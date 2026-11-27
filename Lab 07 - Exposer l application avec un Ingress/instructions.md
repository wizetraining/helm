# LAB 07 - Exposer l'application avec un Ingress

> **Cluster :** `cluster-app` (contexte `cluster-app`) | **Durée : ~45 min**
> **Prérequis :** Lab 06 terminé : release `countvisit` dans le namespace `countvisit`, chart dans
> `~/helm-labs/lab06/countvisit`. Variable `NODE_IP` dans `~/formation.env`.

Jusqu'ici, Countvisit est exposée par un Service `NodePort` : on y accède par l'IP d'un nœud et un
port entre 30000 et 32767. C'est pratique pour un lab, pas pour des utilisateurs. En production, on
publie les applications web derrière un **contrôleur Ingress** : un reverse-proxy unique, exposé par
**une seule** adresse, qui route chaque requête vers le bon Service selon le nom d'hôte et le
chemin.

Ce lab a deux volets Helm :

* **consommer** un chart d'infrastructure : le contrôleur Ingress **Traefik**, installé depuis son
  dépôt officiel ;
* **faire évoluer** votre chart : l'objet `Ingress` devient un composant **optionnel**, activé par
  une valeur. Un développeur sans contrôleur Ingress garde son `NodePort`, la production active
  l'Ingress.

```text
                         navigateur
                             │  http(s)://countvisit.<INGRESS_IP>.nip.io
                             ▼
  ┌───────────── namespace traefik ─────────────┐
  │  Service traefik (LoadBalancer, MetalLB)     │   INGRESS_IP = 192.168.56.200
  │  Pod traefik : lit les objets Ingress        │
  └──────────────────────┬──────────────────────┘
                         ▼
  ┌──────────── namespace countvisit ───────────┐
  │  Ingress countvisit ─▶ Service countvisit-webapp (ClusterIP) ─▶ Pods
  └─────────────────────────────────────────────┘
```

## Objectifs

1. Installer un contrôleur Ingress avec Helm et identifier son point d'entrée.
2. Écrire un template **optionnel** (`if`), avec des listes (`range`) et des blocs facultatifs
   (`with`).
3. Comprendre la portée de `.` dans une boucle et l'usage de `$`.
4. Basculer la release de `NodePort` vers l'Ingress avec un fichier de valeurs dédié.
5. Activer HTTPS avec un certificat stocké dans un Secret TLS.

**Documentation utile :** [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Chart Traefik](https://github.com/traefik/traefik-helm-chart) · [Traefik et les Ingress Kubernetes](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) · [Contrôle de flux (if, with, range)](https://helm.sh/docs/chart_template_guide/control_structures/) · [Variables](https://helm.sh/docs/chart_template_guide/variables/)

---

## Partie 1 : Installer le contrôleur Ingress

Kubernetes ne fournit aucun contrôleur Ingress : il faut en installer un. Nous prenons **Traefik**,
installé avec son chart officiel.

> 🔎 **Attention - pourquoi pas Ingress NGINX ?** Pendant des années, Ingress NGINX a été le choix
> par défaut. Le projet a été **retiré** par Kubernetes en mars 2026 : plus aucune version, plus
> aucun correctif de sécurité. On ne l'installe donc plus sur un nouveau cluster. Pour le futur, le
> successeur désigné de l'API Ingress est la **Gateway API**, que Traefik sait aussi servir.

**1.1 - Le dépôt et les valeurs du chart**

Ajoutez le dépôt `traefik` (`https://traefik.github.io/charts`) et mettez-le à jour. Avant
d'installer, regardez trois choses dans les valeurs par défaut du chart :

* le type du Service qui expose Traefik ;
* si le chart crée une `IngressClass`, et si elle est marquée « par défaut » ;
* les ports exposés.

<details><summary>Correction</summary>

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update traefik
helm search repo traefik/traefik

helm show values traefik/traefik | grep -A5 "^ingressClass:" | grep -v "^ *#"
helm show values traefik/traefik | grep -B2 -A3 "type: LoadBalancer"
helm show values traefik/traefik | grep -E "^  (web|websecure):" -A12 | grep -E "^  web|exposedPort:"
```

```text
ingressClass:  # @schema additionalProperties: false
  enabled: true
  isDefaultClass: true
  name: ""
  web:
    exposedPort: 80
  websecure:
    exposedPort: 443
```

* Le Service est de type `LoadBalancer` : sur `cluster-app`, MetalLB lui attribuera une IP du pool
  `192.168.56.200-250`.
* Le chart crée une `IngressClass` nommée `traefik` et la déclare **par défaut** : un Ingress sans
  `ingressClassName` sera pris en charge par Traefik.
* Deux points d'entrée : `web` (port 80) et `websecure` (port 443).

Les valeurs par défaut conviennent : on installe sans aucune surcharge.

</details>

**1.2 - Installer Traefik**

Installez la release `traefik` dans un namespace `traefik`, créé par Helm. Attendez que le Pod soit
prêt, puis retrouvez l'**IP externe** du Service et l'`IngressClass` créée.

<details><summary>Correction</summary>

```bash
helm install traefik traefik/traefik -n traefik --create-namespace --wait

kubectl get pods,svc -n traefik
kubectl get ingressclass
```

```text
NAME              TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)
service/traefik   LoadBalancer   172.17.31.88   192.168.56.200   80:31744/TCP,443:30215/TCP

NAME                CONTROLLER                      PARAMETERS   AGE
traefik (default)   traefik.io/ingress-controller   <none>       40s
```

L'IP externe vient de MetalLB. C'est l'**unique** point d'entrée HTTP du cluster : toutes les
applications exposées par Ingress passeront par elle.

</details>

**1.3 - L'adresse de l'application**

Rangez l'IP externe de Traefik dans la variable `INGRESS_IP`. Le nom de domaine de Countvisit
n'existe dans aucun DNS : nous utilisons le service public **nip.io**, qui résout tout nom de la
forme `<texte>.<IP>.nip.io` vers `<IP>`. Définissez `HOST_APP=countvisit.<INGRESS_IP>.nip.io`, et
ajoutez les deux variables à `~/formation.env`.

Interrogez enfin Traefik directement par son IP. Que répond-il, et pourquoi ?

<details><summary>Correction</summary>

```bash
INGRESS_IP=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
cat >> ~/formation.env <<EOF
export INGRESS_IP=$INGRESS_IP
export HOST_APP=countvisit.$INGRESS_IP.nip.io
EOF
source ~/formation.env
echo $INGRESS_IP $HOST_APP

nslookup $HOST_APP              # doit répondre l'adresse de INGRESS_IP

curl -i http://$INGRESS_IP/
```

```text
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8

404 page not found
```

C'est Traefik qui répond : le contrôleur fonctionne, mais aucune règle ne correspond à cette
requête. Il n'y a encore aucun Ingress dans le cluster.

🔎 **Attention** - certaines box et certains DNS d'entreprise refusent les réponses DNS qui pointent
vers une adresse privée (protection contre le *DNS rebinding*). Si `nslookup` ne répond rien,
contournez le DNS :

* avec curl : `curl --resolve $HOST_APP:80:$INGRESS_IP http://$HOST_APP/` ;
* pour le navigateur : ajoutez la ligne `<INGRESS_IP> countvisit.<INGRESS_IP>.nip.io` au fichier
  `/etc/hosts` (droits administrateur).

</details>

---

## Partie 2 : Un Ingress optionnel dans le chart

Partez d'une copie de votre chart du Lab 06 et passez sa version à `0.4.0` :

```bash
mkdir -p ~/helm-labs/lab07 && cd ~/helm-labs/lab07
cp -R ~/helm-labs/lab06/countvisit .
sed -i.bak 's/^version: .*/version: 0.4.0/' countvisit/Chart.yaml && rm countvisit/Chart.yaml.bak
```

L'équipe réseau vous transmet l'Ingress qu'elle utilise pour une application équivalente :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: countvisit
spec:
  ingressClassName: traefik
  tls:
  - secretName: countvisit-tls
    hosts:
    - countvisit.example.com
  rules:
  - host: countvisit.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: countvisit-webapp
            port:
              number: 80
```

**2.1 - Les valeurs**

Avant d'écrire le template, décidez de ce qui doit être paramétrable. Ajoutez à `values.yaml`, sous
`webapp`, un bloc `ingress` avec :

* `enabled` : `false` par défaut ;
* `className` : `traefik` ;
* `annotations` : vide par défaut (chaque contrôleur a ses propres annotations) ;
* `hosts` : une **liste** d'hôtes, chacun avec sa liste de chemins ;
* `tls` : une liste vide par défaut.

<details><summary>Correction - extrait de values.yaml</summary>

```yaml
webapp:
  # ... image et service inchangés ...
  ingress:
    enabled: false
    className: traefik
    annotations: {}
    hosts:
      - host: countvisit.local
        paths:
          - /
    tls: []
    # tls:
    #   - secretName: countvisit-tls
    #     hosts:
    #       - countvisit.local
```

Une liste d'hôtes plutôt qu'un seul nom : la même application peut répondre sous plusieurs noms
(`countvisit.example.com` et `www.countvisit.example.com`, par exemple). C'est aussi la structure
qu'utilise l'échafaudage de `helm create`, donc celle que les utilisateurs de charts connaissent.

Le bloc `tls` reprend exactement la structure attendue par Kubernetes : le template pourra le
recopier tel quel.

</details>

**2.2 - Le template**

Créez `templates/ingress.yaml` à partir du manifeste de l'équipe réseau :

* le fichier entier n'est généré que si `webapp.ingress.enabled` vaut `true` ;
* `ingressClassName` n'apparaît que si `className` est renseigné (`with`) ;
* les annotations et le bloc `tls` n'apparaissent que s'ils sont renseignés, recopiés avec `toYaml` ;
* les règles sont produites par une boucle `range` sur les hôtes, puis sur les chemins ;
* le nom de l'Ingress et celui du Service utilisent le helper `countvisit.fullname` ;
* les labels communs sont posés comme sur les autres objets.

<details><summary>Correction - templates/ingress.yaml</summary>

```yaml
{{- if .Values.webapp.ingress.enabled }}
{{- $fullname := include "countvisit.fullname" . -}}
{{- $port := .Values.webapp.service.port -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ $fullname }}
  labels:
    {{- include "countvisit.labels" . | nindent 4 }}
  {{- with .Values.webapp.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  {{- with .Values.webapp.ingress.className }}
  ingressClassName: {{ . }}
  {{- end }}
  {{- with .Values.webapp.ingress.tls }}
  tls:
    {{- toYaml . | nindent 4 }}
  {{- end }}
  rules:
  {{- range .Values.webapp.ingress.hosts }}
  - host: {{ .host | quote }}
    http:
      paths:
      {{- range .paths }}
      - path: {{ . }}
        pathType: Prefix
        backend:
          service:
            name: {{ $fullname }}-webapp
            port:
              number: {{ $port }}
      {{- end }}
  {{- end }}
{{- end }}
```

</details>

**2.3 - 🩺 La portée du point dans une boucle**

Un collègue a écrit la ligne du Service ainsi, directement dans la boucle :

```yaml
            name: {{ include "countvisit.fullname" . }}-webapp
```

Activez l'Ingress dans un rendu (`helm template ... --set webapp.ingress.enabled=true`). Que se
passe-t-il ? Pourquoi le template de la correction calcule-t-il `$fullname` et `$port` **avant**
les boucles ?

<details><summary>Réponse</summary>

```text
Error: countvisit/templates/ingress.yaml:32:21
  executing "countvisit/templates/ingress.yaml" at <include "countvisit.fullname" .>:
    error calling include:
countvisit/templates/_helpers.tpl:15:14
  executing "countvisit.fullname" at <.Values.fullnameOverride>:
    can't evaluate field Values in type string
```

À l'intérieur d'un `range` (comme d'un `with`), le point `.` ne désigne plus le contexte racine,
mais **l'élément courant** : d'abord un hôte (`{host, paths}`), puis un chemin (`"/"`). Le helper
reçoit un chemin à la place du contexte, et `.Values` n'existe pas dans une simple chaîne.

Deux solutions :

* calculer les valeurs **avant** la boucle et les ranger dans des variables (`$fullname`, `$port`),
  qui restent visibles dans les blocs imbriqués ;
* utiliser `$`, qui désigne **toujours** le contexte racine du template :
  `{{ include "countvisit.fullname" $ }}`.

</details>

**2.4 - Valider sans déployer**

Vérifiez avec `helm template` que :

* par défaut, aucun Ingress n'est produit ;
* avec `--set webapp.ingress.enabled=true`, l'Ingress apparaît avec l'hôte `countvisit.local` et la
  classe `traefik` ;
* avec `--set webapp.ingress.className=""`, le champ `ingressClassName` disparaît.

Lancez aussi `helm lint`.

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab07
helm lint countvisit

helm template countvisit countvisit | grep "kind: Ingress"            # rien
helm template countvisit countvisit --set webapp.ingress.enabled=true \
  --show-only templates/ingress.yaml
helm template countvisit countvisit --set webapp.ingress.enabled=true \
  --set webapp.ingress.className="" --show-only templates/ingress.yaml | grep ingressClassName   # rien
```

Avec Ingress désactivé, `--show-only templates/ingress.yaml` renvoie une erreur
(`could not find template`) : le fichier n'a rien produit, Helm ne l'affiche pas.

💡 Si votre chart a un `values.schema.json` (Lab 06), ajoutez-y le bloc `ingress`, sinon une faute
de frappe dans `hosts` passera inaperçue. La solution du lab le fait (`host` obligatoire dans
chaque élément de `hosts`).

</details>

---

## Partie 3 : Basculer la release sur l'Ingress

**3.1 - Un fichier de valeurs pour l'exposition**

Créez `~/helm-labs/lab07/values-ingress.yaml` qui :

* repasse le Service de l'application en `ClusterIP` (il n'a plus à être joignable de l'extérieur) ;
* annule le `nodePort` 30080 fixé aux Labs 05 et 06 : depuis le Lab 06, le chart refuse un
  `nodePort` sur un Service qui n'est pas de type `NodePort` ;
* active l'Ingress, avec la classe `traefik` et l'hôte `$HOST_APP`.

Un fichier de valeurs peut-il lire la variable `HOST_APP` de votre shell ?

<details><summary>Correction - values-ingress.yaml</summary>

```bash
echo $HOST_APP          # countvisit.192.168.56.200.nip.io, par exemple
```

```yaml
webapp:
  service:
    type: ClusterIP
    nodePort: ""                                   # annule le 30080 des labs précédents
  ingress:
    enabled: true
    className: traefik
    hosts:
      - host: countvisit.192.168.56.200.nip.io     # votre HOST_APP
        paths:
          - /
```

Non : un fichier de valeurs est du YAML statique, Helm ne remplace aucune variable
d'environnement. Deux options :

* écrire la vraie valeur dans le fichier, comme ici ;
* la passer en ligne de commande, où c'est le shell qui la remplace :
  `--set "webapp.ingress.hosts[0].host=$HOST_APP"`.

Sans la ligne `nodePort: ""`, l'upgrade échouerait : la valeur `30080`, fournie aux révisions
précédentes, serait réappliquée par `--reset-then-reuse-values`, et le `fail` ajouté au Lab 06
refuserait un `nodePort` sur un Service `ClusterIP`.

</details>

**3.2 - L'upgrade**

Mettez à jour la release `countvisit` avec votre chart `0.4.0` et le fichier `values-ingress.yaml`,
en conservant les valeurs déjà fournies aux labs précédents. Vérifiez ensuite l'Ingress, le type du
Service et les notes de la release.

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab07
helm upgrade countvisit ./countvisit -n countvisit \
  --reset-then-reuse-values -f values-ingress.yaml --wait

kubectl get ingress,svc -n countvisit
helm get notes countvisit -n countvisit
```

```text
NAME                                   CLASS     HOSTS                              ADDRESS          PORTS
ingress.networking.k8s.io/countvisit   traefik   countvisit.192.168.56.200.nip.io   192.168.56.200   80

NAME                          TYPE        CLUSTER-IP      PORT(S)
service/countvisit-postgres   ClusterIP   None            5432/TCP
service/countvisit-webapp     ClusterIP   172.17.12.40    80/TCP
```

`--reset-then-reuse-values` repart des valeurs par défaut du **nouveau** chart, réapplique celles
fournies aux révisions précédentes, puis le nouveau fichier par-dessus (Lab 04). C'est ce qu'il
faut quand le chart lui-même a changé : avec `--reuse-values`, les nouvelles valeurs par défaut du
chart (le bloc `ingress`) seraient ignorées.

Les notes affichent maintenant l'adresse de l'application :

```text
Adresse de l'application (Ingress) :
  http://countvisit.192.168.56.200.nip.io/
```

Le champ `ADDRESS` de l'Ingress est rempli par Traefik : c'est le signe qu'il a pris la règle en
charge.

</details>

**3.3 - Tester**

Ouvrez `http://$HOST_APP` dans le navigateur et rechargez plusieurs fois. Testez aussi avec `curl`.
L'ancien accès par `NodePort` fonctionne-t-il encore ?

<details><summary>Correction</summary>

```bash
curl -s http://$HOST_APP/ | grep -i "<title>"
curl -s --resolve $HOST_APP:80:$INGRESS_IP http://$HOST_APP/ | grep -i "<title>"   # si nip.io est bloqué
```

Le compteur continue là où il en était : seule l'exposition a changé, la base et ses données sont
les mêmes.

L'ancien `NodePort` ne répond plus : le Service est maintenant de type `ClusterIP`, joignable
seulement depuis le cluster. Tout le trafic externe passe par Traefik.

</details>

---

## Partie 4 : HTTPS

**4.1 - Le certificat**

Générez un certificat **auto-signé** pour `$HOST_APP`, valable un an, puis rangez-le dans un Secret
de type TLS nommé `countvisit-tls`, dans le namespace de l'application.

<details><summary>Correction</summary>

```bash
cd ~/helm-labs/lab07
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=$HOST_APP" -addext "subjectAltName=DNS:$HOST_APP"

kubectl create secret tls countvisit-tls -n countvisit --cert=tls.crt --key=tls.key
kubectl get secret countvisit-tls -n countvisit
```

Le Secret est créé **hors du chart**, à la main. C'est voulu : un certificat a sa propre durée de
vie et ne doit pas être régénéré à chaque `helm upgrade`. En production, c'est
[cert-manager](https://cert-manager.io/) qui crée et renouvelle ces Secrets, à partir d'une simple
annotation sur l'Ingress.

</details>

**4.2 - Activer TLS**

Activez TLS sur l'Ingress **sans modifier** `values-ingress.yaml` : créez un second fichier
`values-tls.yaml`, et passez les deux fichiers à `helm upgrade`. Dans quel ordre ? Testez en HTTPS.

<details><summary>Correction - values-tls.yaml</summary>

```yaml
webapp:
  ingress:
    tls:
      - secretName: countvisit-tls
        hosts:
          - countvisit.192.168.56.200.nip.io     # votre HOST_APP
```

```bash
helm upgrade countvisit ./countvisit -n countvisit \
  --reuse-values -f values-ingress.yaml -f values-tls.yaml --wait

curl -k https://$HOST_APP/ | grep -i "<title>"
curl -kv https://$HOST_APP/ 2>&1 | grep "subject:"
helm get notes countvisit -n countvisit | grep https
```

Les fichiers sont fusionnés **dans l'ordre** : le dernier l'emporte en cas de conflit. Ici,
`values-tls.yaml` n'ajoute qu'une clé (`tls`) : les deux fichiers se complètent. Les **maps** sont
fusionnées clé par clé, mais une **liste** est remplacée en entier : si `values-tls.yaml` redéfinissait
`hosts`, sa liste remplacerait celle de `values-ingress.yaml`.

`-k` demande à curl d'accepter un certificat auto-signé. Dans le navigateur, acceptez
l'avertissement de sécurité.

</details>

**4.3 - Et en HTTP ?**

Que répond maintenant `http://$HOST_APP` ? Comment obtenir une redirection automatique de HTTP vers
HTTPS ?

<details><summary>Réponse</summary>

```bash
curl -i http://$HOST_APP/ | head -1
```

```text
HTTP/1.1 200 OK
```

L'application répond toujours en HTTP, en clair : Traefik sert l'Ingress sur ses deux points
d'entrée, `web` (80) et `websecure` (443). Le bloc `tls` **ajoute** HTTPS, il ne retire pas HTTP.

La redirection de HTTP vers HTTPS se règle **dans le contrôleur**, pas dans votre chart : c'est une
option du point d'entrée `web` de Traefik, valable pour toutes les applications du cluster.

```bash
helm show values traefik/traefik | grep -B3 -A6 "redirections:"

helm upgrade traefik traefik/traefik -n traefik --reuse-values --wait \
  --set ports.web.http.redirections.entryPoint.to=websecure \
  --set ports.web.http.redirections.entryPoint.scheme=https \
  --set ports.web.http.redirections.entryPoint.permanent=true

curl -i http://$HOST_APP/ | head -2
```

```text
HTTP/1.1 301 Moved Permanently
Location: https://countvisit.192.168.56.200.nip.io/
```

Chaque application n'a plus à s'en occuper.

Les Labs 10 et 11 testent leurs releases en HTTP simple : revenez à la configuration d'origine de
Traefik.

```bash
helm rollback traefik -n traefik --wait
curl -s -o /dev/null -w "%{http_code}\n" http://$HOST_APP/      # 200
```

</details>

🧹 **Nettoyage** : rien à supprimer. Gardez Traefik, la release `countvisit`, les fichiers
`values-ingress.yaml`, `values-tls.yaml`, `tls.crt` et `tls.key` : ils resservent au Lab 08.

---

## ✅ État attendu en fin de lab

* la release `traefik` tourne dans le namespace `traefik`, avec une IP de MetalLB (`INGRESS_IP`) ;
* `~/formation.env` contient `INGRESS_IP` et `HOST_APP` ;
* la release `countvisit` utilise le chart `0.4.0` : Service `countvisit-webapp` en `ClusterIP`,
  Ingress `countvisit` de classe `traefik` ;
* `https://$HOST_APP` affiche Countvisit (certificat auto-signé).

---

## Points clés

* Un chart d'infrastructure s'installe comme un autre : `helm show values` d'abord, pour savoir ce
  que le chart fait par défaut (ici : Service `LoadBalancer`, `IngressClass` par défaut).
* Un composant optionnel = un fichier entier sous `{{- if .Values.xxx.enabled }}`.
* `with` n'écrit un bloc que si la valeur est renseignée ; `toYaml` recopie une structure telle
  quelle, `nindent` la place à la bonne indentation.
* Dans `range` et `with`, `.` est l'élément courant : rangez avant la boucle ce dont vous avez
  besoin dans des variables, ou utilisez `$` pour revenir au contexte racine.
* Un fichier de valeurs ne lit pas les variables d'environnement ; `--set` si, via le shell.
* Plusieurs `-f` : fusion dans l'ordre, maps fusionnées, listes remplacées.
* Les certificats vivent hors du chart (Secret créé à la main, ou par cert-manager).

---

## Solution

Le chart complet de ce lab, et les deux fichiers de valeurs :

```bash
ls ~/helm-solutions/lab07/
# countvisit/  values-ingress.yaml  values-tls.yaml
```

Pensez à remplacer `192.168.56.200` par votre `INGRESS_IP` dans les deux fichiers de valeurs.
