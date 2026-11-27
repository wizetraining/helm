# LAB 01 - Prélab : Countvisit sans Helm

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~75 min**
> **Prérequis :** Lab 00 terminé : contexte `cluster-app`, variable `NODE_IP` chargée depuis
> `~/formation.env`.

Avant d'ouvrir Helm, on déploie l'application de la formation comme on le ferait sans outil : des
fichiers YAML et `kubectl apply`. Ce n'est pas un cours de Kubernetes : **tous les manifestes sont
donnés dans les corrections**. Recopiez-les, adaptez-les, appliquez-les.

Ce qui compte ici, c'est ce que vous constatez en faisant vivre l'application : une montée de
version, un changement de mot de passe, un second environnement, une désinstallation. Notez au fil
du lab ce qui vous paraît long, fragile ou répétitif : les labs suivants y répondent un par un.

## Objectifs

1. Déployer Countvisit (PostgreSQL et l'application web) avec des manifestes YAML.
2. Faire évoluer l'application : nouvelle version, nouvelle image, nouveau mot de passe.
3. Dupliquer l'application dans un second environnement.
4. La désinstaller sans les fichiers d'origine.
5. Identifier ce qui manque à `kubectl apply` pour gérer une application complète.

**Documentation utile :** [Gestion déclarative avec kubectl](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

Préparez votre dossier de travail et le namespace du lab :

```bash
mkdir -p ~/helm-labs/lab01 && cd ~/helm-labs/lab01
kubectl create namespace countvisit-yaml
```

Toutes les commandes de ce lab précisent le namespace avec `-n`. C'est volontaire : vous verrez au
fil des labs que ce détail compte.

---

## Partie 0 : L'application Countvisit

Countvisit est un compteur de visites : une page web en Python (Flask) qui incrémente un compteur
stocké dans PostgreSQL et affiche le nom du conteneur qui a répondu.

```text
 navigateur
     │  http://<NODE_IP>:30080
     ▼
 Service webapp (NodePort) ──▶ Pods webapp (x2) ──▶ Service postgres ──▶ Pod postgres-0 ──▶ PVC data-postgres-0
                                  │                                          │                 (Longhorn)
                                  ├── ConfigMap webapp-config ◀──────────────┤
                                  └── Secret pg-secret ◀─────────────────────┘
```

Trois images de l'application existent :

| Image | Mot de passe de la base | Particularités |
| --- | --- | --- |
| `public.ecr.aws/wizetraining/webapp-count:v1` | variable d'environnement `PG_PASSWORD` | première version |
| `public.ecr.aws/wizetraining/webapp-count:v2` | variable d'environnement `PG_PASSWORD` | nouvelle version, même configuration |
| `public.ecr.aws/wizetraining/webapp-count-secure:v1` | **fichier** `/etc/app/secrets/pg_password` (chemin modifiable avec `PG_PASSWORD_FILE`) | version « Entreprise » : sondes `/healthz` et `/readyz`, mot de passe jamais dans une variable |

Points communs : l'application écoute sur le port **5000** et lit `PG_HOST` (défaut `postgres`),
`PG_PORT` (`5432`), `PG_USER` (`postgres`) et `PG_DB` (`postgres`). Au premier appel, elle crée la
table `hits` si elle n'existe pas. La base, elle, tourne avec l'image
`public.ecr.aws/wizetraining/postgres:16-alpine`.

<details><summary>Code de l'application webapp-count:v1</summary>

```python
import time
import socket
import logging
import json
import os
import psycopg2
from flask import Flask, Response

app = Flask(__name__)

# Configuration des logs pour voir l'activité en temps réel
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(message)s')

# Paramètres de connexion PostgreSQL (Docker Compose résoudra le hostname 'postgres')
PG_HOST = os.getenv('PG_HOST', 'postgres')
PG_PORT = os.getenv('PG_PORT', '5432')
PG_USER = os.getenv('PG_USER', 'postgres')
PG_PASSWORD = os.getenv('PG_PASSWORD', 'postgres')
PG_DB = os.getenv('PG_DB', 'postgres')

def stream_connection_and_count():
    """
    Générateur Server-Sent Events (SSE).
    Tente de se connecter à PostgreSQL, incrémente le compteur, et envoie 
    l'état en temps réel au navigateur ainsi qu'aux logs.
    """
    retries = 5
    while True:
        # 1. On log en console et on notifie le navigateur de la tentative
        logging.info(f"Tentative de connexion à PostgreSQL (Essais restants : {retries})...")
        yield f"data: {json.dumps({'status': 'loading', 'message': f'Recherche de la base de données... ({retries} essais restants)'})}\n\n"
        
        try:
            # 2. Tentative de connexion
            conn = psycopg2.connect(
                host=PG_HOST, port=PG_PORT, user=PG_USER, password=PG_PASSWORD, dbname=PG_DB,
                connect_timeout=2
            )
            conn.autocommit = True
            with conn.cursor() as cur:
                # On s'assure que la table existe
                cur.execute("CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY, count integer);")
                # On insère la ligne si elle n'existe pas, sinon on l'incrémente
                cur.execute("INSERT INTO hits (id, count) VALUES (1, 1) ON CONFLICT (id) DO UPDATE SET count = hits.count + 1 RETURNING count;")
                count = cur.fetchone()[0]
            conn.close()

            # 3. Succès ! On notifie les logs et le navigateur
            logging.info(f"Connexion réussie ! Visiteur n°{count}")
            yield f"data: {json.dumps({'status': 'success', 'count': count, 'message': 'Connecté à la base de données'})}\n\n"
            break

        except psycopg2.OperationalError as exc:
            # 4. Echec de la tentative
            if retries == 0:
                logging.error("Échec critique : Impossible de joindre PostgreSQL.")
                yield f"data: {json.dumps({'status': 'error', 'message': 'Echec de connexion à la base de données'})}\n\n"
                break
            retries -= 1
            # Pause pour éviter de spammer et pour laisser le temps de voir l'animation côté navigateur
            time.sleep(1.5)

@app.route('/stream')
def stream():
    """Route asynchrone qui envoie les événements au navigateur en temps réel."""
    return Response(stream_connection_and_count(), mimetype='text/event-stream')

@app.route('/')
def hello():
    # L'affichage du HTML est IMMÉDIAT. Il n'y a plus de code bloquant ici.
    hostname = socket.gethostname()

    html_response = f"""
    <!DOCTYPE html>
    <html lang="fr">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Compteur de Visites</title>
        <style>
            body {{ font-family: sans-serif; text-align: center; margin-top: 50px; }}
            .container {{ padding: 20px; border: 1px solid #ccc; border-radius: 8px; display: inline-block; }}
            .hostname {{ font-size: 0.9em; color: #555; margin-top: 20px; }}
            .db-status {{ margin-top: 15px; font-size: 1.1em; }}
            /* Effet visuel clignotant pour le fun */
            .blinking {{ animation: blinker 1s linear infinite; color: #ff9800; font-weight: bold; }}
            @keyframes blinker {{ 50% {{ opacity: 0; }} }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>Bonjour !</h1>
            
            <p>Vous êtes le visiteur numéro <strong id="count-display">...</strong>.</p>
            <div class="hostname">Vous êtes sur le conteneur : {hostname}</div>
            <div class="db-status" id="db-status-display"><span class="blinking">Initialisation de la connexion... 📡</span></div>
        </div>

        <script>
            // Connexion à la route SSE pour recevoir les événements Python en direct
            const source = new EventSource('/stream');
            
            source.onmessage = function(event) {{
                const data = JSON.parse(event.data);
                const statusDisplay = document.getElementById('db-status-display');
                const countDisplay = document.getElementById('count-display');
                
                if (data.status === 'loading') {{
                    statusDisplay.innerHTML = '<span class="blinking">' + data.message + ' 📡</span>';
                }} else if (data.status === 'success') {{
                    statusDisplay.innerHTML = '<strong style="color:green;">' + data.message + '</strong>';
                    countDisplay.innerText = data.count;
                    source.close(); // Le travail est terminé, on ferme la connexion
                }} else if (data.status === 'error') {{
                    statusDisplay.innerHTML = '<span style="color:red;">' + data.message + '</span>';
                    countDisplay.innerText = 'N/A';
                    source.close();
                }}
            }};
        </script>
    </body>
    </html>
    """
    return html_response

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
```

</details>

<details><summary>Code de l'application webapp-count-secure:v1</summary>

```python
import time
import socket
import logging
import json
import os
import psycopg2
from flask import Flask, Response, jsonify, request

# --------------------------------------------------
# Configuration du logging (Format standard Entreprise)
# --------------------------------------------------
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger("app")

app = Flask(__name__)

# --------------------------------------------------
# Configuration PostgreSQL dynamique (12-factor compliant)
# --------------------------------------------------
PG_HOST = os.getenv('PG_HOST', 'postgres')
PG_PORT = os.getenv('PG_PORT', '5432')
PG_USER = os.getenv('PG_USER', 'postgres')
PG_DB = os.getenv('PG_DB', 'postgres')

logger.info(f"Configuration PostgreSQL: {PG_HOST}:{PG_PORT} (User: {PG_USER}, DB: {PG_DB})")

# --------------------------------------------------
# Gestion du mot de passe via Docker/K8s Secret
# --------------------------------------------------
def get_pg_password():
    secret_path = os.getenv("PG_PASSWORD_FILE", "/etc/app/secrets/pg_password")
    try:
        with open(secret_path, 'r') as secret_file:
            password = secret_file.read().strip()
            # On ne logue JAMAIS le mot de passe, juste le succès
            logger.info(f"Mot de passe PostgreSQL chargé avec succès depuis {secret_path}.")
            return password
    except IOError:
        logger.warning(
            f"Secret introuvable dans {secret_path}. "
            "Tentative de connexion sans mot de passe."
        )
        return ""

# --------------------------------------------------
# Sondes Kubernetes (Liveness & Readiness)
# --------------------------------------------------
@app.route('/healthz')
def healthz():
    """Liveness Probe: Vérifie si le conteneur tourne."""
    return jsonify({"status": "alive"}), 200

@app.route('/readyz')
def readyz():
    """
    Readiness Probe: Normalement on teste la DB ici. 
    Mais pour ton lab (où on veut voir l'UI chercher la DB en temps réel), 
    on doit dire à K8s que l'UI est prête à être affichée.
    """
    return jsonify({"status": "ready", "ui": "available"}), 200

# --------------------------------------------------
# Fonction métier : Connexion et incrément (SSE)
# --------------------------------------------------
def stream_connection_and_count():
    """Générateur Server-Sent Events (SSE)."""
    password = get_pg_password()
    retries = 5
    
    while True:
        logger.info(f"Tentative de connexion à PostgreSQL (Essais restants : {retries})...")
        yield f"data: {json.dumps({'status': 'loading', 'message': f'Recherche de la base de données... ({retries} essais restants)'})}\n\n"
        
        try:
            conn = psycopg2.connect(
                host=PG_HOST, port=PG_PORT, user=PG_USER, password=password, dbname=PG_DB,
                connect_timeout=2
            )
            conn.autocommit = True
            with conn.cursor() as cur:
                cur.execute("CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY, count integer);")
                cur.execute("INSERT INTO hits (id, count) VALUES (1, 1) ON CONFLICT (id) DO UPDATE SET count = hits.count + 1 RETURNING count;")
                count = cur.fetchone()[0]
            conn.close()

            logger.info(f"Connexion réussie ! Visiteur n°{count}")
            yield f"data: {json.dumps({'status': 'success', 'count': count, 'message': 'Connecté à PostgreSQL (Sécurisé)'})}\n\n"
            break

        except psycopg2.OperationalError as exc:
            if retries == 0:
                logger.error(f"Échec critique PostgreSQL : {exc}")
                yield f"data: {json.dumps({'status': 'error', 'message': 'Echec de connexion à PostgreSQL'})}\n\n"
                break
            retries -= 1
            time.sleep(1.5)

@app.route('/stream')
def stream():
    """Route asynchrone pour les événements en temps réel."""
    return Response(stream_connection_and_count(), mimetype='text/event-stream')

# --------------------------------------------------
# Route Principale (Chargement immédiat)
# --------------------------------------------------
@app.route('/')
def hello():
    hostname = socket.gethostname()

    html_response = f"""
    <!DOCTYPE html>
    <html lang="fr">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Compteur Sécurisé (PostgreSQL)</title>
        <style>
            body {{ font-family: -apple-system, sans-serif; text-align: center; margin-top: 50px; background: #f8f9fa; }}
            .container {{ padding: 30px; border: 1px solid #e9ecef; border-radius: 12px; display: inline-block; background: #fff; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }}
            .hostname {{ font-size: 0.9em; color: #6c757d; margin-top: 25px; padding: 10px; background: #f8f9fa; border-radius: 6px; }}
            .db-status {{ margin-top: 20px; font-size: 1.1em; }}
            .blinking {{ animation: blinker 1s linear infinite; color: #ff9800; font-weight: bold; }}
            @keyframes blinker {{ 50% {{ opacity: 0; }} }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>Application d'Entreprise 🚀</h1>
            <p>Vous êtes le visiteur numéro <strong id="count-display" style="font-size: 1.2em;">...</strong>.</p>
            <div class="hostname">Instance : <code>{hostname}</code></div>
            <div class="db-status" id="db-status-display"><span class="blinking">Initialisation de la connexion... 📡</span></div>
        </div>

        <script>
            const source = new EventSource('/stream');
            
            source.onmessage = function(event) {{
                const data = JSON.parse(event.data);
                const statusDisplay = document.getElementById('db-status-display');
                const countDisplay = document.getElementById('count-display');
                
                if (data.status === 'loading') {{
                    statusDisplay.innerHTML = '<span class="blinking">' + data.message + ' 📡</span>';
                }} else if (data.status === 'success') {{
                    statusDisplay.innerHTML = '<strong style="color:green;">' + data.message + '</strong>';
                    countDisplay.innerText = data.count;
                    source.close();
                }} else if (data.status === 'error') {{
                    statusDisplay.innerHTML = '<span style="color:red;">' + data.message + '</span>';
                    countDisplay.innerText = 'N/A';
                    source.close();
                }}
            }};
        </script>
    </body>
    </html>
    """
    return html_response

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

</details>

---

## Partie 1 : La base de données

**1.1 - Le Secret**

Créez le fichier `01-secret.yaml` : un Secret `pg-secret`, avec le label `app: countvisit`, qui
contient deux clés : `username` (`postgres`) et `password` (`Countvisit-2026`). Dans la section
`data`, les valeurs doivent être encodées en base64 : encodez-les vous-même.

<details><summary>Correction</summary>

```bash
echo -n 'postgres' | base64           # cG9zdGdyZXM=
echo -n 'Countvisit-2026' | base64    # Q291bnR2aXNpdC0yMDI2
```

```yaml
# 01-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: pg-secret
  labels:
    app: countvisit
type: Opaque
data:
  username: cG9zdGdyZXM=                 # postgres
  password: Q291bnR2aXNpdC0yMDI2         # Countvisit-2026
```

🔎 **Attention** - l'option `-n` de `echo` est indispensable : sans elle, le retour à la ligne est
encodé avec le mot de passe, et l'application enverra `Countvisit-2026\n` à PostgreSQL.

Le base64 n'est **pas** du chiffrement : `echo Q291bnR2aXNpdC0yMDI2 | base64 -d` suffit à relire le
mot de passe. Et ce fichier finira probablement dans un dépôt Git...

</details>

**1.2 - La configuration**

Créez `02-configmap.yaml` : un ConfigMap `webapp-config` (label `app: countvisit`) avec les clés
`PG_HOST` = `postgres`, `PG_PORT` = `5432`, `PG_USER` = `postgres` et `PG_DB` = `countvisit`.

<details><summary>Correction</summary>

```yaml
# 02-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
  labels:
    app: countvisit
data:
  PG_HOST: postgres
  PG_PORT: "5432"
  PG_USER: postgres
  PG_DB: countvisit
```

Les valeurs d'un ConfigMap sont toujours des chaînes : `"5432"` doit être entre guillemets, sinon
l'API refuse le manifeste.

</details>

**1.3 - PostgreSQL**

Créez `03-postgres.yaml`, qui contient deux objets séparés par `---` :

* un Service **headless** `postgres` (`clusterIP: None`), port 5432, qui sélectionne les Pods
  portant les labels `app: countvisit` et `component: postgres` ;
* un StatefulSet `postgres` d'un réplica, image `public.ecr.aws/wizetraining/postgres:16-alpine`,
  avec :
  * les variables `POSTGRES_USER` et `POSTGRES_PASSWORD` lues dans le Secret `pg-secret`, et
    `POSTGRES_DB` lue dans le ConfigMap `webapp-config` (clé `PG_DB`) ;
  * une sonde de disponibilité qui exécute `pg_isready -U postgres` ;
  * un volume persistant de 1 Gi par Pod (`volumeClaimTemplates`, nom `data`), monté dans
    `/var/lib/postgresql/data` avec `subPath: pgdata`.

Si vous n'avez jamais écrit de StatefulSet, partez directement de la correction.

<details><summary>Correction</summary>

```yaml
# 03-postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    app: countvisit
    component: postgres
spec:
  clusterIP: None                        # Service headless, requis par le StatefulSet
  selector:
    app: countvisit
    component: postgres
  ports:
  - name: postgres
    port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  labels:
    app: countvisit
    component: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: countvisit
      component: postgres
  template:
    metadata:
      labels:
        app: countvisit
        component: postgres
    spec:
      containers:
      - name: postgres
        image: public.ecr.aws/wizetraining/postgres:16-alpine
        ports:
        - name: postgres
          containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: password
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: webapp-config
              key: PG_DB
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          periodSeconds: 5
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: pgdata                # PostgreSQL refuse un dossier qui contient lost+found
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

* Le **StatefulSet** donne au Pod un nom stable (`postgres-0`) et lui associe **son propre** volume,
  créé à partir de `volumeClaimTemplates`.
* Pas de `storageClassName` : le PVC utilise la classe par défaut du cluster, `longhorn`.
* Un volume Longhorn neuf est formaté en ext4 et contient un dossier `lost+found`. PostgreSQL
  refuse d'initialiser une base dans un dossier non vide : `subPath: pgdata` lui fait utiliser un
  sous-dossier vide.

</details>

**1.4 - Appliquer et observer**

Appliquez les trois fichiers dans le namespace `countvisit-yaml`. Attendez que le Pod de la base soit
prêt, puis affichez le PVC créé. Comment s'appelle-t-il, et d'où vient ce nom ?

<details><summary>Correction</summary>

```bash
kubectl apply -n countvisit-yaml -f 01-secret.yaml -f 02-configmap.yaml -f 03-postgres.yaml
kubectl get pods -n countvisit-yaml -w          # Ctrl+C quand postgres-0 est 1/1 Running
kubectl get pvc -n countvisit-yaml
```

```text
NAME              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
data-postgres-0   Bound    pvc-3f6c1d2e-8a4b-4c5d-9e7f-1a2b3c4d5e6f   1Gi        RWO            longhorn
```

Le nom suit la règle `<nom du template>-<nom du StatefulSet>-<numéro du Pod>` : `data-postgres-0`.

L'ordre d'application compte : si le StatefulSet arrive avant le Secret, le Pod reste en
`CreateContainerConfigError` jusqu'à ce que le Secret existe. Ici, c'est vous qui gérez cet ordre.

</details>

---

## Partie 2 : L'application, version 1

**2.1 - Le Deployment**

Créez `04-webapp.yaml` : un Deployment `webapp` de **2 réplicas**, avec les labels `app: countvisit`
et `component: webapp`, image `public.ecr.aws/wizetraining/webapp-count:v1`, port 5000 nommé `http`.
Le conteneur reçoit :

* toutes les clés du ConfigMap `webapp-config` comme variables d'environnement (`envFrom`) ;
* la variable `PG_PASSWORD`, lue dans la clé `password` du Secret `pg-secret`.

<details><summary>Correction</summary>

```yaml
# 04-webapp.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: countvisit
    component: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: countvisit
      component: webapp
  template:
    metadata:
      labels:
        app: countvisit
        component: webapp
    spec:
      containers:
      - name: webapp
        image: public.ecr.aws/wizetraining/webapp-count:v1
        ports:
        - name: http
          containerPort: 5000
        envFrom:
        - configMapRef:
            name: webapp-config
        env:
        - name: PG_PASSWORD
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: password
```

</details>

**2.2 - Le Service**

Créez `05-webapp-service.yaml` : un Service `webapp` de type `NodePort` (labels `app: countvisit`,
`component: webapp`), qui expose le port 80 vers le port `http` des Pods, sur le port de nœud
**30080**.

<details><summary>Correction</summary>

```yaml
# 05-webapp-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
  labels:
    app: countvisit
    component: webapp
spec:
  type: NodePort
  selector:
    app: countvisit
    component: webapp
  ports:
  - name: http
    port: 80
    targetPort: http
    nodePort: 30080
```

</details>

**2.3 - Tester**

Appliquez les deux fichiers, puis ouvrez l'application dans votre navigateur. Rechargez la page
plusieurs fois : que voyez-vous changer ?

<details><summary>Correction</summary>

```bash
kubectl apply -n countvisit-yaml -f 04-webapp.yaml -f 05-webapp-service.yaml
kubectl get pods -n countvisit-yaml
echo http://$NODE_IP:30080
```

À chaque rechargement, le compteur augmente de 1, et le nom du conteneur alterne entre les deux Pods
`webapp-...` : le Service répartit les requêtes. La ligne d'état indique « Connecté à la base de
données ».

Utilisez un navigateur plutôt que `curl` : la page charge le compteur en différé (JavaScript), et
`curl` n'afficherait que `...`.

</details>

---

## Partie 3 : Deux montées de version

**3.1 - Passer en v2**

L'équipe de développement livre la v2 (`public.ecr.aws/wizetraining/webapp-count:v2`). Passez-y avec
`kubectl set image`, attendez la fin du déploiement et vérifiez dans le navigateur.

Votre fichier `04-webapp.yaml` indique toujours `v1`. Que se passera-t-il au prochain
`kubectl apply -f 04-webapp.yaml`, par exemple dans trois semaines pour changer le nombre de
réplicas ?

<details><summary>Correction</summary>

```bash
kubectl set image deployment/webapp webapp=public.ecr.aws/wizetraining/webapp-count:v2 -n countvisit-yaml
kubectl rollout status deployment/webapp -n countvisit-yaml
```

Le prochain `apply` du fichier remettra **silencieusement** la v1 en production : le fichier et le
cluster ne disent plus la même chose. Avec `kubectl`, la seule protection est la discipline :
modifier le fichier d'abord, puis l'appliquer. Corrigez donc le fichier maintenant :

```bash
sed -i.bak 's/webapp-count:v1/webapp-count:v2/' 04-webapp.yaml && rm 04-webapp.yaml.bak
```

`kubectl rollout undo` permet de revenir à l'image précédente, mais il ne concerne que le
Deployment : ni le ConfigMap, ni le Secret, ni le Service n'ont d'historique.

</details>

**3.2 - Passer à la version « Entreprise »**

L'équipe sécurité impose l'image `public.ecr.aws/wizetraining/webapp-count-secure:v1`. Relisez le
tableau de la Partie 0 : changer l'image ne suffit pas. Modifiez `04-webapp.yaml` pour que :

1. le conteneur utilise la nouvelle image ;
2. la variable `PG_PASSWORD` disparaisse ;
3. la clé `password` du Secret `pg-secret` soit montée comme **fichier** `pg_password` dans le
   dossier `/etc/app/secrets` (volume en lecture seule) ;
4. le conteneur ait une sonde de disponibilité sur `/readyz` et une sonde de vie sur `/healthz`.

Appliquez et vérifiez l'application. Combien d'endroits du fichier avez-vous modifiés ?

<details><summary>Correction</summary>

```yaml
# 04-webapp.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: countvisit
    component: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: countvisit
      component: webapp
  template:
    metadata:
      labels:
        app: countvisit
        component: webapp
    spec:
      containers:
      - name: webapp
        image: public.ecr.aws/wizetraining/webapp-count-secure:v1     # 1. l'image
        ports:
        - name: http
          containerPort: 5000
        envFrom:
        - configMapRef:
            name: webapp-config
        # 2. plus de variable PG_PASSWORD
        readinessProbe:                  # 4. les sondes
          httpGet:
            path: /readyz
            port: http
        livenessProbe:
          httpGet:
            path: /healthz
            port: http
        volumeMounts:                    # 3. le montage...
        - name: pg-password
          mountPath: /etc/app/secrets
          readOnly: true
      volumes:                           # 3. ...et le volume
      - name: pg-password
        secret:
          secretName: pg-secret
          items:
          - key: password
            path: pg_password            # le fichier lu par l'application
```

```bash
kubectl apply -n countvisit-yaml -f 04-webapp.yaml
kubectl rollout status deployment/webapp -n countvisit-yaml
kubectl exec -n countvisit-yaml deploy/webapp -- ls /etc/app/secrets     # pg_password
```

Cinq modifications à quatre endroits du fichier, pour une seule décision : « on passe à l'image
sécurisée ». Et il fallait connaître le fonctionnement interne de l'application (le chemin du
fichier, le nom des sondes) pour les faire.

</details>

**3.3 - 🩺 Un oubli**

Imaginez que vous ayez changé l'image sans ajouter le volume (étapes 1 et 2 seulement). Le Pod
démarre-t-il ? Que montrent la page et les logs de l'application ?

<details><summary>Réponse</summary>

Le Pod démarre normalement : rien dans Kubernetes ne sait que cette image a besoin d'un fichier. La
page affiche « Echec de connexion à PostgreSQL » et les logs expliquent pourquoi :

```text
WARNING - Secret introuvable dans /etc/app/secrets/pg_password. Tentative de connexion sans mot de passe.
```

Pour le vérifier vous-même, appliquez une copie du fichier sans le volume, lisez les logs
(`kubectl logs -n countvisit-yaml -l component=webapp | grep WARNING`), puis réappliquez la version complète.

Ce genre d'erreur ne se voit qu'**après** le déploiement, en production. Il faudrait que la
connaissance « cette image a besoin de ce fichier » soit rangée **avec** l'application.

</details>

---

## Partie 4 : 🩺 Changer le mot de passe

**4.1 - Mettre à jour le Secret**

Le mot de passe de la base a fuité. L'équipe sécurité demande de le remplacer par
`N0uveau-Mot2Passe`. Mettez à jour `01-secret.yaml` et appliquez-le. Les Pods redémarrent-ils ?

Rechargez ensuite la page de l'application régulièrement pendant deux minutes. Que se passe-t-il ?
Lisez les logs de l'application pour comprendre.

<details><summary>Correction</summary>

```bash
echo -n 'N0uveau-Mot2Passe' | base64        # TjB1dmVhdS1Nb3QyUGFzc2U=
# remplacez la valeur de "password" dans 01-secret.yaml, puis :
kubectl apply -n countvisit-yaml -f 01-secret.yaml
kubectl get pods -n countvisit-yaml          # AGE inchangé : rien n'a redémarré
```

Aucun Pod ne redémarre : Kubernetes ne fait aucun lien entre un Secret et les Pods qui l'utilisent.

Au bout d'une minute environ, la page affiche « Echec de connexion à PostgreSQL ». Les logs de
l'application sont surtout remplis par les appels des sondes (`GET /readyz`, `GET /healthz`) :
filtrez-les, et lisez les deux Pods à la fois avec le label `component=webapp` :

```bash
kubectl logs -n countvisit-yaml -l component=webapp --tail=100 | grep -E "ERROR|WARNING"
```

```text
... - app - ERROR - Échec critique PostgreSQL : connection to server at "postgres" (172.16.2.41), port 5432 failed: FATAL:  password authentication failed for user "postgres"
```

Que s'est-il passé ?

* Le kubelet met à jour le **fichier** monté depuis le Secret, avec un délai d'environ une minute.
  L'application relit ce fichier à chaque visite : elle envoie maintenant le nouveau mot de passe.
* PostgreSQL, lui, ne lit `POSTGRES_PASSWORD` **qu'une seule fois**, quand il initialise un dossier
  de données vide. La base garde l'ancien mot de passe, même si on redémarre son Pod.

</details>

**4.2 - Réparer**

Changez le mot de passe dans PostgreSQL lui-même, avec la commande SQL
`ALTER USER postgres PASSWORD '...'` exécutée dans le Pod `postgres-0`, puis vérifiez l'application.

<details><summary>Correction</summary>

```bash
kubectl exec -n countvisit-yaml postgres-0 -- \
  psql -U postgres -c "ALTER USER postgres PASSWORD 'N0uveau-Mot2Passe';"
# ALTER ROLE
```

Dans le conteneur, `psql` se connecte par le socket local, sans mot de passe. Rechargez la page : le
compteur repart d'où il était.

Bilan d'un simple changement de mot de passe : un encodage base64 à la main, un Secret à modifier,
la connaissance de la façon dont l'application lit son mot de passe, la connaissance du
comportement de PostgreSQL, une commande SQL, et un ordre d'opérations que **rien** dans les
fichiers YAML ne décrit. Avec la v1 (mot de passe dans une variable), il aurait fallu en plus
redémarrer les Pods de l'application.

</details>

---

## Partie 5 : Un second environnement

**5.1 - Staging**

On vous demande un environnement de recette dans le namespace `countvisit-staging`, avec **un seul**
réplica de l'application. Créez le namespace et appliquez-y vos cinq fichiers tels quels
(`kubectl apply -n countvisit-staging -f .`). Tout fonctionne-t-il ?

<details><summary>Correction</summary>

```bash
kubectl create namespace countvisit-staging
kubectl apply -n countvisit-staging -f .
```

```text
secret/pg-secret created
configmap/webapp-config created
service/postgres created
statefulset.apps/postgres created
deployment.apps/webapp created
The Service "webapp" is invalid: spec.ports[0].nodePort: Invalid value: 30080: provided port is already allocated
```

Les noms d'objets ne posent pas de problème (ils sont rangés par namespace), mais le **port de
nœud** est une ressource du cluster entier : 30080 est déjà pris par l'environnement principal. Et
le Deployment a démarré avec 2 réplicas au lieu d'un.

</details>

**5.2 - Une copie des fichiers**

Faites une copie des cinq fichiers dans un sous-dossier `staging/`, adaptez le port de nœud (30081)
et le nombre de réplicas, puis appliquez la copie. Combien de fichiers devrez-vous maintenir à
l'avenir ?

<details><summary>Correction</summary>

```bash
mkdir staging && cp 0*.yaml staging/
sed -i.bak 's/nodePort: 30080/nodePort: 30081/' staging/05-webapp-service.yaml
sed -i.bak 's/replicas: 2/replicas: 1/' staging/04-webapp.yaml
rm staging/*.bak
kubectl apply -n countvisit-staging -f staging/
echo http://$NODE_IP:30081
```

Vous maintenez maintenant **deux copies** de cinq fichiers, qui ne diffèrent que de deux lignes.
Toute correction (une nouvelle image, une sonde) doit être faite deux fois, et rien ne vous dit ce
qui distingue les deux environnements, à part un `diff -r` entre les dossiers. Avec dev, recette et
production, ce serait trois copies.

Le mot de passe de staging est d'ailleurs celui de la production : il faudrait aussi le changer dans
la copie.

</details>

---

## Partie 6 : Désinstaller sans les fichiers

Six mois ont passé. La personne qui a déployé l'environnement de recette a changé d'équipe, et le
dossier `staging/` n'a jamais été versionné. On vous demande de libérer les ressources.

**6.1 - L'inventaire**

Sans utiliser les fichiers, listez ce qui appartient à l'application dans `countvisit-staging`.
Commencez par `kubectl get all`. Que manque-t-il dans cette liste ?

<details><summary>Correction</summary>

```bash
kubectl get all -n countvisit-staging
```

`get all` affiche les Pods, Services, Deployments, ReplicaSets et StatefulSets. Il n'affiche **pas**
le Secret, le ConfigMap ni le volume persistant. Il faut les demander explicitement :

```bash
kubectl get all,configmap,secret,pvc -n countvisit-staging
kubectl get all,configmap,secret,pvc -n countvisit-staging -l app=countvisit
```

Le filtre `-l app=countvisit` fonctionne ici parce que **nous** avons mis ce label sur chaque objet
(et le StatefulSet le recopie sur ses PVC). Sans cette discipline, il n'y a aucun moyen de savoir
quels objets forment « l'application ». Le ConfigMap `kube-root-ca.crt` est présent dans tous les
namespaces : il n'appartient pas à Countvisit.

</details>

**6.2 - Supprimer**

Supprimez l'application objet par objet (pas le namespace). Vérifiez ensuite qu'il ne reste rien.

<details><summary>Correction</summary>

```bash
kubectl delete -n countvisit-staging deployment/webapp statefulset/postgres \
  service/webapp service/postgres secret/pg-secret configmap/webapp-config
kubectl get all,configmap,secret,pvc -n countvisit-staging -l app=countvisit
```

```text
NAME                                    STATUS   VOLUME                                     CAPACITY
persistentvolumeclaim/data-postgres-0   Bound    pvc-8b2d4f6a-1c3e-4a5b-9d7f-2e4c6a8b0d1f   1Gi
```

Le PVC est toujours là, et avec lui le volume Longhorn (répliqué sur trois nœuds). Un StatefulSet ne
supprime jamais les volumes qu'il a créés : c'est une protection des données, mais aussi une source
classique de volumes oubliés.

```bash
kubectl delete pvc data-postgres-0 -n countvisit-staging
kubectl delete namespace countvisit-staging
```

Supprimer le namespace entier aurait tout emporté d'un coup, mais ce n'est possible que si
l'application est seule dans son namespace.

</details>

---

## Partie 7 : Le manifeste complet

Tous les objets peuvent tenir dans **un seul fichier**, séparés par `---`. Voici Countvisit en
version « Entreprise », prêt à déployer. Il est aussi disponible dans le dépôt des solutions :
`~/helm-solutions/lab01/countvisit.yaml`.

<details><summary>Le manifeste complet : countvisit.yaml</summary>

```yaml
# =============================================================================
#  Countvisit - toute l'application en un seul fichier (version « Entreprise »)
#  Déploiement : kubectl apply -n <namespace> -f countvisit.yaml
# =============================================================================
---
apiVersion: v1
kind: Secret
metadata:
  name: pg-secret
  labels:
    app: countvisit
type: Opaque
data:
  username: cG9zdGdyZXM=                 # postgres
  password: Q291bnR2aXNpdC0yMDI2         # Countvisit-2026
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
  labels:
    app: countvisit
data:
  PG_HOST: postgres
  PG_PORT: "5432"
  PG_USER: postgres
  PG_DB: countvisit
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    app: countvisit
    component: postgres
spec:
  clusterIP: None                        # Service headless, requis par le StatefulSet
  selector:
    app: countvisit
    component: postgres
  ports:
  - name: postgres
    port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  labels:
    app: countvisit
    component: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: countvisit
      component: postgres
  template:
    metadata:
      labels:
        app: countvisit
        component: postgres
    spec:
      containers:
      - name: postgres
        image: public.ecr.aws/wizetraining/postgres:16-alpine
        ports:
        - name: postgres
          containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: password
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: webapp-config
              key: PG_DB
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          periodSeconds: 5
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: pgdata                # PostgreSQL refuse un dossier qui contient lost+found
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: countvisit
    component: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: countvisit
      component: webapp
  template:
    metadata:
      labels:
        app: countvisit
        component: webapp
    spec:
      containers:
      - name: webapp
        image: public.ecr.aws/wizetraining/webapp-count-secure:v1
        ports:
        - name: http
          containerPort: 5000
        envFrom:
        - configMapRef:
            name: webapp-config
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
          secretName: pg-secret
          items:
          - key: password
            path: pg_password            # le fichier lu par l'application
---
apiVersion: v1
kind: Service
metadata:
  name: webapp
  labels:
    app: countvisit
    component: webapp
spec:
  type: NodePort
  selector:
    app: countvisit
    component: webapp
  ports:
  - name: http
    port: 80
    targetPort: http
    nodePort: 30080
```

</details>

**7.1 - Tout déployer en une commande**

Supprimez le namespace `countvisit-yaml` (son mot de passe ne correspond plus à celui du
manifeste), recréez-le, puis déployez toute l'application avec ce seul fichier. Vérifiez qu'elle
fonctionne.

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab01
cp ~/helm-solutions/lab01/countvisit.yaml .        # ou copiez le contenu ci-dessus
kubectl delete namespace countvisit-yaml
kubectl create namespace countvisit-yaml
kubectl apply -n countvisit-yaml -f countvisit.yaml
kubectl get pods,pvc -n countvisit-yaml
echo http://$NODE_IP:30080
```

Le compteur repart de 1 : la suppression du namespace a supprimé le volume de la base.

</details>

**7.2 - Un fichier unique résout-il nos problèmes ?**

Reprenez les difficultés rencontrées dans les Parties 3 à 6. Lesquelles ce fichier unique
résout-il ?

<details><summary>Réponse</summary>

Il simplifie le déploiement et la suppression (`kubectl delete -f countvisit.yaml`), à condition de
l'avoir encore. Pour le reste, rien ne change : les valeurs sont toujours écrites en dur, il faut
une copie par environnement, le mot de passe est en base64 dans le fichier, il n'y a ni version de
l'application dans son ensemble, ni historique, ni retour arrière global.

</details>

---

## Bilan

| Ce qui a été pénible | Ce que Helm apporte | Lab |
| --- | --- | --- |
| Appliquer les fichiers dans le bon ordre | une seule commande installe tous les objets, dans un ordre connu | 02, 03 |
| Valeurs en dur, une copie des fichiers par environnement | un **chart** paramétré + un fichier de **valeurs** par environnement | 03 |
| Encoder le mot de passe en base64 à la main | fonctions de template (`b64enc`), mot de passe généré | 03, 06 |
| Port de nœud ou noms en conflit entre deux installations | noms et paramètres dérivés du nom de la **release** | 03, 05 |
| Le fichier et le cluster divergent, pas d'historique global | **révisions**, `helm history`, `helm rollback` | 04 |
| Désinstaller sans savoir ce qui appartient à l'application | la release connaît ses objets : `helm uninstall` | 02, 04 |
| Les Pods ne redémarrent pas quand la configuration change | annotation de **checksum** dans le chart | 06 |
| La connaissance de l'application est hors des fichiers | sondes, volumes et conventions rangés **dans** le chart | 03, 05 |
| Une opération à faire avant une mise à jour (sauvegarde) | **hooks** Helm | 09 |
| Partager l'application avec d'autres équipes | chart empaqueté et publié dans un registre | 10 |

Le volume persistant oublié, en revanche, restera un sujet : vous verrez au Lab 04 que Helm ne
supprime pas non plus les PVC créés par un StatefulSet.

🧹 **Nettoyage** :

```bash
kubectl delete namespace countvisit-yaml
kubectl get namespace | grep countvisit          # plus rien
```

Gardez le dossier `~/helm-labs/lab01` : ses manifestes serviront de point de départ au Lab 03.

---

## ✅ État attendu en fin de lab

* les namespaces `countvisit-yaml` et `countvisit-staging` n'existent plus ;
* le dossier `~/helm-labs/lab01` contient vos cinq fichiers `0*.yaml`, le dossier `staging/` et
  `countvisit.yaml` ;
* vous avez votre liste personnelle de ce qui a été pénible.

---

## Points clés

* Avec `kubectl apply`, une application n'existe pas en tant que telle : Kubernetes ne voit que des
  objets indépendants (Secret, ConfigMap, Services, StatefulSet, Deployment).
* Une seule décision (« passer à l'image sécurisée », « changer le mot de passe ») touche plusieurs
  objets et demande de connaître l'application.
* Un Secret modifié ne redémarre aucun Pod, et PostgreSQL ne lit son mot de passe initial qu'une
  fois.
* Un port de nœud est unique dans tout le cluster ; un nom d'objet, seulement dans son namespace.
* `kubectl get all` n'affiche ni les Secrets, ni les ConfigMaps, ni les PVC. Un StatefulSet ne
  supprime jamais ses volumes.
* Dupliquer les fichiers par environnement, c'est multiplier les corrections et les oublis.
