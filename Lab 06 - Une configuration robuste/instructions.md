# LAB 06 - Une configuration robuste

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~65 min**
> **Prérequis :** Lab 05 terminé : la release `countvisit` (chart `0.2.0`) tourne dans le namespace
> `countvisit`, avec le mot de passe `Countvisit-2026` et le NodePort `30080`. Votre chart se trouve
> dans `~/helm-labs/lab05/countvisit`.

Au Lab 01, deux opérations du quotidien s'étaient mal passées : changer une configuration (les Pods
ne redémarraient pas) et changer le mot de passe de la base (l'application et PostgreSQL ne
s'entendaient plus). Le chart du Lab 05 n'a rien réglé de tout cela : il déploie les mêmes objets,
avec les mêmes défauts.

Dans ce lab, vous rendez la configuration du chart fiable : redémarrage automatique quand la
configuration change, mot de passe généré puis conservé, Secret fourni de l'extérieur, fichiers
embarqués dans le chart, et validation des valeurs avant tout déploiement.

## Objectifs

1. Redémarrer les Pods quand un ConfigMap ou un Secret change (annotations de **checksum**).
2. Comprendre ce que Helm ne fait pas : migrer l'état d'une base de données.
3. Générer un mot de passe à l'installation et le conserver (`randAlphaNum`, `lookup`,
   `helm.sh/resource-policy: keep`).
4. Utiliser un Secret existant, créé hors du chart (`existingSecret`).
5. Embarquer des fichiers dans le chart (`.Files.Get`, `tpl`).
6. Valider les valeurs avec `values.schema.json` et `fail`.

**Documentation utile :** [Astuces (checksum, lookup, resource-policy)](https://helm.sh/docs/howto/charts_tips_and_tricks/) · [Fonction lookup](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/#using-the-lookup-function) · [Accéder aux fichiers](https://helm.sh/docs/chart_template_guide/accessing_files/) · [Schéma des valeurs](https://helm.sh/docs/topics/charts/#schema-files) · [Image PostgreSQL : scripts d'initialisation](https://hub.docker.com/_/postgres)

---

## Préparation

Copiez le chart, puis rangez les valeurs propres à **votre** installation dans un fichier : vous
n'aurez plus à les répéter à chaque commande.

```bash
mkdir -p ~/helm-labs/lab06 && cd ~/helm-labs/lab06
cp -R ~/helm-labs/lab05/countvisit .
# si votre chart du Lab 05 pose problème : cp -R ~/helm-solutions/lab05/countvisit .

cat > values-countvisit.yaml <<'EOF'
webapp:
  service:
    nodePort: 30080
postgres:
  password: Countvisit-2026
EOF
```

Toutes les commandes `helm upgrade` de ce lab utilisent `-f values-countvisit.yaml`.

---

## Partie 1 : 🩺 La configuration change, les Pods ne suivent pas

**1.1 - Un changement silencieux**

Mettez à jour la release en changeant le nom de la base lue par l'application :
`--set postgres.database=countvisit2`. Vérifiez ensuite la valeur de `PG_DB` dans le ConfigMap,
puis **dans un Pod** de l'application. Les Pods ont-ils redémarré ?

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml \
  --set postgres.database=countvisit2

kubectl get cm countvisit-config -n countvisit -o jsonpath='{.data.PG_DB}'; echo   # countvisit2
kubectl exec -n countvisit deploy/countvisit-webapp -- printenv PG_DB               # countvisit
kubectl get pods -n countvisit                                                      # AGE inchangé
```

Le ConfigMap a bien changé, mais le **template de Pod** du Deployment est identique : il référence
le ConfigMap par son nom (`envFrom.configMapRef.name`), et ce nom n'a pas bougé. Kubernetes n'a aucune
raison de lancer un rolling update, et une variable d'environnement n'est lue qu'au démarrage du
conteneur.

Helm affiche `deployed`, mais l'application tourne avec l'ancienne configuration. Le jour où un Pod
redémarre (un nœud qui tombe, un `kubectl delete pod`), il prend la nouvelle. C'est exactement la
situation du Lab 01, une dérive que personne ne voit.

</details>

**1.2 - L'annotation de checksum**

Ajoutez au **template de Pod** du Deployment (`spec.template.metadata.annotations`) deux annotations :

* `checksum/config` : l'empreinte SHA-256 du rendu de `templates/configmap.yaml` ;
* `checksum/secret` : l'empreinte du rendu de `templates/secret.yaml`.

Relancez exactement la même commande qu'en 1.1. Que se passe-t-il cette fois ? Que dit la page de
l'application, et pourquoi ? Revenez enfin à la bonne base.

<details><summary>Correction</summary>

```yaml
# templates/webapp.yaml
  template:
    metadata:
      labels:
        {{- include "countvisit.labels" . | nindent 8 }}
        app.kubernetes.io/component: webapp
      annotations:
        # Toute modification de la configuration change ce hash, donc redémarre les Pods
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        checksum/secret: {{ include (print $.Template.BasePath "/secret.yaml") . | sha256sum }}
```

* `$.Template.BasePath` vaut `countvisit/templates` : `print` construit le chemin complet du fichier ;
* `include` accepte aussi un **fichier** de templates : il renvoie son rendu, comme pour une fonction ;
* `sha256sum` réduit ce rendu à une empreinte. Si le contenu du ConfigMap change, l'empreinte change,
  donc le template de Pod change, donc Kubernetes lance un rolling update.

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml \
  --set postgres.database=countvisit2
kubectl get pods -n countvisit -w                         # nouveaux Pods webapp
kubectl exec -n countvisit deploy/countvisit-webapp -- printenv PG_DB    # countvisit2
kubectl logs -n countvisit -l app.kubernetes.io/component=webapp --tail=100 | grep ERROR
```

La page affiche « Echec de connexion à PostgreSQL » : la base `countvisit2` n'existe pas
(`database "countvisit2" does not exist` dans les logs). La configuration est désormais **vraiment**
appliquée, erreur comprise. Pour réparer, on relance l'upgrade sans la surcharge :

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml
kubectl exec -n countvisit deploy/countvisit-webapp -- printenv PG_DB    # countvisit
```

`helm rollback` aurait aussi fonctionné, mais il rejoue l'ancien template, donc sans les annotations :
le prochain upgrade les remettrait.

Le StatefulSet PostgreSQL, lui, n'a pas de checksum sur ce ConfigMap, et c'est voulu :
`POSTGRES_DB` n'est lu qu'à la création de la base. Le redémarrer n'aurait rien changé.

</details>

**1.3 - 🩺 Changer le mot de passe avec Helm**

Le mot de passe `Countvisit-2026` doit être changé. Mettez à jour la release avec
`--set postgres.password=Nouveau-2026`. Les Pods redémarrent-ils ? L'application fonctionne-t-elle ?
Regardez ses logs. Réparez ensuite **sans** revenir à l'ancien mot de passe.

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml \
  --set postgres.password=Nouveau-2026
kubectl get pods -n countvisit -w                         # checksum/secret : nouveaux Pods webapp
kubectl logs -n countvisit -l app.kubernetes.io/component=webapp --tail=100 | grep ERROR
```

```text
... password authentication failed for user "postgres"
```

L'application lit le nouveau mot de passe, mais PostgreSQL utilise toujours l'ancien. L'image
PostgreSQL ne lit `POSTGRES_PASSWORD` qu'**une fois**, à la création de la base, sur un dossier de
données vide. Ensuite, le mot de passe vit dans la base elle-même.

Sans le checksum, le résultat aurait été le même, juste plus tard : le Secret est monté comme
fichier, et le kubelet met à jour un fichier de Secret monté au bout d'une minute environ.
L'application relit ce fichier à chaque visite.

Pour réparer, il faut changer le mot de passe **dans PostgreSQL**. Dans le conteneur, `psql` se
connecte en local sans mot de passe :

```bash
kubectl exec -n countvisit countvisit-postgres-0 -- \
  psql -U postgres -c "ALTER USER postgres PASSWORD 'Nouveau-2026';"
```

Rechargez la page : l'application se reconnecte. Reportez le nouveau mot de passe dans
`values-countvisit.yaml`, sinon le prochain upgrade remettrait l'ancien :

```bash
sed -i.bak 's/password: Countvisit-2026/password: Nouveau-2026/' values-countvisit.yaml && rm values-countvisit.yaml.bak
```

**La leçon** : Helm déploie des **objets** Kubernetes. Il ne sait rien de l'état qu'ils contiennent :
il ne migre pas un schéma de base, il ne change pas un mot de passe dans PostgreSQL. Ce travail
revient à une procédure d'exploitation, ou à un Opérateur qui connaît la base (CloudNativePG, par
exemple).

</details>

---

## Partie 2 : Un mot de passe généré, puis conservé

`required` (Lab 05) oblige celui qui installe à choisir un mot de passe, puis à le garder quelque
part : il est en ce moment **en clair** dans `values-countvisit.yaml`. Mieux : si aucun mot de passe
n'est fourni, le chart en génère un à l'installation, puis le **réutilise** à chaque mise à jour.

**2.1 - Générer, oui, mais une seule fois**

Dans `secret.yaml`, remplacez temporairement le `required ...` par `randAlphaNum 20`, et faites deux
fois le rendu du Secret. Que se passerait-il à chaque `helm upgrade` avec ce template ?

<details><summary>Correction</summary>

```yaml
  password: {{ randAlphaNum 20 | b64enc | quote }}
```

```bash
helm template countvisit ./countvisit --show-only templates/secret.yaml | grep "password:"
helm template countvisit ./countvisit --show-only templates/secret.yaml | grep "password:"
```

```text
  password: "VTZuZlVRWVB3QkFEWG9WRkxVRU0="
  password: "WjRXdVM0YXFoeGFrMGVOM3A4bEo="
```

Chaque rendu produit un mot de passe différent. À chaque `helm upgrade`, le Secret changerait,
`checksum/secret` redémarrerait les Pods, et l'application présenterait à PostgreSQL un mot de passe
qu'il ne connaît pas : la panne de la question 1.3, à chaque mise à jour.

</details>

**2.2 - Relire le Secret existant avec `lookup`**

`lookup` interroge l'API Kubernetes pendant le rendu :
`lookup "v1" "Secret" <namespace> <nom>` renvoie l'objet s'il existe, une map vide sinon. Réécrivez
`secret.yaml` avec cette logique :

1. si `postgres.password` est fourni, on l'utilise ;
2. sinon, si le Secret existe déjà dans le namespace, on reprend son mot de passe ;
3. sinon, on en génère un avec `randAlphaNum 20`.

Retirez les lignes `postgres:` et `password:` de `values-countvisit.yaml` : le mot de passe actuel
est dans le Secret du cluster. Comparez ensuite :

* deux `helm template` du Secret ;
* une simulation de l'upgrade avec `--dry-run=server`, et le contenu actuel du Secret dans le cluster.

<details><summary>Correction</summary>

```yaml
{{- $name := printf "%s-db" (include "countvisit.fullname" .) }}
{{- $password := .Values.postgres.password }}
{{- if not $password }}
  {{- /* Pas de mot de passe fourni : on réutilise celui du Secret existant, sinon on en génère un */}}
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
    {{- include "countvisit.labels" . | nindent 4 }}
type: Opaque
data:
  username: {{ .Values.postgres.user | b64enc | quote }}
  password: {{ $password | b64enc | quote }}
```

Dans `values.yaml`, remplacez le commentaire de `password` :

```yaml
postgres:
  ...
  # Mot de passe : si vide, il est généré à l'installation puis conservé.
  password: ""
```

```bash
sed -i.bak '/^postgres:/d;/password:/d' values-countvisit.yaml && rm values-countvisit.yaml.bak
cat values-countvisit.yaml          # il ne reste que webapp.service.nodePort

helm template countvisit ./countvisit -n countvisit --show-only templates/secret.yaml | grep "password:"
# une valeur aléatoire, différente à chaque fois

helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml --dry-run=server \
  | grep -A20 "kind: Secret" | grep -m1 "password:"
kubectl get secret countvisit-db -n countvisit -o jsonpath='{.data.password}'; echo
```

```text
  password: "Tm91dmVhdS0yMDI2"
Tm91dmVhdS0yMDI2
```

`helm template` (comme `--dry-run=client`) ne contacte pas le cluster : `lookup` y renvoie toujours
une map vide, d'où un mot de passe aléatoire. Avec `--dry-run=server`, et bien sûr lors d'un vrai
`install` ou `upgrade`, Helm interroge le cluster : `lookup` trouve le Secret, et le chart reprend
`Nouveau-2026`.

Appliquez pour de bon, puis vérifiez :

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml
kubectl get secret countvisit-db -n countvisit -o jsonpath='{.data.password}' | base64 -d; echo
# Nouveau-2026
```

L'application fonctionne toujours, et plus aucun mot de passe n'apparaît dans vos fichiers.

🔎 **Attention** - ne laissez pas une clé vide dans un fichier de valeurs. Un `postgres:` seul, sans
rien dessous, vaut `null` : pour Helm, c'est une demande explicite de **supprimer** toute la section
`postgres` des valeurs par défaut, et le rendu échoue.

🔎 **Attention** - `lookup` ne voit que ce que l'utilisateur de Helm a le droit de lire, et il ne
fonctionne pas avec un outil qui fait seulement le rendu, sans accès au cluster (Argo CD, au Lab 11,
en fait partie).

</details>

**2.3 - Survivre à `helm uninstall`**

Imaginez la séquence : `helm uninstall countvisit`, puis `helm install countvisit` avec le même
chart. Que deviennent le Secret et le PVC de la base ? Quel mot de passe aura le nouveau Secret ?
L'application fonctionnera-t-elle ?

Ajoutez au Secret l'annotation `helm.sh/resource-policy: keep`, appliquez-la avec un upgrade, puis
faites l'essai : désinstallez, regardez ce qui reste, réinstallez.

<details><summary>Correction</summary>

Sans précaution : `helm uninstall` supprime le Secret, mais pas le PVC du StatefulSet (Lab 05). À la
réinstallation, `lookup` ne trouve plus de Secret et génère un **nouveau** mot de passe, alors que la
base conservée sur le PVC attend l'ancien : panne.

```yaml
metadata:
  name: {{ $name }}
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  annotations:
    # Le Secret survit à "helm uninstall" : le volume de la base, lui aussi, est conservé.
    helm.sh/resource-policy: keep
```

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml   # l'annotation doit être dans la release
helm uninstall countvisit -n countvisit
```

```text
These resources were kept due to the resource policy:
[Secret] countvisit-db

release "countvisit" uninstalled
```

```bash
kubectl get secret,pvc -n countvisit
helm install countvisit ./countvisit -n countvisit -f values-countvisit.yaml
kubectl get secret countvisit-db -n countvisit -o jsonpath='{.data.password}' | base64 -d; echo
# Nouveau-2026
```

Le Secret conservé porte encore les annotations de la release `countvisit` : la nouvelle
installation, du même nom et dans le même namespace, le reprend sans conflit. `lookup` y retrouve
le mot de passe, et la base conservée sur le PVC l'accepte. Le compteur continue.

Un objet marqué `keep` n'est plus géré par Helm après la désinstallation : pour le supprimer
vraiment, il faut un `kubectl delete`. C'est le comportement voulu pour une donnée qu'on ne veut pas
perdre par erreur.

</details>

---

## Partie 3 : Des fichiers dans le chart

L'équipe souhaite que le compteur d'une nouvelle installation démarre à une valeur choisie. L'image
PostgreSQL exécute, **au premier démarrage**, les scripts `.sql` déposés dans
`/docker-entrypoint-initdb.d`. Il suffit donc de livrer un script avec le chart.

**3.1 - Un fichier SQL dans le chart**

Créez `countvisit/files/init.sql`, qui crée la table `hits` et y insère la ligne `id = 1` avec, pour
compteur, la valeur `postgres.initialCount` (défaut `0`, à ajouter dans `values.yaml`). Créez un
template `initdb-configmap.yaml` : un ConfigMap `<fullname>-initdb` dont la clé `init.sql` contient
ce fichier, **après** remplacement de la valeur. Faites le rendu avec
`--set postgres.initialCount=1000`.

<details><summary>Correction</summary>

```sql
-- Exécuté par PostgreSQL au premier démarrage uniquement (dossier de données vide)
CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY, count integer);
INSERT INTO hits (id, count) VALUES (1, {{ .Values.postgres.initialCount }}) ON CONFLICT (id) DO NOTHING;
```

```yaml
# values.yaml, sous postgres
  initialCount: 0                # valeur de départ du compteur (premier démarrage seulement)
```

```yaml
# templates/initdb-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "countvisit.fullname" . }}-initdb
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
data:
  init.sql: |
    {{- tpl (.Files.Get "files/init.sql") . | nindent 4 }}
```

```bash
helm template countvisit ./countvisit --set postgres.initialCount=1000 \
  --show-only templates/initdb-configmap.yaml
```

```text
data:
  init.sql: |
    -- Exécuté par PostgreSQL au premier démarrage uniquement (dossier de données vide)
    CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY, count integer);
    INSERT INTO hits (id, count) VALUES (1, 1000) ON CONFLICT (id) DO NOTHING;
```

* Seuls les fichiers de `templates/` sont rendus. Les autres fichiers du chart sont accessibles par
  `.Files` : `.Files.Get "chemin"` renvoie le contenu brut, sans l'interpréter ;
* `tpl` rend une chaîne comme un template : c'est lui qui remplace `{{ .Values.postgres.initialCount }}` ;
* `.Files.Glob "files/*.sql"` sélectionne plusieurs fichiers, et `.AsConfig` les transforme en
  `data:` de ConfigMap (`.AsSecrets` pour un Secret) ;
* les fichiers listés dans `.helmignore` ne sont ni empaquetés, ni accessibles par `.Files`. Les
  fichiers de `templates/` ne le sont pas non plus.

</details>

**3.2 - Monter le script**

Montez ce ConfigMap dans le conteneur PostgreSQL, sur `/docker-entrypoint-initdb.d`. Ajoutez au
template de Pod du StatefulSet une annotation `checksum/initdb`, sur le modèle de la Partie 1.

<details><summary>Correction</summary>

```yaml
# templates/postgres.yaml, StatefulSet
  template:
    metadata:
      labels:
        {{- include "countvisit.labels" . | nindent 8 }}
        app.kubernetes.io/component: postgres
      annotations:
        checksum/initdb: {{ include (print $.Template.BasePath "/initdb-configmap.yaml") . | sha256sum }}
    spec:
      containers:
      - name: postgres
        ...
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
```

</details>

**3.3 - 🩺 Sur la release existante**

Mettez à jour la release `countvisit` avec `--set postgres.initialCount=1000`. Que fait le Pod
PostgreSQL ? Le compteur affiché par l'application passe-t-il à 1000 ? Regardez les premières lignes
des logs de PostgreSQL.

<details><summary>Correction</summary>

```bash
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml --set postgres.initialCount=1000
kubectl get pods -n countvisit -w                     # countvisit-postgres-0 redémarre
kubectl logs -n countvisit countvisit-postgres-0 | head -3
```

```text
PostgreSQL Database directory appears to contain a database; Skipping initialization
```

Le Pod redémarre (le checksum et le nouveau volume ont changé son template), mais le compteur ne
bouge pas. L'image PostgreSQL n'exécute les scripts de `/docker-entrypoint-initdb.d` que si le
dossier de données est vide. Ici, la base existe depuis le Lab 05, sur le PVC conservé.

Encore une fois, Helm a fait son travail : le ConfigMap est à jour, le Pod l'a monté. Ce qui ne suit
pas, c'est l'état de la base. `initialCount` ne sert qu'à une **nouvelle** installation : vous
l'utiliserez dans la Partie 4.

</details>

---

## Partie 4 : Un Secret géré hors du chart

Dans beaucoup d'équipes, les mots de passe ne passent jamais par Helm : ils sont créés par un outil
dédié (External Secrets Operator depuis Vault ou le gestionnaire de secrets du cloud, Sealed
Secrets, un Opérateur de base de données...). Le chart doit alors **référencer** un Secret existant
au lieu d'en créer un.

**4.1 - L'option `existingSecret`**

Ajoutez `postgres.existingSecret: ""` dans `values.yaml`, puis :

* une fonction `countvisit.secretName` dans `_helpers.tpl` : `existingSecret` s'il est renseigné,
  sinon `<fullname>-db` ;
* dans `secret.yaml` : ne créer le Secret que si `existingSecret` est vide, et utiliser la fonction
  pour son nom ;
* dans `postgres.yaml` et `webapp.yaml` : remplacer toutes les références à `<fullname>-db` par la
  fonction.

Vérifiez le rendu avec `--set postgres.existingSecret=demo-creds`.

<details><summary>Correction</summary>

```go
{{/*
Nom du Secret qui porte les identifiants de la base.
*/}}
{{- define "countvisit.secretName" -}}
{{- .Values.postgres.existingSecret | default (printf "%s-db" (include "countvisit.fullname" .)) }}
{{- end }}
```

```yaml
# templates/secret.yaml (début et fin)
{{- if not .Values.postgres.existingSecret }}
{{- $name := include "countvisit.secretName" . }}
...
{{- end }}
```

```yaml
# templates/postgres.yaml (POSTGRES_USER et POSTGRES_PASSWORD), templates/webapp.yaml (volume)
              name: {{ include "countvisit.secretName" . }}
...
          secretName: {{ include "countvisit.secretName" . }}
```

```yaml
# values.yaml, sous postgres
  # Secret existant à utiliser à la place (clés "username" et "password").
  # S'il est renseigné, le chart ne crée pas de Secret.
  existingSecret: ""
```

```bash
helm template demo ./countvisit --set postgres.existingSecret=demo-creds \
  | grep -E "^kind: Secret|secretName|name: demo-creds"
```

```text
          secretName: demo-creds
              name: demo-creds
              name: demo-creds
```

Plus aucun objet `kind: Secret` dans le rendu, et toutes les références pointent vers `demo-creds`.

</details>

**4.2 - Une nouvelle installation**

Ne touchez pas à la release `countvisit` : sa base a déjà un mot de passe, et on a vu en 1.3 ce qui
arrive quand on le change. Créez plutôt une nouvelle installation :

* un namespace `lab06-demo`, et dedans un Secret `demo-creds` avec les clés `username=postgres` et
  `password=Demo-2026` ;
* une release `demo` du chart, qui utilise ce Secret et démarre le compteur à 1000.

Ouvrez l'application (le NOTES vous donne la commande). Quel numéro de visiteur s'affiche ?

<details><summary>Correction</summary>

```bash
kubectl create namespace lab06-demo
kubectl create secret generic demo-creds -n lab06-demo \
  --from-literal=username=postgres --from-literal=password='Demo-2026'

helm install demo ./countvisit -n lab06-demo \
  --set postgres.existingSecret=demo-creds --set postgres.initialCount=1000
kubectl get pods -n lab06-demo -w

export NODE_PORT=$(kubectl get svc demo-countvisit-webapp -n lab06-demo -o jsonpath='{.spec.ports[0].nodePort}')
echo http://$NODE_IP:$NODE_PORT
```

Premier visiteur : **1001**. La base est neuve : PostgreSQL a exécuté `init.sql` (compteur à 1000),
puis l'application a incrémenté le compteur.

🔎 **Attention** - la clé `username` du Secret sert à créer l'utilisateur PostgreSQL, alors que
l'application se connecte avec `PG_USER`, qui vient de `postgres.user` dans les valeurs. Les deux
doivent correspondre. Un chart qui accepte un Secret externe doit documenter les clés qu'il attend.

💡 Avec `existingSecret`, `checksum/secret` ne voit plus rien : `secret.yaml` ne produit aucun objet,
son empreinte ne change jamais. Si le Secret externe change, les Pods ne redémarrent pas tout seuls.
Des outils comme Reloader (stakater) surveillent les Secrets et relancent les Deployments concernés.

</details>

---

## Partie 5 : Valider les valeurs

Une faute de frappe dans une valeur (`Nodeport` au lieu de `NodePort`, `replicaCount: "deux"`) passe
le rendu sans bruit et ne casse qu'au moment où Kubernetes refuse l'objet, ou pire, pas du tout.
Mieux vaut refuser des valeurs invalides **avant** tout déploiement.

**5.1 - `fail` : une règle métier**

Au Lab 05, un `nodePort` fourni avec un Service `ClusterIP` était ignoré sans prévenir. Faites
échouer le rendu, avec un message explicite, dans ce cas. Testez.

<details><summary>Correction</summary>

```yaml
# templates/webapp.yaml, juste après la ligne $fullname
{{- if and .Values.webapp.service.nodePort (ne .Values.webapp.service.type "NodePort") }}
{{- fail "webapp.service.nodePort n'a de sens qu'avec webapp.service.type=NodePort" }}
{{- end }}
```

```bash
helm template countvisit ./countvisit --set webapp.service.type=ClusterIP --set webapp.service.nodePort=30080
```

```text
Error: execution error at (countvisit/templates/webapp.yaml:3:4): webapp.service.nodePort n'a de sens qu'avec webapp.service.type=NodePort
```

`fail` arrête le rendu avec un message. Il convient aux règles qui portent sur **plusieurs** valeurs,
qu'un schéma exprime mal.

</details>

**5.2 - Un schéma pour les valeurs**

Si le chart contient un fichier `values.schema.json` (JSON Schema), Helm vérifie les valeurs
fusionnées avant tout rendu. Créez-le avec les règles suivantes, puis testez chacune :

* `replicaCount` : un entier entre 1 et 10 ;
* `webapp.service.type` : `ClusterIP`, `NodePort` ou `LoadBalancer` ;
* `webapp.service.nodePort` : un entier entre 30000 et 32767, ou une chaîne vide ;
* `webapp.image.pullPolicy` : `Always`, `IfNotPresent` ou `Never` ;
* `postgres.storage` : un nombre suivi de `Mi` ou `Gi` ;
* `postgres.initialCount` : un entier positif ou nul.

```bash
helm template countvisit ./countvisit --set replicaCount=0
helm template countvisit ./countvisit --set replicaCount=deux
helm template countvisit ./countvisit --set webapp.service.type=Nodeport
helm template countvisit ./countvisit --set postgres.storage=1G
helm lint ./countvisit --set replicaCount=0
```

<details><summary>Correction</summary>

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "title": "Valeurs du chart countvisit",
  "type": "object",
  "required": ["replicaCount", "webapp", "postgres"],
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 10
    },
    "webapp": {
      "type": "object",
      "properties": {
        "image": {
          "type": "object",
          "properties": {
            "repository": { "type": "string", "minLength": 1 },
            "tag": { "type": "string" },
            "pullPolicy": { "enum": ["Always", "IfNotPresent", "Never"] }
          }
        },
        "service": {
          "type": "object",
          "properties": {
            "type": { "enum": ["ClusterIP", "NodePort", "LoadBalancer"] },
            "port": { "type": "integer" },
            "nodePort": {
              "anyOf": [
                { "type": "integer", "minimum": 30000, "maximum": 32767 },
                { "type": "string", "maxLength": 0 }
              ]
            }
          }
        }
      }
    },
    "postgres": {
      "type": "object",
      "properties": {
        "storage": { "type": "string", "pattern": "^[0-9]+(Mi|Gi)$" },
        "initialCount": { "type": "integer", "minimum": 0 }
      }
    }
  }
}
```

Les messages de Helm 4 :

```text
Error: values don't meet the specifications of the schema(s) in the following chart(s):
countvisit:
- at '/replicaCount': minimum: got 0, want 1

countvisit:
- at '/replicaCount': got string, want integer

countvisit:
- at '/webapp/service/type': value must be one of 'ClusterIP', 'NodePort', 'LoadBalancer'

countvisit:
- at '/postgres/storage': '1G' does not match pattern '^[0-9]+(Mi|Gi)$'
```

Le schéma est vérifié par `helm install`, `helm upgrade`, `helm template` et `helm lint`. Il sert
aussi de documentation : il dit, sans ambiguïté, quelles valeurs le chart accepte.

💡 `--set replicaCount=deux` est refusé parce que `--set` devine le type : `0` devient un entier,
`deux` une chaîne. `--set-string` force une chaîne, `--set-json` permet de passer une structure
complète.

</details>

**5.3 - Finaliser**

Passez `version` à `0.3.0` dans `Chart.yaml`, comparez votre chart à la solution, puis mettez à jour
la release `countvisit` une dernière fois, avec vos seules valeurs.

<details><summary>Correction</summary>

```bash
sed -i.bak 's/^version: .*/version: 0.3.0/' countvisit/Chart.yaml && rm countvisit/Chart.yaml.bak
diff -r ~/helm-solutions/lab06/countvisit ./countvisit
helm lint ./countvisit
helm upgrade countvisit ./countvisit -n countvisit -f values-countvisit.yaml
helm list -n countvisit
```

`helm lint` passe désormais **sans** mot de passe : il n'est plus obligatoire.

</details>

🧹 **Nettoyage** : supprimez l'installation de démonstration. Le namespace emporte avec lui le PVC
et le Secret `demo-creds`. Gardez la release `countvisit`.

```bash
helm uninstall demo -n lab06-demo
kubectl delete namespace lab06-demo
```

---

## ✅ État attendu en fin de lab

* `helm list -n countvisit` affiche la release `countvisit`, chart `countvisit-0.3.0`, `deployed` ;
* le Secret `countvisit-db` porte l'annotation `helm.sh/resource-policy: keep` et contient le mot de
  passe `Nouveau-2026` ;
* `~/helm-labs/lab06/values-countvisit.yaml` ne contient plus que le NodePort `30080` : aucun mot de
  passe dans vos fichiers ;
* l'application répond sur `http://$NODE_IP:30080` ;
* le namespace `lab06-demo` n'existe plus.

---

## Points clés

* Un Pod ne redémarre que si **son template** change. Les annotations `checksum/config` et
  `checksum/secret` font entrer le contenu de la configuration dans ce template.
* Helm gère des objets, pas l'état qu'ils contiennent : changer le mot de passe dans un Secret ne le
  change pas dans PostgreSQL.
* `randAlphaNum` seul change à chaque rendu. Avec `lookup`, le chart relit le Secret existant et
  conserve la valeur. `lookup` ne fonctionne qu'avec un accès au cluster (pas avec `helm template`).
* `helm.sh/resource-policy: keep` protège un objet de `helm uninstall` : indispensable quand les
  données qui en dépendent (le PVC) sont conservées.
* `existingSecret` : le chart référence un Secret créé ailleurs, et documente les clés attendues.
* `.Files.Get` lit un fichier du chart, `tpl` l'interprète comme un template. Les scripts
  d'initialisation de PostgreSQL ne s'exécutent que sur une base vide.
* `values.schema.json` valide le type et la forme des valeurs ; `fail` exprime les règles entre
  plusieurs valeurs.

---

## Solution

Le chart complet de ce lab est dans `~/helm-solutions/lab06/countvisit`. Pour repartir de la
solution :

```bash
rm -rf ~/helm-labs/lab06/countvisit
cp -R ~/helm-solutions/lab06/countvisit ~/helm-labs/lab06/
```
