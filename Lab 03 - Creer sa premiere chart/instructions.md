# LAB 03 - Créer sa première chart

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~75 min**
> **Prérequis :** Lab 01 terminé (fichier `~/helm-labs/lab01/countvisit.yaml`, ou sa copie
> `~/helm-solutions/lab01/countvisit.yaml`) et Lab 02 terminé.

Au Lab 01, Countvisit tenait dans un fichier YAML de six objets, avec un mot de passe encodé à la
main, un port en dur et des noms fixes. Au Lab 02, vous avez installé des charts écrites par
d'autres. Ici, vous écrivez la vôtre : vous transformez le manifeste du Lab 01 en chart Helm, pas à
pas, jusqu'à pouvoir installer deux exemplaires de l'application côte à côte, une « prod » et une
« staging », avec une seule commande chacune.

La méthode est volontairement progressive : on commence par copier le YAML tel quel, on constate
ce qui coince, et on ne paramètre que ce qui en a besoin.

## Objectifs

1. Générer un chart avec `helm create` et comprendre sa structure.
2. Transformer des manifestes existants en templates.
3. Utiliser les objets intégrés `.Release`, `.Chart` et `.Values`.
4. Rendre le chart installable plusieurs fois dans le même namespace.
5. Extraire les paramètres dans `values.yaml` et les surcharger avec `--set`.
6. Vérifier un chart avec `helm lint` et `helm template --debug`, et écrire un `NOTES.txt`.

**Documentation utile :** [Démarrer avec les templates](https://helm.sh/docs/chart_template_guide/getting_started/) · [Objets intégrés](https://helm.sh/docs/chart_template_guide/builtin_objects/) · [Fichiers de valeurs](https://helm.sh/docs/chart_template_guide/values_files/) · [Le fichier Chart.yaml](https://helm.sh/docs/topics/charts/#the-chartyaml-file) · [helm lint](https://helm.sh/docs/helm/helm_lint/)

---

## Partie 1 : L'échafaudage

**1.1 - Générer un chart**

Dans `~/helm-labs/lab03`, générez un chart nommé `countvisit` avec `helm create`. Affichez son
arborescence et ouvrez le dossier dans votre éditeur. À quoi sert chaque fichier ?

<details><summary>Correction</summary>

```bash
mkdir -p ~/helm-labs/lab03 && cd ~/helm-labs/lab03
helm create countvisit
find countvisit | sort
```

```text
countvisit/
├── .helmignore                   fichiers exclus de l'archive (comme un .gitignore)
├── Chart.yaml                    carte d'identité du chart
├── values.yaml                   les paramètres par défaut
├── charts/                       les sous-charts (dépendances, Lab 08) : vide
└── templates/
    ├── _helpers.tpl              fonctions réutilisables (Lab 05) : ne produit aucun objet
    ├── deployment.yaml
    ├── service.yaml
    ├── serviceaccount.yaml
    ├── ingress.yaml              désactivé par défaut
    ├── hpa.yaml                  désactivé par défaut
    ├── NOTES.txt                 le message affiché après install et upgrade
    └── tests/
        └── test-connection.yaml  un Pod lancé par `helm test` (Lab 09)
```

Selon la version de Helm, l'échafaudage peut contenir un ou deux fichiers de plus (par exemple
`httproute.yaml` pour la Gateway API). Le principe reste le même.

Dans `Chart.yaml` :

| Champ | Rôle |
| --- | --- |
| `apiVersion: v2` | le format du chart (v2 depuis Helm 3, toujours valable avec Helm 4) |
| `name` | le nom du chart |
| `version` | la version **du chart** (SemVer) : elle change à chaque modification du chart |
| `appVersion` | la version **de l'application** empaquetée : purement informative |
| `type` | `application` (installable) ou `library` (fonctions partagées, non installable) |

</details>

**1.2 - Le rendu de l'échafaudage**

Sans rien modifier, faites le rendu du chart pour une release nommée `prod`, sans rien installer.
Quels objets sont produits, et comment s'appellent-ils ? Quelle application l'échafaudage
déploie-t-il ?

<details><summary>Correction</summary>

```bash
helm template prod ./countvisit | grep -E "^kind:|^  name:"
```

```text
kind: ServiceAccount
  name: prod-countvisit
kind: Service
  name: prod-countvisit
kind: Deployment
  name: prod-countvisit
kind: Pod
  name: "prod-countvisit-test-connection"
```

`helm template` fait le rendu en local : il ne contacte pas le cluster et n'installe rien. C'est
l'outil que vous utiliserez le plus en écrivant un chart.

L'échafaudage déploie un **nginx** d'exemple (`image.repository: nginx` dans `values.yaml`). Il
sert de modèle : nous allons le vider et y mettre Countvisit.

</details>

**1.3 - Faire de la place**

Videz le dossier `templates/` (gardez le dossier lui-même), remplacez le contenu de `values.yaml`
par une simple ligne de commentaire, et mettez à jour `Chart.yaml` : description
« Countvisit, le compteur de visites, et sa base PostgreSQL », `version` 0.1.0, `appVersion`
« v1 ». Que donne maintenant `helm template` ?

<details><summary>Correction</summary>

```bash
rm -rf countvisit/templates/*
echo "# Valeurs par défaut du chart countvisit" > countvisit/values.yaml
```

`countvisit/Chart.yaml` :

```yaml
apiVersion: v2
name: countvisit
description: Countvisit, le compteur de visites, et sa base PostgreSQL
type: application
version: 0.1.0
appVersion: "v1"
```

```bash
helm template prod ./countvisit        # aucune sortie : il n'y a plus aucun template
```

Les guillemets autour de `"v1"` ne sont pas obligatoires ici, mais ils le deviennent pour une
version comme `1.10` que YAML lirait comme un nombre (`1.1`). Prenez l'habitude de les mettre.

</details>

---

## Partie 2 : Migrer les manifestes du Lab 01

**2.1 - Copier le YAML tel quel**

Découpez le fichier `countvisit.yaml` du Lab 01 en quatre fichiers dans `countvisit/templates/`,
sans rien modifier d'autre :

| Fichier | Objets |
| --- | --- |
| `secret.yaml` | le Secret `pg-secret` |
| `configmap.yaml` | le ConfigMap `webapp-config` |
| `postgres.yaml` | le Service `postgres` et le StatefulSet `postgres` |
| `webapp.yaml` | le Deployment `webapp` et le Service `webapp` |

Faites le rendu du chart. Puis affichez uniquement le rendu de `webapp.yaml`.

<details><summary>Correction</summary>

Copiez chaque bloc (entre deux `---`) dans le fichier correspondant, avec votre éditeur. Dans
`postgres.yaml` et `webapp.yaml`, gardez le séparateur `---` entre les deux objets.

```bash
cp ~/helm-labs/lab01/countvisit.yaml .     # ou ~/helm-solutions/lab01/countvisit.yaml
# ... découpage dans l'éditeur ...
ls countvisit/templates/
# configmap.yaml  postgres.yaml  secret.yaml  webapp.yaml

helm template prod ./countvisit | grep -E "^# Source|^kind:"
helm template prod ./countvisit --show-only templates/webapp.yaml
```

Tout fichier YAML Kubernetes valide est un template valide : sans aucune balise `{{ }}`, Helm le
recopie tel quel. Chaque objet du rendu est précédé d'un commentaire `# Source:` qui indique son
template d'origine, pratique pour s'y retrouver dans un rendu de plusieurs centaines de lignes.

Un seul gros fichier dans `templates/` fonctionnerait aussi. On découpe pour la lisibilité : un
fichier par composant.

</details>

**2.2 - Première installation**

Installez le chart sous le nom de release `prod`, dans le namespace `lab03` (créé au passage par
Helm). Vérifiez la release, les Pods, puis ouvrez l'application dans votre navigateur.

<details><summary>Correction</summary>

```bash
helm install prod ./countvisit -n lab03 --create-namespace
helm list -n lab03
kubectl get pods,svc,pvc -n lab03
```

```text
NAME   NAMESPACE   REVISION   STATUS     CHART              APP VERSION
prod   lab03       1          deployed   countvisit-0.1.0   v1
```

```bash
source ~/formation.env
echo http://$NODE_IP:30080
```

Rechargez la page plusieurs fois : le compteur augmente. C'est exactement l'application du Lab 01,
mais Helm sait maintenant qu'elle forme un tout : la release `prod`.

</details>

---

## Partie 3 : Une deuxième release

**3.1 - 🩺 La staging**

L'équipe veut une copie de l'application pour tester les mises à jour : une release `staging`,
dans le même namespace. Essayez de l'installer avec le même chart. Que se passe-t-il, et pourquoi ?

<details><summary>Correction</summary>

```bash
helm install staging ./countvisit -n lab03
```

```text
Error: INSTALLATION FAILED: unable to continue with install: Secret "pg-secret" in namespace "lab03"
exists and cannot be imported into the current release: invalid ownership metadata; annotation
validation error: key "meta.helm.sh/release-name" must equal "staging": current value is "prod"
```

Les noms sont écrits en dur : la release `staging` voudrait créer un Secret `pg-secret` qui existe
déjà. Helm vérifie à qui appartient chaque objet existant, grâce à des annotations qu'il pose sur
tout ce qu'il crée :

```bash
kubectl get secret pg-secret -n lab03 -o jsonpath='{.metadata.annotations}'; echo
# {"meta.helm.sh/release-name":"prod","meta.helm.sh/release-namespace":"lab03"}
```

L'objet appartient à `prod` : Helm refuse de le prendre, et rien n'est modifié. Sans cette
vérification, la staging écraserait les objets de la prod.

</details>

**3.2 - Les objets intégrés**

Pour que chaque release ait ses propres objets, il faut que les noms dépendent de la release. Helm
met à disposition des templates plusieurs objets. Complétez le tableau à l'aide de la
documentation (lien « Objets intégrés ») :

| Objet | Contenu |
| --- | --- |
| `.Release.Name` | ? |
| `.Release.Namespace` | ? |
| `.Release.Revision` | ? |
| `.Release.IsInstall` / `.Release.IsUpgrade` | ? |
| `.Chart.Name`, `.Chart.Version`, `.Chart.AppVersion` | ? |
| `.Values` | ? |
| `.Capabilities.KubeVersion` | ? |
| `.Template.Name` | ? |

<details><summary>Réponse</summary>

| Objet | Contenu |
| --- | --- |
| `.Release.Name` | le nom de la release (`prod`, `staging`) |
| `.Release.Namespace` | le namespace où la release est installée |
| `.Release.Revision` | le numéro de révision : 1 à l'installation, +1 à chaque upgrade ou rollback |
| `.Release.IsInstall` / `.Release.IsUpgrade` | vrai pendant une installation / une mise à jour |
| `.Chart.Name`, `.Chart.Version`, `.Chart.AppVersion` | les champs de `Chart.yaml` |
| `.Values` | les valeurs : `values.yaml`, fusionné avec les fichiers `-f` et les `--set` |
| `.Capabilities.KubeVersion` | la version de Kubernetes du cluster cible |
| `.Template.Name` | le chemin du template en cours de rendu |

Le point de départ `.` désigne le contexte racine, qui contient tous ces objets. Les noms des
objets intégrés commencent par une majuscule ; les clés de `values.yaml`, par convention, par une
minuscule.

</details>

**3.3 - Des noms propres à chaque release**

Modifiez les quatre templates :

* préfixez le nom de chaque objet par `{{ .Release.Name }}-` (exemple : `prod-pg-secret`) ;
* mettez à jour **toutes les références** entre objets : `secretKeyRef`, `configMapKeyRef`,
  `configMapRef`, `secretName`, `serviceName` du StatefulSet, et la variable `PG_HOST` du
  ConfigMap ;
* remplacez le label `app: countvisit` par `app: {{ .Release.Name }}`, partout : labels des
  objets, labels des Pods et **selectors**.

Pourquoi faut-il aussi changer les selectors, et pas seulement les noms ? Vérifiez le rendu avec
deux noms de release différents.

<details><summary>Correction</summary>

Extraits des modifications (le contenu complet des templates est donné à la Partie 4) :

```yaml
# secret.yaml
metadata:
  name: {{ .Release.Name }}-pg-secret
  labels:
    app: {{ .Release.Name }}

# configmap.yaml
  PG_HOST: {{ .Release.Name }}-postgres

# postgres.yaml (StatefulSet)
  serviceName: {{ .Release.Name }}-postgres
  selector:
    matchLabels:
      app: {{ .Release.Name }}
      component: postgres
  ...
              name: {{ .Release.Name }}-pg-secret      # secretKeyRef
  ...
              name: {{ .Release.Name }}-webapp-config  # configMapKeyRef

# webapp.yaml (Deployment)
        - configMapRef:
            name: {{ .Release.Name }}-webapp-config
  ...
          secretName: {{ .Release.Name }}-pg-secret
```

```bash
helm template prod ./countvisit    | grep -E "^  name:|app:|PG_HOST"
helm template staging ./countvisit | grep -E "^  name:|app:|PG_HOST"
```

Un Service envoie le trafic à **tous** les Pods du namespace qui portent les labels de son
selector. Avec `app: countvisit` partout, le Service `staging-webapp` enverrait aussi des requêtes
aux Pods de la prod, et inversement : les deux releases seraient mélangées sans aucun message
d'erreur. Avec `app: {{ .Release.Name }}`, chaque Service ne voit que les Pods de sa release.

🔎 **Attention** - un `{{ .Release.Name }}` oublié dans une référence ne produit aucune erreur au
rendu : le Pod de la staging chercherait le Secret `pg-secret`, qui n'existe pas, et resterait en
`CreateContainerConfigError`. Relisez le rendu avec `grep`.

</details>

**3.4 - 🩺 Mettre à jour la prod**

Appliquez le chart modifié à la release `prod` avec `helm upgrade`. Que se passe-t-il ? Affichez
l'historique de la release, puis la liste des objets du namespace.

<details><summary>Correction</summary>

```bash
helm upgrade prod ./countvisit -n lab03
```

```text
Error: UPGRADE FAILED: failed to create resource: server-side apply failed for object
lab03/prod-webapp /v1, Kind=Service: Service "prod-webapp" is invalid: spec.ports[0].nodePort:
Invalid value: 30080: provided port is already allocated
```

Pour passer d'une révision à l'autre, Helm compare les deux rendus. Il crée d'abord les objets
nouveaux (`prod-pg-secret`, `prod-webapp`...) et ne supprime ceux qui ont disparu du chart
(`pg-secret`, `webapp`...) qu'à la fin, si tout s'est bien passé. Ici, le nouveau Service
`prod-webapp` demande le port 30080 alors que l'ancien Service `webapp` l'occupe encore : le
port de nœud est unique dans tout le cluster.

```bash
helm history prod -n lab03
kubectl get all,secret,configmap -n lab03
```

```text
REVISION  STATUS    DESCRIPTION
1         deployed  Install complete
2         failed    Upgrade "prod" failed: failed to create resource: ...
```

La révision 2 est en échec, et le namespace contient un mélange : les anciens objets, toujours en
service, et une partie des nouveaux (`prod-pg-secret`, `prod-webapp-config`, `prod-postgres`).

Revenez d'abord à la révision 1 : Helm supprime les objets créés par la tentative ratée.

```bash
helm rollback prod 1 -n lab03
kubectl get all,secret,configmap -n lab03          # plus aucun objet prod-...
```

Le renommage de tous les objets est un changement trop profond pour une mise à jour en place. La
prod n'étant encore qu'un essai, réinstallez-la :

```bash
helm uninstall prod -n lab03
kubectl get pvc -n lab03
```

```text
NAME              STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS
data-postgres-0   Bound    pvc-...    1Gi        RWO            longhorn
```

`helm uninstall` a supprimé tous les objets de la release, sauf le volume. Les PVC d'un
StatefulSet sont créés par le contrôleur Kubernetes à partir de `volumeClaimTemplates`, pas par
Helm : Helm ne les connaît pas et ne les supprime pas. Supprimez l'orphelin, puis réinstallez :

```bash
kubectl delete pvc data-postgres-0 -n lab03
helm install prod ./countvisit -n lab03
kubectl get pods,svc -n lab03                      # prod-postgres-0, prod-webapp-..., prod-webapp
```

Le compteur repart de 1 : la base est neuve.

</details>

**3.5 - 🩺 La staging, deuxième essai**

Installez de nouveau la release `staging`. Que se passe-t-il cette fois ? Dans quel état la release
reste-t-elle, et que faut-il faire avant de réessayer ?

<details><summary>Correction</summary>

```bash
helm install staging ./countvisit -n lab03
```

```text
Error: INSTALLATION FAILED: ... Service "staging-webapp" is invalid: spec.ports[0].nodePort:
Invalid value: 30080: provided port is already allocated
```

Les noms ne posent plus de problème, mais le **port NodePort** 30080 est réservé sur tout le
cluster par le Service de la prod. Il doit être différent pour chaque release : c'est un
**paramètre**, il a sa place dans `values.yaml` (Partie 4).

```bash
helm list -n lab03
# prod      ... deployed
# staging   ... failed
```

L'installation a échoué en cours de route : la release `staging` existe en état `failed`, et une
partie de ses objets a été créée (`helm list --failed` n'affiche que les releases en échec). On ne peut pas réinstaller une release du même nom tant qu'elle
existe :

```bash
helm uninstall staging -n lab03
kubectl delete pvc data-staging-postgres-0 -n lab03 --ignore-not-found
```

</details>

---

## Partie 4 : Les valeurs

**4.1 - Le fichier values.yaml**

Écrivez `values.yaml` avec les paramètres suivants, puis remplacez les valeurs en dur des
templates par des références `{{ .Values.xxx }}` :

* `replicaCount` : 2 ;
* `webapp.image.repository` et `webapp.image.tag` : `public.ecr.aws/wizetraining/webapp-count-secure`
  et `v1` ;
* `webapp.service.type`, `webapp.service.port`, `webapp.service.nodePort` : `NodePort`, 80, 30080 ;
* `postgres.image` : `public.ecr.aws/wizetraining/postgres:16-alpine` ;
* `postgres.user`, `postgres.password`, `postgres.database` : `postgres`, `Countvisit-2026`,
  `countvisit` ;
* `postgres.storage` : `1Gi`.

Le mot de passe est écrit **en clair** dans `values.yaml`. Comment obtenir dans le Secret la valeur
encodée en base64 qu'attend Kubernetes ?

<details><summary>Correction</summary>

`countvisit/values.yaml` :

```yaml
# Valeurs par défaut du chart countvisit

replicaCount: 2

webapp:
  image:
    repository: public.ecr.aws/wizetraining/webapp-count-secure
    tag: v1
  service:
    type: NodePort
    port: 80
    nodePort: 30080

postgres:
  image: public.ecr.aws/wizetraining/postgres:16-alpine
  user: postgres
  password: Countvisit-2026     # en clair ici : Helm l'encode en base64
  database: countvisit
  storage: 1Gi
```

`templates/secret.yaml` :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ .Release.Name }}-pg-secret
  labels:
    app: {{ .Release.Name }}
type: Opaque
data:
  username: {{ .Values.postgres.user | b64enc | quote }}
  password: {{ .Values.postgres.password | b64enc | quote }}
```

`b64enc` encode la valeur en base64, `quote` l'entoure de guillemets. Le `|` (pipe) passe le
résultat d'une fonction à la suivante, comme dans un shell. Plus besoin d'encoder le mot de passe à
la main, comme au Lab 01.

`templates/configmap.yaml` :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-webapp-config
  labels:
    app: {{ .Release.Name }}
data:
  PG_HOST: {{ .Release.Name }}-postgres
  PG_PORT: "5432"
  PG_USER: {{ .Values.postgres.user | quote }}
  PG_DB: {{ .Values.postgres.database | quote }}
```

`templates/postgres.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-postgres
  labels:
    app: {{ .Release.Name }}
    component: postgres
spec:
  clusterIP: None
  selector:
    app: {{ .Release.Name }}
    component: postgres
  ports:
  - name: postgres
    port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ .Release.Name }}-postgres
  labels:
    app: {{ .Release.Name }}
    component: postgres
spec:
  serviceName: {{ .Release.Name }}-postgres
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Release.Name }}
      component: postgres
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
        component: postgres
    spec:
      containers:
      - name: postgres
        image: {{ .Values.postgres.image }}
        ports:
        - name: postgres
          containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: {{ .Release.Name }}-pg-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ .Release.Name }}-pg-secret
              key: password
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: {{ .Release.Name }}-webapp-config
              key: PG_DB
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", {{ .Values.postgres.user | quote }}]
          periodSeconds: 5
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: pgdata
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: {{ .Values.postgres.storage }}
```

`templates/webapp.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-webapp
  labels:
    app: {{ .Release.Name }}
    component: webapp
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
      component: webapp
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
        component: webapp
    spec:
      containers:
      - name: webapp
        image: "{{ .Values.webapp.image.repository }}:{{ .Values.webapp.image.tag }}"
        ports:
        - name: http
          containerPort: 5000
        envFrom:
        - configMapRef:
            name: {{ .Release.Name }}-webapp-config
        readinessProbe:
          httpGet:
            path: /readyz
            port: http
        livenessProbe:
          httpGet:
            path: /healthz
            port: http
        volumeMounts:
        - name: pg-password
          mountPath: /etc/app/secrets
          readOnly: true
      volumes:
      - name: pg-password
        secret:
          secretName: {{ .Release.Name }}-pg-secret
          items:
          - key: password
            path: pg_password
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-webapp
  labels:
    app: {{ .Release.Name }}
    component: webapp
spec:
  type: {{ .Values.webapp.service.type }}
  selector:
    app: {{ .Release.Name }}
    component: webapp
  ports:
  - name: http
    port: {{ .Values.webapp.service.port }}
    targetPort: http
    nodePort: {{ .Values.webapp.service.nodePort }}
```

L'image est entre guillemets : `"{{ .Values.webapp.image.repository }}:{{ .Values.webapp.image.tag }}"`
assemble deux valeurs en une seule chaîne. Pour les valeurs qui viennent de l'utilisateur et qui
pourraient être lues autrement par YAML (`v1`, `true`, `1.10`...), `quote` évite les surprises.

</details>

**4.2 - Vérifier puis mettre à jour la prod**

Faites le rendu de la release `prod` et vérifiez que le Secret contient bien
`Q291bnR2aXNpdC0yMDI2`, la même valeur qu'au Lab 01. Mettez ensuite la prod à jour. Les Pods
ont-ils redémarré ? Pourquoi ?

<details><summary>Correction</summary>

```bash
helm template prod ./countvisit --show-only templates/secret.yaml
```

```yaml
data:
  username: "cG9zdGdyZXM="
  password: "Q291bnR2aXNpdC0yMDI2"
```

```bash
helm upgrade prod ./countvisit -n lab03
helm list -n lab03                  # révision 2
kubectl get pods -n lab03           # même AGE qu'avant : aucun redémarrage
```

Le rendu est identique à celui de la révision 1 : les valeurs par défaut reproduisent exactement
ce qui était écrit en dur. Kubernetes ne voit aucun changement dans la définition des Pods, il ne
redémarre rien. C'est le bon test après un refactoring de chart : même rendu, aucun effet.

💡 Pour comparer deux rendus, redirigez-les dans des fichiers et utilisez `diff` :
`helm template prod ./countvisit > apres.yaml`. Le plugin `helm diff`, vu au Lab 04, compare
directement avec ce qui est installé.

</details>

**4.3 - La staging, enfin**

Installez la release `staging` avec **une seule réplique** et le port **30081**, sans modifier
aucun fichier. Vérifiez que les deux applications tournent, chacune avec son compteur.

<details><summary>Correction</summary>

```bash
helm install staging ./countvisit -n lab03 \
  --set replicaCount=1 \
  --set webapp.service.nodePort=30081

helm list -n lab03
kubectl get pods -n lab03 -L app
```

```text
NAME                            READY   STATUS    ...   APP
prod-postgres-0                 1/1     Running         prod
prod-webapp-6c9d8b7f5-4kxqz     1/1     Running         prod
prod-webapp-6c9d8b7f5-zt2wd     1/1     Running         prod
staging-postgres-0              1/1     Running         staging
staging-webapp-5f7b9c6d4-8hm2c  1/1     Running         staging
```

Ouvrez `http://$NODE_IP:30080` et `http://$NODE_IP:30081` : deux compteurs indépendants, deux
bases, deux volumes.

`--set` surcharge une valeur de `values.yaml` pour cette release seulement. La notation pointée
suit l'arborescence du fichier : `webapp.service.nodePort`. Helm conserve ces valeurs avec la
release :

```bash
helm get values staging -n lab03
```

```text
USER-SUPPLIED VALUES:
replicaCount: 1
webapp:
  service:
    nodePort: 30081
```

Au Lab 01, la même opération demandait de copier six objets, de les renommer et de modifier le
port à la main.

</details>

---

## Partie 5 : Qualité du chart

**5.1 - helm lint**

Lancez `helm lint` sur votre chart. Introduisez ensuite une erreur d'indentation dans
`templates/webapp.yaml` (décalez la ligne `image:` de deux espaces vers la droite) et relancez
`helm lint`, puis `helm template`. Comment voir le YAML fautif ? Corrigez.

<details><summary>Correction</summary>

```bash
helm lint ./countvisit
```

```text
==> Linting ./countvisit
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

Le `[INFO]` est un simple conseil (une icône pour les catalogues comme Artifact Hub). Avec
l'erreur d'indentation :

```text
==> Linting ./countvisit
[INFO] Chart.yaml: icon is recommended
[ERROR] templates/webapp.yaml: unable to parse YAML: error converting YAML to JSON: yaml: line 22: mapping values are not allowed in this context

Error: 1 chart(s) linted, 1 chart(s) failed
```

```bash
helm template prod ./countvisit
# Error: YAML parse error on countvisit/templates/webapp.yaml: ... line 22 ...
# Use --debug flag to render out invalid YAML

helm template prod ./countvisit --debug
```

Avec `--debug`, Helm affiche le rendu **même invalide** : on retrouve la ligne 22 du rendu de
`webapp.yaml` (le numéro de ligne concerne le YAML produit, pas le template). C'est le réflexe à
avoir dès qu'un rendu échoue.

Une erreur dans la syntaxe des balises est signalée autrement, avec le numéro de ligne du
template. Par exemple avec `{{ .Values.replicaCount }` (accolade manquante) :

```text
[ERROR] templates/: parse error at (countvisit/templates/webapp.yaml:9): unexpected "}" in operand
```

🔎 **Attention** - `helm lint` ne détecte pas une faute de frappe dans un nom de valeur :
`{{ .Values.webapp.image.tga }}` produit une chaîne vide, sans erreur. L'image devient
`...webapp-count-secure:`, et c'est le Pod qui échoue. Le Lab 05 montre comment rendre une valeur
obligatoire.

</details>

**5.2 - Le message d'après installation**

Créez `templates/NOTES.txt` : il affiche le namespace et le nom de la release, l'adresse de
l'application (`http://<IP d'un nœud>:<nodePort>`) et la commande pour suivre le démarrage des
Pods de la release. Mettez la prod à jour, puis réaffichez le message sans refaire d'upgrade.

<details><summary>Correction</summary>

`templates/NOTES.txt` :

```text
Countvisit est installé dans le namespace {{ .Release.Namespace }} (release {{ .Release.Name }}).

Ouvrez l'application sur : http://<IP d'un nœud>:{{ .Values.webapp.service.nodePort }}

Suivre le démarrage :
  kubectl get pods -n {{ .Release.Namespace }} -l app={{ .Release.Name }} -w
```

```bash
helm upgrade prod ./countvisit -n lab03      # le message s'affiche à la fin
helm get notes prod -n lab03
helm get notes staging -n lab03              # ancien chart : pas de NOTES pour la staging
```

`NOTES.txt` est un template comme les autres (on y utilise `.Values`, `.Release`...), mais son
rendu n'est pas envoyé au cluster : il est affiché après `helm install` et `helm upgrade`, et
conservé avec la release. C'est la documentation de première ligne de votre chart.

</details>

**5.3 - Comparer avec la solution**

Comparez votre chart avec la solution du formateur.

<details><summary>Correction</summary>

```bash
diff -r ~/helm-labs/lab03/countvisit ~/helm-solutions/lab03/countvisit
```

Les différences de commentaires ou d'espaces ne comptent pas. Le `.helmignore` de la solution est
une version courte de celui de l'échafaudage : gardez le vôtre. Pour tout le reste (noms de clés,
noms d'objets, références), alignez-vous sur la solution : les labs suivants partent de ce chart.

</details>

---

## ✅ État attendu en fin de lab

* le chart `~/helm-labs/lab03/countvisit` (version 0.1.0) contient `Chart.yaml`, `values.yaml` et
  les templates `secret.yaml`, `configmap.yaml`, `postgres.yaml`, `webapp.yaml`, `NOTES.txt` ;
* `helm lint ./countvisit` ne signale aucune erreur ;
* avant le nettoyage : deux releases dans le namespace `lab03`, `prod` (2 Pods webapp, port 30080)
  et `staging` (1 Pod webapp, port 30081), chacune avec sa base.

**Solution :** `~/helm-solutions/lab03/countvisit`. Si votre chart ne fonctionne pas, repartez de
la solution pour le lab suivant : `cp -R ~/helm-solutions/lab03/countvisit ~/helm-labs/lab04/`.

🧹 **Nettoyage** : gardez le dossier du chart, le Lab 04 en a besoin. Supprimez les releases et le
namespace : les PVC des StatefulSets ne partent pas avec `helm uninstall`, la suppression du
namespace les emporte.

```bash
helm uninstall prod staging -n lab03
kubectl get pvc -n lab03           # data-prod-postgres-0 et data-staging-postgres-0 sont toujours là
kubectl delete namespace lab03
```

---

## Points clés

* `helm create` génère un échafaudage complet ; on le vide et on y met ses propres manifestes.
* Tout manifeste YAML valide est un template valide : la migration commence par un copier-coller.
* Helm pose sur chaque objet les annotations `meta.helm.sh/release-name` et
  `meta.helm.sh/release-namespace`, et refuse de prendre un objet qui appartient à une autre release.
* Pour installer un chart plusieurs fois dans un namespace : des noms **et des selectors** qui
  dépendent de `{{ .Release.Name }}`.
* `helm upgrade` crée les nouveaux objets avant de supprimer ceux qui ont disparu du chart ; en cas
  d'échec, `helm rollback` remet la révision précédente. Ni `upgrade` ni `uninstall` ne suppriment
  les PVC créés par un StatefulSet.
* Ce qui change d'un environnement à l'autre va dans `values.yaml`, et se surcharge avec `--set`
  (ou `-f`, Lab 04). `b64enc` et `quote` évitent l'encodage et les guillemets à la main.
* `helm template --debug` affiche le rendu même invalide ; `helm lint` vérifie la structure, pas
  les fautes de frappe dans les noms de valeurs.
* `NOTES.txt` est un template affiché après chaque installation et mise à jour.
