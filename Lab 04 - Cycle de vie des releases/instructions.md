# LAB 04 - Cycle de vie des releases

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~65 min**
> **Prérequis :** Lab 03 terminé : le chart `~/helm-labs/lab03/countvisit` (ou la solution
> `~/helm-solutions/lab03/countvisit`). L'outil `jq` sur le poste (sinon, `python3`).

Votre chart fonctionne. Reste à l'exploiter : mettre à jour la configuration, savoir ce qui est
installé et avec quelles valeurs, revenir en arrière quand une mise à jour casse, et comprendre ce
que Helm garde en mémoire. Ce lab suit la vie d'une release `countvisit`, de l'installation à la
désinstallation, en passant par une mise à jour ratée.

## Objectifs

1. Retrouver où Helm stocke l'état d'une release, et le lire.
2. Mettre à jour une release avec un fichier de valeurs, et éviter le piège des valeurs oubliées.
3. Prévisualiser une mise à jour avant de l'appliquer.
4. Diagnostiquer une mise à jour ratée, revenir en arrière avec `helm rollback`, et automatiser ce
   retour avec `--rollback-on-failure`.
5. Comprendre ce qui se passe quand Helm perd sa mémoire, et comment il adopte des objets
   existants.
6. Désinstaller une release proprement, sans oublier les volumes.

**Documentation utile :** [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/) · [helm rollback](https://helm.sh/docs/helm/helm_rollback/) · [helm history](https://helm.sh/docs/helm/helm_history/) · [helm get](https://helm.sh/docs/helm/helm_get/) · [Plugin helm-diff](https://github.com/databus23/helm-diff) · [Nouveautés de Helm 4](https://helm.sh/docs/overview/)

---

## Partie 1 : Installation et mémoire de Helm

**1.1 - Installer et attendre**

Copiez votre chart dans `~/helm-labs/lab04`. Installez-le sous le nom de release `countvisit`, dans
le namespace `countvisit`, en demandant à Helm d'**attendre** que l'application soit prête (3
minutes maximum). Affichez ensuite l'état de la release.

<details><summary>Correction</summary>

```bash
mkdir -p ~/helm-labs/lab04 && cd ~/helm-labs/lab04
cp -R ~/helm-labs/lab03/countvisit .        # ou ~/helm-solutions/lab03/countvisit

helm install countvisit ./countvisit -n countvisit --create-namespace --wait --timeout 3m
helm status countvisit -n countvisit
kubectl get all -n countvisit
```

Sans `--wait`, `helm install` rend la main dès que Kubernetes a **accepté** les objets, sans
attendre que les Pods démarrent. Avec `--wait`, Helm surveille les objets (Deployment déployé,
StatefulSet prêt, Pods prêts) jusqu'au délai `--timeout` (5 minutes par défaut). C'est l'option à
utiliser dans un pipeline : la commande échoue si l'application ne démarre pas.

La release s'appelle `countvisit` : les objets sont nommés `countvisit-webapp`,
`countvisit-postgres`, `countvisit-pg-secret`, `countvisit-webapp-config`.

</details>

**1.2 - Où est la mémoire de Helm ?**

Helm n'a pas de serveur ni de base de données. Il garde pourtant l'historique de chaque release.
Cherchez où, dans le namespace `countvisit`. Quels labels portent ces objets ?

<details><summary>Correction</summary>

```bash
kubectl get secrets -n countvisit
kubectl get secrets -n countvisit -l owner=helm --show-labels
```

```text
NAME                               TYPE                 DATA   AGE   LABELS
sh.helm.release.v1.countvisit.v1   helm.sh/release.v1   1      2m    modifiedAt=1795782485,name=countvisit,owner=helm,status=deployed,version=1
```

Chaque **révision** d'une release est un Secret de type `helm.sh/release.v1`, dans le namespace de
la release, nommé `sh.helm.release.v1.<release>.v<révision>`. Les labels permettent à Helm de
retrouver rapidement l'historique (`name`), la révision (`version`) et la révision active
(`status=deployed`).

Conséquence : les droits sur Helm sont les droits Kubernetes. Pour lister les releases d'un
namespace, il faut pouvoir lire ses Secrets.

</details>

**1.3 - Lire une révision**

Le Secret contient la release complète, compressée. Décodez-la et affichez le nom, la révision,
l'état, les valeurs fournies et la version du chart.

<details><summary>Correction</summary>

```bash
kubectl get secret sh.helm.release.v1.countvisit.v1 -n countvisit -o jsonpath='{.data.release}' \
  | base64 -d | base64 -d | gunzip \
  | jq '{name, version, status: .info.status, values: .config, chart: .chart.metadata.version}'
```

```json
{
  "name": "countvisit",
  "version": 1,
  "status": "deployed",
  "values": null,
  "chart": "0.1.0"
}
```

Sans `jq`, remplacez la dernière ligne par `| python3 -m json.tool | head -40`.

Le contenu est encodé deux fois en base64 (une fois par Helm, une fois par Kubernetes pour tout
Secret), puis compressé en gzip. On y trouve le chart **entier** (templates, `values.yaml`), les
valeurs fournies par l'utilisateur (`config`, vide ici), le rendu final (`manifest`) et les
`NOTES`. C'est ce qui permet à `helm rollback` de revenir à une révision sans avoir le chart sous la
main.

Les commandes `helm get` lisent ce même Secret, sans décodage manuel :

```bash
helm get values countvisit -n countvisit       # valeurs fournies
helm get manifest countvisit -n countvisit     # le YAML envoyé au cluster
helm get notes countvisit -n countvisit
helm get all countvisit -n countvisit          # tout
```

</details>

**1.4 - La marque de Helm sur les objets**

Affichez les annotations et les labels du Deployment `countvisit-webapp`. Qu'est-ce que Helm a
ajouté, alors que le chart ne le demande pas ?

<details><summary>Correction</summary>

```bash
kubectl get deployment countvisit-webapp -n countvisit -o jsonpath='{.metadata.annotations}'; echo
kubectl get deployment countvisit-webapp -n countvisit --show-labels
```

```text
{"deployment.kubernetes.io/revision":"1","meta.helm.sh/release-name":"countvisit","meta.helm.sh/release-namespace":"countvisit"}
```

```text
NAME                READY   ...   LABELS
countvisit-webapp   2/2           app.kubernetes.io/managed-by=Helm,app=countvisit,component=webapp
```

Sur **chaque** objet qu'il crée, Helm pose deux annotations, `meta.helm.sh/release-name` et
`meta.helm.sh/release-namespace`, et le label `app.kubernetes.io/managed-by=Helm`. C'est grâce à
elles qu'il a refusé, au Lab 03, de prendre les objets de la release `prod` pour la `staging`.

</details>

---

## Partie 2 : Les valeurs au fil des révisions

**2.1 - Un fichier de valeurs pour la production**

La production doit tourner avec 3 répliques. Plutôt que `--set`, créez un fichier
`values-prod.yaml` et mettez la release à jour avec ce fichier. Affichez ensuite les valeurs de la
release : celles que vous avez fournies, puis **toutes** les valeurs calculées, puis celles de la
révision 1.

<details><summary>Correction</summary>

`values-prod.yaml` :

```yaml
# Valeurs de production de Countvisit (Lab 04)
# À passer à chaque install / upgrade : helm upgrade ... -f values-prod.yaml
replicaCount: 3
```

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml
kubectl get pods -n countvisit -l component=webapp       # 3 Pods

helm get values countvisit -n countvisit
helm get values countvisit -n countvisit --all
helm get values countvisit -n countvisit --revision 1
```

```text
USER-SUPPLIED VALUES:
replicaCount: 3
```

`--all` affiche le résultat de la fusion : `values.yaml` du chart, puis les fichiers `-f` dans
l'ordre, puis les `--set`. En cas de conflit, **le dernier l'emporte**. La révision 1 n'a aucune
valeur fournie (`null`).

Un fichier de valeurs se versionne dans Git, se relit en revue de code, et se réutilise à chaque
mise à jour : c'est la bonne pratique, `--set` sert aux essais et aux valeurs ponctuelles.

</details>

**2.2 - 🩺 Les répliques disparues**

Un collègue doit changer le type du Service. Il tape, sans le fichier de production :

```bash
helm upgrade countvisit ./countvisit -n countvisit --set webapp.service.type=NodePort
```

Combien de Pods `webapp` tournent ensuite ? Pourquoi ? Comment aurait-il dû faire ?

<details><summary>Correction</summary>

```bash
kubectl get pods -n countvisit -l component=webapp     # 2 Pods : un a été supprimé
helm get values countvisit -n countvisit
```

```text
USER-SUPPLIED VALUES:
webapp:
  service:
    type: NodePort
```

À chaque `upgrade`, Helm recalcule les valeurs à partir de `values.yaml` du chart et de ce qui est
passé **sur cette commande**. Le `replicaCount: 3` de la révision précédente n'a pas été repris :
on revient au défaut du chart, 2.

Trois façons de faire :

| Option | Comportement |
| --- | --- |
| `-f values-prod.yaml --set ...` | **recommandé** : on repasse toujours les mêmes fichiers |
| `--reuse-values --set ...` | reprend les valeurs de la révision précédente ; ignore les nouvelles valeurs par défaut si le chart a évolué |
| `--reset-then-reuse-values --set ...` | repart des défauts du chart actuel, puis réapplique les valeurs fournies précédemment |

`--reuse-values` paraît pratique, mais une nouvelle clé ajoutée dans le `values.yaml` d'une
nouvelle version du chart ne sera pas prise en compte : le rendu peut échouer ou produire un objet
incomplet. Remettez la production dans le bon état :

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml
```

</details>

---

## Partie 3 : Voir avant d'appliquer

**3.1 - Le rendu côté serveur**

Avant de passer à 4 répliques, prévisualisez la mise à jour avec `helm upgrade --dry-run=server`.
Quelle différence avec `helm template` ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml --set replicaCount=4 \
  --dry-run=server | less
```

La commande affiche le rendu complet et les `NOTES`, sans rien modifier. Contrairement à
`helm template`, elle contacte le cluster : elle lit la release en place, la version de Kubernetes,
et les fonctions qui lisent le cluster (`lookup`, Lab 06) fonctionnent.

Deux limites :

* on voit **tout** le rendu, pas ce qui change. Sur un chart de 30 objets, impossible de repérer la
  ligne modifiée à l'œil ;
* les objets ne sont **pas** soumis à l'API Server. Un port de nœud hors plage ou un champ
  immuable modifié passent la simulation, et ne sont refusés qu'au vrai `upgrade` (vous le verrez
  aux Labs 05 et 08).

</details>

**3.2 - Le plugin helm-diff**

Installez le plugin `helm-diff` et affichez **uniquement les différences** entre la release
installée et la mise à jour à 4 répliques.

<details><summary>Correction</summary>

```bash
helm plugin install https://github.com/databus23/helm-diff --verify=false
helm plugin list

helm diff upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml --set replicaCount=4
```

```text
countvisit, countvisit-webapp, Deployment (apps) has changed:
  ...
  spec:
-   replicas: 3
+   replicas: 4
  ...
```

Helm 4 vérifie la signature des plugins à l'installation. `helm-diff` ne publie pas encore de
signature : `--verify=false` désactive la vérification pour ce plugin. À n'utiliser que pour des
plugins dont vous connaissez la source.

`helm diff upgrade` prend exactement les mêmes arguments que `helm upgrade`. C'est l'étape à
ajouter dans un pipeline avant toute mise à jour de production. Rien n'a été modifié : la
production reste à 3 répliques.

</details>

---

## Partie 4 : La mise à jour ratée

**4.1 - 🩺 Une faute de frappe**

Mettez à jour la release avec l'image `v1-typo` (faute de frappe volontaire), en gardant le fichier
de production. Que répond Helm ? Dans quel état sont les Pods ? L'application répond-elle encore ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml --set webapp.image.tag=v1-typo
helm list -n countvisit                       # STATUS : deployed
kubectl get pods -n countvisit -l component=webapp
```

```text
NAME                                 READY   STATUS             RESTARTS   AGE
countvisit-webapp-6c9d8b7f5-4kxqz    1/1     Running            0          12m
countvisit-webapp-6c9d8b7f5-q8wrt    1/1     Running            0          12m
countvisit-webapp-6c9d8b7f5-zt2wd    1/1     Running            0          9m
countvisit-webapp-7f6c5d9b8-m2kpl    0/1     ImagePullBackOff   0          40s
```

Helm annonce un succès : sans `--wait`, il considère la mise à jour réussie dès que Kubernetes a
accepté le nouveau Deployment. Kubernetes, lui, n'arrive pas à télécharger l'image.

L'application répond toujours : la stratégie de mise à jour progressive du Deployment crée **un**
Pod de plus (`maxSurge`) et ne supprime aucun ancien Pod (`maxUnavailable` à 0 avec 3 répliques)
tant que le nouveau n'est pas prêt. Elle restera bloquée ainsi.

</details>

**4.2 - L'historique et le retour arrière**

Affichez l'historique de la release. Revenez à la dernière révision qui fonctionnait. Que montre
l'historique ensuite ?

<details><summary>Correction</summary>

```bash
helm history countvisit -n countvisit
```

```text
REVISION   UPDATED   STATUS       CHART              APP VERSION   DESCRIPTION
1          ...       superseded   countvisit-0.1.0   v1            Install complete
2          ...       superseded   countvisit-0.1.0   v1            Upgrade complete
3          ...       superseded   countvisit-0.1.0   v1            Upgrade complete
4          ...       superseded   countvisit-0.1.0   v1            Upgrade complete
5          ...       deployed     countvisit-0.1.0   v1            Upgrade complete
```

Les numéros dépendent de vos manipulations. Ici, la révision 4 est la dernière bonne
(`-f values-prod.yaml`), la 5 contient la faute de frappe.

```bash
helm rollback countvisit 4 -n countvisit
helm history countvisit -n countvisit
kubectl get pods -n countvisit -l component=webapp       # le Pod en erreur a disparu
```

```text
5          ...       superseded   countvisit-0.1.0   v1            Upgrade complete
6          ...       deployed     countvisit-0.1.0   v1            Rollback to 4
```

Un rollback ne revient pas à la révision 4 : il crée une **révision 6** dont le contenu est celui
de la 4. L'historique ne recule jamais, il garde la trace de l'incident et de sa correction.
`helm rollback countvisit` sans numéro revient à la révision précédente.

Helm conserve 10 révisions par release (`--history-max` sur `helm upgrade` pour changer cette
limite) : au-delà, les plus anciennes sont supprimées.

</details>

**4.3 - Attendre pour savoir**

Refaites la même mise à jour ratée, cette fois avec `--wait --timeout 60s`. Quel est l'état de la
release ? Revenez ensuite à la révision précédente.

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml \
  --set webapp.image.tag=v1-typo --wait --timeout 60s
```

Après 60 secondes, Helm abandonne :

```text
Error: UPGRADE FAILED: resource Deployment/countvisit/countvisit-webapp not ready. status: InProgress, message: Updated: 1/3
context deadline exceeded
```

Le code de retour n'est pas nul (`echo $?` affiche `1`) : un pipeline s'arrête.

```bash
helm history countvisit -n countvisit
# 7   ...   failed   ...   Upgrade "countvisit" failed: ...

helm rollback countvisit -n countvisit
```

La release est en état `failed`, mais les objets, eux, sont bien ceux de la révision 7 : le Pod en
`ImagePullBackOff` est toujours là. `--wait` dit la vérité, il ne répare rien.

</details>

**4.4 - Le retour arrière automatique**

Refaites la mise à jour ratée avec `--rollback-on-failure --timeout 60s`. Que contient l'historique
ensuite ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-prod.yaml \
  --set webapp.image.tag=v1-typo --rollback-on-failure --timeout 60s

helm history countvisit -n countvisit
```

```text
9    ...   failed       ...   Upgrade "countvisit" failed: ...
10   ...   deployed     ...   Rollback to 8
```

`--rollback-on-failure` implique `--wait` : en cas d'échec, Helm revient lui-même à la dernière
révision réussie. Sur une `helm install`, l'équivalent supprime la release ratée.

Cette option s'appelait `--atomic` jusqu'à Helm 3. Avec Helm 4, `--atomic` fonctionne encore, avec
un avertissement d'obsolescence : utilisez le nouveau nom dans vos scripts.

💡 Dans un pipeline, on combine souvent ces options avec `helm upgrade --install` : la commande
installe la release si elle n'existe pas, et la met à jour sinon. La même ligne sert au premier
déploiement et aux suivants.

```bash
helm upgrade --install countvisit ./countvisit -n countvisit --create-namespace \
  -f values-prod.yaml --rollback-on-failure --timeout 3m
```

</details>

---

## Partie 5 : L'amnésie et l'adoption

**5.1 - 🩺 Les Secrets supprimés**

Un script de « nettoyage » a supprimé tous les Secrets Helm du namespace. Reproduisez-le, puis
répondez : que voit Helm ? L'application fonctionne-t-elle encore ?

```bash
kubectl delete secret -n countvisit -l owner=helm,name=countvisit
```

<details><summary>Correction</summary>

```bash
helm list -n countvisit                    # vide
helm status countvisit -n countvisit       # Error: release: not found
kubectl get all -n countvisit              # tout est là
```

Sans ses Secrets, Helm ne sait plus que la release existe. Kubernetes, lui, ne connaît pas Helm :
le Deployment, le StatefulSet et les Services continuent de tourner. L'application répond
toujours.

Le risque est ailleurs : plus de `helm upgrade`, plus de `helm rollback`, plus de
`helm uninstall`. On est revenu à la situation du Lab 01.

</details>

**5.2 - Reprendre la main**

Réinstallez la release `countvisit` avec le même chart et le fichier de production. Helm
accepte-t-il ? Les Pods ont-ils redémarré ? Quel est le numéro de révision ?

<details><summary>Correction</summary>

```bash
helm install countvisit ./countvisit -n countvisit -f values-prod.yaml
helm history countvisit -n countvisit       # révision 1 : l'historique précédent est perdu
kubectl get pods -n countvisit              # même AGE : rien n'a redémarré
```

Helm trouve les objets existants et lit leurs métadonnées : le label
`app.kubernetes.io/managed-by` vaut `Helm`, `meta.helm.sh/release-name` vaut `countvisit` et
`meta.helm.sh/release-namespace` vaut `countvisit`, exactement la release qu'on installe. Il les **adopte** au lieu de refuser, et les met à jour si nécessaire. Le rendu étant
identique, rien ne change.

C'est la même vérification qu'au Lab 03, dans l'autre sens : là-bas, les objets appartenaient à
`prod` et l'installation de `staging` a été refusée.

💡 Pour faire adopter par Helm des objets créés avec `kubectl` (une application du Lab 01, par
exemple), il suffit de leur poser ces deux annotations et ce label, puis d'installer une release
dont le rendu produit des objets de mêmes noms :

```bash
kubectl annotate deployment webapp meta.helm.sh/release-name=countvisit \
  meta.helm.sh/release-namespace=countvisit
kubectl label deployment webapp app.kubernetes.io/managed-by=Helm
```

</details>

---

## Partie 6 : Désinstaller

**6.1 - Garder l'historique**

Désinstallez la release en **gardant son historique**. Que montre `helm list` ? Que reste-t-il dans
le namespace ?

<details><summary>Correction</summary>

```bash
helm uninstall countvisit -n countvisit --keep-history
helm list -n countvisit                    # countvisit ... STATUS : uninstalled
helm list -n countvisit --deployed         # vide : plus aucune release active
helm history countvisit -n countvisit      # l'historique est toujours là
kubectl get all,pvc,secret -n countvisit
```

```text
NAME                                               STATUS   VOLUME   CAPACITY   ...
persistentvolumeclaim/data-countvisit-postgres-0   Bound    pvc-...  1Gi

NAME                                      TYPE                 DATA
secret/sh.helm.release.v1.countvisit.v1   helm.sh/release.v1   1
```

Avec Helm 4, `helm list` affiche les releases dans **tous** les états (`deployed`, `failed`,
`uninstalled`...). Les options `--deployed`, `--failed` ou `--uninstalled` filtrent la liste.

Tous les objets du chart ont disparu, sauf deux choses :

* le **PVC** `data-countvisit-postgres-0` : il a été créé par le contrôleur du StatefulSet, pas
  par Helm. Les données de la base sont toujours là ;
* le Secret de la release, conservé par `--keep-history` : il permet un audit après coup.

Avec un historique conservé, le nom `countvisit` reste réservé : `helm install countvisit`
refuserait (`cannot reuse a name that is still in use`), sauf avec `--replace`.

</details>

**6.2 - Repartir sur une base propre**

Le Lab 05 a besoin d'une release `countvisit` toute neuve. Supprimez le namespace (il emporte le
PVC et l'historique), puis réinstallez la release avec le chart du Lab 03 et ses valeurs par
défaut. Vérifiez que l'application répond.

<details><summary>Correction</summary>

```bash
kubectl delete namespace countvisit
helm install countvisit ./countvisit -n countvisit --create-namespace --wait --timeout 3m
helm list -n countvisit
source ~/formation.env && echo http://$NODE_IP:30080
```

Le compteur repart de 1 : le volume a été supprimé avec le namespace. Gardez cette release, le
Lab 05 la met à jour.

</details>

---

## ✅ État attendu en fin de lab

* la release `countvisit` (révision 1, état `deployed`, chart `countvisit-0.1.0`) tourne dans le
  namespace `countvisit`, avec les valeurs par défaut du chart : 2 Pods `webapp`, port 30080 ;
* le plugin `helm-diff` est installé (`helm plugin list`) ;
* le fichier `~/helm-labs/lab04/values-prod.yaml` existe (aussi dans
  `~/helm-solutions/lab04/values-prod.yaml`).

🧹 **Nettoyage** : rien à supprimer, la release sert au Lab 05.

---

## Points clés

* Chaque révision d'une release est un Secret `sh.helm.release.v1.<release>.v<n>` dans le namespace
  de la release : chart, valeurs, rendu et notes. `helm get` le lit pour vous.
* Helm marque chaque objet avec `meta.helm.sh/release-name` et `meta.helm.sh/release-namespace` ;
  il adopte un objet existant si ces annotations correspondent, et refuse sinon.
* À chaque `upgrade`, les valeurs repartent du chart : repassez toujours les mêmes fichiers `-f`.
  `--reuse-values` a des effets de bord, `--reset-then-reuse-values` est plus sûr.
* `helm upgrade --dry-run=server` fait le rendu avec les informations du cluster, sans soumettre les
  objets à l'API Server ; `helm diff upgrade` montre ce qui change.
* Sans `--wait`, Helm annonce un succès dès que Kubernetes accepte les objets.
  `--rollback-on-failure` (ex-`--atomic`) attend et revient en arrière tout seul.
* Un rollback crée une nouvelle révision : l'historique ne recule jamais.
* `helm uninstall` ne supprime pas les PVC créés par un StatefulSet ; `--keep-history` garde la
  trace de la release.
