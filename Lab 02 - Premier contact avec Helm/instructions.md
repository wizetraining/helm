# LAB 02 - Premier contact avec Helm

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~60 min**
> **Prérequis :** Lab 00 terminé (Helm 4 installé, `helm version` répond `v4.x`). Accès Internet
> depuis le poste et les nœuds vers `stefanprodan.github.io` et `ghcr.io`.

Au Lab 01, Countvisit tenait en cinq fichiers et demandait déjà de l'organisation. Avant d'écrire
notre propre chart, on commence par **utiliser** celui de quelqu'un d'autre, comme on installe un
paquet avec `apt` ou `brew`.

Le chart de ce lab est **podinfo**, une petite application web écrite pour tester des outils
Kubernetes. Son chart est simple, bien maintenu, et publié à la fois dans un dépôt classique et dans
un registre OCI.

Le vocabulaire de Helm tient en cinq mots :

| Terme | Définition |
| --- | --- |
| **chart** | un paquet : des templates de manifestes, un fichier `values.yaml` de paramètres par défaut, des métadonnées (`Chart.yaml`) |
| **values** | les paramètres que vous passez au chart pour l'adapter (fichier `-f` ou option `--set`) |
| **release** | une installation d'un chart dans le cluster, sous un nom et dans un namespace |
| **révision** | chaque `install`, `upgrade` ou `rollback` d'une release crée une révision numérotée |
| **dépôt** (*repository*) | un catalogue de charts : dépôt HTTP classique ou registre OCI |

```text
   dépôt / registre                 votre poste                            cluster
 ┌──────────────────┐  helm repo add  ┌──────────────────┐  helm install  ┌──────────────────────────┐
 │ podinfo-6.x.tgz  │ ──────────────▶ │ chart            │ ─────────────▶ │ release "podinfo"        │
 │ index.yaml       │  helm pull      │ + vos values     │  (rendu des    │ révisions 1, 2, 3...     │
 └──────────────────┘                 └──────────────────┘   templates)   │ Deployment, Service...   │
                                                                          └──────────────────────────┘
```

## Objectifs

1. Gérer les **dépôts** de charts : ajouter, mettre à jour, rechercher.
2. **Inspecter** un chart avant de l'installer : métadonnées, valeurs par défaut, fichiers.
3. Personnaliser un chart avec ses **values** et prévisualiser le résultat (`helm template`).
4. **Installer** une release et l'exploiter : `list`, `status`, `get`.
5. Mettre à jour une release, lire son **historique** et revenir en arrière.
6. Installer un chart depuis un **registre OCI**.

**Documentation utile :** [Démarrage rapide](https://helm.sh/docs/intro/quickstart/) · [Utiliser Helm](https://helm.sh/docs/intro/using_helm/) · [Commandes Helm](https://helm.sh/docs/helm/) · [Registres OCI](https://helm.sh/docs/topics/registries/) · [Artifact Hub](https://artifacthub.io/)

```bash
mkdir -p ~/helm-labs/lab02 && cd ~/helm-labs/lab02
```

---

## Partie 1 : Les dépôts

**1.1 - État initial**

Listez les dépôts que votre client Helm connaît.

<details><summary>Correction</summary>

```bash
helm repo list
# Error: no repositories to show
```

Sur un poste neuf, Helm ne connaît aucun dépôt. La liste des dépôts est propre à **votre poste**
(elle est rangée dans votre dossier personnel, voir `helm env | grep REPOSITORY`) : elle ne dit rien
de ce qui est installé dans le cluster.

</details>

**1.2 - Ajouter un dépôt**

Ajoutez le dépôt de podinfo sous le nom `podinfo` (URL : `https://stefanprodan.github.io/podinfo`),
puis mettez à jour le catalogue local. Pourquoi cette mise à jour est-elle nécessaire ?

<details><summary>Correction</summary>

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
helm repo list
```

```text
NAME     URL
podinfo  https://stefanprodan.github.io/podinfo
```

Un dépôt classique est un simple serveur web qui publie un fichier `index.yaml` : la liste de ses
charts et de toutes leurs versions. `helm repo update` télécharge ce fichier dans votre cache. Sans
mise à jour, Helm ne voit pas les versions publiées depuis votre dernier `update`.

</details>

**1.3 - Rechercher**

Cherchez le chart `podinfo` dans vos dépôts, puis affichez **toutes** ses versions disponibles.
Que représentent les colonnes `CHART VERSION` et `APP VERSION` ?

<details><summary>Correction</summary>

```bash
helm search repo podinfo
helm search repo podinfo/podinfo -l | head -5
```

```text
NAME              CHART VERSION   APP VERSION   DESCRIPTION
podinfo/podinfo   6.x.y           6.x.y         Podinfo Helm chart for Kubernetes
```

* `CHART VERSION` : la version du **paquet** (templates, valeurs par défaut). Elle change à chaque
  modification du chart.
* `APP VERSION` : la version de l'**application** empaquetée (ici, l'image de podinfo). Elle est
  informative.

Pour podinfo, les deux suivent le même numéro ; c'est un choix de son auteur. Pour beaucoup de
charts, elles diffèrent (le chart d'un outil peut en être à sa version 45 pour une application en
version 2.8).

</details>

**1.4 - Chercher ailleurs que dans ses dépôts**

`helm search repo` ne cherche que dans les dépôts ajoutés. Comment trouver un chart que vous ne
connaissez pas encore ? Essayez `helm search hub podinfo`.

<details><summary>Correction</summary>

```bash
helm search hub podinfo --max-col-width 60 | head -5
```

`helm search hub` interroge **Artifact Hub** ([artifacthub.io](https://artifacthub.io/)), le
catalogue public des charts de la communauté. Il renvoie l'adresse de la page du chart, où l'on
trouve l'URL du dépôt à ajouter, la documentation et les valeurs.

Sur Artifact Hub, regardez aussi qui publie le chart (badge « Verified Publisher », « Official ») :
un chart installe du code dans votre cluster, avec les droits que vous lui donnez.

</details>

---

## Partie 2 : Inspecter avant d'installer

**2.1 - Les métadonnées**

Affichez le fichier `Chart.yaml` du chart `podinfo/podinfo` sans le télécharger. Quelle version de
Kubernetes exige-t-il ? Notez la valeur de `apiVersion`.

<details><summary>Correction</summary>

```bash
helm show chart podinfo/podinfo
```

```text
apiVersion: v1
appVersion: 6.x.y
description: Podinfo Helm chart for Kubernetes
home: https://github.com/stefanprodan/podinfo
kubeVersion: '>=1.23.0-0'
maintainers:
- email: stefanprodan@users.noreply.github.com
  name: stefanprodan
name: podinfo
sources:
- https://github.com/stefanprodan/podinfo
version: 6.x.y
```

`kubeVersion` est une contrainte : Helm refuse d'installer le chart sur un cluster trop ancien.

`apiVersion: v1` est l'ancien format de chart, hérité de Helm 2 et toujours accepté. Les charts
récents utilisent `apiVersion: v2`, celui que vous écrirez au Lab 03.

</details>

**2.2 - Les valeurs par défaut**

Affichez les valeurs par défaut du chart et enregistrez-les dans `podinfo-defaults.yaml`. Retrouvez
dans ce fichier : le nombre de réplicas, la couleur et le message de l'interface, le type de Service
et le port de nœud prévu.

<details><summary>Correction</summary>

```bash
helm show values podinfo/podinfo > podinfo-defaults.yaml
grep -n -E "^replicaCount|^ui:|^  color|^  message|^service:|^  type|^  nodePort" podinfo-defaults.yaml
```

```yaml
replicaCount: 1
ui:
  color: "#34577c"
  message: ""
service:
  type: ClusterIP
  httpPort: 9898
  externalPort: 9898
  nodePort: 31198
```

Ce fichier est la **documentation** du chart : chaque clé est un paramètre que vous pouvez changer.
Prenez l'habitude de le lire avant toute installation. `helm show readme podinfo/podinfo` affiche le
README, avec le tableau des paramètres.

</details>

**2.3 - Le contenu du paquet**

Téléchargez le chart et décompressez-le dans le dossier courant. Explorez son arborescence : quel est
le rôle de chaque fichier ou dossier ?

<details><summary>Correction</summary>

```bash
helm pull podinfo/podinfo --untar
find podinfo -maxdepth 2 | sort
```

```text
podinfo
podinfo/.helmignore
podinfo/Chart.yaml
podinfo/README.md
podinfo/templates
podinfo/templates/NOTES.txt
podinfo/templates/_helpers.tpl
podinfo/templates/deployment.yaml
podinfo/templates/hpa.yaml
podinfo/templates/ingress.yaml
podinfo/templates/service.yaml
podinfo/templates/tests
...
podinfo/values.yaml
```

| Élément | Rôle |
| --- | --- |
| `Chart.yaml` | carte d'identité : nom, versions, description, contraintes |
| `values.yaml` | valeurs par défaut |
| `templates/` | les manifestes, écrits avec des variables : `{{ .Values.replicaCount }}`... |
| `templates/_helpers.tpl` | des morceaux de template réutilisables (le `_` indique un fichier qui ne produit aucun objet) |
| `templates/NOTES.txt` | le message affiché après l'installation |
| `templates/tests/` | des Pods de test, lancés par `helm test` (Lab 09) |
| `.helmignore` | les fichiers exclus du paquet |

Ouvrez `templates/service.yaml` dans votre éditeur : vous y reconnaîtrez un manifeste de Service
dont certaines valeurs sont remplacées par des expressions entre `{{ }}`. C'est ce que vous écrirez
à partir du Lab 03.

</details>

---

## Partie 3 : Personnaliser et prévisualiser

**3.1 - Votre fichier de valeurs**

Créez un fichier `my-values.yaml` qui ne contient **que** ce que vous voulez changer : 2 réplicas, le
message « Bonjour depuis Helm », la couleur `#e8478b`, et un Service de type `NodePort`.

Sans rien installer, affichez le rendu final du chart avec ces valeurs (`helm template`). Vérifiez
le nombre de réplicas, la présence de votre message et le port de nœud. Affichez ensuite le rendu du
seul Deployment.

<details><summary>Correction</summary>

```yaml
# my-values.yaml
replicaCount: 2
ui:
  message: "Bonjour depuis Helm"
  color: "#e8478b"
service:
  type: NodePort
```

```bash
helm template podinfo podinfo/podinfo -f my-values.yaml > rendu.yaml
grep -n -E "replicas:|Bonjour depuis Helm|nodePort" rendu.yaml
helm template podinfo podinfo/podinfo -f my-values.yaml --show-only templates/deployment.yaml
```

`helm template` exécute les templates **sur votre poste** et affiche le YAML qui serait envoyé au
cluster. C'est l'outil de vérification de base : il ne crée rien et n'a même pas besoin du cluster.

Le port de nœud 31198 vient des valeurs par défaut : vous n'avez pas eu besoin de le préciser.

</details>

**3.2 - L'ordre de priorité des valeurs**

Sans exécuter la commande, prévoyez le nombre de réplicas obtenu avec :

```bash
helm template podinfo podinfo/podinfo -f my-values.yaml --set replicaCount=3
```

Créez ensuite un second fichier `more-replicas.yaml` contenant `replicaCount: 4`, et prévoyez le
résultat de `-f my-values.yaml -f more-replicas.yaml`, puis de `-f more-replicas.yaml -f
my-values.yaml`. Vérifiez.

<details><summary>Correction</summary>

```bash
helm template podinfo podinfo/podinfo -f my-values.yaml --set replicaCount=3 | grep replicas:          # 3
echo "replicaCount: 4" > more-replicas.yaml
helm template podinfo podinfo/podinfo -f my-values.yaml -f more-replicas.yaml | grep replicas:     # 4
helm template podinfo podinfo/podinfo -f more-replicas.yaml -f my-values.yaml | grep replicas:     # 2
```

Helm fusionne les valeurs dans cet ordre, la dernière source l'emporte :

```text
values.yaml du chart  <  -f fichier1  <  -f fichier2  <  ...  <  --set
```

En pratique : un fichier commun à tous les environnements, puis un fichier par environnement
(`-f values.yaml -f values-prod.yaml`), et `--set` réservé aux cas ponctuels.

</details>

**3.3 - La syntaxe de `--set`**

Pour chaque besoin, trouvez l'option `--set` qui convient, et testez-la avec `helm template` :

1. mettre la couleur à `#2e7d32` ;
2. définir le premier hôte de l'Ingress : `podinfo.local` (clé `ingress.hosts`, une liste) ;
3. forcer le tag d'image `6.10`, avec `--set`, puis dans un fichier de valeurs (attention au piège) ;
4. ajouter l'annotation de Pod `example.com/team: formation` (clé `podAnnotations` ; le nom de
   l'annotation contient un point).

<details><summary>Correction</summary>

```bash
# 1. clé imbriquée : un point par niveau
helm template podinfo podinfo/podinfo --set ui.color="#2e7d32" | grep -A1 UI_COLOR

# 2. élément de liste : index entre crochets
helm template podinfo podinfo/podinfo --set ingress.enabled=true \
  --set 'ingress.hosts[0].host=podinfo.local' --set 'ingress.hosts[0].paths[0].path=/' \
  --set 'ingress.hosts[0].paths[0].pathType=ImplementationSpecific' | grep host:

# 3. avec --set, pas de surprise : seuls les entiers et true/false sont convertis
helm template podinfo podinfo/podinfo --set image.tag=6.10 | grep -m1 "image:"      # ...:6.10
#    dans un fichier de valeurs, YAML lit 6.10 comme un nombre décimal : 6.1 !
printf 'image:\n  tag: 6.10\n' > tag.yaml
helm template podinfo podinfo/podinfo -f tag.yaml | grep -m1 "image:"               # ...:6.1
printf 'image:\n  tag: "6.10"\n' > tag.yaml
helm template podinfo podinfo/podinfo -f tag.yaml | grep -m1 "image:"               # ...:6.10

# 4. un point dans une clé s'échappe avec \
helm template podinfo podinfo/podinfo --set 'podAnnotations.example\.com/team=formation' | grep team
```

| Option | Usage |
| --- | --- |
| `--set a.b=c` | valeur simple : les entiers et `true`/`false` sont convertis, le reste reste du texte |
| `--set-string a.b=c` | toujours du texte (pour `true` ou `1234` qui doivent rester du texte) |
| `--set-file a.b=chemin` | le contenu d'un fichier (un certificat, un script) |
| `--set-json 'a.b={"x":1}'` | une structure complète en JSON |

Dès que les `--set` s'accumulent, passez à un fichier de valeurs : il se relit, se versionne dans Git
et ne pose pas de problème de guillemets.

</details>

---

## Partie 4 : Installer et exploiter

**4.1 - L'installation**

Installez une release nommée `podinfo`, à partir du chart `podinfo/podinfo` et de votre fichier
`my-values.yaml`, dans le namespace `podinfo` que Helm doit créer lui-même. Lisez la sortie de la
commande.

<details><summary>Correction</summary>

```bash
helm install podinfo podinfo/podinfo -n podinfo --create-namespace -f my-values.yaml
```

```text
NAME: podinfo
LAST DEPLOYED: ...
NAMESPACE: podinfo
STATUS: deployed
REVISION: 1
NOTES:
1. Get the application URL by running these commands:
  ...
```

La sortie rappelle le nom de la release, son namespace, son état et sa **révision** (1), puis affiche
les **NOTES** du chart (le fichier `templates/NOTES.txt`, lui aussi rendu avec vos valeurs).

`--create-namespace` évite un `kubectl create namespace` préalable. Helm ne supprimera pas ce
namespace à la désinstallation.

</details>

**4.2 - Tester**

Interrogez l'application sur le port de nœud 31198 avec `curl`, puis ouvrez la même adresse dans votre
navigateur.

<details><summary>Correction</summary>

```bash
kubectl get pods -n podinfo
curl -s http://$NODE_IP:31198
```

```text
{
  "hostname": "podinfo-6d8f9b7c5d-4xk2p",
  "version": "6.x.y",
  "color": "#e8478b",
  "message": "Bonjour depuis Helm",
  ...
}
```

`curl` reçoit du JSON ; le navigateur affiche l'interface, avec votre couleur et votre message.

</details>

**4.3 - Lister les releases**

Listez les releases du namespace `podinfo`, puis celles de **tous** les namespaces. Que vous
apprend la seconde liste sur le cluster lui-même ?

<details><summary>Correction</summary>

```bash
helm list -n podinfo
helm list -A
```

```text
NAME            NAMESPACE        REVISION  STATUS    CHART                   APP VERSION
cilium          kube-system      1         deployed  cilium-1.20.5           1.20.5
longhorn        longhorn-system  1         deployed  longhorn-1.12.2         v1.12.2
metallb         metallb-system   1         deployed  metallb-x.y.z           vx.y.z
metrics-server  kube-system      1         deployed  metrics-server-x.y.z    x.y.z
my-headlamp     kube-system      1         deployed  headlamp-x.y.z          x.y.z
podinfo         podinfo          1         deployed  podinfo-6.x.y           6.x.y
```

Le cluster `cluster-app` a lui-même été **construit avec Helm** : le réseau (Cilium), le stockage
(Longhorn), les adresses des Services `LoadBalancer` (MetalLB), metrics-server et Headlamp sont des
releases. Elles ont été installées depuis la VM `master` pendant le provisionnement, et pourtant
votre poste les voit : l'état d'une release est stocké **dans le cluster**, pas sur le poste qui l'a
installée (Lab 04).

Sans `-n` ni `-A`, `helm list` ne regarde que le namespace courant de votre contexte : une release
peut sembler avoir disparu alors qu'elle est simplement ailleurs.

</details>

**4.4 - Interroger une release**

Pour la release `podinfo`, affichez :

* son état ;
* les valeurs **que vous avez fournies**, puis **toutes** les valeurs calculées ;
* la liste des objets Kubernetes qu'elle a créés (manifeste) ;
* ses NOTES.

<details><summary>Correction</summary>

```bash
helm status podinfo -n podinfo
helm get values podinfo -n podinfo              # uniquement vos valeurs : le contenu de my-values.yaml
helm get values podinfo -n podinfo --all        # valeurs par défaut + les vôtres
helm get manifest podinfo -n podinfo | grep -E "^kind:|^  name:"
helm get notes podinfo -n podinfo
```

`helm get all podinfo -n podinfo` regroupe tout. C'est la commande à connaître quand on arrive sur un
cluster que l'on ne connaît pas : elle dit avec quelles valeurs l'application a été installée, sans
avoir besoin des fichiers de la personne qui l'a fait.

</details>

**4.5 - Le lien avec Kubernetes**

Affichez les labels et les annotations du Deployment `podinfo`. Lesquels viennent de Helm, lesquels
du chart ? Servez-vous-en pour lister avec `kubectl` uniquement les objets de la release `podinfo`.

<details><summary>Correction</summary>

```bash
kubectl get deployment podinfo -n podinfo -o yaml | grep -A5 -E "^  labels:|^  annotations:"
```

```text
  annotations:
    deployment.kubernetes.io/revision: "1"
    meta.helm.sh/release-name: podinfo
    meta.helm.sh/release-namespace: podinfo
  ...
  labels:
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: podinfo
    app.kubernetes.io/version: 6.x.y
    helm.sh/chart: podinfo-6.x.y
```

* Les annotations `meta.helm.sh/release-name` et `meta.helm.sh/release-namespace` et le label
  `app.kubernetes.io/managed-by: Helm` sont posés par **Helm** sur tous les objets de la release :
  ils indiquent à qui appartient l'objet.
* Les autres labels viennent des **templates du chart**. Le chart podinfo met le nom de la release
  dans `app.kubernetes.io/name` (`podinfo` ici, `podinfo-oci` pour la release de la Partie 6) :
  c'est ce label qui permet de filtrer.

```bash
kubectl get all -n podinfo -l app.kubernetes.io/name=podinfo
```

Chaque chart choisit ses labels. Les conventions de Kubernetes recommandent
`app.kubernetes.io/instance` pour le nom de la release, mais podinfo ne le pose pas : regardez
toujours les labels d'un objet avant d'écrire un filtre. Votre chart, lui, suivra les conventions
(Lab 05).

</details>

---

## Partie 5 : Mettre à jour et revenir en arrière

**5.1 - 🩺 Une mise à jour qui efface**

On vous demande de passer la couleur en vert. Lancez :

```bash
helm upgrade podinfo podinfo/podinfo -n podinfo --set ui.color="#2e7d32"
```

Vérifiez l'application : couleur, message, nombre de Pods, accès sur le port 31198. Que s'est-il
passé ? Comparez `helm get values` avant et après.

<details><summary>Correction</summary>

```bash
kubectl get pods -n podinfo                # 1 seul Pod
curl -s http://$NODE_IP:31198              # ne répond plus
kubectl get svc -n podinfo                 # TYPE : ClusterIP
helm get values podinfo -n podinfo
```

```text
USER-SUPPLIED VALUES:
ui:
  color: '#2e7d32'
```

À chaque `upgrade`, Helm recalcule les valeurs à partir des valeurs par défaut du chart et de **ce
que vous passez dans la commande**, rien d'autre. Le contenu de `my-values.yaml` n'ayant pas été
fourni, on revient à 1 réplica, sans message, avec un Service `ClusterIP`.

Trois façons de l'éviter :

| Méthode | Effet | Quand l'utiliser |
| --- | --- | --- |
| repasser **tous** les fichiers : `-f my-values.yaml --set ...` | état prévisible, décrit par les fichiers | **toujours**, les fichiers étant versionnés dans Git |
| `--reuse-values` | reprend les valeurs de la révision précédente, ignore les valeurs par défaut d'une nouvelle version du chart | dépannage ponctuel, jamais lors d'un changement de version du chart |
| `--reset-then-reuse-values` | repart des valeurs par défaut du chart, puis réapplique les valeurs de la révision précédente | dépannage, quand on n'a plus les fichiers |

Réparez en mettant la couleur dans votre fichier. `--wait` fait attendre Helm jusqu'à ce que les
nouveaux Pods soient prêts : sans cette option, le `curl` qui suit risque de tomber encore sur un
ancien Pod.

```bash
sed -i.bak 's/#e8478b/#2e7d32/' my-values.yaml && rm my-values.yaml.bak
helm upgrade podinfo podinfo/podinfo -n podinfo -f my-values.yaml --wait
curl -s http://$NODE_IP:31198 | grep -E "color|message"
```

</details>

**5.2 - L'historique**

Affichez l'historique de la release. Combien de révisions y a-t-il, et dans quel état ?

<details><summary>Correction</summary>

```bash
helm history podinfo -n podinfo
```

```text
REVISION  UPDATED   STATUS      CHART          APP VERSION  DESCRIPTION
1         ...       superseded  podinfo-6.x.y  6.x.y        Install complete
2         ...       superseded  podinfo-6.x.y  6.x.y        Upgrade complete
3         ...       deployed    podinfo-6.x.y  6.x.y        Upgrade complete
```

Chaque révision conserve les valeurs et le manifeste complet de l'époque :
`helm get values podinfo -n podinfo --revision 1` affiche les valeurs de l'installation.

</details>

**5.3 - Revenir en arrière**

Le vert ne plaît pas. Revenez à l'état de la révision 1 en une commande, vérifiez la couleur, puis
affichez de nouveau l'historique. Êtes-vous « revenu » à la révision 1 ?

<details><summary>Correction</summary>

```bash
helm rollback podinfo 1 -n podinfo --wait
curl -s http://$NODE_IP:31198 | grep color          # "#e8478b"
helm history podinfo -n podinfo
```

```text
REVISION  STATUS      DESCRIPTION
1         superseded  Install complete
2         superseded  Upgrade complete
3         superseded  Upgrade complete
4         deployed    Rollback to 1
```

Un rollback crée une **nouvelle révision** (4), copie de la révision 1. L'historique ne recule
jamais : on voit qu'il y a eu des changements, puis un retour arrière. Le rollback concerne **tous**
les objets de la release (Deployment, Service...), pas seulement le Deployment comme
`kubectl rollout undo`.

Votre fichier `my-values.yaml`, lui, dit toujours vert : comme au Lab 01, le prochain `upgrade` avec
ce fichier remettra le vert. La source de vérité doit rester le fichier.

</details>

---

## Partie 6 : Installer depuis un registre OCI

Un chart peut aussi être publié dans un **registre OCI**, le même type de registre que pour les
images de conteneurs (GitHub Container Registry, Harbor, ECR, Docker Hub). podinfo y est publié sous
`oci://ghcr.io/stefanprodan/charts/podinfo`.

**6.1 - Lire un chart dans un registre**

Affichez le `Chart.yaml` du chart podinfo publié dans le registre OCI. Quelle version est la plus
récente ?

<details><summary>Correction</summary>

```bash
helm show chart oci://ghcr.io/stefanprodan/charts/podinfo
```

```text
Pulled: ghcr.io/stefanprodan/charts/podinfo:6.x.y
Digest: sha256:...
apiVersion: v1
...
version: 6.x.y
```

Sans `--version`, Helm prend le tag le plus récent. Pas de `helm repo add` ni de `helm repo update` :
l'adresse OCI désigne directement le chart.

</details>

**6.2 - Une seconde release**

Installez une seconde release, `podinfo-oci`, dans le même namespace, depuis le registre OCI, en
fixant la version trouvée ci-dessus et **sans** fichier de valeurs. Testez-la avec un
`port-forward`. Pourquoi n'y a-t-il pas de conflit de port de nœud avec la première release ?

<details><summary>Correction</summary>

```bash
helm install podinfo-oci oci://ghcr.io/stefanprodan/charts/podinfo --version 6.x.y -n podinfo
helm list -n podinfo
kubectl port-forward -n podinfo svc/podinfo-oci 9898:9898      # dans un second terminal
curl -s http://localhost:9898 | grep message
```

Sans valeurs, le Service est de type `ClusterIP` : pas de port de nœud, donc pas de conflit. Les
noms d'objets ne se gênent pas non plus : le chart les construit à partir du nom de la release
(`podinfo-oci`). Vous ferez la même chose pour Countvisit au Lab 03.

Avec un registre OCI, `helm search` ne fonctionne pas (il n'y a pas d'`index.yaml`) : il faut
connaître l'adresse du chart. La version du chart est le **tag** de l'artefact. Vous publierez
Countvisit de cette façon dans Harbor au Lab 10.

</details>

🧹 **Nettoyage** :

```bash
helm uninstall podinfo podinfo-oci -n podinfo
helm list -n podinfo                     # vide
kubectl get all -n podinfo               # vide (ou en cours de suppression)
kubectl delete namespace podinfo
```

`helm uninstall` supprime tous les objets de la release **et** son historique. Avec
`--keep-history`, l'historique est conservé (`helm list -n podinfo --uninstalled`) et la release peut
être restaurée avec `helm rollback`.

---

## ✅ État attendu en fin de lab

* le dépôt `podinfo` figure dans `helm repo list` ;
* le namespace `podinfo` n'existe plus ;
* le dossier `~/helm-labs/lab02` contient `podinfo-defaults.yaml`, `my-values.yaml`, `rendu.yaml` et
  le dossier `podinfo/` décompressé.

---

## Points clés

* **Chart** = paquet, **values** = paramètres, **release** = installation nommée dans un namespace,
  **révision** = chaque changement de la release.
* Avant d'installer : `helm show values` pour connaître les paramètres, `helm template` pour voir le
  résultat.
* Priorité des valeurs : `values.yaml` du chart < `-f` (de gauche à droite) < `--set`. Utilisez
  des guillemets dans les fichiers de valeurs pour les versions comme `"6.10"`.
* Un `helm upgrade` repart des valeurs par défaut : repassez **toujours** vos fichiers de valeurs.
* `helm get values|manifest|notes|all` et `helm history` racontent la vie d'une release sans avoir
  les fichiers d'origine.
* Un rollback crée une nouvelle révision et concerne tous les objets de la release.
* Deux sources de charts : dépôt HTTP (`helm repo add`, `index.yaml`, `helm search`) et registre
  OCI (`oci://...`, version = tag).
