# LAB 10 - Packager et distribuer le chart

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~50 min** (+ 15 min pour la partie optionnelle)
> **Prérequis :** Lab 09 terminé : release `countvisit` dans le namespace `countvisit` (chart 0.6.0),
> Traefik et la variable `INGRESS_IP` (Lab 07). Les identifiants du registre Harbor
> `harbor.wizetraining.com` (un projet par groupe) fournis par le formateur.

Depuis le Lab 03, votre chart vit dans un dossier de votre poste. Pour l'installer, il faut ce
dossier, le dossier `postgres` à côté, et lancer `helm dependency build` avant. Personne d'autre que
vous ne peut le déployer.

Dans ce lab, vous transformez ce dossier en un **artefact versionné**, une archive `.tgz` qui contient
tout, sous-chart compris. Vous la publiez dans **Harbor**, le registre de l'entreprise, au format
**OCI** (le même format que les images de conteneurs). N'importe qui ayant accès au registre peut
alors installer Countvisit avec une seule commande, sans jamais voir le code source du chart.

```text
 ~/helm-labs/lab10/countvisit/      helm package        countvisit-1.0.0.tgz      helm push
 ~/helm-labs/lab10/postgres/     ─────────────────▶   (chart + sous-chart)   ─────────────────▶  Harbor
                                                                                                    │
                                    helm install oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit
                                                                                                    ▼
                                                                                        release countvisit-oci
```

## Objectifs

1. Distinguer la version du chart (`version`) de la version de l'application (`appVersion`).
2. Compléter les métadonnées du chart et contraindre la version de Kubernetes (`kubeVersion`).
3. Empaqueter le chart avec ses dépendances (`helm package`).
4. Publier le chart dans un registre OCI (`helm registry login`, `helm push`).
5. Installer et mettre à jour une release uniquement depuis le registre.
6. Comparer avec un dépôt Helm « classique » (`index.yaml`).

**Documentation utile :** [Fichier Chart.yaml](https://helm.sh/docs/topics/charts/#the-chartyaml-file) · [helm package](https://helm.sh/docs/helm/helm_package/) · [Registres OCI](https://helm.sh/docs/topics/registries/) · [Dépôts de charts](https://helm.sh/docs/topics/chart_repository/) · [Harbor : gérer les charts](https://goharbor.io/docs/main/working-with-projects/working-with-images/managing-helm-charts/) · [Signer un chart](https://helm.sh/docs/topics/provenance/)

---

## Partie 1 : Préparer la version 1.0.0

Repartez de votre chart du Lab 09, ou de la solution :

```bash
mkdir -p ~/helm-labs/lab10 && cd ~/helm-labs/lab10
cp -R ~/helm-labs/lab09/countvisit ~/helm-labs/lab09/postgres .
# ou : cp -R ~/helm-solutions/lab09/countvisit ~/helm-solutions/lab09/postgres .
rm -rf countvisit/charts            # on reconstruira les dépendances proprement
```

**1.1 - Deux numéros de version**

Ouvrez `countvisit/Chart.yaml`. Il contient `version: 0.6.0` et `appVersion: "v1"`. Pour chacune
des situations suivantes, dites lequel des deux champs change, et comment :

1. vous ajoutez une option `webapp.podAnnotations` dans les templates ;
2. l'équipe de développement publie l'image `webapp-count-secure:v2`, et vous changez le tag par
   défaut ;
3. vous corrigez une faute de frappe dans `NOTES.txt` ;
4. vous renommez la clé `webapp.service.nodePort` en `webapp.service.port.node`.

<details><summary>Réponse</summary>

| Situation | `version` (le chart) | `appVersion` (l'application) |
| --- | --- | --- |
| 1. nouvelle option | 0.6.0 → **0.7.0** (fonctionnalité compatible) | inchangée |
| 2. nouvelle image | 0.6.0 → 0.6.1 ou 0.7.0 : le chart **change aussi** | `v1` → **`v2`** |
| 3. correction de NOTES.txt | 0.6.0 → **0.6.1** (correctif) | inchangée |
| 4. clé renommée | 0.6.0 → **1.0.0** (rupture : les fichiers de valeurs existants ne marchent plus) | inchangée |

`version` suit le **versionnage sémantique** (SemVer, `MAJEUR.MINEUR.CORRECTIF`) et Helm l'exige :
c'est elle qui identifie l'archive. `appVersion` est une simple information, au format libre. Dans
notre chart, elle sert aussi de tag d'image par défaut (helper `countvisit.image`, Lab 05).

La règle qui découle de tout cela : **une version publiée ne change plus jamais**. Le moindre
changement dans le chart, même un commentaire, donne un nouveau numéro.

</details>

**1.2 - Un chart propre avant publication**

Lancez `helm lint --strict countvisit`. Que se passe-t-il, et que faut-il faire avant ?

<details><summary>Correction</summary>

```bash
helm lint --strict countvisit
```

```text
==> Linting countvisit
[INFO] Chart.yaml: icon is recommended
[WARNING] /home/.../countvisit: chart directory is missing these dependencies: postgres

Error: 1 chart(s) linted, 1 chart(s) failed
```

Avec `--strict`, un simple avertissement fait échouer le lint : c'est le mode à utiliser en
intégration continue. Ici, le dossier `charts/` est vide (nous l'avons supprimé) : il faut d'abord
reconstruire les dépendances à partir de `Chart.lock`.

```bash
helm dependency build countvisit
ls countvisit/charts                       # postgres-0.1.0.tgz
helm lint --strict countvisit              # 1 chart(s) linted, 0 chart(s) failed
```

💡 `helm dependency build` rafraîchit au passage tous les dépôts déclarés sur votre poste
(`helm repo list`), ce qui peut être long. Avec une dépendance locale (`file://`), ajoutez
`--skip-refresh`.

</details>

**1.3 - Les métadonnées**

Le chart va être publié : complétez `Chart.yaml` pour qu'un utilisateur sache d'où il vient et à
quoi il sert. Passez-le en version **1.0.0**, ajoutez des mots-clés, une page d'accueil, l'adresse des
sources, un mainteneur, et une contrainte sur la version de Kubernetes : le chart demande au moins
Kubernetes 1.30.

Vérifiez ensuite la contrainte : que répond `helm template` si on lui fait croire que le cluster est
en 1.29 (option `--kube-version`) ?

<details><summary>Correction</summary>

```yaml
apiVersion: v2
name: countvisit
description: Countvisit, le compteur de visites, et sa base PostgreSQL
type: application
version: 1.0.0
appVersion: "v1"
kubeVersion: ">=1.30.0-0"
keywords:
  - countvisit
  - formation
  - postgresql
home: https://github.com/wizetraining/helm-solutions
sources:
  - https://github.com/wizetraining/helm-solutions
maintainers:
  - name: WizeTraining
annotations:
  category: Formation
dependencies:
  - name: postgres
    version: 0.1.0
    repository: file://../postgres
    condition: postgres.enabled
```

```bash
helm template test countvisit --kube-version 1.29.0
# Error: chart requires kubeVersion: >=1.30.0-0 which is incompatible with Kubernetes v1.29.0
```

Le suffixe `-0` n'est pas une coquille : sans lui, une version de pré-publication comme
`v1.37.1-gke.1200` ou `v1.38.0-rc.1` serait refusée, car en SemVer une pré-version est
« inférieure » à la version finale. À l'installation, Helm compare la contrainte avec la version
réelle du cluster (v1.37.1 ici) et refuse d'installer si elle n'est pas respectée.

Les champs `keywords`, `home`, `sources` et `maintainers` n'ont aucun effet sur le déploiement : ils
s'affichent dans `helm show chart`, dans Harbor et sur Artifact Hub.

</details>

---

## Partie 2 : L'archive du chart

**2.1 - `helm package`**

Empaquetez le chart. Quel fichier obtenez-vous ? Listez son contenu : le sous-chart `postgres`
est-il dedans ?

Créez ensuite un fichier `countvisit/brouillon.bak`, empaquetez de nouveau et vérifiez s'il apparaît
dans l'archive. Pourquoi ?

<details><summary>Correction</summary>

```bash
helm package countvisit
# Successfully packaged chart and saved it to: /home/.../lab10/countvisit-1.0.0.tgz

tar -tzf countvisit-1.0.0.tgz
```

```text
countvisit/Chart.yaml
countvisit/Chart.lock
countvisit/values.yaml
countvisit/values.schema.json
countvisit/templates/NOTES.txt
countvisit/templates/_helpers.tpl
countvisit/templates/backup-pvc.yaml
...
countvisit/templates/tests/test-webapp.yaml
countvisit/templates/webapp.yaml
countvisit/.helmignore
countvisit/charts/postgres/Chart.yaml
countvisit/charts/postgres/values.yaml
countvisit/charts/postgres/templates/statefulset.yaml
...
countvisit/charts/postgres/files/init.sql
```

Le nom de l'archive vient de `name` et `version` : `countvisit-1.0.0.tgz`. Le sous-chart est
**inclus** : l'archive se suffit à elle-même, le dossier `../postgres` n'est plus nécessaire pour
l'installer.

```bash
touch countvisit/brouillon.bak
helm package countvisit
tar -tzf countvisit-1.0.0.tgz | grep brouillon      # rien
rm countvisit/brouillon.bak
```

Le fichier est exclu par la ligne `*.bak` du fichier `.helmignore`, qui fonctionne comme un
`.gitignore`. Pensez-y pour ne pas embarquer de fichiers de travail, et surtout pas un fichier de
valeurs contenant des mots de passe.

</details>

**2.2 - Utiliser l'archive**

Sans décompresser l'archive, affichez ses métadonnées, vérifiez-la avec `helm lint`, puis faites
un rendu des templates.

<details><summary>Correction</summary>

```bash
helm show chart ./countvisit-1.0.0.tgz
helm lint ./countvisit-1.0.0.tgz
helm template test ./countvisit-1.0.0.tgz | head -20
```

Toutes les commandes qui acceptent un dossier de chart acceptent aussi une archive. C'est d'ailleurs
cette archive que reçoit Helm quand il télécharge un chart depuis un dépôt.

</details>

**2.3 - Forcer les numéros de version**

En intégration continue, on ne modifie pas toujours `Chart.yaml` à la main : la version vient souvent
du tag Git. Produisez une archive en version `1.0.1`, sans toucher au fichier. Que devient
`appVersion` ?

<details><summary>Correction</summary>

```bash
helm package countvisit --version 1.0.1 --app-version v1
# Successfully packaged chart and saved it to: .../countvisit-1.0.1.tgz
helm show chart ./countvisit-1.0.1.tgz | grep -i version
rm countvisit-1.0.1.tgz          # on ne publiera que la 1.0.0
```

`--version` et `--app-version` remplacent les valeurs du `Chart.yaml` **dans l'archive** seulement.
Sans `--app-version`, l'`appVersion` du fichier est conservée.

</details>

---

## Partie 3 : Publier dans Harbor

Depuis Helm 3.8, les registres **OCI** sont pris en charge sans option : le même registre stocke les
images de conteneurs et les charts. Harbor, GitHub Container Registry, Amazon ECR, Google Artifact
Registry ou Azure Container Registry fonctionnent de la même façon.

**3.1 - Se connecter**

Connectez Helm au registre `harbor.wizetraining.com` avec les identifiants de votre groupe. Où Helm
range-t-il ces identifiants ?

<details><summary>Correction</summary>

```bash
helm registry login harbor.wizetraining.com -u <utilisateur>
# Password:
# Login Succeeded

helm env | grep REGISTRY_CONFIG
```

On donne **uniquement le nom du registre**, sans `oci://` ni chemin. Les identifiants sont écrits dans
le fichier indiqué par `HELM_REGISTRY_CONFIG` (`~/.config/helm/registry/config.json` sous Linux),
au même format que la configuration de Docker.

</details>

**3.2 - Pousser l'archive**

Publiez `countvisit-1.0.0.tgz` sous `oci://harbor.wizetraining.com/<projet>/<prénom>`. Retrouvez
ensuite votre chart dans l'interface web de Harbor.

<details><summary>Correction</summary>

```bash
helm push countvisit-1.0.0.tgz oci://harbor.wizetraining.com/<projet>/<prénom>
```

```text
Pushed: harbor.wizetraining.com/<projet>/<prénom>/countvisit:1.0.0
Digest: sha256:3f1c...
```

On ne donne que le **chemin parent** : Helm ajoute lui-même le nom du chart (`countvisit`) et sa
version comme **tag** (`1.0.0`). La référence complète du chart est donc
`oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit`.

Dans Harbor : **Projets** → votre projet → **Dépôts** → `<prénom>/countvisit`. L'artefact porte le
tag `1.0.0` et le type *Chart* (et non *Image*).

</details>

**3.3 - Consulter le chart à distance**

Sans rien télécharger dans votre dossier, affichez les métadonnées puis les valeurs par défaut du
chart publié. Téléchargez-le ensuite dans un dossier `pull/` et décompressez-le.

<details><summary>Correction</summary>

```bash
CHART=oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit

helm show chart  $CHART --version 1.0.0
helm show values $CHART --version 1.0.0 | head -20

helm pull $CHART --version 1.0.0 --untar -d pull
ls pull/countvisit
```

`helm search` ne fonctionne **pas** sur un registre OCI : il n'y a pas d'index à parcourir. On
consulte le registre par son interface web, ou on connaît la référence exacte du chart.

</details>

**3.4 - 🩺 Republier la même version**

Modifiez un commentaire dans `countvisit/values.yaml`, empaquetez de nouveau en 1.0.0 et poussez.
Que se passe-t-il ? Est-ce souhaitable ?

<details><summary>Réponse</summary>

Selon la configuration du projet Harbor, deux comportements sont possibles :

* le push **réussit** et le tag `1.0.0` désigne désormais une autre archive (le digest change) ;
* le push est **refusé**, si une règle d'**immuabilité des tags** est active sur le projet.

Le premier cas est dangereux : deux personnes qui installent « countvisit 1.0.0 » à une heure
d'intervalle n'obtiennent pas le même chart, et un retour arrière vers la 1.0.0 ne ramène pas ce
qui tournait. En production, on active l'immuabilité dans le registre, et on change **toujours** de
version avant de publier.

Annulez votre modification : `helm package countvisit` doit reproduire l'archive initiale.

</details>

---

## Partie 4 : Installer depuis le registre

Vous êtes maintenant l'équipe d'exploitation : vous n'avez **pas** le code du chart, seulement sa
référence dans Harbor et vos propres valeurs.

**4.1 - Une release sans dossier de chart**

Placez-vous dans un dossier vide. Écrivez un fichier `values-oci.yaml` qui expose l'application en
`ClusterIP`, derrière l'Ingress Traefik, sur l'hôte `countvisit-oci.<INGRESS_IP>.nip.io`. Installez la
release `countvisit-oci`, chart **1.0.0** du registre, dans le namespace `countvisit-oci`.

<details><summary>Correction</summary>

```bash
source ~/formation.env
mkdir -p ~/helm-labs/lab10/exploitation && cd ~/helm-labs/lab10/exploitation

cat > values-oci.yaml <<EOF
webapp:
  service:
    type: ClusterIP
  ingress:
    enabled: true
    className: traefik
    hosts:
      - host: countvisit-oci.${INGRESS_IP}.nip.io
        paths:
          - /
EOF

helm install countvisit-oci oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit \
  --version 1.0.0 -n countvisit-oci --create-namespace -f values-oci.yaml --wait

helm list -n countvisit-oci           # CHART countvisit-1.0.0, APP VERSION v1
curl -s http://countvisit-oci.${INGRESS_IP}.nip.io/ | grep -o "<title>.*</title>"
```

Helm télécharge l'archive en mémoire, sous-chart compris, la fusionne avec `values-oci.yaml` et
l'installe. Aucun dossier `countvisit` ni `postgres` n'est nécessaire.

💡 Précisez **toujours** `--version`. Sans elle, Helm prend la version la plus récente publiée :
pratique pour un essai, mais une installation de production doit être reproductible.

</details>

**4.2 - Publier et déployer la 1.1.0**

Retour côté développement (`~/helm-labs/lab10`) : l'application a désormais besoin de 3 réplicas par
défaut. Faites le changement dans le chart, publiez la version **1.1.0**, puis mettez à jour la
release `countvisit-oci` depuis le registre. Contrôlez l'historique de la release.

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab10
sed -i.orig 's/^replicaCount: 2/replicaCount: 3/' countvisit/values.yaml && rm countvisit/values.yaml.orig
sed -i.orig 's/^version: 1.0.0/version: 1.1.0/' countvisit/Chart.yaml && rm countvisit/Chart.yaml.orig

helm lint --strict countvisit
helm package countvisit
helm push countvisit-1.1.0.tgz oci://harbor.wizetraining.com/<projet>/<prénom>

cd exploitation
helm upgrade countvisit-oci oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit \
  --version 1.1.0 -n countvisit-oci -f values-oci.yaml --wait

kubectl get pods -n countvisit-oci -l app.kubernetes.io/component=webapp   # 3 Pods
helm history countvisit-oci -n countvisit-oci
```

```text
REVISION  STATUS      CHART             APP VERSION  DESCRIPTION
1         superseded  countvisit-1.0.0  v1           Install complete
2         deployed    countvisit-1.1.0  v1           Upgrade complete
```

La colonne `CHART` de l'historique indique quelle version du chart a produit chaque révision : un
`helm rollback countvisit-oci 1` ramènerait le chart 1.0.0. Pendant l'upgrade, les hooks du Lab 09
ont tourné (vérification de la base, puis sauvegarde) : le chart publié embarque tout son
comportement.

</details>

---

## Partie 5 : Le dépôt Helm « classique »

Avant l'OCI, un dépôt Helm était un simple serveur web qui expose un fichier `index.yaml` et les
archives. C'est encore le cas de nombreux dépôts publics (podinfo au Lab 02, Traefik au Lab 07).

**5.1 - Construire un dépôt**

Dans `~/helm-labs/lab10`, créez un dossier `repo/`, copiez-y vos deux archives et générez l'index pour
l'adresse `http://localhost:8000`. Que contient `index.yaml` ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab10
mkdir -p repo && cp countvisit-1.0.0.tgz countvisit-1.1.0.tgz repo/
helm repo index repo --url http://localhost:8000
cat repo/index.yaml
```

```yaml
apiVersion: v1
entries:
  countvisit:
  - apiVersion: v2
    appVersion: v1
    created: "..."
    description: Countvisit, le compteur de visites, et sa base PostgreSQL
    digest: de1d21b6...
    ...
    urls:
    - http://localhost:8000/countvisit-1.1.0.tgz
    version: 1.1.0
  - ...
    urls:
    - http://localhost:8000/countvisit-1.0.0.tgz
    version: 1.0.0
generated: "..."
```

L'index reprend les métadonnées de chaque version, avec son **digest** et l'**URL** de son archive.
C'est ce fichier que `helm repo update` télécharge, et que `helm search repo` parcourt.

</details>

**5.2 - L'utiliser**

Dans un second terminal, servez le dossier `repo/` en HTTP sur le port 8000. Ajoutez ce dépôt à Helm
sous le nom `local`, puis cherchez toutes les versions de `countvisit`.

<details><summary>Correction</summary>

```bash
# terminal 2
cd ~/helm-labs/lab10 && python3 -m http.server 8000 -d repo

# terminal 1
helm repo add local http://localhost:8000
helm search repo local/ -l
```

```text
NAME              CHART VERSION  APP VERSION  DESCRIPTION
local/countvisit  1.1.0          v1           Countvisit, le compteur de visites, et sa base ...
local/countvisit  1.0.0          v1           Countvisit, le compteur de visites, et sa base ...
```

Comparez avec l'OCI :

| | Dépôt classique | Registre OCI |
| --- | --- | --- |
| Publication | copier l'archive **et régénérer `index.yaml`** | `helm push` |
| Côté client | `helm repo add` puis `helm repo update` | rien, la référence suffit |
| Recherche | `helm search repo` | non, interface du registre |
| Hébergement | n'importe quel serveur web (GitHub Pages avec *chart-releaser*, ChartMuseum...) | le registre d'images existant |

L'OCI est aujourd'hui la voie recommandée : un seul registre, une seule gestion des droits et de la
rétention pour les images et les charts. Harbor, d'ailleurs, ne propose plus que l'OCI pour les
charts.

Arrêtez le serveur (`Ctrl+C`) une fois l'exercice terminé.

</details>

---

## Partie 6 (optionnelle) : Des images privées

Cette partie suppose que le formateur a déposé une copie **privée** de l'image dans Harbor :
`harbor.wizetraining.com/<projet>/webapp-count-secure:v1`. Sinon, lisez-la sans la faire.

**6.1 - 🩺 Une image qu'on ne peut pas tirer**

Mettez à jour `countvisit-oci` pour qu'elle utilise l'image privée. Que deviennent les nouveaux Pods ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab10/exploitation
helm upgrade countvisit-oci oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit --version 1.1.0 \
  -n countvisit-oci -f values-oci.yaml \
  --set webapp.image.repository=harbor.wizetraining.com/<projet>/webapp-count-secure

kubectl get pods -n countvisit-oci                       # ErrImagePull / ImagePullBackOff
kubectl get events -n countvisit-oci --field-selector reason=Failed | grep "pull access denied"
```

```text
... failed to resolve reference "harbor.wizetraining.com/<projet>/webapp-count-secure:v1":
pull access denied, repository does not exist or may require authorization: authorization failed:
no basic auth credentials
```

Le kubelet ne dispose d'aucun identifiant pour ce registre, et le projet Harbor est privé : le
téléchargement est refusé. Les anciens Pods continuent de tourner, la mise à jour ne progresse pas.

</details>

**6.2 - Fournir les identifiants**

Le chart 1.x sait référencer des Secrets `dockerconfigjson` existants (`imagePullSecrets`) ou en créer
un à partir d'identifiants (`imageCredentials`). Utilisez la première méthode : créez le Secret avec
`kubectl create secret docker-registry`, puis référencez-le. Pourquoi est-elle préférable à la
seconde ?

<details><summary>Correction</summary>

```bash
kubectl create secret docker-registry harbor-pull -n countvisit-oci \
  --docker-server=harbor.wizetraining.com \
  --docker-username=<utilisateur> --docker-password='<mot de passe>'

helm upgrade countvisit-oci oci://harbor.wizetraining.com/<projet>/<prénom>/countvisit --version 1.1.0 \
  -n countvisit-oci -f values-oci.yaml \
  --set webapp.image.repository=harbor.wizetraining.com/<projet>/webapp-count-secure \
  --set 'imagePullSecrets[0].name=harbor-pull' --wait

kubectl get pods -n countvisit-oci                       # Running
```

Avec `imageCredentials`, le mot de passe passerait dans les valeurs de la release : il serait lisible
par `helm get values`, stocké dans le Secret de release et souvent recopié dans un fichier de valeurs
versionné. Avec un Secret créé à part, le chart ne manipule qu'un **nom**.

Pour voir ce que produit la seconde méthode, rendez le Secret localement (identifiants fictifs) et
décodez-le :

```bash
helm template test ~/helm-labs/lab10/countvisit-1.1.0.tgz \
  --set imageCredentials.create=true --set imageCredentials.username=alice \
  --set imageCredentials.password=s3cret --show-only templates/registry-secret.yaml \
  | awk '/dockerconfigjson:/ {print $2}' | base64 -d; echo
# {"auths":{"harbor.wizetraining.com":{"auth":"YWxpY2U6czNjcmV0","password":"s3cret","username":"alice"}}}
```

C'est exactement le format de `~/.docker/config.json`, construit par le helper
`countvisit.dockerconfigjson` avec `dict`, `toJson` et `b64enc`.

</details>

> 💡 **Signer les charts.** Un chart publié peut être signé : `helm package --sign` produit un fichier
> de provenance `.prov` (clé GPG) que `helm verify` ou `helm install --verify` contrôlent. Pour les
> registres OCI, on utilise plutôt **cosign** (projet Sigstore), qui signe l'artefact dans le
> registre lui-même. Helm 4 vérifie d'ailleurs par défaut la signature des plugins.

---

## 🧹 Nettoyage

```bash
helm uninstall countvisit-oci -n countvisit-oci
kubectl delete namespace countvisit-oci          # supprime aussi le volume et le Secret conservés
helm repo remove local
```

---

## ✅ État attendu en fin de lab

* le chart `countvisit` est publié dans Harbor en versions **1.0.0** et **1.1.0** ;
* `~/helm-labs/lab10/countvisit-1.1.0.tgz` existe ; le dossier `countvisit` est en version 1.1.0 ;
* la release `countvisit` du namespace `countvisit` est inchangée (chart 0.6.0) ;
* le namespace `countvisit-oci` et le dépôt `local` n'existent plus.

---

## Points clés

* `version` = la version du **chart**, en SemVer, obligatoire ; `appVersion` = la version de
  l'**application**, informative. Une version publiée ne change plus.
* `kubeVersion` dans `Chart.yaml` refuse l'installation sur un cluster trop ancien.
* `helm dependency build` puis `helm package` : l'archive embarque les sous-charts, elle se suffit à
  elle-même. `.helmignore` exclut les fichiers inutiles.
* OCI : `helm registry login <registre>`, `helm push <archive> oci://<registre>/<chemin>`, puis
  `helm install|upgrade|show|pull oci://<registre>/<chemin>/<chart> --version X.Y.Z`.
* Pas de `helm search` sur un registre OCI ; un dépôt classique repose sur `index.yaml`
  (`helm repo index`).
* Les identifiants de registre restent dans des Secrets créés à part ; le chart ne reçoit que leur
  nom (`imagePullSecrets`).
