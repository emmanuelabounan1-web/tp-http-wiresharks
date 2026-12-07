# Compte rendu : observer HTTP, du navigateur à Wireshark

**Environnement :** Windows, XAMPP (Apache 2.4.65, PHP 8.5.12), Google Chrome 158, Wireshark 5.0.0.
**Serveur local :** `http://localhost/mondossier/` (HTTP sans HTTPS, pour observer les échanges en clair).
**Fichiers de test :** `formulaire.php`, `redirige.php` (et `test.html` pour le cache).

---

## 1. Observation dans le navigateur (outils de développement, onglet Réseau)

### Tableau 1 : requête simple `GET /mondossier/formulaire.php`

| Élément | Où le trouver | Valeur observée |
|---|---|---|
| Méthode | En-têtes, ligne de requête | GET |
| URL complète | En-têtes | http://localhost/mondossier/formulaire.php |
| Code de statut | En-têtes, ligne de statut | 200 OK |
| Version HTTP | En-têtes (affichage brut) | HTTP/1.1 |
| Host | En-têtes de requête | localhost |
| User-Agent | En-têtes de requête | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36 |
| Content-Type | En-têtes de réponse | text/html; charset=UTF-8 |
| Content-Length | En-têtes de réponse | 355 |
| Server | En-têtes de réponse | Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12 |
| Durée totale | Délais (Timing) | 6,36 ms |

### Autres observations

- **Formulaire GET :** le nom saisi apparaît dans la barre d'adresse (`formulaire.php?nom=...`). Il est visible dans la rubrique Charge utile (paramètres de chaîne de requête).
- **Formulaire POST :** la méthode est POST, l'URL ne contient pas le nom. Le nom se trouve dans le corps de la requête (Données de formulaire). L'en-tête `Content-Type` de la requête vaut `application/x-www-form-urlencoded`.
- **Erreur 404 :** `absent.php` renvoie le code **404 Not Found**. Le navigateur affiche la page d'erreur d'Apache (« The requested URL was not found on this server »).
- **Redirection :** `redirige.php` répond **302 Found** avec l'en-tête `Location: formulaire.php`. Le serveur demande au navigateur d'aller vers `formulaire.php`, puis le navigateur effectue une nouvelle requête (200 OK).
- **Cache :** avec le cache activé, le second chargement de `test.html` renvoie **304 Not Modified**. Le navigateur envoie `If-Modified-Since`, et le serveur répond que la ressource n'a pas changé : il ne renvoie pas le contenu.

---

## 2. Observation avec Wireshark

Capture sur l'interface *Adapter for loopback traffic capture*, avec le filtre de capture `tcp port 80`, puis filtre d'affichage `http`.

### Tableau 2 : les couches de la requête `GET /mondossier/formulaire.php`

| Couche | Ligne dans Wireshark | Information relevée |
|---|---|---|
| Accès réseau | Null/Loopback | Encapsulation NULL/Loopback, famille IPv6, trame de 812 octets |
| Internet | Internet Protocol Version 6 | Source `::1`, destination `::1` (localhost en IPv6) |
| Transport | Transmission Control Protocol | Port source 57921, port destination 80 |
| Application | Hypertext Transfer Protocol | `GET /mondossier/formulaire.php HTTP/1.1`, `Host: localhost` |

### Poignée de main TCP (filtre `tcp.port == 80`)

Les trois premiers paquets de la connexion (port client 57921) :

1. `57921 → 80 [SYN] Seq=0`
2. `80 → 57921 [SYN, ACK] Seq=0 Ack=1`
3. `57921 → 80 [ACK] Seq=1 Ack=1`

Schéma du dialogue complet :

```
  Client (::1, port 57921)            Serveur Apache (::1, port 80)
        |                                      |
        |------------- SYN ------------------>|   1. le client demande la connexion
        |<------------ SYN, ACK ---------------|   2. le serveur accepte
        |------------- ACK ------------------>|   3. le client confirme
        |                                      |   (connexion ouverte)
        |---- GET /mondossier/formulaire.php ->|
        |<--- HTTP/1.1 200 OK (text/html) -----|
        |                                      |
        |<------------ FIN, ACK ---------------|   fermeture, environ 5 s plus tard
        |------------- ACK ------------------>|   (Keep-Alive: timeout=5)
        |------------- FIN, ACK -------------->|
        |<------------ ACK --------------------|
```

La fermeture arrive environ 5 secondes après la réponse : c'est la valeur `Keep-Alive: timeout=5` envoyée par le serveur.

### Flux TCP suivi (Suivre > Flux TCP, `tcp.stream eq 19`)

La requête (en rouge) et la réponse (en bleu) apparaissent en texte clair.

![Flux TCP suivi dans Wireshark](flux-tcp.png)

Comparaison avec l'onglet Réseau du navigateur : les informations sont les mêmes (méthode GET, `Host`, `User-Agent`, `200 OK`, `Content-Length: 355`, `Keep-Alive`). Le navigateur les présente déjà décodées, alors que Wireshark montre le texte exact qui circule sur le réseau.

### Données d'un formulaire POST

Filtre `http.request.method == "POST"`, section *HTML Form URL Encoded* : `Form item: "nom" = "kossi"`. La valeur saisie circule en clair dans le corps de la requête.

### Résolution DNS

Commande `nslookup www.wikipedia.org`, puis filtre `dns` :

- Requête : `Standard query A www.wikipedia.org`, de `192.168.1.72` vers le serveur DNS `192.168.1.254`.
- Réponse : `www.wikipedia.org CNAME dyna.wikimedia.org`, adresse `185.15.59.224` (et `2a02:ec80:300:ed1a::1` en IPv6).
- `nslookup` affiche les mêmes valeurs (nom `dyna.wikimedia.org`, alias `www.wikipedia.org`, adresse `185.15.59.224`).

### Ce que change HTTPS

Ouverture de `https://fr.wikipedia.org`, filtre `tls` :

- Le paquet **Client Hello** (TLS 1.3, port 443) montre `SNI=fr.wikipedia.org` : le nom du site reste visible.
- Les paquets **Application Data** sont chiffrés : leur contenu est illisible.

La capture HTTP est enregistrée dans `captures/tp2-http.pcapng`.

---

## 3. Réponses aux questions

### 1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?

HTTP est sans état parce que chaque requête est indépendante : le serveur ne garde aucune mémoire de la requête précédente. Il traite chaque requête comme si elle venait d'un inconnu.
Pour reconnaître un visiteur, on ajoute un état par-dessus HTTP : le serveur envoie un identifiant de session dans l'en-tête `Set-Cookie`, et le navigateur le renvoie à chaque requête dans l'en-tête `Cookie`. C'est le principe des sessions (par exemple `PHPSESSID` en PHP) ou des jetons d'authentification.

### 2. Où se trouvent les données d'un formulaire envoyé en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?

- **GET :** les données sont dans l'URL, après `?` (par exemple `?nom=abounan`). Elles sont visibles dans la barre d'adresse, l'historique et les journaux du serveur.
- **POST :** les données sont dans le corps de la requête (`nom=kossi`, avec `Content-Type: application/x-www-form-urlencoded`). Elles n'apparaissent pas dans l'URL.

Aucune des deux n'est sûre sans HTTPS : Wireshark a montré que le corps d'une requête POST se lit en clair sur le réseau. POST évite seulement d'afficher les données dans l'URL.

### 3. Que contient la réponse à une requête HEAD ? (test avec `curl.exe -I`)

La réponse à HEAD contient **uniquement la ligne de statut et les en-têtes**, sans corps. Résultat du test `curl.exe -I http://localhost/mondossier/redirige.php` :

```
HTTP/1.1 302 Found
Date: Sun, 06 Dec 2026 04:16:36 GMT
Server: Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12
X-Powered-By: PHP/8.5.12
Location: formulaire.php
Content-Type: text/html; charset=UTF-8
```

On obtient les mêmes en-têtes qu'avec GET, mais sans contenu : HEAD sert à vérifier l'existence d'une ressource ou à lire ses métadonnées sans la télécharger.

### 4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?

Il faut **trois paquets** (poignée de main en trois temps) :

1. **SYN** : le client demande l'ouverture et propose son numéro de séquence initial.
2. **SYN, ACK** : le serveur accepte, confirme le numéro du client et propose le sien.
3. **ACK** : le client confirme à son tour. La connexion est ouverte et les données peuvent circuler.

### 5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?

- **Visible :** les adresses IP source et destination, les ports (443), les en-têtes TCP, la négociation TLS (le Client Hello, la version TLS 1.3, le nom du site dans le SNI : `fr.wikipedia.org`), ainsi que la taille et le moment des paquets. Les requêtes DNS, si elles ne sont pas chiffrées, révèlent aussi les sites visités.
- **Caché :** tout le contenu applicatif, dans les paquets *Application Data* chiffrés : le chemin et l'URL complète, les en-têtes HTTP, les cookies, les données de formulaire et la page reçue.

---

## 4. Livrables

- [x] `formulaire.php` et `redirige.php`
- [x] Capture Wireshark : `captures/tp2-http.pcapng`
- [x] Compte rendu : `compte-rendu-monitoring-httpd.md`
- [x] Les deux tableaux remplis
- [x] Le schéma de la poignée de main TCP
- [x] La capture d'écran du flux TCP suivi (`flux-tcp.png`)
