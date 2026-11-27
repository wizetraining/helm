# LAB 11 - GitOps avec Argo CD (optionnel)

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~60 min**
> **Prérequis :** Lab 10 terminé : chart `countvisit` 1.1.0 publié dans Harbor ; Traefik et la
> variable `INGRESS_IP` (Lab 07) ; votre compte sur le GitLab de la formation
> `http://gitlab.wizetraining.com` (fourni par le formateur) ; `git` sur le poste.

Jusqu'ici, c'est vous qui lanciez `helm install` et `helm upgrade`. En production, on évite qu'un
humain modifie le cluster depuis son poste : la configuration voulue est décrite dans **Git**, et un
contrôleur qui tourne dans le cluster l'applique en continu. C'est le **GitOps**.

**Argo CD** est ce contrôleur. Vous allez lui confier Countvisit : le chart viendra de Harbor, les
valeurs de production d'un dépôt Git, et Argo CD fera le reste, y compris remettre en état ce
qu'on modifierait à la main.

```text
  Harbor (chart countvisit 1.1.0) ──┐
                                    ├──▶ Argo CD (namespace argocd) ──▶ namespace countvisit-gitops
  GitLab (values-prod.yaml) ────────┘    rend le chart, applique,
                                          surveille les écarts
```

Vous verrez aussi ce que Helm devient dans ce modèle : un simple moteur de rendu.

## Objectifs

1. Installer Argo CD avec son chart Helm.
2. Déclarer un registre OCI Harbor et un dépôt Git comme sources d'Argo CD.
3. Décrire Countvisit dans une `Application` à deux sources : le chart et les valeurs.
4. Comprendre ce qui change par rapport à Helm : releases, hooks, `lookup`, retours arrière.
5. Observer la réconciliation : auto-guérison et déploiement par `git push`.

**Documentation utile :** [Argo CD : prise en main](https://argo-cd.readthedocs.io/en/stable/getting_started/) · [Chart Helm d'Argo CD](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd) · [Argo CD et Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/) · [Sources multiples](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/) · [Configuration déclarative des dépôts](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/) · [Synchronisation automatique](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) · [GitLab : jetons de déploiement](https://docs.gitlab.com/user/project/deploy_tokens/)

---

## Partie 1 : Installer Argo CD

**1.1 - Avec Helm, évidemment**

Ajoutez le dépôt `https://argoproj.github.io/argo-helm` sous le nom `argo`, puis installez le chart
`argo/argo-cd` : release `argocd`, namespace `argocd`. Le Service de l'interface web (`argocd-server`)
doit être de type `LoadBalancer`, pour obtenir une IP de MetalLB. Retrouvez la clé de valeur à
utiliser dans `helm show values`.

<details><summary>Correction</summary>

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm show values argo/argo-cd | grep -n -A3 "^server:" | head        # puis chercher "service:"

helm install argocd argo/argo-cd -n argocd --create-namespace \
  --set server.service.type=LoadBalancer --wait

kubectl get pods -n argocd
```

```text
argocd-application-controller-0                     1/1   Running
argocd-applicationset-controller-...                1/1   Running
argocd-dex-server-...                               1/1   Running
argocd-notifications-controller-...                 1/1   Running
argocd-redis-...                                    1/1   Running
argocd-redis-secret-init-...                        0/1   Completed
argocd-repo-server-...                              1/1   Running
argocd-server-...                                   1/1   Running
```

Les deux composants à retenir :

* le **repo-server** télécharge les sources (Git, dépôts Helm, OCI) et produit les manifestes ;
* l'**application-controller** compare ces manifestes avec le cluster et applique les différences.

Notez qu'Argo CD lui-même est une release Helm : `helm list -n argocd`.

</details>

**1.2 - Se connecter à l'interface**

Récupérez l'IP du Service `argocd-server` et le mot de passe initial de l'utilisateur `admin`, stocké
dans le Secret `argocd-initial-admin-secret`. Connectez-vous à l'interface web.

<details><summary>Correction</summary>

```bash
ARGOCD_IP=$(kubectl get svc argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo https://$ARGOCD_IP

kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
```

Ouvrez `https://<ARGOCD_IP>` et acceptez le certificat auto-signé. Utilisateur `admin`, mot de passe
affiché ci-dessus.

💡 Le CLI `argocd` est optionnel dans ce lab : tout se fait avec `kubectl` et l'interface web.

</details>

---

## Partie 2 : Les valeurs de production dans Git

**2.1 - Le dépôt `countvisit-gitops`**

Sur le GitLab de la formation (`http://gitlab.wizetraining.com`), créez un projet **privé**
`countvisit-gitops` dans votre espace personnel. C'est dans ce GitLab que vous rangerez vos dépôts et
vos pipelines. Ajoutez au projet un fichier `values-prod.yaml` qui configure Countvisit ainsi :

* 3 réplicas ;
* Service `ClusterIP`, Ingress Traefik activé sur l'hôte `countvisit-gitops.<INGRESS_IP>.nip.io` ;
* mot de passe de la base lu dans un Secret existant, `countvisit-gitops-db` ;
* sauvegarde automatique (`backup.enabled`) **désactivée** : vous comprendrez pourquoi en Partie 4.

<details><summary>Correction</summary>

Dans GitLab : **New project** → **Create blank project**, nom `countvisit-gitops`, visibilité
**Private**, case **Initialize repository with a README** cochée (le projet a ainsi une branche
`main`). Créez ensuite le fichier dans l'interface (**+** → **New file**), ou depuis le poste :

```bash
source ~/formation.env
mkdir -p ~/helm-labs/lab11 && cd ~/helm-labs/lab11
git clone http://gitlab.wizetraining.com/<utilisateur>/countvisit-gitops.git && cd countvisit-gitops
# git demande votre identifiant et votre mot de passe GitLab

cat > values-prod.yaml <<EOF
replicaCount: 3

webapp:
  service:
    type: ClusterIP
  ingress:
    enabled: true
    className: traefik
    hosts:
      - host: countvisit-gitops.${INGRESS_IP}.nip.io
        paths:
          - /

postgres:
  existingSecret: countvisit-gitops-db

backup:
  enabled: false
EOF

git add values-prod.yaml && git commit -m "Valeurs de production de Countvisit" && git push
```

Le fichier complet et commenté est dans `~/helm-solutions/lab11/values-prod.yaml`.

Ce fichier ne contient **aucun mot de passe** : un dépôt Git n'est pas un coffre-fort, même privé.

</details>

---

## Partie 3 : L'Application Argo CD

**3.1 - Le Secret de la base, avant tout**

Créez le namespace `countvisit-gitops` et, dedans, le Secret `countvisit-gitops-db` (clés `username`
et `password`) attendu par `values-prod.yaml`.

<details><summary>Correction</summary>

```bash
kubectl create namespace countvisit-gitops
kubectl create secret generic countvisit-gitops-db -n countvisit-gitops \
  --from-literal=username=postgres --from-literal=password='GitOps-2026'
```

En production, ce Secret serait créé par un outil dédié : *External Secrets Operator* (qui le lit dans
Vault ou le gestionnaire de secrets d'un cloud) ou *Sealed Secrets* (Secret chiffré, versionnable dans
Git).

</details>

**3.2 - Déclarer le registre Harbor**

Argo CD doit pouvoir télécharger le chart dans Harbor. Déclarez le registre avec un Secret du
namespace `argocd` portant le label `argocd.argoproj.io/secret-type: repository`, de type `helm`, avec
l'option OCI activée et les identifiants de votre groupe. Vérifiez dans l'interface
(**Settings** → **Repositories**) que la connexion réussit.

<details><summary>Correction</summary>

```yaml
# harbor-repo.yaml : NE PAS versionner (il contient un mot de passe)
apiVersion: v1
kind: Secret
metadata:
  name: harbor-countvisit
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  name: harbor-countvisit
  type: helm
  url: harbor.wizetraining.com/<projet>/<prénom>
  enableOCI: "true"
  username: <utilisateur>
  password: <mot de passe>
```

```bash
kubectl apply -f harbor-repo.yaml
```

🔎 **Attention** - pour Argo CD, l'adresse d'un registre OCI s'écrit **sans** `oci://`, au contraire
de la commande `helm`. C'est `enableOCI: "true"` qui indique le protocole.

</details>

**3.3 - Déclarer le dépôt GitLab**

Le projet `countvisit-gitops` est privé : Argo CD doit lui aussi s'y authentifier. Dans GitLab, créez
un **jeton de déploiement** en lecture seule pour ce projet, puis déclarez le dépôt dans Argo CD avec
un second Secret, de type `git`. Vérifiez la connexion dans **Settings** → **Repositories**.

<details><summary>Correction</summary>

Dans le projet : **Settings** → **Repository** → **Deploy tokens** → **Add token**. Nom `argocd`,
portée `read_repository` uniquement. GitLab affiche une seule fois le nom d'utilisateur du jeton
(par exemple `gitlab+deploy-token-1`) et sa valeur : notez-les.

```yaml
# gitlab-repo.yaml : NE PAS versionner (il contient un jeton)
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-countvisit-gitops
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  name: countvisit-gitops
  type: git
  url: http://gitlab.wizetraining.com/<utilisateur>/countvisit-gitops.git
  username: <utilisateur du jeton>
  password: <jeton>
```

```bash
kubectl apply -f gitlab-repo.yaml
```

Un jeton de déploiement ne donne accès qu'à **ce** projet, en lecture : si le Secret fuit, ni vos
autres projets ni votre compte ne sont exposés. Votre identifiant et votre mot de passe GitLab
fonctionneraient aussi, mais avec tous vos droits.

L'URL doit être **exactement** celle utilisée dans l'`Application` (question suivante), protocole
compris : le GitLab de la formation est servi en `http://`.

</details>

**3.4 - Une Application à deux sources**

Écrivez une `Application` nommée `countvisit-gitops` (namespace `argocd`) qui :

* prend le chart `countvisit` **1.1.0** dans Harbor ;
* lui applique le fichier `values-prod.yaml` de votre dépôt Git, branche `main` ;
* déploie dans le namespace `countvisit-gitops` ;
* se synchronise automatiquement, supprime ce qui disparaît des sources (`prune`) et corrige les
  modifications manuelles (`selfHeal`).

Appliquez-la et suivez la synchronisation dans l'interface.

<details><summary>Correction</summary>

```yaml
# application.yaml (aussi dans ~/helm-solutions/lab11/application.yaml)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: countvisit-gitops
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  sources:
    - repoURL: harbor.wizetraining.com/<projet>/<prénom>
      chart: countvisit
      targetRevision: 1.1.0
      helm:
        valueFiles:
          - $values/values-prod.yaml
    - repoURL: http://gitlab.wizetraining.com/<utilisateur>/countvisit-gitops.git
      targetRevision: main
      ref: values
  destination:
    server: https://kubernetes.default.svc
    namespace: countvisit-gitops
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f application.yaml
kubectl get applications -n argocd -w
```

```text
NAME                SYNC STATUS   HEALTH STATUS
countvisit-gitops   OutOfSync     Missing
countvisit-gitops   Synced        Progressing
countvisit-gitops   Synced        Healthy
```

* La première source fournit le **chart**. `targetRevision` est la **version du chart**.
* La seconde source est un dépôt Git référencé sous le nom `values` (`ref: values`). Elle ne produit
  aucun objet : elle sert seulement à fournir des fichiers. `$values/values-prod.yaml` désigne le
  fichier à la racine de ce dépôt.
* Le finalizer `resources-finalizer.argocd.argoproj.io` fait supprimer les objets de l'application
  quand on supprime l'`Application`.

C'est la **dernière** commande `kubectl apply` du lab : à partir de maintenant, on modifie Git, pas le
cluster.

</details>

---

## Partie 4 : Ce que Helm devient

**4.1 - L'application tourne**

Vérifiez que l'application répond sur `http://countvisit-gitops.<INGRESS_IP>.nip.io`, et comptez ses
Pods.

<details><summary>Correction</summary>

```bash
source ~/formation.env
kubectl get pods,ingress -n countvisit-gitops
curl -s http://countvisit-gitops.${INGRESS_IP}.nip.io/ | grep -o "<title>.*</title>"
```

Trois Pods `countvisit-gitops-webapp-...` et un Pod `countvisit-gitops-postgres-0`. Argo CD utilise
le nom de l'`Application` comme nom de release : les objets s'appellent donc `countvisit-gitops-...`.

🩺 Si l'application reste en `Progressing`, regardez l'Ingress : Argo CD le considère sain quand sa
colonne `ADDRESS` est renseignée par le contrôleur d'Ingress.

</details>

**4.2 - Où est la release ?**

Listez les releases Helm de tout le cluster. Voyez-vous `countvisit-gitops` ? Comment Argo CD
utilise-t-il Helm ? Qu'est-ce que cela change pour un retour arrière ?

<details><summary>Réponse</summary>

```bash
helm list -A          # argocd, countvisit, traefik... mais pas countvisit-gitops
kubectl get secrets -n countvisit-gitops -l owner=helm      # aucun Secret de release
```

Argo CD n'exécute **jamais** `helm install` ni `helm upgrade`. Son repo-server lance l'équivalent de
`helm template` pour produire les manifestes, puis l'application-controller les applique lui-même.
Il n'y a donc pas de release, pas de Secret `sh.helm.release.v1...`, et `helm history`,
`helm rollback` ou `helm uninstall` ne connaissent pas cette application.

Le cycle de vie appartient à Argo CD :

| Avec Helm | Avec Argo CD |
| --- | --- |
| `helm upgrade` | un commit dans Git (valeurs) ou dans l'`Application` (version du chart) |
| `helm history` | l'historique Git, et l'onglet **History** de l'application |
| `helm rollback` | `git revert` : on revient en arrière **dans Git** |
| `helm list` | `kubectl get applications -n argocd` |

Helm reste indispensable pour **écrire** et **publier** les charts : c'est leur format qui circule.

</details>

**4.3 - Pourquoi désactiver la sauvegarde et créer le Secret à la main ?**

Deux réglages de `values-prod.yaml` viennent de différences entre Helm et Argo CD. Lisez la page
[Argo CD et Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/) et expliquez :

1. ce que deviendraient les Jobs du Lab 09 (hooks `pre-upgrade,pre-rollback`) lors de la **première**
   synchronisation ;
2. ce que deviendrait le mot de passe généré par le chart (fonction `lookup`, Lab 06) si on ne
   fournissait pas `postgres.existingSecret` ;
3. ce que deviennent les tests `helm test` du Lab 09.

<details><summary>Réponse</summary>

1. Argo CD traduit les annotations de hook de Helm en **phases de synchronisation** : `pre-install` et
   `pre-upgrade` deviennent `PreSync`, `post-install` et `post-upgrade` deviennent `PostSync`,
   `pre-rollback` est ignoré, `hook-weight` devient une *sync wave*. Argo CD ne fait pas la différence
   entre une installation et une mise à jour : nos Jobs `pre-upgrade` tourneraient dès la **première**
   synchronisation, avant la création de la base et du volume de sauvegarde. La vérification de la base
   échouerait, la sauvegarde attendrait un volume qui n'existe pas, et la synchronisation échouerait.
2. `helm template` ne contacte pas le cluster : `lookup` renvoie toujours un résultat vide. Le chart
   générerait un **nouveau** mot de passe aléatoire à chaque rendu, c'est-à-dire à chaque
   rafraîchissement d'Argo CD. L'application serait toujours `OutOfSync`, et PostgreSQL, qui garde le
   mot de passe de sa première initialisation, refuserait les connexions dès le deuxième rendu. Avec
   Argo CD, les secrets doivent venir d'un Secret existant.
3. Les hooks `test` n'ont pas d'équivalent : Argo CD **ignore** ces manifestes. Les Pods de test ne
   sont jamais créés.

Retenez-le pour vos propres charts : un chart prévu pour Argo CD doit fonctionner avec un rendu
**déterministe** et sans accès au cluster.

</details>

---

## Partie 5 : La réconciliation en action

**5.1 - L'auto-guérison**

Faites ce qu'un administrateur pressé ferait : passez le Deployment de l'application à 1 réplica
avec `kubectl scale`. Observez pendant quelques secondes. Supprimez ensuite le Service
`countvisit-gitops-webapp`. Que se passe-t-il ?

<details><summary>Correction</summary>

```bash
kubectl scale deployment countvisit-gitops-webapp -n countvisit-gitops --replicas=1
kubectl get deployment countvisit-gitops-webapp -n countvisit-gitops -w      # revient à 3

kubectl delete service countvisit-gitops-webapp -n countvisit-gitops
kubectl get service -n countvisit-gitops                                    # recréé
```

Argo CD détecte l'écart entre le cluster et les sources (état **OutOfSync**) et, avec
`selfHeal: true`, réapplique aussitôt l'état décrit. L'onglet **History and Rollback** et les
événements de l'application en gardent la trace. Le seul moyen durable de changer l'application est
de modifier Git.

</details>

**5.2 - Déployer par un commit**

L'équipe veut 2 réplicas en production. Faites le changement **dans Git**, puis observez le cluster.
Comment revenir en arrière ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab11/countvisit-gitops
sed -i.orig 's/^replicaCount: 3/replicaCount: 2/' values-prod.yaml && rm values-prod.yaml.orig
git commit -am "Production : 2 réplicas" && git push
# ou : modifiez le fichier directement dans GitLab (bouton Edit), puis Commit changes

kubectl get pods -n countvisit-gitops -l app.kubernetes.io/component=webapp -w
```

Argo CD interroge ses sources toutes les 3 minutes environ. Pour ne pas attendre, cliquez sur
**Refresh** dans l'interface. Les Pods passent à 2.

Pour revenir en arrière : `git revert HEAD && git push`. Le retour arrière est un commit comme un
autre, relu, tracé et réversible.

Passer à une nouvelle version du chart se fait de la même façon, en changeant `targetRevision` dans
l'`Application`. En pratique, les manifestes `Application` sont eux-mêmes rangés dans Git, et une
application Argo CD les déploie (modèle *app of apps*).

</details>

---

## 🧹 Nettoyage

```bash
kubectl delete application countvisit-gitops -n argocd       # le finalizer supprime les objets
kubectl delete namespace countvisit-gitops                   # volume de la base et Secret compris
kubectl delete secret harbor-countvisit gitlab-countvisit-gitops -n argocd
helm uninstall argocd -n argocd
kubectl delete namespace argocd
kubectl get crd | grep argoproj.io                           # les CRD d'Argo CD sont conservées
```

Le chart d'Argo CD conserve volontairement ses CRD à la désinstallation, pour ne pas supprimer par
accident toutes les `Application` d'un cluster. Supprimez-les si vous n'en avez plus besoin :
`kubectl get crd -o name | grep argoproj.io | xargs kubectl delete`.

Gardez le projet GitLab `countvisit-gitops` : il contient l'historique de vos déploiements.

---

## ✅ État attendu en fin de lab

* les namespaces `argocd` et `countvisit-gitops` n'existent plus ;
* la release `countvisit` du namespace `countvisit` est inchangée ;
* votre dépôt `countvisit-gitops` contient l'historique des changements de `values-prod.yaml`.

---

## Points clés

* GitOps : l'état voulu est dans Git, un contrôleur du cluster l'applique et corrige les écarts
  (`selfHeal`). On ne déploie plus avec `kubectl` ni `helm` depuis son poste.
* Une `Application` Argo CD peut combiner plusieurs sources : le chart dans un registre OCI (sans
  `oci://`, avec `enableOCI`) et les valeurs dans Git (`ref`, `$values/...`).
* Argo CD rend les charts avec `helm template` : pas de release, pas de `helm history` ni de
  `helm rollback`. Le retour arrière se fait dans Git.
* Les hooks Helm deviennent des phases Argo CD (`pre-upgrade` → `PreSync`, `test` ignoré) et
  `lookup` ne voit pas le cluster : un chart destiné à Argo CD doit avoir un rendu déterministe.
* Les secrets ne vont pas dans Git : Secret existant, External Secrets ou Sealed Secrets.
