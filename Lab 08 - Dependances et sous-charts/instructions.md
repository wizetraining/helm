# LAB 08 - Dépendances et sous-charts

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~60 min**
> **Prérequis :** Lab 07 terminé : Traefik installé, release `countvisit` exposée par Ingress,
> fichiers `~/helm-labs/lab07/values-ingress.yaml` (et `values-tls.yaml`, `tls.crt`, `tls.key` si
> vous avez fait la partie HTTPS). Variables `INGRESS_IP` et `HOST_APP` dans `~/formation.env`.

Le chart `countvisit` fait aujourd'hui deux métiers : il déploie l'application web **et** sa base
PostgreSQL. Or ces deux composants n'ont pas la même vie :

* la base pourrait servir à d'autres applications que Countvisit ;
* une autre équipe pourrait la maintenir (version de PostgreSQL, sauvegardes, réglages) ;
* en production, on la remplacera peut-être par une base **externe** (un service managé, un
  cluster PostgreSQL géré par un opérateur), et l'application ne doit alors plus rien déployer.

Dans ce lab, vous sortez PostgreSQL du chart dans un chart à part, `postgres`, puis vous le
déclarez comme **dépendance** de `countvisit`. Une simple valeur (`postgres.enabled`) décidera si la
base est embarquée ou externe.

```text
 Avant (Lab 07)                       Après (Lab 08)

 countvisit 0.4.0                     countvisit 0.5.0
 ├─ webapp                            ├─ webapp
 ├─ ingress                           ├─ ingress
 ├─ postgres (StatefulSet, Service)   └─ charts/
 ├─ secret db                             └─ postgres 0.1.0      (si postgres.enabled)
 └─ initdb                                    ├─ StatefulSet, Service
                                              ├─ Secret
                                              └─ initdb
```

## Objectifs

1. Déclarer une dépendance dans `Chart.yaml` : `repository`, `version`, `condition`.
2. Construire un chart réutilisable à partir de templates existants.
3. Récupérer les dépendances avec `helm dependency update` / `build` et lire le `Chart.lock`.
4. Passer des valeurs à un sous-chart, et partager des valeurs avec `global`.
5. Brancher l'application sur une base **externe** en désactivant le sous-chart.

**Documentation utile :** [Charts : dépendances](https://helm.sh/docs/topics/charts/#chart-dependencies) · [Sous-charts et valeurs globales](https://helm.sh/docs/chart_template_guide/subcharts_and_globals/) · [helm dependency](https://helm.sh/docs/helm/helm_dependency/) · [Library charts](https://helm.sh/docs/topics/library_charts/)

---

## Partie 1 : Les dépendances d'un chart

Un chart peut en embarquer d'autres. Ils sont déclarés dans la section `dependencies` du
`Chart.yaml`, puis téléchargés dans le dossier `charts/` du chart parent. Au rendu, Helm produit les
objets du parent **et** ceux de chaque sous-chart, dans une seule release.

```yaml
# Chart.yaml du chart parent
dependencies:
  - name: postgres                      # nom du chart
    version: 0.1.0                      # version, ou contrainte : "~0.1.0", ">=0.1.0 <1.0.0"
    repository: file://../postgres      # dossier local, https://... (dépôt) ou oci://... (registre)
    condition: postgres.enabled         # valeur qui active ou désactive le sous-chart
```

**1.1 - Où trouver un sous-chart ?**

Pour chacun de ces besoins, quelle valeur donneriez-vous à `repository` ?

1. le chart `postgres` que vous allez écrire, dans un dossier voisin de `countvisit` ;
2. le chart `redis` d'un dépôt Helm classique déjà ajouté avec `helm repo add` ;
3. un chart publié dans un registre OCI, comme Harbor (Lab 10).

<details><summary>Réponse</summary>

1. `file://../postgres` : un chemin **relatif au chart parent**. Pratique pendant le développement,
   ou quand les deux charts vivent dans le même dépôt Git.
2. l'URL du dépôt, par exemple `https://charts.example.com/stable` (ou son alias : `@mon-depot`).
3. `oci://harbor.wizetraining.com/<projet>` : le nom du chart est ajouté par Helm.

Trois autres champs existent, plus rares :

| Champ | Usage |
| --- | --- |
| `alias` | installer le même chart deux fois sous deux noms (`db-ventes`, `db-stock`) |
| `tags` | activer ou désactiver un **groupe** de sous-charts d'un coup (`tags.monitoring=false`) |
| `import-values` | remonter des valeurs du sous-chart vers le parent |

</details>

---

## Partie 2 : Le chart `postgres`

Préparez le dossier de travail, avec une copie de votre chart du Lab 07 :

```bash
mkdir -p ~/helm-labs/lab08 && cd ~/helm-labs/lab08
cp -R ~/helm-labs/lab07/countvisit .
mkdir -p postgres/templates postgres/files
```

À la fin du lab, `~/helm-labs/lab08` contient deux charts **voisins** : `countvisit/` et `postgres/`.

**2.1 - La carte d'identité et les valeurs**

Écrivez `postgres/Chart.yaml` (nom `postgres`, version `0.1.0`, `appVersion` `"16"`) et
`postgres/values.yaml`. Le chart doit rester utilisable **seul**, sans Countvisit : ses valeurs
décrivent une base PostgreSQL, pas une application. Prévoyez :

* l'image ;
* le mot de passe, ou un Secret existant ;
* le nom de la base et de l'utilisateur ;
* la valeur de départ du compteur (fichier `init.sql`, Lab 06), la taille du volume, les ressources.

<details><summary>Correction - Chart.yaml et values.yaml</summary>

```yaml
# postgres/Chart.yaml
apiVersion: v2
name: postgres
description: Une base PostgreSQL mono-instance, pour le développement et la formation
type: application
version: 0.1.0
appVersion: "16"
```

```yaml
# postgres/values.yaml
# Partagées avec le chart parent : base et utilisateur à créer
global:
  database:
    name: postgres
    user: postgres

fullnameOverride: ""

image: public.ecr.aws/wizetraining/postgres:16-alpine

# Mot de passe : si vide, généré à l'installation puis conservé.
password: ""
# Secret existant à utiliser à la place (clés "username" et "password").
existingSecret: ""

initialCount: 0          # valeur de départ du compteur (premier démarrage seulement)
storage: 1Gi
resources: {}
```

Le nom de la base et l'utilisateur sont rangés sous `global` : l'application en a besoin aussi
(variables `PG_DB` et `PG_USER`). Nous verrons pourquoi en Partie 4.

</details>

**2.2 - Déménager les templates**

Déplacez vers le chart `postgres` tout ce qui concerne la base :

| Dans `countvisit/` (Lab 07) | Dans `postgres/` |
| --- | --- |
| `templates/postgres.yaml` (Service + StatefulSet) | `templates/service.yaml` et `templates/statefulset.yaml` |
| `templates/secret.yaml` | `templates/secret.yaml` |
| `templates/initdb-configmap.yaml` | `templates/initdb-configmap.yaml` |
| `files/init.sql` | `files/init.sql` |

Puis adaptez-les :

* un `_helpers.tpl` propre au chart, avec des helpers préfixés `postgres.` (et non `countvisit.`) ;
* tous les objets nommés `<release>-postgres` (le Secret, le Service, le StatefulSet), la ConfigMap
  `<release>-postgres-initdb` ;
* `.Values.postgres.xxx` devient `.Values.xxx` : dans son propre chart, les valeurs sont à la
  racine ;
* le nom de la base et l'utilisateur viennent de `.Values.global.database`.

```bash
cd ~/helm-labs/lab08
mv countvisit/templates/secret.yaml countvisit/templates/initdb-configmap.yaml postgres/templates/
mv countvisit/files/init.sql postgres/files/ && rmdir countvisit/files
mv countvisit/templates/postgres.yaml postgres/templates/statefulset.yaml   # à découper ensuite
cp countvisit/.helmignore postgres/
```

<details><summary>Correction - templates/_helpers.tpl</summary>

```yaml
{{/*
Nom des objets : <release>-postgres. Le chart parent compte sur ce nom.
*/}}
{{- define "postgres.fullname" -}}
{{- .Values.fullnameOverride | default (printf "%s-%s" .Release.Name .Chart.Name) | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "postgres.secretName" -}}
{{- .Values.existingSecret | default (include "postgres.fullname" .) }}
{{- end }}

{{- define "postgres.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{ include "postgres.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{- define "postgres.selectorLabels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

Le nom est volontairement simple et **prévisible** (`<release>-postgres`) : l'application doit
pouvoir le calculer pour trouver la base (Partie 4).

</details>

<details><summary>Correction - templates/secret.yaml et files/init.sql</summary>

```yaml
{{- if not .Values.existingSecret }}
{{- $name := include "postgres.secretName" . }}
{{- $password := .Values.password }}
{{- if not $password }}
  {{- $existing := lookup "v1" "Secret" .Release.Namespace $name }}
  {{- if $existing }}
    {{- $password = index $existing.data "password" | b64dec }}
  {{- else }}
    {{- $password = randAlphaNum 20 }}
  {{- end }}
{{- end }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ $name }}
  labels:
    {{- include "postgres.labels" . | nindent 4 }}
  annotations:
    helm.sh/resource-policy: keep
type: Opaque
data:
  username: {{ .Values.global.database.user | b64enc | quote }}
  password: {{ $password | b64enc | quote }}
{{- end }}
```

```sql
-- files/init.sql
-- Exécuté par PostgreSQL au premier démarrage uniquement (dossier de données vide)
CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY, count integer);
INSERT INTO hits (id, count) VALUES (1, {{ .Values.initialCount }}) ON CONFLICT (id) DO NOTHING;
```

La logique du Lab 06 est conservée : mot de passe fourni, sinon relu dans le Secret existant
(`lookup`), sinon généré ; le Secret survit à `helm uninstall`.

</details>

<details><summary>Correction - templates/initdb-configmap.yaml et templates/service.yaml</summary>

```yaml
# templates/initdb-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "postgres.fullname" . }}-initdb
  labels:
    {{- include "postgres.labels" . | nindent 4 }}
data:
  init.sql: |
    {{- tpl (.Files.Get "files/init.sql") . | nindent 4 }}
```

```yaml
# templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "postgres.fullname" . }}
  labels:
    {{- include "postgres.labels" . | nindent 4 }}
spec:
  clusterIP: None
  selector:
    {{- include "postgres.selectorLabels" . | nindent 4 }}
  ports:
  - name: postgres
    port: 5432
```

`.Files.Get` lit les fichiers **du chart qui contient le template** : `files/init.sql` doit donc
être dans le chart `postgres`, plus dans `countvisit`.

</details>

<details><summary>Correction - templates/statefulset.yaml</summary>

```yaml
{{- $fullname := include "postgres.fullname" . -}}
{{- $secret := include "postgres.secretName" . -}}
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ $fullname }}
  labels:
    {{- include "postgres.labels" . | nindent 4 }}
spec:
  serviceName: {{ $fullname }}
  replicas: 1
  selector:
    matchLabels:
      {{- include "postgres.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "postgres.labels" . | nindent 8 }}
      annotations:
        checksum/initdb: {{ include (print $.Template.BasePath "/initdb-configmap.yaml") . | sha256sum }}
    spec:
      containers:
      - name: postgres
        image: {{ .Values.image }}
        ports:
        - name: postgres
          containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: {{ $secret }}
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ $secret }}
              key: password
        - name: POSTGRES_DB
          value: {{ .Values.global.database.name | quote }}
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", {{ .Values.global.database.user | quote }}]
          periodSeconds: 5
        {{- with .Values.resources }}
        resources:
          {{- toYaml . | nindent 10 }}
        {{- end }}
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: pgdata
        - name: initdb
          mountPath: /docker-entrypoint-initdb.d
      volumes:
      - name: initdb
        configMap:
          name: {{ $fullname }}-initdb
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: {{ .Values.storage }}
```

`POSTGRES_DB` ne vient plus de la ConfigMap de l'application : le chart `postgres` ne doit dépendre
d'aucun objet de Countvisit. La vérification `pg_isready` utilise elle aussi l'utilisateur global.

</details>

**2.3 - Le chart tient-il debout seul ?**

Vérifiez le chart `postgres` **indépendamment** de Countvisit : `helm lint`, puis un rendu avec une
release nommée `test`. Comment s'appellent les objets ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab08
helm lint postgres
helm template test postgres | grep -E "^kind|^  name:"
```

```text
kind: Secret
  name: test-postgres
kind: ConfigMap
  name: test-postgres-initdb
kind: Service
  name: test-postgres
kind: StatefulSet
  name: test-postgres
```

Le chart est autonome : on pourrait l'installer seul (`helm install test ./postgres`) pour une
autre application. C'est le signe qu'il est bien découpé.

</details>

---

## Partie 3 : Déclarer la dépendance

**3.1 - Le `Chart.yaml` de Countvisit**

Dans `countvisit/Chart.yaml`, passez la version à `0.5.0` et déclarez la dépendance au chart
`postgres` 0.1.0, rangé dans le dossier voisin, activée par la valeur `postgres.enabled`.

Lancez ensuite `helm template countvisit countvisit`. Que se passe-t-il ?

<details><summary>Correction</summary>

```yaml
apiVersion: v2
name: countvisit
description: Countvisit, le compteur de visites, et sa base PostgreSQL
type: application
version: 0.5.0
appVersion: "v1"
dependencies:
  - name: postgres
    version: 0.1.0
    repository: file://../postgres
    condition: postgres.enabled
```

```text
Error: an error occurred while checking for chart dependencies. You may need to run
'helm dependency build' to fetch missing dependencies: found in Chart.yaml, but missing in
charts/ directory: postgres
```

Déclarer une dépendance ne suffit pas : Helm ne lit les sous-charts que dans le dossier `charts/`
du parent. Il faut les y **récupérer**.

</details>

**3.2 - Récupérer la dépendance**

Récupérez la dépendance, puis observez ce qui a été créé dans le chart `countvisit`. Affichez l'état
des dépendances avec `helm dependency list`. Quel est le rôle du fichier `Chart.lock` ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab08
helm dependency list countvisit          # STATUS : missing
helm dependency update countvisit
ls countvisit/charts/                    # postgres-0.1.0.tgz
cat countvisit/Chart.lock
helm dependency list countvisit          # STATUS : ok
```

```text
dependencies:
- name: postgres
  repository: file://../postgres
  version: 0.1.0
digest: sha256:3aeada8a389e...
generated: "2026-11-27T09:14:12.239951+01:00"
```

| Commande | Ce qu'elle fait |
| --- | --- |
| `helm dependency update` | résout les versions demandées dans `Chart.yaml`, télécharge les charts dans `charts/`, **réécrit** `Chart.lock` |
| `helm dependency build` | reconstruit `charts/` à partir des versions **figées** dans `Chart.lock` |

Le `Chart.lock` joue le même rôle qu'un `package-lock.json` : il fige les versions exactes
retenues. On le versionne dans Git ; le dossier `charts/*.tgz`, lui, est en général ignoré et
reconstruit avec `helm dependency build` (c'est le cas dans `~/helm-solutions`).

💡 `update` et `build` mettent d'abord à jour **tous** vos dépôts Helm (`helm repo update`), ce qui
peut être long. Avec des dépendances locales uniquement, ajoutez `--skip-refresh`.

</details>

🔎 **Attention** - `charts/postgres-0.1.0.tgz` est une **copie** du chart `postgres` au moment du
`dependency update`. Si vous modifiez ensuite un template de `postgres/`, Countvisit ne le voit
pas : relancez `helm dependency update countvisit` après chaque modification du sous-chart. En
pratique, on change aussi la `version` du sous-chart à chaque modification publiée.

---

## Partie 4 : Les valeurs entre parent et sous-chart

**4.1 - Passer des valeurs au sous-chart**

Les valeurs d'un sous-chart se règlent depuis le parent, sous une clé qui porte **le nom du
sous-chart**. Remplacez l'ancien bloc `postgres:` de `countvisit/values.yaml` par :

```yaml
# Partagées avec le sous-chart postgres
global:
  database:
    name: countvisit
    user: postgres

# Base embarquée : sous-chart "postgres" (voir Chart.yaml, dependencies)
# Tout ce qui est sous cette clé est transmis au sous-chart.
postgres:
  enabled: true
  password: ""
  existingSecret: ""
  initialCount: 0
  storage: 1Gi

# Base externe : utilisée quand postgres.enabled=false
externalDatabase:
  host: ""
  port: 5432
  existingSecret: ""             # Secret existant, clés "username" et "password"
```

Rendez le chart avec `--set postgres.storage=5Gi`. Quelle taille demande le StatefulSet ? Quel nom
de base reçoit `POSTGRES_DB`, alors que le chart `postgres` a `postgres` comme valeur par défaut ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab08
helm template countvisit countvisit --set postgres.storage=5Gi \
  --show-only charts/postgres/templates/statefulset.yaml | grep -E "storage:|POSTGRES_DB" -A1
```

```text
        - name: POSTGRES_DB
          value: "countvisit"
--
          storage: 5Gi
```

* `postgres.storage` dans le parent devient `storage` dans le sous-chart : tout ce qui est sous la
  clé `postgres` est transmis au chart du même nom, et **remplace** ses valeurs par défaut.
* `global.database.name` vaut `countvisit` : les valeurs `global` du parent sont recopiées dans
  **chaque** sous-chart, sous `.Values.global`, et l'emportent sur celles du sous-chart.

La clé `enabled`, elle, est lue par Helm (la `condition` du `Chart.yaml`) : elle n'est utilisée par
aucun template.

</details>

**4.2 - Qui voit quoi ?**

Ajoutez temporairement cette ligne à la fin de `postgres/templates/initdb-configmap.yaml`, puis
mettez à jour la dépendance et rendez ce fichier :

```yaml
  debug: {{ .Values.webapp | default "rien" | quote }}
```

Faites la même expérience dans l'autre sens : dans `countvisit/templates/configmap.yaml`, affichez
`{{ .Values.postgres.image | quote }}`. Qu'en concluez-vous ? Retirez ensuite les deux lignes et
refaites un `helm dependency update`.

<details><summary>Correction</summary>

```bash
helm dependency update countvisit --skip-refresh
helm template countvisit countvisit --show-only charts/postgres/templates/initdb-configmap.yaml | grep debug
#   debug: "rien"
helm template countvisit countvisit --show-only templates/configmap.yaml | grep debug
#   ... "public.ecr.aws/wizetraining/postgres:16-alpine"
```

La visibilité n'est **pas** symétrique :

| Depuis | Voit |
| --- | --- |
| le **parent** | toutes ses valeurs, y compris `.Values.postgres.*` **complétées** par les valeurs par défaut du sous-chart (Helm les fusionne) |
| le **sous-chart** | uniquement sa propre section (`postgres:` du parent, devenue `.Values`) et `.Values.global` |

Le sous-chart ne sait rien de `webapp`, ni du reste du parent. C'est ce qui le rend réutilisable :
il ne dépend que de ses propres valeurs.

D'où `global` : c'est le seul moyen de donner **une** valeur à la fois au parent et à tous ses
sous-charts. Le nom de la base et l'utilisateur doivent être identiques des deux côtés
(`POSTGRES_DB` pour la base, `PG_DB` pour l'application) : on les écrit une seule fois, dans
`global.database`.

</details>

**4.3 - L'application trouve sa base**

L'application doit maintenant connaître trois choses qui dépendent du mode choisi :

| | Base embarquée (`postgres.enabled=true`) | Base externe (`postgres.enabled=false`) |
| --- | --- | --- |
| hôte | `<release>-postgres` | `externalDatabase.host` (obligatoire) |
| port | `5432` | `externalDatabase.port` |
| Secret du mot de passe | `<release>-postgres` (ou `postgres.existingSecret`) | `externalDatabase.existingSecret` (obligatoire) |

Écrivez dans `countvisit/templates/_helpers.tpl` les helpers `countvisit.dbHost`,
`countvisit.dbPort` et `countvisit.secretName` (remplacez l'ancien), puis utilisez-les dans la
ConfigMap et le Deployment. Retirez du Deployment l'annotation `checksum/secret` : pourquoi
n'a-t-elle plus de sens ? Mettez enfin à jour `values.schema.json` si votre chart en a un.

<details><summary>Correction - les helpers</summary>

```yaml
{{/*
Connexion à la base : sous-chart postgres, ou base externe.
Le sous-chart nomme ses objets <release>-postgres.
*/}}
{{- define "countvisit.dbHost" -}}
{{- if .Values.postgres.enabled }}
{{- .Values.postgres.fullnameOverride | default (printf "%s-postgres" .Release.Name) | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- required "externalDatabase.host est obligatoire quand postgres.enabled=false" .Values.externalDatabase.host }}
{{- end }}
{{- end }}

{{- define "countvisit.dbPort" -}}
{{- if .Values.postgres.enabled }}5432{{ else }}{{ .Values.externalDatabase.port }}{{ end }}
{{- end }}

{{- define "countvisit.secretName" -}}
{{- if .Values.postgres.enabled }}
{{- .Values.postgres.existingSecret | default (include "countvisit.dbHost" .) }}
{{- else }}
{{- required "externalDatabase.existingSecret est obligatoire quand postgres.enabled=false" .Values.externalDatabase.existingSecret }}
{{- end }}
{{- end }}
```

</details>

<details><summary>Correction - ConfigMap et Deployment</summary>

```yaml
# templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "countvisit.fullname" . }}-config
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
data:
  PG_HOST: {{ include "countvisit.dbHost" . | quote }}
  PG_PORT: {{ include "countvisit.dbPort" . | quote }}
  PG_USER: {{ .Values.global.database.user | quote }}
  PG_DB: {{ .Values.global.database.name | quote }}
```

Dans `templates/webapp.yaml`, le volume du mot de passe utilise toujours
`{{ include "countvisit.secretName" . }}`, et la ligne suivante disparaît :

```yaml
        checksum/secret: {{ include (print $.Template.BasePath "/secret.yaml") . | sha256sum }}
```

`$.Template.BasePath` désigne le dossier `templates/` **du chart courant**. Le Secret est
maintenant produit par le sous-chart : `countvisit/templates/secret.yaml` n'existe plus, et
`include` échouerait. L'annotation `checksum/config` reste : la ConfigMap est toujours dans le
parent.

Dans `values.schema.json`, remplacez la description de `postgres` (les clés `user`, `password`,
`database` ont disparu) et ajoutez `externalDatabase` :

```json
    "postgres": {
      "type": "object",
      "properties": {
        "enabled": { "type": "boolean" },
        "storage": { "type": "string", "pattern": "^[0-9]+(Mi|Gi)$" },
        "initialCount": { "type": "integer", "minimum": 0 }
      }
    },
    "externalDatabase": {
      "type": "object",
      "properties": {
        "host": { "type": "string" },
        "port": { "type": "integer" },
        "existingSecret": { "type": "string" }
      }
    }
```

</details>

**4.4 - Le rendu complet**

Validez le chart (`helm lint`), puis rendez-le en n'affichant que les commentaires `# Source:`.
D'où vient chaque objet ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab08
helm dependency update countvisit --skip-refresh
helm lint countvisit
helm template countvisit countvisit -n countvisit | grep "^# Source"
```

```text
# Source: countvisit/charts/postgres/templates/secret.yaml
# Source: countvisit/charts/postgres/templates/initdb-configmap.yaml
# Source: countvisit/templates/configmap.yaml
# Source: countvisit/charts/postgres/templates/service.yaml
# Source: countvisit/templates/webapp.yaml
# Source: countvisit/templates/webapp.yaml
# Source: countvisit/charts/postgres/templates/statefulset.yaml
```

Les objets de la base viennent de `charts/postgres/`, ceux de l'application de `templates/`. Pour
Kubernetes, tout cela forme **une seule** release `countvisit`.

</details>

---

## Partie 5 : Déployer la nouvelle version

**5.1 - 🩺 Pourquoi pas un simple `helm upgrade` ?**

La release `countvisit` tourne avec le chart `0.4.0`. Prévisualisez d'abord la mise à jour vers
`0.5.0` avec `helm diff` (Lab 04), en conservant les valeurs déjà fournies :

```bash
cd ~/helm-labs/lab08
helm diff upgrade countvisit ./countvisit -n countvisit --reset-then-reuse-values \
  -f ../lab07/values-ingress.yaml | grep -E "has been (added|removed)|has changed"
```

Quels objets changent pour la base ? Lancez ensuite l'upgrade pour de bon (même commande, avec
`helm upgrade`). Que répond l'API Server ? Et même si l'upgrade passait, l'application
pourrait-elle se connecter à sa base ?

<details><summary>Réponse</summary>

```text
countvisit, countvisit-postgres, Service (v1) has changed:
countvisit, countvisit-postgres, StatefulSet (apps) has changed:
countvisit, countvisit-initdb, ConfigMap (v1) has been removed:
countvisit, countvisit-postgres, Secret (v1) has been added:
countvisit, countvisit-postgres-initdb, ConfigMap (v1) has been added:
...
```

```bash
helm upgrade countvisit ./countvisit -n countvisit --reset-then-reuse-values \
  -f ../lab07/values-ingress.yaml
```

```text
Error: UPGRADE FAILED: server-side apply failed for object countvisit/countvisit-postgres apps/v1,
Kind=StatefulSet: StatefulSet.apps "countvisit-postgres" is invalid: spec.selector: Invalid value:
{"matchLabels":{"app.kubernetes.io/instance":"countvisit","app.kubernetes.io/name":"postgres"}}:
field is immutable
```

Deux raisons empêchent la migration en place :

1. **Le selector du StatefulSet change.** Il valait `app.kubernetes.io/name: countvisit` +
   `component: postgres` ; il vaut maintenant `app.kubernetes.io/name: postgres`. Un selector est
   immuable (Lab 05).
2. **Le Secret change de nom** : `countvisit-db` devient `countvisit-postgres`. Le nouveau Secret
   serait créé avec un mot de passe **généré**, alors que la base existante (volume
   `data-countvisit-postgres-0`) a été initialisée avec l'ancien. L'application ne pourrait plus
   s'authentifier.

Deux remarques sur les commandes :

* `--reset-then-reuse-values`, et pas `--reuse-values` : ce dernier ignore les valeurs par défaut du
  **nouveau** chart. Le bloc `externalDatabase`, apparu en `0.5.0`, serait absent, et le rendu
  échouerait (`nil pointer evaluating interface {}.host`) ;
* `helm upgrade --dry-run=server` n'aurait pas détecté le problème : il valide le rendu et fait
  fonctionner `lookup`, mais n'essaie pas d'appliquer les objets. Seul le vrai `upgrade` se heurte
  au selector immuable, et laisse une révision `failed`.

Migrer une base de production demanderait une sauvegarde et une restauration (Lab 09). Ici, on
repart d'une base neuve.

</details>

**5.2 - Repartir de zéro**

Désinstallez la release, puis supprimez le namespace `countvisit` : que contenait-il encore après le
`helm uninstall` ? Réinstallez ensuite la release `countvisit` avec le chart `0.5.0`, exposée par
l'Ingress du Lab 07, avec un compteur qui démarre à `1000`. Si vous aviez activé HTTPS, recréez le
Secret TLS **avant** l'installation.

<details><summary>Correction</summary>

```bash
helm uninstall countvisit -n countvisit
# These resources were kept due to the resource policy:
# [Secret] countvisit-postgres

kubectl get secret,pvc -n countvisit
kubectl delete namespace countvisit
```

Après le `helm uninstall`, le namespace contient encore :

* les Secrets `countvisit-db` (chart 0.4.0) et `countvisit-postgres` (créé par l'upgrade raté de la
  question 5.1), tous deux marqués `helm.sh/resource-policy: keep` ;
* le Secret TLS `countvisit-tls`, créé à la main au Lab 07 ;
* le PVC `data-countvisit-postgres-0`, créé par le StatefulSet et jamais géré par Helm.

`helm uninstall` lit la **dernière** révision de la release, ici la révision en échec : c'est
pourquoi il annonce `countvisit-postgres`. Supprimer le namespace supprime tout ce qu'il contient.

```bash
cd ~/helm-labs/lab08
kubectl create namespace countvisit

# Seulement si vous avez fait la partie HTTPS du Lab 07 :
kubectl create secret tls countvisit-tls -n countvisit \
  --cert=../lab07/tls.crt --key=../lab07/tls.key

helm install countvisit ./countvisit -n countvisit \
  -f ../lab07/values-ingress.yaml \
  --set postgres.initialCount=1000 --wait
# avec HTTPS : ajoutez -f ../lab07/values-tls.yaml

helm list -n countvisit
kubectl get pods,svc,secret,pvc -n countvisit
```

```text
NAME         NAMESPACE   REVISION   STATUS     CHART              APP VERSION
countvisit   countvisit  1          deployed   countvisit-0.5.0   v1
```

Ouvrez `http://$HOST_APP` : le compteur affiche **1001**. La valeur `postgres.initialCount` a
traversé le parent pour arriver dans le `init.sql` du sous-chart.

`helm list` n'affiche qu'**une** release : le sous-chart n'a pas de release à lui. Le chart
`postgres` n'apparaît que dans les objets créés (`app.kubernetes.io/name: postgres`).

</details>

---

## Partie 6 : Brancher l'application sur une base externe

Une seconde équipe veut déployer sa propre instance de Countvisit, **sans** base : elle utilisera
celle de la release `countvisit`, comme elle utiliserait une base managée.

**6.1 - Une release sans sous-chart**

Installez une release `countvisit-ext` dans le **même** namespace :

* sans le sous-chart `postgres` ;
* branchée sur l'hôte `countvisit-postgres` et sur le Secret `countvisit-postgres` ;
* exposée en `NodePort` (pas d'Ingress, pour ne pas entrer en conflit avec l'hôte de `countvisit`).

Essayez d'abord en oubliant l'hôte. Que se passe-t-il ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab08
helm install countvisit-ext ./countvisit -n countvisit --set postgres.enabled=false
```

```text
Error: INSTALLATION FAILED: execution error at (countvisit/templates/webapp.yaml:25:28):
externalDatabase.host est obligatoire quand postgres.enabled=false
```

`required` arrête le rendu avant que quoi que ce soit n'arrive au cluster.

```bash
helm install countvisit-ext ./countvisit -n countvisit \
  --set postgres.enabled=false \
  --set externalDatabase.host=countvisit-postgres \
  --set externalDatabase.existingSecret=countvisit-postgres \
  --wait

helm get manifest countvisit-ext -n countvisit | grep "^kind"
```

```text
kind: ConfigMap
kind: Service
kind: Deployment
```

Avec `postgres.enabled=false`, aucun objet du sous-chart n'est produit : ni StatefulSet, ni
Secret, ni volume. Le Secret `countvisit-postgres` doit exister **dans le même namespace** : un Pod
ne peut monter qu'un Secret de son propre namespace. Pour une base dans un autre namespace, on
recopierait le Secret, et l'hôte deviendrait `countvisit-postgres.<namespace>.svc`.

</details>

**6.2 - Un compteur partagé**

Ouvrez l'application `countvisit-ext` (les notes de la release donnent la commande) et rechargez la
page. Ouvrez aussi `http://$HOST_APP`. Que constatez-vous ?

<details><summary>Correction</summary>

```bash
helm get notes countvisit-ext -n countvisit
NODE_PORT=$(kubectl get svc countvisit-ext-webapp -n countvisit -o jsonpath='{.spec.ports[0].nodePort}')
echo http://$NODE_IP:$NODE_PORT
```

Les deux applications incrémentent **le même** compteur : elles partagent la table `hits` de la
même base. Le chart est le même ; seules les valeurs ont décidé si la base était embarquée ou
externe.

</details>

🧹 **Nettoyage** : supprimez la seconde release, et gardez `countvisit`.

```bash
helm uninstall countvisit-ext -n countvisit
```

---

## ✅ État attendu en fin de lab

* `~/helm-labs/lab08` contient deux charts voisins : `countvisit` (0.5.0) et `postgres` (0.1.0),
  et `countvisit/charts/postgres-0.1.0.tgz` ;
* la release `countvisit` (chart `countvisit-0.5.0`) tourne dans le namespace `countvisit`, avec les
  objets `countvisit-postgres` (StatefulSet, Service, Secret) issus du sous-chart ;
* `http://$HOST_APP` affiche Countvisit, compteur parti de 1000 ;
* la release `countvisit-ext` a été supprimée.

---

## Points clés

* `dependencies` dans `Chart.yaml` : `name`, `version`, `repository` (`file://`, `https://`,
  `oci://`), `condition` pour activer ou non un sous-chart.
* `helm dependency update` résout et télécharge dans `charts/` et réécrit `Chart.lock` ;
  `helm dependency build` reconstruit à partir du `Chart.lock`. Le `.tgz` est une copie : à refaire
  après chaque modification du sous-chart.
* Les valeurs d'un sous-chart se règlent sous la clé qui porte son nom. Le sous-chart ne voit que
  cette section et `global` ; `global` sert à partager une valeur entre parent et sous-charts.
* Un sous-chart ne crée pas de release à lui : tout appartient à la release du parent.
* Un bon sous-chart est autonome (installable seul) et nomme ses objets de façon prévisible.
* Changer le selector d'un StatefulSet ou le nom du Secret d'une base n'est pas une simple mise à
  jour : c'est une migration.
* Pour partager des **helpers** sans déployer d'objets, Helm propose les **library charts**
  (`type: library` dans `Chart.yaml`) : un chart qui ne contient que des `define`, utilisé comme
  dépendance par d'autres charts.

---

## Solution

```bash
ls ~/helm-solutions/lab08/
# countvisit/  postgres/
cd ~/helm-solutions/lab08 && helm dependency build countvisit --skip-refresh
```

Le dossier `charts/` n'est pas versionné : reconstruisez-le avec `helm dependency build` avant
d'utiliser la solution.
