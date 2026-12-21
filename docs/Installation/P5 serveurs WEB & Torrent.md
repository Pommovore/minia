Voici un guide complet et détaillé pour mettre en place une infrastructure sécurisée sur **Fedora Server** avec **Podman**. Chaque étape est décomposée et accompagnée d'une explication du _pourquoi_ de chaque réglage.

Sur Fedora Server, la méthode la plus propre et native pour gérer des conteneurs au démarrage du PC est d'utiliser **Podman + `podman-compose`** (très proche de Docker Compose, donc plus facile à lire et à maintenir au début).
### Vue d'ensemble de l'architecture

Créer deux « bulles » (conteneurs et réseaux) totalement étanches sur le Bosgame M5 :

1. **La bulle Web (`stack-web`)** : **Caddy** (le gardien à l'entrée qui gère le HTTPS) + **CrowdSec** (le vigile qui lit les logs et bloque les attaques) + le serveur web.

2. **La bulle Torrent (`stack-torrent`)** : **Gluetun** (un tunnel VPN WireGuard) + **qBittorrent** (qui passe _exclusivement_ par ce tunnel).

Le serveur IA (`halogen-flash-server`) restera complètement à l'écart, dans son propre coin, sans aucun lien réseau avec ces deux bulles.
### Étape 1 : Préparer Fedora Server et un utilisateur dédié

Créer la structure de dossiers dans `/home/apps`

Ne **jamais** faire tourner les services web ou torrent en tant que `root` (l'administrateur suprême). Utiliser un utilisateur standard appelé `apps`. Si un pirate parvient à compromettre le site web, il sera bloqué dans cet utilisateur sans pouvoir toucher au système.

Se connecter en SSH sur le Fedora Server et lancer ces commandes :

```shell
# À faire depuis le compte 'apps' :
mkdir -p ~/stacks/{web,torrent}
mkdir -p ~/stacks/web/{caddy_data,caddy_config,crowdsec_db,crowdsec_config,site}
mkdir -p ~/stacks/torrent/{gluetun,qbittorrent,downloads}
```

_Vérification :_ saisir `ls -la ~/stacks/web ~/stacks/torrent` — tous les sous-dossiers créés doivent apparaître et appartenir à l'utilisateur `apps`.

### Étape 2 : La bulle Torrent (Gluetun + qBittorrent)

**Le concept clé :** qBittorrent n'aura **pas de carte réseau à lui**. Il sera branché directement sur le conteneur **Gluetun** (qui gère le VPN). Si le VPN tombe en panne, qBittorrent n'a plus d'Internet du tout : c'est un _kill-switch_ physique impossible à contourner.

Créer le fichier `~/stacks/torrent/compose.yml` :

```
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    # Droits minimaux nécessaires uniquement pour créer le tunnel VPN (tun)
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    ports:
      # Exposer l'interface web de qBittorrent UNIQUEMENT sur le réseau local (localhost/LAN)
      # Remplacer 127.0.0.1 par l'IP locale du serveur (ex: 192.168.1.50) pour y accéder depuis un autre PC
      - "127.0.0.1:8080:8080"
    environment:
      - VPN_SERVICE_PROVIDER=custom # Ou protonvpn, mullvad, airvpn, etc.
      - VPN_TYPE=wireguard
      # En cas d'utilisation d'un fournisseur connu (ex: ProtonVPN), renseigner ses variables dédiées.
      # Sinon en mode 'custom', placer le fichier wg0.conf dans ./gluetun/wireguard/
      - WIREGUARD_PRIVATE_KEY=CLE_PRIVEE_WIREGUARD
      - WIREGUARD_ADDRESSES=10.x.x.x/32
      # Empêcher les fuites DNS hors du VPN
      - DNS_KEEP_NAMESERVER=off
      - TZ=Europe/Paris
    volumes:
      # Le ":Z" à la fin est vital sur Fedora : il indique à SELinux d'autoriser ce conteneur à lire ce dossier
      - ./gluetun:/gluetun:Z
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    # LA LIGNE MAGIQUE : qBittorrent partage le réseau de Gluetun
    network_mode: "service:gluetun"
    depends_on:
      - gluetun
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Paris
      - WEBUI_PORT=8080
    volumes:
      - ./qbittorrent:/config:Z
      - ./downloads:/downloads:Z
    restart: unless-stopped
```

**Points de sécurité expliqués :**

- **`127.0.0.1:8080:8080`** : le `127.0.0.1` empêche tout le monde (même sur le Wi-Fi) d'ouvrir l'interface web de qBittorrent, sauf depuis la machine elle-même (ou via un tunnel SSH/VPN privé). Pour y accéder depuis le PC principal sur le réseau local, remplacer `127.0.0.1` par l'adresse IP locale du Bosgame M5 (par exemple `192.168.1.50`), mais **ne jamais ouvrir le port 8080 sur la box Internet**.

- **Le suffixe `:Z`** : Fedora utilise **SELinux**, un bouclier très puissant. Sans `:Z`, le conteneur se verra refuser l'accès à ses propres dossiers de configuration.

_Pour lancer la bulle :_

```shell
cd ~/stacks/torrent
podman-compose up -d
```

_Vérification :_ lancer `podman exec -it gluetun wget -qO- [https://ipinfo.io/ip](https://ipinfo.io/ip)`. L'adresse IP affichée doit être celle du fournisseur VPN, **pas** celle de la box Internet.

### Étape 3 : La bulle Web (Caddy + CrowdSec)

**Le concept clé :**

- **Caddy** reçoit les connexions HTTPS (port 443) et HTTP (port 80). Il obtient et renouvelle tout seul les certificats SSL (Let's Encrypt).
- **CrowdSec** est le vigile : il surveille en temps réel le fichier de logs de Caddy. Si quelqu'un essaie de scanner le serveur, de tester des mots de passe ou d'exploiter une faille, CrowdSec le détecte et le bloque automatiquement.

#### 3.1. Créer le fichier de configuration de Caddy (`~/stacks/web/Caddyfile`)

Créer un fichier nommé `Caddyfile` dans `~/stacks/web/` :

Extrait de code

```
# Remplacer mondomaine.fr par le vrai nom de domaine
mondomaine.fr {
    # Activer les logs au format JSON pour que CrowdSec puisse les lire facilement
    log {
        output file /var/log/caddy/access.log
        format json
    }

    # En-têtes de sécurité HTTP basiques
    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        -Server
    }

    # Servir un site statique présent dans le dossier ./site
    root * /srv/site
    file_server
}
```
#### 3.2. Créer le fichier `~/stacks/web/compose.yml`

```
services:
  caddy:
    image: docker.io/library/caddy:2-alpine
    container_name: caddy
    # Empêcher le conteneur d'écrire dans son propre système (seuls les volumes montés sont modifiables)
    read_only: true
    # Empêcher le processus d'obtenir plus de droits que prévu
    security_opt:
      - no-new-privileges:true
    ports:
      # Sur un utilisateur non-root, impossible d'écouter directement sur 80/443 sans réglage système.
      # Utiliser donc 8080/8443 en interne (voir étape 4 pour le routage).
      - "8080:80"
      - "8443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro,Z
      - ./site:/srv/site:ro,Z
      - ./caddy_data:/data:Z
      - ./caddy_config:/config:Z
      # Dossier partagé pour les logs lus par CrowdSec
      - caddy_logs:/var/log/caddy:Z
    networks:
      - web_net
    restart: unless-stopped

  crowdsec:
    image: docker.io/crowdsecurity/crowdsec:latest
    container_name: crowdsec
    environment:
      - COLLECTIONS=crowdsecurity/caddy crowdsecurity/http-cve
      - TZ=Europe/Paris
    volumes:
      - ./crowdsec_db:/var/lib/crowdsec/data:Z
      - ./crowdsec_config:/etc/crowdsec:Z
      # CrowdSec lit les logs de Caddy en LECTURE SEULE (:ro)
      - caddy_logs:/var/log/caddy:ro,Z
    networks:
      - web_net
    restart: unless-stopped

networks:
  web_net:
    driver: bridge

volumes:
  caddy_logs:
```

_Notes importantes :_

- **`read_only: true` et `:ro`** : Caddy n'a pas le droit de modifier son propre code ni les fichiers du site web (`./site:/srv/site:ro,Z`). Même si une faille était trouvée, un attaquant ne pourrait pas y déposer de virus ou modifier la page d'accueil.
    
- **`no-new-privileges:true`** : bloque toute tentative d'élévation de privilèges à l'intérieur du conteneur.
    

_Pour lancer la bulle :_

```shell
cd ~/stacks/web
podman-compose up -d
```

_Vérification :_ saisir `podman ps` — les deux conteneurs (`caddy` et `crowdsec`) doivent afficher le statut `Up`. Puis lancer `podman exec -it crowdsec cscli collections list` pour vérifier que la collection `crowdsecurity/caddy` est bien chargée.

### Étape 4 : Le pare-feu Fedora (`firewalld`) et les ports privilégiés

Par sécurité sous Linux, un utilisateur normal (`apps`) n'a pas le droit d'ouvrir les ports 80 et 443 (inférieurs à 1024). Plutôt que de lui donner des droits `root`, demander simplement au pare-feu de Fedora de rediriger discrètement le port 80 vers 8080 et le port 443 vers 8443.

Lancer ces commandes depuis le compte administrateur (`sudo`) :

```shell
# Rediriger le trafic entrant 80 -> 8080 et 443 -> 8443
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
sudo firewall-cmd --permanent --add-forward-port=port=443:proto=tcp:toport=8443

# Ouvrir les ports 80 et 443 dans le pare-feu
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https

# Appliquer les changements
sudo firewall-cmd --reload
```

_Vérification :_ lancer `sudo firewall-cmd --list-all` — `http https` doit apparaître dans `services` et les deux redirections dans `forward-ports`.

### Étape 5 : Activer le blocage automatique de CrowdSec

Avec la configuration ci-dessus, CrowdSec **détecte** les attaques et les enregistre. Pour qu'il **bloque** concrètement les adresses IP malveillantes, la méthode la plus simple sur Fedora est d'installer le _bouncer_ pare-feu directement sur l'hôte :

```shell
# Depuis le compte administrateur (sudo) :
sudo dnf install -y crowdsec-firewall-bouncer-nftables
```

Une fois installé, il se connecte automatiquement à l'API locale de CrowdSec (si besoin, il est possible de générer une clé d'API depuis le conteneur avec `podman exec -it crowdsec cscli bouncers add fedora-host`).

_Vérification :_ saisir `podman exec -it crowdsec cscli metrics` — des statistiques de lecture du fichier `/var/log/caddy/access.log` doivent apparaître (après avoir visité le site une ou deux fois).

### Résumé des réflexes à garder

1. **Ne jamais rediriger le port 22 (SSH) ni le port 8080 (qBittorrent) sur la box Internet.** Utiliser uniquement les ports 80 et 443 si le site doit être public.
2. **Pour mettre à jour les conteneurs** (toutes les semaines ou tous les mois) :
    ```shell
    cd ~/stacks/web && podman-compose pull && podman-compose up -d
    cd ~/stacks/torrent && podman-compose pull && podman-compose up -d
    ```
3. **Pour vérifier les logs en cas de souci** : `podman logs caddy` ou `podman logs gluetun`.