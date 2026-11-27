# LAB 00 - Découvrir l'environnement

> **Cluster :** `cluster-app` (déjà installé) | **Durée : ~35 min**
> **Prérequis :** le cluster `cluster-app` démarré sur votre poste (dossier Vagrant `~/k8s-install`),
> `kubectl` installé sur le poste.

Pendant ces deux jours, vous allez déployer, empaqueter et distribuer une application avec **Helm**.
Pour ne pas perdre de temps à installer Kubernetes, un cluster complet a été préparé pour vous :
**`cluster-app`**, quatre machines virtuelles VirtualBox créées par Vagrant et assemblées en cluster
par kubeadm.

Ce premier lab fait le tour de l'environnement : le cluster, l'outil `helm` sur votre poste,
l'interface web, et le dossier de travail que vous garderez jusqu'à la fin.

## Objectifs

1. Vérifier l'état du cluster et configurer le contexte `kubectl` sous le nom `cluster-app`.
2. Repérer ce qui est déjà installé dans le cluster, et ce qui ne l'est pas.
3. Vérifier la présence de **Helm 4** sur le poste, l'installer ou le mettre à jour si besoin.
4. Comprendre comment Helm trouve le cluster et où il range ses fichiers.
5. Préparer le dossier de travail et récupérer le dépôt des solutions.

**Documentation utile :** [Installer Helm](https://helm.sh/docs/intro/install/) · [Helm, vue d'ensemble et nouveautés de Helm 4](https://helm.sh/docs/overview/) · [helm env](https://helm.sh/docs/helm/helm_env/) · [Organiser l'accès avec kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)

---

## Partie 1 : Le cluster

```text
              votre poste : kubectl, helm, éditeur
                   │  HTTPS  https://192.168.56.10:6443
                   ▼
 ┌──────────── master-node (192.168.56.10) ────────────┐
 │  plan de contrôle : API Server, etcd, scheduler...   │
 └──────────────────────────────────────────────────────┘
                   │
     ┌─────────────┼─────────────┐
     ▼             ▼             ▼
 worker-node01  worker-node02  worker-node03        vos applications
 192.168.56.11  192.168.56.12  192.168.56.13
```

**1.1 - Les machines**

Placez-vous dans le dossier Vagrant du cluster et vérifiez que les quatre machines sont démarrées.

<details><summary>Correction</summary>

```bash
cd ~/k8s-install
vagrant status
```

```text
master                    running (virtualbox)
node01                    running (virtualbox)
node02                    running (virtualbox)
node03                    running (virtualbox)
```

Si elles sont arrêtées (`poweroff` ou `saved`), lancez `vagrant up` depuis ce dossier et attendez
quelques minutes.

</details>

**1.2 - Le contexte kubectl**

Listez les contextes de votre kubeconfig. kubeadm donne le même nom à tous les clusters qu'il
installe (`kubernetes-admin@kubernetes`) : renommez-le en **`cluster-app`**. Affichez ensuite les
nœuds avec leur adresse IP et leur version.

<details><summary>Correction</summary>

```bash
kubectl config get-contexts
kubectl config rename-context kubernetes-admin@kubernetes cluster-app
kubectl config current-context        # cluster-app
kubectl get nodes -o wide
```

```text
NAME            STATUS   ROLES           AGE   VERSION   INTERNAL-IP     OS-IMAGE             CONTAINER-RUNTIME
master-node     Ready    control-plane   19m   v1.37.1   192.168.56.10   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node01   Ready    worker          13m   v1.37.1   192.168.56.11   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node02   Ready    worker          9m    v1.37.1   192.168.56.12   Ubuntu 24.04.3 LTS   containerd://2.4.0
worker-node03   Ready    worker          4m    v1.37.1   192.168.56.13   Ubuntu 24.04.3 LTS   containerd://2.4.0
```

Si le contexte s'appelle déjà `cluster-app`, quelqu'un a fait le renommage avant vous : passez à la
suite.

</details>

**1.3 - Ce qui est installé, et ce qui ne l'est pas**

Listez les namespaces et les Pods de tous les namespaces. Pour chacun des besoins ci-dessous,
indiquez quel composant y répond sur `cluster-app`, ou s'il manque :

* le réseau des Pods ;
* les volumes persistants ;
* une adresse IP pour les Services de type `LoadBalancer` ;
* les mesures CPU et mémoire (`kubectl top`) ;
* le routage HTTP par nom d'hôte (Ingress).

<details><summary>Correction</summary>

```bash
kubectl get ns
kubectl get pods -A
kubectl get storageclass
```

| Besoin | Composant | Namespace |
| --- | --- | --- |
| Réseau des Pods (CNI) | Cilium | `kube-system` |
| Volumes persistants (CSI) | Longhorn, StorageClass `longhorn` par défaut | `longhorn-system` |
| IP des Services `LoadBalancer` | MetalLB, adresses `192.168.56.200` à `.250` | `metallb-system` |
| `kubectl top`, autoscaling | metrics-server | `kube-system` |
| Interface web | Headlamp | `kube-system` |
| Ingress | **aucun contrôleur** : vous installerez Traefik avec Helm au Lab 07 | - |

Les adresses MetalLB et les ports `NodePort` des nœuds sont joignables directement depuis votre
poste : c'est ainsi que vous testerez vos applications.

</details>

---

## Partie 2 : Helm sur votre poste

Helm est un **client** : un binaire sur votre poste, qui parle à l'API Server de Kubernetes avec le
même kubeconfig que `kubectl`. Il n'y a rien à installer dans le cluster.

```text
 votre poste                                  cluster-app
 ┌────────────────────────┐                  ┌───────────────────────────┐
 │ helm  ── ~/.kube/config ┼──── API ────────▶│ objets Kubernetes          │
 │  └ dépôts, cache local  │                  │ + l'état des releases Helm │
 └────────────────────────┘                  │   (dans des Secrets)       │
                                             └───────────────────────────┘
```

**2.1 - Quelle version ?**

Vérifiez si `helm` est installé et dans quelle version. Cette formation utilise **Helm 4**. Si la
commande est introuvable, ou si elle affiche une version `v3.x`, installez la dernière version de
Helm 4 avec le script officiel, puis vérifiez de nouveau.

<details><summary>Correction</summary>

```bash
helm version
# version.BuildInfo{Version:"v4.3.1", GitCommit:"...", GitTreeState:"clean", GoVersion:"go1.25.x"}
```

Installation ou mise à jour avec le script officiel (Linux et macOS) :

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

Autres méthodes : `brew install helm` (ou `brew upgrade helm`) sur macOS, ou l'archive du binaire
depuis la page [des versions de Helm](https://github.com/helm/helm/releases).

Helm 4 est sorti en novembre 2025. Helm 3 ne reçoit plus que des correctifs de sécurité, jusqu'au
10 février 2027. Pour vous, les différences visibles sont minimes :

| Helm 3 | Helm 4 |
| --- | --- |
| `--atomic` | `--rollback-on-failure` (l'ancien nom fonctionne encore, avec un avertissement) |
| `--force` | `--force-replace` |
| application des objets côté client | **server-side apply** par défaut pour les nouvelles installations |
| plugins installés sans contrôle | signature des plugins vérifiée par défaut |

Les charts de Helm 3 (`apiVersion: v2`) fonctionnent sans modification, et Helm 4 reprend les
releases créées par Helm 3.

</details>

**2.2 - Où Helm range-t-il ses fichiers ?**

Affichez les variables d'environnement de Helm. Dans quels dossiers Helm garde-t-il la liste des
dépôts, le cache des charts téléchargés et ses plugins ? Ces fichiers sont-ils sur votre poste ou
dans le cluster ?

<details><summary>Correction</summary>

```bash
helm env
```

```text
HELM_CACHE_HOME="/Users/alice/Library/Caches/helm"
HELM_CONFIG_HOME="/Users/alice/Library/Preferences/helm"
HELM_DATA_HOME="/Users/alice/Library/helm"
HELM_KUBECONTEXT=""
HELM_NAMESPACE="default"
HELM_REPOSITORY_CONFIG="/Users/alice/Library/Preferences/helm/repositories.yaml"
...
```

Sous Linux, ce sont `~/.cache/helm`, `~/.config/helm` et `~/.local/share/helm`.

| Variable | Contenu |
| --- | --- |
| `HELM_REPOSITORY_CONFIG` | la liste des dépôts ajoutés avec `helm repo add` |
| `HELM_CACHE_HOME` | les index des dépôts et les charts téléchargés |
| `HELM_DATA_HOME` | les plugins |
| `HELM_NAMESPACE` | le namespace utilisé quand on ne passe pas `-n` |

Tout cela est **sur votre poste**. Un collègue qui travaille sur le même cluster n'a pas vos
dépôts. En revanche, l'état des applications installées (les *releases*) est stocké **dans le
cluster** : vous le verrez au Lab 04.

Helm utilise le contexte courant de votre kubeconfig, comme `kubectl`. Pour viser un autre cluster
sans changer de contexte : `helm --kube-context <contexte> ...`.

</details>

**2.3 - La complétion**

Activez la complétion de `helm` dans votre shell, comme pour `kubectl`.

<details><summary>Correction</summary>

Avec **bash** :

```bash
echo 'source <(helm completion bash)' >> ~/.bashrc
source ~/.bashrc
```

Avec **zsh** (macOS) :

```bash
echo 'source <(helm completion zsh)' >> ~/.zshrc
source ~/.zshrc
```

Testez : `helm ` puis deux fois la touche Tab.

</details>

**2.4 - Le cluster a été installé avec Helm**

Listez les releases Helm de **tous** les namespaces. Que reconnaissez-vous ? Qu'en concluez-vous sur
la façon dont `cluster-app` a été construit ?

<details><summary>Correction</summary>

```bash
helm list -A
```

```text
NAME            NAMESPACE        REVISION  STATUS    CHART                   APP VERSION
cilium          kube-system      1         deployed  cilium-1.20.5           1.20.5
longhorn        longhorn-system  1         deployed  longhorn-1.12.2         v1.12.2
metallb         metallb-system   1         deployed  metallb-0.x.y           v0.x.y
metrics-server  kube-system      1         deployed  metrics-server-3.x.y    0.x.y
my-headlamp     kube-system      1         deployed  headlamp-0.x.y          0.x.y
```

Le réseau, le stockage, les adresses IP et l'interface web ont tous été installés avec Helm par les
scripts de provisionnement. Helm ne sert pas seulement à déployer vos applications : c'est aussi la
façon la plus courante d'installer les briques d'un cluster.

Vous voyez ces releases depuis votre poste alors qu'elles ont été installées depuis la VM
`master-node` : leur état est stocké dans le cluster, pas sur la machine qui a lancé `helm install`.

🔎 **Attention** - ces releases font fonctionner le cluster. Pendant la formation, n'utilisez jamais
`helm uninstall` ou `helm upgrade` sur elles.

</details>

---

## Partie 3 : L'interface web Headlamp

**3.1 - Se connecter**

Lancez le script `access-dashboard.sh` du dossier Vagrant : il affiche un jeton puis ouvre un
tunnel. Gardez ce terminal ouvert, copiez le jeton, ouvrez
[http://localhost:8080](http://localhost:8080) et collez-le. Retrouvez la liste des releases Helm
dans le menu de Headlamp.

```bash
cd ~/k8s-install
./access-dashboard.sh
```

![Dashboard Headlamp](../images/headlamp-dashboard.png)

<details><summary>Correction</summary>

Le jeton est un jeton de ServiceAccount à durée limitée (`kubectl create token my-headlamp -n
kube-system`). Headlamp affiche les releases Helm dans la section **Apps** : il lit les mêmes
informations que `helm list`, directement dans le cluster.

Le tunnel occupe le port **8080** de votre poste. Dans les labs, quand vous aurez besoin d'un
`port-forward`, utilisez un autre port (8081 par exemple).

</details>

---

## Partie 4 : Votre environnement de travail

**4.1 - Alias et variables**

Ajoutez à la configuration de votre shell l'alias `k` pour `kubectl` et la variable `do`
(`--dry-run=client -o yaml`). Créez ensuite le fichier `~/formation.env`, chargé par votre shell, avec
l'adresse d'un worker dans la variable `NODE_IP`. D'autres labs y ajouteront leurs variables.

<details><summary>Correction</summary>

```bash
# ~/.bashrc, ou ~/.zshrc sous macOS
cat >> ~/.bashrc <<'EOF'
alias k=kubectl
export do="--dry-run=client -o yaml"
source ~/formation.env
EOF

cat > ~/formation.env <<'EOF'
export NODE_IP=192.168.56.11      # worker-node01
EOF

source ~/.bashrc
echo $NODE_IP
```

Sous bash, ajoutez aussi `complete -o default -F __start_kubectl k` après la ligne
`source <(kubectl completion bash)` pour que la complétion fonctionne avec l'alias.

</details>

**4.2 - Le dossier de travail et les solutions**

Créez le dossier `~/helm-labs`, qui recevra un sous-dossier par lab. Clonez ensuite le dépôt des
solutions `https://github.com/wizetraining/helm-solutions` dans `~/helm-solutions`. Que
contient-il ? Ouvrez les deux dossiers dans votre éditeur.

<details><summary>Correction</summary>

```bash
mkdir -p ~/helm-labs
git clone https://github.com/wizetraining/helm-solutions.git ~/helm-solutions
ls ~/helm-solutions
# README.md  lab01  lab02  lab03  lab04  lab05  lab06  lab07  lab08  lab09  lab10  lab11
code ~/helm-labs ~/helm-solutions        # VS Code ; sinon, ouvrez-les depuis votre éditeur
```

Le dépôt contient le manifeste complet du Lab 01, les fichiers de valeurs utilisés dans les labs, et
la chart `countvisit` telle qu'elle doit être à la fin de chaque lab. Deux usages :

* comparer votre travail avec la solution (`diff -r`) ;
* repartir d'une version propre si votre chart ne fonctionne plus, au lieu de rester bloqué.

Travaillez toujours dans `~/helm-labs`, jamais directement dans `~/helm-solutions` : un `git pull`
du formateur écraserait vos modifications.

💡 Dans VS Code, l'extension **Kubernetes** (Microsoft) reconnaît les templates Helm, et
l'extension **YAML** (Red Hat) valide les fichiers de valeurs.

</details>

---

## Partie 5 : En fin de journée

**5.1 - Arrêter et redémarrer le cluster**

Le cluster occupe 16 Go de mémoire tant que ses VM tournent. Comment l'arrêter le soir sans rien
perdre, et le retrouver le lendemain ?

<details><summary>Correction</summary>

```bash
cd ~/k8s-install
vagrant halt          # arrête les 4 VM ; le cluster et vos releases sont conservés
vagrant up            # le lendemain ; comptez quelques minutes
kubectl get nodes     # attendre les 4 nœuds Ready
helm list -A          # vos releases sont toujours là
```

`vagrant destroy` supprime définitivement les VM : ne l'utilisez qu'en fin de formation, si le
formateur le demande.

</details>

---

## ✅ État attendu en fin de lab

* `kubectl config current-context` affiche `cluster-app`, et les 4 nœuds sont `Ready` ;
* `helm version` affiche une version **v4.x** ;
* `helm list -A` affiche les 5 releases du cluster ;
* `~/formation.env` contient `NODE_IP`, et l'alias `k` fonctionne ;
* `~/helm-labs` existe, et `~/helm-solutions` contient le dépôt des solutions.

---

## Points clés

* Helm est un **client** : un binaire sur votre poste, qui utilise le kubeconfig et le contexte
  courant de `kubectl`. Rien à installer dans le cluster.
* Les dépôts et le cache sont sur votre poste (`helm env`) ; l'état des releases est dans le
  cluster, visible par tous ceux qui y ont accès.
* Helm 4 est la version actuelle. Les charts de Helm 3 restent compatibles ; quelques options ont
  changé de nom (`--rollback-on-failure`, `--force-replace`).
* Helm sert aussi à installer les briques du cluster : Cilium, Longhorn, MetalLB, metrics-server et
  Headlamp sont des releases Helm. On ne les touche pas.
* Il n'y a pas de contrôleur Ingress sur `cluster-app` : vous l'installerez avec Helm au Lab 07.
