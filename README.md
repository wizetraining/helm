# Formation Helm : labs

Ce dossier contient les travaux pratiques de la formation **Helm** (deux jours), destinée aux équipes
d'Elastic qui déploient et exploitent des applications sur Kubernetes.

Le parcours part d'un constat simple : déployer une application de quelques objets avec des
fichiers YAML bruts, puis la faire vivre (nouvelle version, nouveau mot de passe, second
environnement, désinstallation), c'est fastidieux et fragile. On découvre ensuite Helm en
utilisateur, puis on construit pas à pas la chart de l'application, jusqu'à la publier dans un
registre et la confier à Argo CD.

L'application fil rouge est **Countvisit**, un compteur de visites en Python avec sa base
PostgreSQL. Ses images sont publiques, sur Amazon ECR :

| Image | Rôle |
| --- | --- |
| `public.ecr.aws/wizetraining/webapp-count:v1` et `:v2` | l'application, mot de passe lu dans une variable d'environnement |
| `public.ecr.aws/wizetraining/webapp-count-secure:v1` | la version « Entreprise » : mot de passe lu dans un fichier, sondes `/healthz` et `/readyz` |
| `public.ecr.aws/wizetraining/postgres:16-alpine` | la base de données |

---

## 1. Le plan

| Lab | Titre | Durée | Ce qu'on y apprend |
| --- | --- | --- | --- |
| 00 | [Découvrir l'environnement](./Lab%2000%20-%20Decouvrir%20l%20environnement/instructions.md) | 35 min | le cluster, Helm 4 sur le poste, le dépôt des solutions |
| 01 | [Prélab : Countvisit sans Helm](./Lab%2001%20-%20Prelab%20-%20Countvisit%20sans%20Helm/instructions.md) | 75 min | l'application déployée avec des manifestes bruts, et tout ce qui coince |
| 02 | [Premier contact avec Helm](./Lab%2002%20-%20Premier%20contact%20avec%20Helm/instructions.md) | 60 min | dépôts, inspection d'une chart, valeurs, install, upgrade, rollback, OCI |
| 03 | [Créer sa première chart](./Lab%2003%20-%20Creer%20sa%20premiere%20chart/instructions.md) | 75 min | `helm create`, migration des manifestes, objets intégrés, `values.yaml` |
| 04 | [Cycle de vie des releases](./Lab%2004%20-%20Cycle%20de%20vie%20des%20releases/instructions.md) | 65 min | la mémoire de Helm, valeurs au fil des révisions, helm-diff, échecs, adoption |
| 05 | [Templates avancés](./Lab%2005%20-%20Templates%20avances/instructions.md) | 70 min | helpers, labels standard, conditions, boucles, fonctions, sélecteurs immuables |
| 06 | [Une configuration robuste](./Lab%2006%20-%20Une%20configuration%20robuste/instructions.md) | 65 min | checksum, `lookup`, `resource-policy`, fichiers, `existingSecret`, schéma des valeurs |
| 07 | [Exposer l'application avec un Ingress](./Lab%2007%20-%20Exposer%20l%20application%20avec%20un%20Ingress/instructions.md) | 45 min | Traefik installé avec Helm, Ingress optionnel, TLS |
| 08 | [Dépendances et sous-charts](./Lab%2008%20-%20Dependances%20et%20sous-charts/instructions.md) | 60 min | PostgreSQL en chart dépendante, `global`, base externe |
| 09 | [Hooks et tests](./Lab%2009%20-%20Hooks%20et%20tests/instructions.md) | 55 min | sauvegarde avant upgrade, poids et politiques de suppression, `helm test` |
| 10 | [Packager et distribuer](./Lab%2010%20-%20Packager%20et%20distribuer/instructions.md) | 50 min | versions, `helm package`, registre OCI Harbor, dépôt HTTP classique |
| 11 | [GitOps avec Argo CD *(optionnel)*](./Lab%2011%20-%20GitOps%20avec%20Argo%20CD%20(optionnel)/instructions.md) | 60 min | la chart publiée, déployée et réconciliée par Argo CD |

Soit environ **12 h** de pratique, Lab 11 compris. Découpage indicatif :

* **jour 1** : Labs 00 à 04 (environ 5 h 10), de l'enfer des manifestes à la gestion des releases ;
* **jour 2** : Labs 05 à 10 (environ 5 h 45), de la chart « artisanale » à la chart publiée.

Le Lab 11 se fait en fin de jour 2 si le temps le permet, ou en autonomie.

Les labs s'enchaînent : chacun part de l'état laissé par le précédent (section **✅ État attendu en
fin de lab**). La chart `countvisit` évolue ainsi :

| Après le lab | Version | Ajouts |
| --- | --- | --- |
| 03 | 0.1.0 | manifestes du Lab 01 paramétrés, noms préfixés par la release |
| 05 | 0.2.0 | `_helpers.tpl`, labels standard, `if`, `with`, `range`, `default`, `required` |
| 06 | 0.3.0 | annotations de checksum, mot de passe généré et conservé, `existingSecret`, `init.sql`, `values.schema.json` |
| 07 | 0.4.0 | Ingress optionnel et TLS |
| 08 | 0.5.0 | dépendance vers la chart `postgres`, base externe possible |
| 09 | 0.6.0 | hooks de sauvegarde, tests |
| 10 | 1.0.0 | métadonnées de publication, images privées |

---

## 2. L'environnement

Chaque participant travaille sur **`cluster-app`**, un cluster installé à l'avance sur son poste
avec le dossier Vagrant `work/Les_Clusters/cluster-app/k8s-install` (`./install.sh`).

| Élément | Valeur |
| --- | --- |
| Machines | 4 VM VirtualBox (Ubuntu 24.04), 4 vCPU et 4 Go chacune |
| Nœuds | `master-node` (`192.168.56.10`), `worker-node01` à `03` (`.11` à `.13`) |
| Kubernetes | v1.37.1 (kubeadm), runtime containerd |
| Déjà installé | Cilium, Longhorn (StorageClass `longhorn` par défaut), MetalLB (`192.168.56.200` à `.250`), metrics-server, Headlamp : tous installés avec Helm |
| Installé pendant la formation | Traefik (Lab 07), Argo CD (Lab 11) |
| Contexte `kubectl` | **`cluster-app`** (renommé au Lab 00) |
| Helm | **Helm 4**, sur le poste (vérifié ou installé au Lab 00) |

Le contrôleur Ingress de la formation est **Traefik** : Ingress NGINX, longtemps le choix par défaut,
a été retiré par le projet Kubernetes en mars 2026 (plus de nouvelles versions ni de correctifs de
sécurité).

---

## 3. Prérequis

* Un poste avec **16 Go de mémoire libres** pour les VM, VirtualBox et Vagrant, sur lequel
  `cluster-app` est installé et démarré.
* `kubectl`, `git`, `openssl`, `curl` sur le poste, et un éditeur de code (VS Code ou autre).
  `jq` est utile au Lab 04.
* Un accès Internet depuis le poste et les VM : images, charts, résolution DNS `nip.io` (Lab 07).
* Pour le Lab 10 : un compte sur le registre **Harbor** `harbor.wizetraining.com` (un projet et des
  identifiants par groupe, fournis par le formateur).
* Pour le Lab 11 : un compte sur le GitLab de la formation `gitlab.wizetraining.com` (fourni par le
  formateur), où chacun crée ses dépôts et ses pipelines.

---

## 4. Les solutions

Le dépôt [`wizetraining/helm-solutions`](https://github.com/wizetraining/helm-solutions), cloné
au Lab 00 dans `~/helm-solutions`, contient le manifeste complet du Lab 01 et la chart
`countvisit` telle qu'elle doit être à la fin de chaque lab. Son contenu est préparé dans le dossier
[`helm-solutions/`](./helm-solutions/) : c'est ce dossier qu'il faut pousser sur GitHub.

Les participants travaillent dans `~/helm-labs/labNN` et copient une solution quand ils veulent
repartir d'une version propre.

---

## 5. Conventions des énoncés

Chaque question donne un énoncé suffisant pour être traitée **sans** ouvrir la correction, placée
dans un bloc repliable **Correction**.

| Repère | Signification |
| --- | --- |
| `> **Cluster :** ...` | en-tête : contexte `kubectl`, durée, prérequis |
| 🔎 **Attention** | un piège fréquent |
| 💡 | une astuce ou une méthode de travail |
| 🩺 | une question de diagnostic : quelque chose ne marche pas, trouvez pourquoi |
| 🧹 | du ménage à faire avant de continuer |

---

## 6. Ce que ce parcours ne couvre pas

Kubernetes lui-même n'est pas enseigné : le Lab 01 fournit tous les manifestes, et les labs
supposent qu'on sait lire un Deployment ou un Service. Ne sont pas traités non plus : l'écriture de
plugins Helm, les post-renderers, les charts au format expérimental `v3`, et les outils qui
orchestrent plusieurs releases (helmfile, Helm controller de Flux), simplement cités.
