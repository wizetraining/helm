# LAB 05 - Templates avancés

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~70 min**
> **Prérequis :** Lab 04 terminé : la release `countvisit` tourne dans le namespace `countvisit`
> (chart du Lab 03, mot de passe `Countvisit-2026`, NodePort `30080`), et votre chart se trouve dans
> `~/helm-labs/lab04/countvisit`.

Le chart du Lab 03 fonctionne, mais il a été écrit vite :

* `{{ .Release.Name }}-...` est recopié partout, à la main ;
* les labels (`app`, `component`) sont maison, et aucun outil ne les reconnaît ;
* toutes les valeurs sont obligatoires, et rien n'est prévu pour ajouter des ressources CPU/mémoire
  ou une variable d'environnement sans modifier les templates ;
* le mot de passe de la base a une valeur par défaut, écrite en clair dans `values.yaml`.

Dans ce lab, vous reprenez le chart avec les outils du langage de template : fonctions nommées,
conditions, boucles, variables et fonctions utilitaires. Presque tout se vérifie **sans cluster**, avec
`helm template`. À la fin, vous mettez à jour la release, et vous tombez sur une règle de Kubernetes
que tout auteur de chart doit connaître.

## Objectifs

1. Centraliser les noms et les labels dans `_helpers.tpl` avec `define` et `include`.
2. Adopter les labels standards `app.kubernetes.io/*`.
3. Maîtriser le contrôle de flux : `if`, `with`, `range`, et la gestion des espaces.
4. Comprendre le contexte `.` et l'utilité de `$` et des variables.
5. Utiliser les fonctions courantes : `default`, `required`, `quote`, `toYaml`, `printf`.
6. Comprendre pourquoi un selector ne doit jamais changer.

**Documentation utile :** [Guide des templates](https://helm.sh/docs/chart_template_guide/getting_started/) · [Named templates](https://helm.sh/docs/chart_template_guide/named_templates/) · [Contrôle de flux](https://helm.sh/docs/chart_template_guide/control_structures/) · [Variables](https://helm.sh/docs/chart_template_guide/variables/) · [Liste des fonctions](https://helm.sh/docs/chart_template_guide/function_list/) · [Labels recommandés](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/) · [Bonnes pratiques : labels](https://helm.sh/docs/chart_best_practices/labels/)

---

## Préparation

Travaillez sur une copie du chart :

```bash
mkdir -p ~/helm-labs/lab05 && cd ~/helm-labs/lab05
cp -R ~/helm-labs/lab04/countvisit .
# si votre chart du Lab 04 pose problème : cp -R ~/helm-solutions/lab03/countvisit .
```

💡 **La boucle de travail de ce lab** : on modifie un template, on fait le rendu, on recommence.

```bash
helm template countvisit ./countvisit                                   # tout le chart
helm template countvisit ./countvisit --show-only templates/webapp.yaml # un seul fichier
helm lint ./countvisit                                                  # vérifications de base
```

`helm template` n'a besoin d'aucun cluster : il est rapide et sans risque.

---

## Partie 1 : Les named templates

**1.1 - Le constat**

Comptez combien de fois `.Release.Name` apparaît dans les templates du chart. Que faudrait-il
modifier si l'on voulait changer la règle de nommage des objets, par exemple pour ajouter le nom du
chart ?

<details><summary>Réponse</summary>

```bash
grep -c "Release.Name" countvisit/templates/*.yaml
```

```text
countvisit/templates/configmap.yaml:3
countvisit/templates/postgres.yaml:11
countvisit/templates/secret.yaml:2
countvisit/templates/webapp.yaml:9
```

25 occurrences, dans 4 fichiers. Changer la règle de nommage, c'est 25 modifications, avec le risque
d'en oublier une : un Service qui ne trouve plus ses Pods, un Pod qui cherche un Secret qui n'existe
pas. On a recréé, à l'intérieur du chart, le problème de duplication du Lab 01.

</details>

**1.2 - Un fichier de fonctions**

Créez le fichier `templates/_helpers.tpl` avec deux fonctions :

* `countvisit.name` : le nom du chart, ou `.Values.nameOverride` s'il est renseigné ;
* `countvisit.fullname` : le préfixe de tous les objets. Règle : `<release>-<chart>`, sauf si le nom
  de la release contient déjà le nom du chart, auquel cas on garde le nom de la release seul.
  `.Values.fullnameOverride`, s'il est renseigné, remplace tout. Le résultat est tronqué à 63
  caractères.

Ajoutez `nameOverride: ""` et `fullnameOverride: ""` en tête de `values.yaml`. Utilisez ensuite
`countvisit.fullname` pour le nom du ConfigMap, et faites le rendu avec les releases `prod`,
`countvisit` et `countvisit-staging`. Quel nom obtenez-vous dans chaque cas ?

<details><summary>Correction</summary>

```go
{{/*
Nom court de l'application : le nom du chart, sauf si nameOverride est défini.
*/}}
{{- define "countvisit.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Nom complet, préfixe de tous les objets.
Si le nom de la release contient déjà le nom du chart, on ne le répète pas :
  release "prod"       -> prod-countvisit
  release "countvisit" -> countvisit
*/}}
{{- define "countvisit.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}
```

```yaml
# templates/configmap.yaml
metadata:
  name: {{ include "countvisit.fullname" . }}-config
```

```bash
for r in prod countvisit countvisit-staging; do
  helm template $r ./countvisit --show-only templates/configmap.yaml | grep "^  name:"
done
```

```text
  name: prod-countvisit-config
  name: countvisit-config
  name: countvisit-staging-config
```

Quelques points sur la syntaxe :

* un fichier dont le nom commence par `_` n'est **pas** rendu comme un manifeste : Helm le lit
  seulement pour ses définitions ;
* `define "nom"` ... `end` déclare une fonction ; `{{/* ... */}}` est un commentaire, absent du rendu ;
* les noms de fonctions sont **globaux** à tout le chart (et à ses sous-charts, Lab 08) : on les
  préfixe toujours par le nom du chart ;
* `trunc 63` existe parce que beaucoup de noms Kubernetes sont limités à 63 caractères (labels,
  Services). `trimSuffix "-"` évite un nom qui se terminerait par un tiret après la coupe.

C'est exactement la logique que `helm create` génère : vous la retrouverez dans la plupart des charts
publics.

</details>

**1.3 - `include`, `template` et le point**

Deux essais rapides, à annuler ensuite :

1. dans `configmap.yaml`, remplacez `{{ include "countvisit.fullname" . }}` par
   `{{ include "countvisit.fullname" }}` (sans le point) ;
2. remettez le point, puis remplacez `include` par `template`, en gardant un filtre derrière :
   `{{ template "countvisit.fullname" . | upper }}`.

Que se passe-t-il à chaque fois ? À quoi sert le `.` passé à la fonction ?

<details><summary>Correction</summary>

```text
# essai 1
Error: countvisit/templates/configmap.yaml:4:11
  executing "countvisit/templates/configmap.yaml" at <include>:
    wrong number of args for include: want 2 got 1

# essai 2
Error: countvisit/templates/configmap.yaml:4:46
  executing "countvisit/templates/configmap.yaml" at <upper>:
    wrong type for value; expected string; got common.Values
```

* Une fonction nommée ne voit **que ce qu'on lui passe**. Le `.` est le contexte complet du rendu
  (`.Values`, `.Release`, `.Chart`...). Sans lui, la fonction n'a rien à lire.
* `template` insère le résultat directement dans la sortie : on ne peut pas le passer à un filtre.
  Dans l'essai 2, Go comprend même `. | upper` comme l'argument de `template`, d'où ce message peu
  clair. `include` **renvoie** le texte : on peut l'enchaîner avec `| nindent 4`, `| quote`,
  `| upper`... Dans un chart, on utilise toujours `include`.

Remettez `{{ include "countvisit.fullname" . }}` avant de continuer.

</details>

**1.4 - Les labels standards**

Kubernetes recommande un jeu de labels communs, que comprennent Headlamp, Argo CD ou les outils de
supervision. Ajoutez à `_helpers.tpl` :

* `countvisit.selectorLabels` : `app.kubernetes.io/name` et `app.kubernetes.io/instance` ;
* `countvisit.labels` : les labels de sélection, plus `helm.sh/chart` (`<chart>-<version>`),
  `app.kubernetes.io/version` (l'`appVersion`) et `app.kubernetes.io/managed-by` (`.Release.Service`).

Pourquoi deux fonctions, et pas une seule ? Un collègue propose d'ajouter un label
`deploy-date: {{ now | htmlDate }}` pour savoir quand l'application a été déployée : qu'en pensez-vous ?

<details><summary>Correction</summary>

```go
{{/*
Labels communs, posés sur tous les objets.
*/}}
{{- define "countvisit.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 }}
{{ include "countvisit.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Labels de sélection : stables d'une version à l'autre (un selector est immuable).
*/}}
{{- define "countvisit.selectorLabels" -}}
app.kubernetes.io/name: {{ include "countvisit.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

| Label | Valeur pour la release `countvisit` |
| --- | --- |
| `app.kubernetes.io/name` | `countvisit` : l'application |
| `app.kubernetes.io/instance` | `countvisit` : la release, ce qui distingue deux installations |
| `app.kubernetes.io/version` | `"v1"` : la version de l'application |
| `app.kubernetes.io/component` | `webapp` ou `postgres` : ajouté objet par objet |
| `app.kubernetes.io/managed-by` | `Helm` |
| `helm.sh/chart` | `countvisit-0.2.0` : le chart qui a produit l'objet |

**Deux fonctions**, parce que les labels ne servent pas tous à la même chose. Les labels de
**sélection** relient un Service ou un Deployment à ses Pods. Ils sont écrits dans `spec.selector`,
qui est **immuable** sur un Deployment ou un StatefulSet : ils doivent rester identiques d'une version
du chart à l'autre. Les autres labels (version, chart) changent à chaque montée de version : ils
décrivent l'objet, ils ne le sélectionnent pas.

🔎 **Attention** - pas de date dans les labels, ni dans aucun template :

* `now` donne un rendu différent à chaque exécution : `helm template` n'est plus reproductible, et un
  outil GitOps (Lab 11) verrait une différence permanente ;
* posé sur le template de Pod, le label change à chaque `helm upgrade`, ce qui redémarre tous les Pods
  même quand rien n'a changé ;
* dans un selector, il rendrait la mise à jour impossible (Partie 5).

La date de déploiement existe déjà : `helm history` l'affiche pour chaque révision.

</details>

**1.5 - Appliquer les fonctions partout**

Reprenez les quatre templates :

* les noms d'objets deviennent `<fullname>-db` (Secret), `<fullname>-config` (ConfigMap),
  `<fullname>-postgres` et `<fullname>-webapp`. Mettez à jour **toutes** les références (Secret,
  ConfigMap, `PG_HOST`, `serviceName`) ;
* chaque objet porte `countvisit.labels`, plus `app.kubernetes.io/component` ;
* chaque selector (Service, Deployment, StatefulSet) utilise `countvisit.selectorLabels`, plus
  `app.kubernetes.io/component`.

Dans les fichiers qui contiennent plusieurs objets, calculez le nom complet une seule fois, dans une
variable `$fullname`, en tête de fichier. Vérifiez le rendu : plus aucun label `app:` ne doit rester.

<details><summary>Correction - templates/postgres.yaml</summary>

```yaml
{{- $fullname := include "countvisit.fullname" . -}}
apiVersion: v1
kind: Service
metadata:
  name: {{ $fullname }}-postgres
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
    app.kubernetes.io/component: postgres
spec:
  clusterIP: None
  selector:
    {{- include "countvisit.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: postgres
  ports:
  - name: postgres
    port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ $fullname }}-postgres
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
    app.kubernetes.io/component: postgres
spec:
  serviceName: {{ $fullname }}-postgres
  replicas: 1
  selector:
    matchLabels:
      {{- include "countvisit.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: postgres
  template:
    metadata:
      labels:
        {{- include "countvisit.labels" . | nindent 8 }}
        app.kubernetes.io/component: postgres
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
              name: {{ $fullname }}-db
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ $fullname }}-db
              key: password
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: {{ $fullname }}-config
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

</details>

<details><summary>Correction - templates/secret.yaml et templates/configmap.yaml</summary>

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "countvisit.fullname" . }}-db
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
type: Opaque
data:
  username: {{ .Values.postgres.user | b64enc | quote }}
  password: {{ .Values.postgres.password | b64enc | quote }}
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "countvisit.fullname" . }}-config
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
data:
  PG_HOST: {{ include "countvisit.fullname" . }}-postgres
  PG_PORT: "5432"
  PG_USER: {{ .Values.postgres.user | quote }}
  PG_DB: {{ .Values.postgres.database | quote }}
```

`webapp.yaml` suit le même modèle (le fichier complet est donné à la fin de la Partie 2).
Vérification :

```bash
helm template countvisit ./countvisit | grep -E "^  name:|  app:"
```

Les noms attendus sont `countvisit-db`, `countvisit-config`, `countvisit-postgres` et
`countvisit-webapp`, et `grep "  app:"` ne doit plus rien trouver.

</details>

---

## Partie 2 : Le contrôle de flux

**2.1 - Les espaces, première source d'erreurs**

Dans `configmap.yaml`, remplacez la ligne des labels par
`{{ include "countvisit.labels" . | indent 4 }}` (sans tiret, et `indent` au lieu de `nindent`), puis
faites le rendu. Ajoutez `--debug` pour voir le YAML produit. Corrigez, puis essayez
`{{ include "countvisit.labels" . | nindent 4 }}`, toujours sans tiret. Que change le tiret ?

<details><summary>Correction</summary>

```text
Error: YAML parse error on countvisit/templates/configmap.yaml: error converting YAML to JSON: yaml: line 6: did not find expected key
```

```bash
helm template countvisit ./countvisit --show-only templates/configmap.yaml --debug
```

```yaml
  labels:
        helm.sh/chart: countvisit-0.2.0       # 4 espaces de la ligne + 4 ajoutés par indent
    app.kubernetes.io/name: countvisit
```

`indent 4` décale **chaque** ligne de 4 espaces, y compris la première, qui était déjà précédée des 4
espaces écrits dans le fichier. `nindent 4` commence par un retour à la ligne : on l'écrit donc juste
après `{{-`, qui supprime les espaces et le retour à la ligne **avant** la balise.

Sans le tiret, avec `nindent`, le rendu reste valide mais laisse une ligne vide de 4 espaces sous
`labels:`. Les deux formes à retenir :

| Écriture | Effet |
| --- | --- |
| `{{- ...` | supprime les espaces et retours à la ligne **avant** la balise |
| `... -}}` | supprime les espaces et retours à la ligne **après** la balise |
| `{{- include "x" . \| nindent N }}` | la forme standard pour insérer un bloc à N espaces |

`--debug` affiche le YAML produit même quand il est invalide : c'est le premier réflexe face à une
`YAML parse error`.

</details>

**2.2 - Un nodePort seulement quand il a un sens**

Dans `values.yaml`, passez `webapp.service.nodePort` à `""` (vide = port choisi par Kubernetes).
Dans le Service de `webapp.yaml`, n'écrivez le champ `nodePort` que si le type est `NodePort` **et**
qu'une valeur est fournie. Vérifiez le rendu avec `--set webapp.service.type=ClusterIP`, puis avec
`--set webapp.service.nodePort=30080`.

<details><summary>Correction</summary>

```yaml
  ports:
  - name: http
    port: {{ .Values.webapp.service.port }}
    targetPort: http
    {{- if and (eq .Values.webapp.service.type "NodePort") .Values.webapp.service.nodePort }}
    nodePort: {{ .Values.webapp.service.nodePort }}
    {{- end }}
```

* `eq a b` compare deux valeurs ; `and` et `or` combinent des conditions ; tout est en notation
  préfixe : `and (eq ...) ...`.
* Une chaîne vide, `0`, `false`, une liste ou une map vides sont considérés comme **faux** : c'est
  pour cela que `nodePort: ""` suffit à désactiver le champ.

Avec un Service `ClusterIP`, un `nodePort` serait refusé par Kubernetes. Ici, la valeur est
simplement ignorée. Au Lab 06, vous ferez échouer le rendu avec un message clair.

</details>

**2.3 - Des ressources optionnelles**

Ajoutez `resources: {}` sous `webapp` et sous `postgres` dans `values.yaml`, avec un exemple en
commentaire. Dans les conteneurs, n'écrivez un bloc `resources:` que si la map n'est pas vide, en
recopiant son contenu tel quel. Testez avec et sans `--set webapp.resources.requests.cpu=50m`.

<details><summary>Correction</summary>

```yaml
# values.yaml
webapp:
  ...
  resources: {}
  # resources:
  #   requests:
  #     cpu: 50m
  #     memory: 64Mi
  #   limits:
  #     memory: 128Mi
```

```yaml
# templates/webapp.yaml, dans le conteneur
        {{- with .Values.webapp.resources }}
        resources:
          {{- toYaml . | nindent 10 }}
        {{- end }}
```

```bash
helm template countvisit ./countvisit --show-only templates/webapp.yaml \
  --set webapp.resources.requests.cpu=50m | grep -A3 "resources:"
```

```text
        resources:
          requests:
            cpu: 50m
```

`with` fait deux choses : il teste la valeur (une map vide est fausse, le bloc disparaît), et il
fait pointer `.` sur cette valeur à l'intérieur du bloc. `toYaml .` recopie alors la structure telle
qu'elle est écrite dans les valeurs : le chart n'a pas besoin de connaître toutes les options
possibles de `resources`.

Faites de même pour `postgres.resources` dans `postgres.yaml`.

</details>

**2.4 - Des variables d'environnement en plus**

Ajoutez `extraEnv: []` sous `webapp` dans `values.yaml`. Chaque élément de la liste a un `name` et une
`value`. Ajoutez-les au conteneur, en plus du `envFrom` existant. Testez avec :

```bash
helm template countvisit ./countvisit --show-only templates/webapp.yaml \
  --set 'webapp.extraEnv[0].name=LOG_LEVEL' --set 'webapp.extraEnv[0].value=debug'
```

<details><summary>Correction</summary>

```yaml
        envFrom:
        - configMapRef:
            name: {{ $fullname }}-config
        {{- with .Values.webapp.extraEnv }}
        env:
        {{- range . }}
        - name: {{ .name }}
          value: {{ .value | quote }}
        {{- end }}
        {{- end }}
```

```text
        env:
        - name: LOG_LEVEL
          value: "debug"
```

`range` parcourt la liste ; à chaque tour, `.` désigne l'élément courant. `quote` est indispensable
sur `value` : une variable d'environnement est toujours une chaîne, et `value: 8080` ou `value: true`
serait refusé par Kubernetes.

💡 Avec plusieurs éléments, un fichier de valeurs est plus lisible que des `--set` :

```yaml
webapp:
  extraEnv:
    - name: LOG_LEVEL
      value: debug
    - name: TZ
      value: Europe/Paris
```

</details>

**2.5 - 🔎 Le point change de sens**

Dans la boucle `range` de la question précédente, ajoutez en fin de ligne `value` un commentaire
`# {{ .Release.Name }}`, puis faites le rendu avec un élément dans `extraEnv`. Que se passe-t-il ?
Comment accéder au nom de la release depuis l'intérieur de la boucle ?

<details><summary>Correction</summary>

```text
Error: countvisit/templates/webapp.yaml:35:53
  executing "countvisit/templates/webapp.yaml" at <.Release.Name>:
    nil pointer evaluating interface {}.Name
```

*(Les numéros de ligne et de colonne dépendent de votre fichier.)*

Dans `range` (comme dans `with`), `.` est l'élément courant : `{name: LOG_LEVEL, value: debug}`. Cet
élément n'a pas de champ `Release`. Deux solutions :

* `$` désigne toujours le contexte racine : `{{ $.Release.Name }}` ;
* une variable calculée **avant** la boucle reste visible dedans : c'est le rôle de `$fullname`, en
  tête de `webapp.yaml` et de `postgres.yaml`.

```yaml
{{- $fullname := include "countvisit.fullname" . -}}
```

Retirez le commentaire avant de continuer.

</details>

**2.6 - Des sondes désactivables**

Ajoutez `webapp.probes.enabled: true` dans `values.yaml`, et entourez les deux sondes du conteneur
d'une condition. Dans quel cas désactiverait-on les sondes ?

<details><summary>Correction</summary>

```yaml
        {{- if .Values.webapp.probes.enabled }}
        readinessProbe:
          httpGet:
            path: /readyz
            port: http
        livenessProbe:
          httpGet:
            path: /healthz
            port: http
        {{- end }}
```

Pour déboguer : une sonde de vie trop stricte redémarre le conteneur en boucle, et empêche d'aller
voir ce qui se passe dedans. On la coupe le temps de l'enquête, avec un simple
`--set webapp.probes.enabled=false`, sans toucher au chart.

</details>

<details><summary>Le fichier templates/webapp.yaml à la fin de la Partie 2</summary>

Le Deployment et le Service, avec les labels de la Partie 1 et les blocs de la Partie 2. L'image
utilise la fonction `countvisit.image`, écrite à la question 3.1.

```yaml
{{- $fullname := include "countvisit.fullname" . -}}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ $fullname }}-webapp
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
    app.kubernetes.io/component: webapp
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "countvisit.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: webapp
  template:
    metadata:
      labels:
        {{- include "countvisit.labels" . | nindent 8 }}
        app.kubernetes.io/component: webapp
    spec:
      containers:
      - name: webapp
        image: {{ include "countvisit.image" . | quote }}
        imagePullPolicy: {{ .Values.webapp.image.pullPolicy }}
        ports:
        - name: http
          containerPort: 5000
        envFrom:
        - configMapRef:
            name: {{ $fullname }}-config
        {{- with .Values.webapp.extraEnv }}
        env:
        {{- range . }}
        - name: {{ .name }}
          value: {{ .value | quote }}
        {{- end }}
        {{- end }}
        {{- if .Values.webapp.probes.enabled }}
        readinessProbe:
          httpGet:
            path: /readyz
            port: http
        livenessProbe:
          httpGet:
            path: /healthz
            port: http
        {{- end }}
        {{- with .Values.webapp.resources }}
        resources:
          {{- toYaml . | nindent 10 }}
        {{- end }}
        volumeMounts:
        - name: pg-password
          mountPath: /etc/app/secrets
          readOnly: true
      volumes:
      - name: pg-password
        secret:
          secretName: {{ $fullname }}-db
          items:
          - key: password
            path: pg_password
---
apiVersion: v1
kind: Service
metadata:
  name: {{ $fullname }}-webapp
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
    app.kubernetes.io/component: webapp
spec:
  type: {{ .Values.webapp.service.type }}
  selector:
    {{- include "countvisit.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: webapp
  ports:
  - name: http
    port: {{ .Values.webapp.service.port }}
    targetPort: http
    {{- if and (eq .Values.webapp.service.type "NodePort") .Values.webapp.service.nodePort }}
    nodePort: {{ .Values.webapp.service.nodePort }}
    {{- end }}
```

</details>

---

## Partie 3 : Les fonctions

**3.1 - Un tag par défaut**

Dans `values.yaml`, videz `webapp.image.tag` et ajoutez `webapp.image.pullPolicy: IfNotPresent`.
Créez dans `_helpers.tpl` une fonction `countvisit.image` qui renvoie `<repository>:<tag>`, le tag
valant `.Chart.AppVersion` quand il est vide. Utilisez-la dans le Deployment. Vérifiez le rendu avec
et sans `--set webapp.image.tag=v2`.

<details><summary>Correction</summary>

```go
{{/*
Image de l'application : le tag par défaut est l'appVersion du chart.
*/}}
{{- define "countvisit.image" -}}
{{- printf "%s:%s" .Values.webapp.image.repository (.Values.webapp.image.tag | default .Chart.AppVersion) }}
{{- end }}
```

```yaml
      containers:
      - name: webapp
        image: {{ include "countvisit.image" . | quote }}
        imagePullPolicy: {{ .Values.webapp.image.pullPolicy }}
```

```bash
helm template countvisit ./countvisit | grep "image:"
#  image: "public.ecr.aws/wizetraining/webapp-count-secure:v1"     <- appVersion de Chart.yaml
helm template countvisit ./countvisit --set webapp.image.tag=v2 | grep "image:"
#  image: "public.ecr.aws/wizetraining/webapp-count-secure:v2"
```

`default` renvoie sa première valeur si la seconde est vide : `x | default y` se lit « x, ou y à
défaut ». La version de l'application est désormais portée par `appVersion` dans `Chart.yaml` :
publier une nouvelle version de l'application revient à publier une nouvelle version du chart.

</details>

**3.2 - Un mot de passe obligatoire**

Videz `postgres.password` dans `values.yaml`. Dans `secret.yaml`, faites échouer le rendu, avec un
message qui explique quoi faire, si aucun mot de passe n'est fourni. Pourquoi est-ce préférable à un
mot de passe par défaut ?

<details><summary>Correction</summary>

```yaml
  password: {{ required "postgres.password est obligatoire (--set postgres.password=...)" .Values.postgres.password | b64enc | quote }}
```

```bash
helm template countvisit ./countvisit
```

```text
Error: execution error at (countvisit/templates/secret.yaml:10:15): postgres.password est obligatoire (--set postgres.password=...)
```

Un mot de passe par défaut, écrit dans un chart publié, est connu de tout le monde : il finit
toujours en production. Avec `required`, l'installation échoue tant que quelqu'un n'a pas fait le
choix explicitement.

Désormais, les commandes de rendu de ce lab prennent `--set postgres.password=Countvisit-2026`.
Au Lab 06, vous irez plus loin : un mot de passe généré, puis conservé d'une mise à jour à l'autre.

</details>

**3.3 - La boîte à outils**

Sans regarder la correction, devinez le rendu de chacune de ces expressions, puis vérifiez-les en les
plaçant temporairement dans un commentaire du ConfigMap (`# {{ ... }}`) :

1. `{{ "countvisit" | upper | quote }}`
2. `{{ printf "%s-%d" "pod" 3 }}`
3. `{{ "Countvisit-2026" | b64enc }}`
4. `{{ .Values.replicaCount | default 1 }}`
5. `{{ list "a" "b" | join "," }}`

Enfin, que se passerait-il si l'on écrivait `PG_PORT: 5432`, sans guillemets, dans le ConfigMap ?

<details><summary>Correction</summary>

| Expression | Rendu |
| --- | --- |
| `"countvisit" \| upper \| quote` | `"COUNTVISIT"` |
| `printf "%s-%d" "pod" 3` | `pod-3` |
| `"Countvisit-2026" \| b64enc` | `Q291bnR2aXNpdC0yMDI2` |
| `.Values.replicaCount \| default 1` | `2` (la valeur existe) |
| `list "a" "b" \| join ","` | `a,b` |

Les fonctions viennent de Go et de la bibliothèque **Sprig** : chaînes, listes, maps, dates,
encodage, chiffrement... La [liste complète](https://helm.sh/docs/chart_template_guide/function_list/)
est à garder sous la main.

`PG_PORT: 5432` passe le rendu (`helm template` ne connaît pas le schéma des objets), mais l'API
Kubernetes refuse l'objet à l'installation : les valeurs d'un ConfigMap sont **toujours** des
chaînes. D'où la règle : `quote` sur toute valeur qui doit rester une chaîne.

Retirez vos commentaires de test.

</details>

**3.4 - La version du chart**

Le chart a changé de structure : passez `version` à `0.2.0` dans `Chart.yaml`. Gardez
`appVersion: "v1"`. Lancez `helm lint` avec un mot de passe.

<details><summary>Correction</summary>

```bash
sed -i.bak 's/^version: .*/version: 0.2.0/' countvisit/Chart.yaml && rm countvisit/Chart.yaml.bak
helm lint ./countvisit --set postgres.password=Countvisit-2026
```

```text
==> Linting ./countvisit
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

`version` change à chaque modification du chart ; `appVersion` ne change que si l'application
change. Les deux apparaissent dans les labels (`helm.sh/chart` et `app.kubernetes.io/version`).

</details>

---

## Partie 4 : Un NOTES.txt utile

**4.1 - Des instructions qui s'adaptent**

`templates/NOTES.txt` est rendu comme un template, puis affiché après `helm install` et
`helm upgrade` (et par `helm status`). Réécrivez-le pour qu'il donne la bonne façon d'accéder à
l'application selon le type de Service :

* `NodePort` : la commande qui récupère le port, puis l'URL `http://$NODE_IP:<port>` ;
* `LoadBalancer` : la commande qui affiche l'adresse externe ;
* sinon : un `kubectl port-forward`.

Vérifiez avec une installation simulée, sans rien créer :
`helm install demo ./countvisit -n lab05 --dry-run=client --set postgres.password=x`, en changeant
le type de Service.

<details><summary>Correction</summary>

```text
Countvisit {{ .Chart.AppVersion }} est installé : release {{ .Release.Name }}, namespace {{ .Release.Namespace }}.
{{- $fullname := include "countvisit.fullname" . }}
{{ if eq .Values.webapp.service.type "NodePort" }}
Adresse de l'application :
  export NODE_PORT=$(kubectl get svc {{ $fullname }}-webapp -n {{ .Release.Namespace }} -o jsonpath='{.spec.ports[0].nodePort}')
  echo http://$NODE_IP:$NODE_PORT
{{- else if eq .Values.webapp.service.type "LoadBalancer" }}
Adresse de l'application (l'IP peut mettre quelques secondes à apparaître) :
  kubectl get svc {{ $fullname }}-webapp -n {{ .Release.Namespace }}
{{- else }}
L'application n'est pas exposée hors du cluster. Pour la tester :
  kubectl port-forward svc/{{ $fullname }}-webapp -n {{ .Release.Namespace }} 8081:{{ .Values.webapp.service.port }}
{{- end }}

Suivre le démarrage :
  kubectl get pods -n {{ .Release.Namespace }} -l app.kubernetes.io/instance={{ .Release.Name }} -w
```

```bash
helm install demo ./countvisit -n lab05 --dry-run=client --set postgres.password=x | sed -n '/^NOTES:/,$p'
```

```text
NOTES:
Countvisit v1 est installé : release demo, namespace lab05.

Adresse de l'application :
  export NODE_PORT=$(kubectl get svc demo-countvisit-webapp -n lab05 -o jsonpath='{.spec.ports[0].nodePort}')
  echo http://$NODE_IP:$NODE_PORT

Suivre le démarrage :
  kubectl get pods -n lab05 -l app.kubernetes.io/instance=demo -w
```

Le NOTES.txt est la documentation que l'utilisateur lit vraiment : celle qui s'affiche juste après
l'installation. Il réutilise les mêmes fonctions que les templates, ici `countvisit.fullname`.

</details>

---

## Partie 5 : 🩺 Mettre à jour la release

**5.1 - Comparer avec la solution**

Comparez votre chart avec la solution, puis faites un dernier rendu complet.

<details><summary>Correction</summary>

```bash
diff -r ~/helm-solutions/lab05/countvisit ./countvisit
helm template countvisit ./countvisit --set postgres.password=Countvisit-2026 | grep -E "^kind:|^  name:"
```

Les différences de commentaires ou de mise en forme sont sans importance. Si le rendu diverge, copiez
le fichier concerné depuis la solution.

</details>

**5.2 - L'upgrade**

Mettez à jour la release `countvisit` avec ce nouveau chart, en gardant le même mot de passe et le
même NodePort :

```bash
helm upgrade countvisit ./countvisit -n countvisit \
  --set postgres.password=Countvisit-2026 --set webapp.service.nodePort=30080
```

Que se passe-t-il ? Dans quel état est la release (`helm history`) ? L'application répond-elle
encore sur `http://$NODE_IP:30080` ?

<details><summary>Correction</summary>

L'upgrade échoue :

```text
Error: UPGRADE FAILED: server-side apply failed for object countvisit/countvisit-webapp apps/v1,
Kind=Deployment: Deployment.apps "countvisit-webapp" is invalid: spec.selector: Invalid value:
{"matchLabels":{"app.kubernetes.io/component":"webapp","app.kubernetes.io/instance":"countvisit",
"app.kubernetes.io/name":"countvisit"}}: field is immutable && server-side apply failed for object
countvisit/countvisit-postgres apps/v1, Kind=StatefulSet: StatefulSet.apps "countvisit-postgres"
is invalid: spec.selector: ... field is immutable
```

Le Deployment et le StatefulSet sont refusés pour la même raison : `spec.selector` ...
`field is immutable`.

```bash
helm history countvisit -n countvisit       # la dernière révision est "failed"
kubectl get endpointslices -n countvisit -l kubernetes.io/service-name=countvisit-webapp
```

```text
NAME                      ADDRESSTYPE   PORTS     ENDPOINTS   AGE
countvisit-webapp-xvz82   IPv4          <unset>   <unset>     2m
```

L'application ne répond plus. Helm a appliqué les objets dans l'ordre : le Secret et le ConfigMap
(nouveaux noms), puis le Service, dont le selector est **modifiable**. Ce Service cherche maintenant
des Pods `app.kubernetes.io/...`, alors que les Pods en cours portent encore `app: countvisit` :
plus aucun endpoint. Le Deployment, lui, a été refusé. Une mise à jour à moitié appliquée, c'est le
pire des cas.

</details>

**5.3 - Pourquoi ?**

Pourquoi Kubernetes refuse-t-il de modifier le selector d'un Deployment ? Quelles sont les deux
façons de s'en sortir ?

<details><summary>Réponse</summary>

Le selector est le lien entre un Deployment et ses ReplicaSets et Pods. S'il changeait, le Deployment
perdrait la trace des Pods existants : ils resteraient orphelins pendant que de nouveaux Pods
seraient créés. Kubernetes interdit donc toute modification de `spec.selector` sur un Deployment, un
StatefulSet, un DaemonSet ou un Job.

Deux issues :

1. **garder l'ancien selector** dans le nouveau chart, et n'ajouter les nouveaux labels qu'en dehors
   du selector. C'est la bonne réponse pour une application en production ;
2. **supprimer et recréer** les objets concernés. Ça implique une interruption de service. Helm 4
   propose `--force-replace` (anciennement `--force`), qui supprime puis recrée les objets refusés.
   À éviter sur un StatefulSet sans savoir exactement ce qui se passe.

Leçon pour tout auteur de chart : **les labels de sélection se choisissent une fois pour toutes**,
à la première version du chart. C'est pour cela que `countvisit.selectorLabels` est une fonction à
part, qui ne contient ni version ni date.

</details>

**5.4 - Réinstaller sans perdre les données**

Ici, une interruption est acceptable. Désinstallez la release, puis regardez ce qui reste dans le
namespace. Supprimez d'éventuels restes de l'ancienne version (`countvisit-pg-secret`,
`countvisit-webapp-config`), mais **pas** le PVC. Réinstallez ensuite avec le **même** mot de passe
et le NodePort `30080`. Le compteur repart-il de zéro ?

<details><summary>Correction</summary>

```bash
helm uninstall countvisit -n countvisit
kubectl get all,cm,secret,pvc -n countvisit
```

```text
NAME                                              STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/data-countvisit-postgres-0   Bound    pvc-...    1Gi        RWO            longhorn
```

Selon l'endroit où l'upgrade s'est arrêté, l'ancien Secret et l'ancien ConfigMap peuvent subsister :
ils n'appartiennent plus à aucune révision que Helm connaît.

```bash
kubectl delete secret countvisit-pg-secret -n countvisit --ignore-not-found
kubectl delete cm countvisit-webapp-config -n countvisit --ignore-not-found

helm install countvisit ./countvisit -n countvisit \
  --set postgres.password=Countvisit-2026 --set webapp.service.nodePort=30080
kubectl get pods -n countvisit -w
```

Le PVC d'un StatefulSet est créé par Kubernetes à partir du `volumeClaimTemplates`, pas par Helm :
`helm uninstall` ne le supprime pas. Le nouveau StatefulSet s'appelle toujours `countvisit-postgres`
(`fullname` vaut `countvisit` pour la release `countvisit`) : son Pod `countvisit-postgres-0`
retrouve le PVC `data-countvisit-postgres-0`, et la base avec ses données.

Ouvrez `http://$NODE_IP:30080` : le compteur **continue** là où il s'était arrêté.

🔎 **Attention** - le mot de passe doit être le même que celui avec lequel la base a été créée.
PostgreSQL ne lit `POSTGRES_PASSWORD` qu'au premier démarrage, sur un dossier de données vide. Avec
un autre mot de passe, l'application afficherait « Echec de connexion à PostgreSQL ». C'est le point
de départ du Lab 06.

</details>

---

## ✅ État attendu en fin de lab

* `helm list -n countvisit` affiche la release `countvisit`, chart `countvisit-0.2.0`, `deployed` ;
* les objets s'appellent `countvisit-db`, `countvisit-config`, `countvisit-postgres`,
  `countvisit-webapp`, et portent les labels `app.kubernetes.io/*` ;
* l'application répond sur `http://$NODE_IP:30080`, et le compteur a conservé sa valeur ;
* votre chart est dans `~/helm-labs/lab05/countvisit`.

---

## Points clés

* `_helpers.tpl` centralise les noms et les labels ; `define` déclare, `include` appelle et peut être
  suivi d'un filtre. On passe toujours le contexte : `include "x" .`.
* `fullname` : `<release>-<chart>`, ou la release seule si elle contient déjà le nom du chart ; 63
  caractères au maximum.
* Labels standards `app.kubernetes.io/*`. Les labels de **sélection** sont stables : ni version ni
  date, et on ne les change jamais après la première version.
* `{{-` et `-}}` gèrent les espaces ; `nindent` s'écrit après `{{-`. `--debug` montre le YAML fautif.
* `if`, `with` (test et changement de contexte), `range` (boucle). Dans `with` et `range`, `.` change :
  `$` ou une variable (`$fullname`) donnent accès à la racine.
* `default`, `required`, `quote`, `toYaml`, `printf` : les fonctions les plus utilisées.
* `spec.selector` est immuable sur un Deployment ou un StatefulSet. `helm uninstall` ne supprime pas
  les PVC d'un StatefulSet.

---

## Solution

Le chart complet de ce lab est dans `~/helm-solutions/lab05/countvisit`. Pour repartir de la
solution :

```bash
rm -rf ~/helm-labs/lab05/countvisit
cp -R ~/helm-solutions/lab05/countvisit ~/helm-labs/lab05/
```
