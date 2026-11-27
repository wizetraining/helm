# LAB 09 - Hooks et tests

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~55 min**
> **Prérequis :** Lab 08 terminé : release `countvisit` (chart `0.5.0` avec le sous-chart
> `postgres`) dans le namespace `countvisit`, charts dans `~/helm-labs/lab08`.

Countvisit tourne en production. L'équipe d'exploitation pose une règle simple : **aucune mise à
jour sans sauvegarde de la base juste avant**. Personne ne pense à lancer un `pg_dump` à la main
avant chaque `helm upgrade`. Le chart va donc s'en charger lui-même, avec des **hooks** : des objets
que Helm crée à un moment précis du cycle de vie d'une release, et dont il attend la fin avant de
continuer.

Dans un second temps, vous ajoutez au chart des **tests** : de petits Pods qui vérifient qu'une
release installée fonctionne vraiment, lancés à la demande avec `helm test`.

## Objectifs

1. Connaître les moments où Helm peut lancer un hook, et les annotations qui les pilotent.
2. Écrire des hooks `pre-upgrade` ordonnés par leur poids.
3. Observer comment Helm attend un hook, et ce qui se passe quand il échoue.
4. Comprendre pourquoi un hook ne peut pas utiliser un objet que la même mise à jour crée.
5. Écrire et lancer des tests de release avec `helm test`.

**Documentation utile :** [Chart Hooks](https://helm.sh/docs/topics/charts_hooks/) · [Chart Tests](https://helm.sh/docs/topics/chart_tests/) · [helm test](https://helm.sh/docs/helm/helm_test/) · [helm get hooks](https://helm.sh/docs/helm/helm_get_hooks/) · [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)

---

## Partie 1 : Les hooks

Un hook est un objet Kubernetes ordinaire (presque toujours un `Job`) portant l'annotation
`helm.sh/hook`. Helm ne l'applique pas avec le reste de la release : il le crée **au moment
indiqué**, attend qu'il se termine, et ne continue que s'il a réussi.

| Hook | Moment |
| --- | --- |
| `pre-install` / `post-install` | avant / après la création des objets d'une nouvelle release |
| `pre-upgrade` / `post-upgrade` | avant / après la mise à jour des objets |
| `pre-rollback` / `post-rollback` | avant / après un `helm rollback` |
| `pre-delete` / `post-delete` | avant / après la suppression des objets (`helm uninstall`) |
| `test` | uniquement quand on lance `helm test` |

Le déroulé d'un `helm upgrade` :

```text
helm upgrade
  ├─ rendu des templates (chart + valeurs)
  ├─ hooks pre-upgrade   ← par poids croissant ; Helm attend la fin de chacun
  ├─ mise à jour des objets de la release
  ├─ attente des objets (si --wait)
  ├─ hooks post-upgrade
  └─ nouvelle révision : deployed
```

Trois annotations pilotent un hook :

| Annotation | Rôle | Exemple |
| --- | --- | --- |
| `helm.sh/hook` | le ou les moments, séparés par des virgules | `pre-upgrade,pre-rollback` |
| `helm.sh/hook-weight` | l'ordre entre hooks du même moment : du plus petit au plus grand (une **chaîne**) | `"-10"` |
| `helm.sh/hook-delete-policy` | quand Helm supprime l'objet du hook | `before-hook-creation,hook-succeeded` |

Les politiques de suppression : `before-hook-creation` (supprimer l'ancien avant d'en créer un
nouveau, c'est le défaut), `hook-succeeded` (supprimer s'il a réussi), `hook-failed` (supprimer
s'il a échoué).

**1.1 - Un hook fait-il partie de la release ?**

Un hook est-il affiché par `helm get manifest` ? Est-il supprimé par `helm uninstall` ? Cherchez la
réponse dans la documentation des hooks.

<details><summary>Réponse</summary>

Non dans les deux cas. Les objets de hook ne font **pas** partie du manifeste de la release :

* `helm get manifest` ne les montre pas ; `helm get hooks` les affiche à part ;
* `helm uninstall` ne les supprime pas. Seule la `hook-delete-policy` les fait disparaître.

D'où l'importance de la politique de suppression : sans elle, chaque upgrade laisserait un Job
terminé dans le namespace. Avec `before-hook-creation,hook-succeeded`, un hook réussi disparaît
aussitôt, et un hook échoué reste en place pour qu'on puisse lire ses logs, jusqu'à la prochaine
exécution.

</details>

---

## Partie 2 : La sauvegarde automatique

Préparez le dossier de travail et passez la version du chart à `0.6.0` :

```bash
mkdir -p ~/helm-labs/lab09 && cd ~/helm-labs/lab09
cp -R ~/helm-labs/lab08/countvisit ~/helm-labs/lab08/postgres .
sed -i.bak 's/^version: 0.5.0/version: 0.6.0/' countvisit/Chart.yaml && rm countvisit/Chart.yaml.bak
helm dependency build countvisit --skip-refresh
mkdir -p countvisit/templates/hooks countvisit/templates/tests
```

Les hooks et les tests vont dans des sous-dossiers de `templates/` : Helm lit tous les fichiers de
`templates/`, sous-dossiers compris. Ce rangement n'a aucun effet technique, il aide à relire le
chart.

**2.1 - Les valeurs et le volume des sauvegardes**

Ajoutez à `values.yaml` un bloc `backup` (`enabled: true`, `storage: 1Gi`). Puis créez
`templates/backup-pvc.yaml` : un PVC `<fullname>-backups`, créé seulement si `backup.enabled`, qui
doit **survivre** à `helm uninstall`.

<details><summary>Correction</summary>

```yaml
# values.yaml (à la fin)
# Sauvegarde automatique de la base avant chaque upgrade et chaque rollback (hook)
backup:
  enabled: true
  storage: 1Gi
```

```yaml
# templates/backup-pvc.yaml
{{- if .Values.backup.enabled }}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: {{ include "countvisit.fullname" . }}-backups
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    # Les sauvegardes survivent à "helm uninstall"
    helm.sh/resource-policy: keep
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: {{ .Values.backup.storage }}
{{- end }}
```

Le PVC est un objet **normal** de la release, pas un hook : il doit exister en permanence, d'une
sauvegarde à l'autre. Pensez aussi à ajouter `backup` dans `values.schema.json`.

</details>

**2.2 - Les variables de connexion**

Les clients PostgreSQL (`pg_isready`, `pg_dump`, `psql`) lisent leurs paramètres dans des variables
d'environnement : `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, `PGPASSWORD`. Plusieurs templates en
auront besoin. Écrivez dans `_helpers.tpl` un helper `countvisit.pgEnv` qui produit cette liste
`env`, en réutilisant les helpers du Lab 08 (`dbHost`, `dbPort`, `secretName`).

<details><summary>Correction - _helpers.tpl</summary>

```yaml
{{/*
Variables de connexion pour les clients PostgreSQL (pg_dump, psql, pg_isready).
*/}}
{{- define "countvisit.pgEnv" -}}
- name: PGHOST
  value: {{ include "countvisit.dbHost" . | quote }}
- name: PGPORT
  value: {{ include "countvisit.dbPort" . | quote }}
- name: PGUSER
  value: {{ .Values.global.database.user | quote }}
- name: PGDATABASE
  value: {{ .Values.global.database.name | quote }}
- name: PGPASSWORD
  valueFrom:
    secretKeyRef:
      name: {{ include "countvisit.secretName" . }}
      key: password
{{- end }}
```

Les hooks fonctionneront aussi bien avec la base embarquée qu'avec une base externe : ils passent
par les mêmes helpers que l'application.

</details>

**2.3 - Deux hooks ordonnés**

Écrivez deux Jobs, qui s'exécutent avant chaque **upgrade** et avant chaque **rollback** :

1. `templates/hooks/db-check-job.yaml` : `<fullname>-db-check`, poids `-10`. Il vérifie que la base
   répond (`pg_isready -t 20`).
2. `templates/hooks/backup-job.yaml` : `<fullname>-backup`, poids `-5`. Il écrit un `pg_dump` dans
   `/backups/countvisit-rev<révision>-<date>.sql` (volume monté depuis le PVC), puis liste les
   sauvegardes.

Contraintes communes :

* créés seulement si `backup.enabled` ;
* supprimés s'ils réussissent, et avant toute nouvelle exécution ;
* **aucune** nouvelle tentative en cas d'échec (`backoffLimit: 0`), et une durée maximale
  (`activeDeadlineSeconds` : 60 s pour la vérification, 120 s pour la sauvegarde) ;
* image `public.ecr.aws/wizetraining/postgres:16-alpine` (ou `.Values.postgres.image` s'il est
  défini) ;
* le script de sauvegarde doit échouer si `pg_dump` échoue.

<details><summary>Correction - templates/hooks/db-check-job.yaml</summary>

```yaml
{{- if .Values.backup.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "countvisit.fullname" . }}-db-check
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-upgrade,pre-rollback
    "helm.sh/hook-weight": "-10"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 60
  template:
    metadata:
      labels:
        {{- include "countvisit.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: db-check
    spec:
      restartPolicy: Never
      containers:
      - name: db-check
        image: {{ .Values.postgres.image | default "public.ecr.aws/wizetraining/postgres:16-alpine" }}
        env:
          {{- include "countvisit.pgEnv" . | nindent 10 }}
        command: ["sh", "-c"]
        args:
        - |
          echo "Vérification de la base $PGHOST:$PGPORT..."
          pg_isready -t 20 && echo "Base joignable."
{{- end }}
```

</details>

<details><summary>Correction - templates/hooks/backup-job.yaml</summary>

```yaml
{{- if .Values.backup.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "countvisit.fullname" . }}-backup
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-upgrade,pre-rollback
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 120
  template:
    metadata:
      labels:
        {{- include "countvisit.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: backup
    spec:
      restartPolicy: Never
      containers:
      - name: backup
        image: {{ .Values.postgres.image | default "public.ecr.aws/wizetraining/postgres:16-alpine" }}
        env:
          {{- include "countvisit.pgEnv" . | nindent 10 }}
        command: ["sh", "-c"]
        args:
        - |
          set -e
          f=/backups/countvisit-rev{{ .Release.Revision }}-$(date +%Y%m%d-%H%M%S).sql
          echo "Sauvegarde de $PGDATABASE vers $f..."
          pg_dump > "$f"
          echo "Sauvegarde terminée : $(wc -c < "$f") octets"
          ls -1 /backups
        volumeMounts:
        - name: backups
          mountPath: /backups
      volumes:
      - name: backups
        persistentVolumeClaim:
          claimName: {{ include "countvisit.fullname" . }}-backups
{{- end }}
```

Quelques choix à relever :

* **`set -e`** : sans lui, un `pg_dump` en échec n'arrêterait pas le script, la dernière commande
  (`ls`) réussirait, le Job serait `Complete`... et Helm poursuivrait l'upgrade sans sauvegarde.
* **`backoffLimit: 0`** : par défaut, un Job retente 6 fois, avec un délai croissant. Helm
  attendrait plusieurs minutes avant de constater l'échec.
* **`activeDeadlineSeconds`** : un hook bloqué bloque la commande `helm`. Une durée maximale
  garantit qu'il finit par échouer proprement.
* **`.Release.Revision`** : dans un hook `pre-upgrade`, c'est le numéro de la révision **en cours
  de création**. Le fichier indique ainsi quelle mise à jour il précède.
* **`.Values.postgres.image`** : le parent voit les valeurs par défaut du sous-chart (Lab 08), la
  valeur est donc normalement définie ; le `default` couvre le cas d'une base externe.

</details>

**2.4 - Vérifier le rendu**

Lancez `helm lint`, puis affichez les seules sources du rendu. Les hooks apparaissent-ils dans
`helm template` ?

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab09
helm lint countvisit
helm template countvisit countvisit -n countvisit | grep "^# Source"
```

```text
# Source: countvisit/charts/postgres/templates/secret.yaml
# Source: countvisit/charts/postgres/templates/initdb-configmap.yaml
# Source: countvisit/templates/configmap.yaml
# Source: countvisit/templates/backup-pvc.yaml
# Source: countvisit/charts/postgres/templates/service.yaml
# Source: countvisit/templates/webapp.yaml
# Source: countvisit/templates/webapp.yaml
# Source: countvisit/charts/postgres/templates/statefulset.yaml
# Source: countvisit/templates/hooks/backup-job.yaml
# Source: countvisit/templates/hooks/db-check-job.yaml
```

`helm template` affiche tout, hooks compris, **à la fin** : il ne sait pas à quel moment ils
seront exécutés, il se contente de rendre les fichiers.

</details>

**2.5 - 🩺 Le premier upgrade**

Avant de lancer quoi que ce soit, relisez le déroulé d'un `helm upgrade` (Partie 1). La release
`countvisit` n'a pas encore de PVC `countvisit-backups`. Que va-t-il se passer lors de l'upgrade
qui introduit la sauvegarde ?

Vérifiez votre hypothèse. Dans un premier terminal, surveillez le namespace ; dans un second,
lancez l'upgrade :

```bash
# Terminal 1
kubectl get jobs,pods,pvc -n countvisit -w

# Terminal 2
cd ~/helm-labs/lab09
helm upgrade countvisit ./countvisit -n countvisit --reset-then-reuse-values
```

Pendant l'attente, décrivez le Pod de sauvegarde (`kubectl describe pod -n countvisit -l
app.kubernetes.io/component=backup`). Laissez la commande aller à son terme (2 minutes environ).

<details><summary>Réponse</summary>

Les hooks `pre-upgrade` s'exécutent **avant** la mise à jour des objets. Or le PVC
`countvisit-backups` fait partie de ces objets : au moment de la sauvegarde, il n'existe pas
encore.

1. `countvisit-db-check` démarre, réussit, et disparaît (`hook-succeeded`).
2. `countvisit-backup` est créé, mais son Pod reste `Pending` :

   ```text
   Warning  FailedScheduling  ...  0/4 nodes are available: persistentvolumeclaim "countvisit-backups" not found.
   ```

3. Au bout de 120 secondes (`activeDeadlineSeconds`), Kubernetes déclare le Job en échec, et Helm
   abandonne :

   ```text
   Error: UPGRADE FAILED: pre-upgrade hooks failed: resource Job/countvisit/countvisit-backup not ready.
   status: Failed, message: Job Failed. failed: 1/1
   ```

La mise à jour n'a **pas** été appliquée : pas de PVC, pas de changement sur les Pods. Seule trace :
une révision `failed` dans `helm history countvisit -n countvisit`.

Un hook ne peut pas compter sur un objet que **la même** mise à jour crée. Pour introduire la
fonctionnalité sur une release existante, on fait une mise à jour **sans hooks**, qui crée le PVC.
Les mises à jour suivantes, elles, auront leur sauvegarde :

```bash
helm upgrade countvisit ./countvisit -n countvisit --reset-then-reuse-values --no-hooks
kubectl get pvc -n countvisit                      # countvisit-backups : Bound
kubectl delete job countvisit-backup -n countvisit # le Job échoué, gardé pour diagnostic
helm history countvisit -n countvisit
```

Pourquoi `--reset-then-reuse-values` et pas `--reuse-values` ? Avec `--reuse-values`, Helm reprend
**uniquement** les valeurs de la révision précédente, sans les nouvelles valeurs par défaut du
chart : `backup.enabled` n'existerait pas, et aucun hook ne serait rendu (Lab 04).

Sur une **nouvelle** installation, le problème ne se pose pas : les hooks sont `pre-upgrade` et
`pre-rollback`, pas `pre-install`.

</details>

---

## Partie 3 : Observer l'orchestration

**3.1 - Un upgrade avec sauvegarde**

Gardez la surveillance du terminal 1. Dans le terminal 2, passez l'application à 3 réplicas. Dans
un troisième terminal, suivez les logs du Job de sauvegarde dès qu'il apparaît. Notez l'ordre des
événements, et le moment où la commande `helm upgrade` rend la main.

<details><summary>Correction</summary>

```bash
# Terminal 2
helm upgrade countvisit ./countvisit -n countvisit --reuse-values --set replicaCount=3

# Terminal 3, dès que le Job existe
kubectl logs -f job/countvisit-backup -n countvisit
```

```text
Sauvegarde de countvisit vers /backups/countvisit-rev4-20261127-101532.sql...
Sauvegarde terminée : 1406 octets
countvisit-rev4-20261127-101532.sql
```

L'ordre observé dans le terminal 1 :

1. le Job `countvisit-db-check` (poids `-10`) est créé, son Pod passe `Completed`, le Job disparaît ;
2. le Job `countvisit-backup` (poids `-5`) est créé à son tour, puis disparaît ;
3. alors seulement, le troisième Pod `countvisit-webapp` apparaît ;
4. `helm upgrade` rend la main.

Pendant l'exécution des hooks, la commande `helm` **attend** : elle ne fait rien d'autre tant
qu'ils ne sont pas terminés. Le numéro de révision dans le nom du fichier dépend de votre
historique (`helm history`).

</details>

**3.2 - Où sont les sauvegardes ?**

Le Job a disparu avec ses logs. Listez le contenu du PVC `countvisit-backups` avec un Pod
temporaire qui le monte.

<details><summary>Correction</summary>

```yaml
# ~/helm-labs/lab09/list-backups.yaml
apiVersion: v1
kind: Pod
metadata:
  name: list-backups
spec:
  restartPolicy: Never
  containers:
  - name: ls
    image: public.ecr.aws/wizetraining/busybox:latest
    command: ["ls", "-l", "/backups"]
    volumeMounts:
    - name: backups
      mountPath: /backups
  volumes:
  - name: backups
    persistentVolumeClaim:
      claimName: countvisit-backups
```

```bash
kubectl apply -n countvisit -f list-backups.yaml
kubectl logs -n countvisit list-backups          # une fois le Pod Completed
kubectl delete pod -n countvisit list-backups
```

Le volume est en `ReadWriteOnce` : un seul nœud peut le monter à la fois. Ce n'est pas un problème
ici, le Job de sauvegarde est terminé. Pour restaurer, on lancerait de la même façon un Pod
`psql < /backups/<fichier>.sql`.

</details>

**3.3 - Les hooks de la release**

Comparez `helm get manifest` et `helm get hooks` pour la release `countvisit`.

<details><summary>Correction</summary>

```bash
helm get manifest countvisit -n countvisit | grep "^kind"
helm get hooks countvisit -n countvisit | grep -E "^kind|helm.sh/hook\""
```

Le manifeste contient les objets permanents (ConfigMap, Services, Deployment, StatefulSet, PVC,
Secret) ; les deux Jobs n'apparaissent que dans `helm get hooks`. Helm les garde dans la révision
pour pouvoir les rejouer, mais ils ne sont pas « installés » avec la release.

</details>

---

## Partie 4 : 🩺 Quand un hook échoue

**4.1 - Une sauvegarde en échec**

Simulez un disque de sauvegarde plein : dans `templates/hooks/backup-job.yaml`, ajoutez ces deux
lignes juste après `set -e` :

```yaml
          echo "ERREUR : disque de sauvegarde plein" >&2
          exit 1
```

Relancez un upgrade qui repasse l'application à 2 réplicas. Que répond Helm ? Combien de réplicas
tournent ensuite ? Où trouver la cause de l'échec ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit --reuse-values --set replicaCount=2
```

```text
Error: UPGRADE FAILED: pre-upgrade hooks failed: resource Job/countvisit/countvisit-backup not ready.
status: Failed, message: Job Failed. failed: 1/1
```

```bash
helm history countvisit -n countvisit | tail -3
kubectl get deploy countvisit-webapp -n countvisit      # toujours 3/3
kubectl get jobs -n countvisit                          # countvisit-backup : Failed
kubectl logs job/countvisit-backup -n countvisit        # ERREUR : disque de sauvegarde plein
```

La nouvelle révision est `failed`, et **rien** n'a changé dans le cluster : les hooks `pre-upgrade`
ont échoué, Helm n'a pas touché aux objets de la release. C'est exactement la règle demandée : pas
de mise à jour sans sauvegarde.

Le Job échoué est resté en place (la politique ne contient pas `hook-failed`) : ses logs sont
lisibles. Il sera supprimé automatiquement au prochain passage du hook (`before-hook-creation`).

</details>

**4.2 - Revenir automatiquement en arrière**

Relancez le même upgrade avec l'option `--rollback-on-failure`. Que montre l'historique ? Quel
script de sauvegarde a été exécuté pendant le retour arrière ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit --reuse-values --set replicaCount=2 \
  --rollback-on-failure
helm history countvisit -n countvisit | tail -3
```

`--rollback-on-failure` (l'ancien `--atomic` de Helm 3, toujours accepté avec un avertissement)
déclenche un `helm rollback` vers la dernière révision réussie dès que l'upgrade échoue. La
dernière ligne de l'historique est `deployed`, avec la description `Rollback to N`.

Pendant ce retour arrière, les hooks `pre-rollback` sont ceux de la révision **visée**, rendue avec
l'ancien template : la sauvegarde y fonctionne, un fichier de plus apparaît dans le PVC.

Dans un pipeline de déploiement, `--rollback-on-failure` évite de laisser une release dans l'état
`failed` jusqu'à l'intervention de quelqu'un.

</details>

**4.3 - Remettre en ordre**

Retirez les deux lignes ajoutées, puis faites un upgrade normal à 2 réplicas. Vérifiez qu'une
nouvelle sauvegarde a bien été écrite.

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit --reuse-values --set replicaCount=2
helm history countvisit -n countvisit | tail -2

kubectl apply -n countvisit -f list-backups.yaml
kubectl logs -n countvisit list-backups
kubectl delete pod -n countvisit list-backups
```

</details>

---

## Partie 5 : Tester une release

Une release `deployed` signifie que Kubernetes a accepté les objets, pas que l'application
fonctionne. Les **tests** de chart vérifient la seconde partie. Ce sont des Pods portant
l'annotation `helm.sh/hook: test`, exécutés **uniquement** par `helm test`. Un test réussit si son
conteneur se termine avec le code 0.

**5.1 - Deux tests**

Créez dans `templates/tests/` :

1. `test-webapp.yaml` : un Pod `<fullname>-test-webapp` (image busybox) qui appelle
   `http://<fullname>-webapp:<port>/healthz` avec `wget` ;
2. `test-db.yaml` : un Pod `<fullname>-test-db` (image PostgreSQL) qui affiche la valeur du
   compteur avec `psql`, en réutilisant `countvisit.pgEnv`.

Les Pods de test doivent rester en place après leur exécution, pour qu'on puisse lire leurs logs,
et être remplacés à chaque nouvelle exécution.

<details><summary>Correction - templates/tests/test-webapp.yaml</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "countvisit.fullname" . }}-test-webapp
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  restartPolicy: Never
  containers:
  - name: wget
    image: public.ecr.aws/wizetraining/busybox:latest
    command: ["sh", "-c"]
    args:
    - |
      url=http://{{ include "countvisit.fullname" . }}-webapp:{{ .Values.webapp.service.port }}/healthz
      echo "GET $url"
      wget -qO- "$url"
```

</details>

<details><summary>Correction - templates/tests/test-db.yaml</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "countvisit.fullname" . }}-test-db
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  restartPolicy: Never
  containers:
  - name: psql
    image: {{ .Values.postgres.image | default "public.ecr.aws/wizetraining/postgres:16-alpine" }}
    env:
      {{- include "countvisit.pgEnv" . | nindent 6 }}
    command: ["sh", "-c"]
    args:
    - |
      echo "Compteur actuel :"
      psql -tAc "SELECT count FROM hits WHERE id = 1"
```

Seule la politique `before-hook-creation` est posée : le Pod reste après le test (logs lisibles,
`kubectl get pods` le montre en `Completed`), et il est supprimé juste avant le test suivant.

</details>

**5.2 - Lancer les tests**

Les nouveaux fichiers doivent d'abord arriver dans la release : faites un upgrade, puis lancez les
tests avec leurs logs. Lancez ensuite un seul des deux tests.

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit --reuse-values
helm test countvisit -n countvisit --logs
```

```text
TEST SUITE:     countvisit-test-db
Last Started:   ...
Last Completed: ...
Phase:          Succeeded
TEST SUITE:     countvisit-test-webapp
Last Started:   ...
Last Completed: ...
Phase:          Succeeded

POD LOGS: countvisit-test-db (psql)
Compteur actuel :
1012

POD LOGS: countvisit-test-webapp (wget)
GET http://countvisit-webapp:80/healthz
{"status":"alive"}
```

```bash
helm test countvisit -n countvisit --filter name=countvisit-test-db --logs
```

`helm test` teste la release **telle qu'elle est installée** (dernière révision), pas les fichiers
de votre dossier : d'où l'upgrade préalable.

</details>

**5.3 - 🩺 Un test qui échoue**

Mettez l'application à 0 réplica avec `kubectl`, puis relancez les tests. Quel test échoue, avec
quel message ? Remettez ensuite 2 réplicas.

<details><summary>Correction</summary>

```bash
kubectl scale deployment countvisit-webapp -n countvisit --replicas=0
helm test countvisit -n countvisit --logs
```

```text
POD LOGS: countvisit-test-webapp (wget)
GET http://countvisit-webapp:80/healthz
wget: can't connect to remote host (172.17.12.40): Connection refused
Error: resource Pod/countvisit/countvisit-test-webapp not ready. status: Failed, message: pod countvisit-test-webapp failed
```

Le Service existe toujours, mais n'a plus aucun Pod derrière lui. Le test de la base, lui, réussit.
La release est pourtant `deployed` dans `helm list` : seul un test fonctionnel voit la panne.

```bash
kubectl scale deployment countvisit-webapp -n countvisit --replicas=2
helm test countvisit -n countvisit
```

Dans un pipeline, on enchaîne `helm upgrade --wait` puis `helm test` : si le test échoue, le
pipeline s'arrête (et peut lancer un `helm rollback`).

</details>

🧹 **Nettoyage** : supprimez les Pods de test restés en place, gardez la release.

```bash
kubectl delete pod -n countvisit countvisit-test-webapp countvisit-test-db
```

---

## ✅ État attendu en fin de lab

* la release `countvisit` utilise le chart `countvisit-0.6.0`, 2 réplicas, statut `deployed` ;
* le PVC `countvisit-backups` contient au moins une sauvegarde `countvisit-rev<N>-<date>.sql` ;
* `helm test countvisit -n countvisit` réussit ;
* aucun Job de hook ne reste dans le namespace.

---

## Points clés

* Un hook est un objet ordinaire (souvent un Job) avec l'annotation `helm.sh/hook`. Helm le crée au
  moment indiqué et **attend** sa fin avant de continuer.
* `hook-weight` ordonne les hooks d'un même moment (du plus petit au plus grand). `hook-delete-policy`
  décide quand l'objet disparaît : `before-hook-creation,hook-succeeded` garde les échecs pour le
  diagnostic.
* Un hook `pre-upgrade` en échec annule l'upgrade avant toute modification des objets.
  `--rollback-on-failure` (ex `--atomic`) revient automatiquement à la dernière révision réussie.
* Les hooks ne font pas partie du manifeste : `helm get hooks`, et pas de suppression par
  `helm uninstall`.
* Un hook ne peut pas utiliser un objet créé par la même mise à jour : les hooks `pre-*` passent
  **avant**.
* Écrivez des hooks courts, avec `backoffLimit: 0`, une durée maximale et un script qui échoue
  vraiment (`set -e`). Un hook peut être rejoué : il doit pouvoir s'exécuter plusieurs fois sans
  dégât.
* Les tests (`helm.sh/hook: test`) ne tournent qu'avec `helm test`. Ils vérifient que l'application
  répond, ce que le statut `deployed` ne garantit pas.
* Avec Argo CD (Lab 11), les hooks Helm sont traduits : `pre-install` et `pre-upgrade` deviennent
  `PreSync`, `post-*` deviennent `PostSync`. Les hooks `pre-rollback`, `post-rollback` et `test`
  sont ignorés.

---

## Solution

```bash
ls ~/helm-solutions/lab09/
# countvisit/  postgres/
cd ~/helm-solutions/lab09 && helm dependency build countvisit --skip-refresh
```
