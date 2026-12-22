## I. Installation

Voici un guide complet et détaillé pour mettre en place le serveur Torrent sécurisé sur **Fedora Server** avec **Podman** et **`podman-compose`**.

### I.0 Vue d'ensemble de l'architecture

La **bulle Torrent (`stack-torrent`)** isole le client BitTorrent derrière un tunnel VPN dédié :

- **Gluetun** : un client VPN (WireGuard) qui établit le tunnel sécurisé.
- **qBittorrent** : le client Torrent, qui passe _exclusivement_ par le tunnel de Gluetun.

### I.1 Étape 1 : Préparer les dossiers sur Fedora Server

Ne faites **jamais** tourner le service torrent en tant que `root`. Utilisez l'utilisateur standard `apps`.

Connectez-vous en SSH sur le Fedora Server et lancez ces commandes depuis le compte `apps` :

```shell
# À faire depuis le compte 'apps' :
mkdir -p ~/stacks/torrent/{gluetun,qbittorrent,downloads}
```

_Vérification :_ saisissez `ls -la ~/stacks/torrent` — tous les sous-dossiers créés doivent apparaître et appartenir à l'utilisateur `apps`.

### I.2 Étape 2 : La bulle Torrent (Gluetun + qBittorrent)

_Note :_ pour se passer de Gluetun (sans abonnement VPN), voir la section [II. Usage de Gluetun sans fournisseur de VPN](#ii-usage-de-gluetun-sans-fournisseur-de-vpn) en bas du fichier.

**Le concept clé :** qBittorrent n'aura **pas de carte réseau à lui**. Il sera branché directement sur le conteneur **Gluetun** (qui gère le VPN). Si le VPN tombe en panne, qBittorrent n'a plus d'Internet du tout : c'est un _kill-switch_ physique impossible à contourner.

Créez le fichier `~/stacks/torrent/compose.yml` :

```yaml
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
      # Adapter PUID/PGID à l'UID/GID de l'utilisateur 'apps' (vérifier avec `id -u` et `id -g`)
      - PUID=1001
      - PGID=1001
      - TZ=Europe/Paris
      - WEBUI_PORT=8080
    volumes:
      - ./qbittorrent:/config:Z
      - ./downloads:/downloads:Z
    restart: unless-stopped
```

**Points de sécurité expliqués :**

- **`127.0.0.1:8080:8080`** : le `127.0.0.1` empêche tout le monde (même sur le Wi-Fi) d'ouvrir l'interface web de qBittorrent, sauf depuis la machine elle-même (ou via un tunnel SSH/VPN privé). Pour y accéder depuis le PC principal sur le réseau local, remplacez `127.0.0.1` par l'adresse IP locale du Bosgame M5 (par exemple `192.168.1.50`), mais **n'ouvrez jamais le port 8080 sur la box Internet**.
- **Le suffixe `:Z`** : Fedora utilise **SELinux**, un bouclier très puissant. Sans `:Z`, le conteneur se verra refuser l'accès à ses propres dossiers de configuration.

_Pour lancer la bulle :_

```shell
cd ~/stacks/torrent
podman-compose up -d
```

_Vérification :_ lancez `podman exec -it gluetun wget -qO- https://ipinfo.io/ip` (ou consultez [https://ipinfo.io/ip](https://ipinfo.io/ip)). L'adresse IP affichée doit être celle du fournisseur VPN, **pas** celle de la box Internet.

### I.3 Résumé des réflexes à garder

1. **Ne redirigez jamais le port 8080 (qBittorrent) sur la box Internet.**
2. **Pour mettre à jour les conteneurs** (toutes les semaines ou tous les mois) :
   ```shell
   cd ~/stacks/torrent && podman-compose pull && podman-compose up -d
   ```
3. **Pour vérifier les logs en cas de souci** : `podman logs gluetun` ou `podman logs qbittorrent`.

---

## II. Usage de `Gluetun` sans fournisseur de VPN

**Gluetun n'est pas un fournisseur de VPN** : c'est uniquement le _client_ (le conteneur qui ouvre le tunnel et gère le _kill switch_). **Sans abonnement ni serveur VPN distant, Gluetun ne peut donc pas se connecter ni masquer l'adresse IP.**

En l'absence de fournisseur VPN, trois options sont possibles :

### II.1 Prendre un VPN payant (recommandé pour `qBittorrent` / le P2P)

Les VPN gratuits bloquent généralement le trafic BitTorrent ou imposent des limites de débit/volume qui les rendent peu adaptés à un conteneur tournant 24/7. Pour Gluetun, les plus simples à configurer en WireGuard sont :

- **ProtonVPN** (souvent utilisé avec Gluetun, supporte le _port forwarding_ sur les offres payantes),
- **Mullvad** (sans compte email, tarif fixe mensuel, très simple en WireGuard),
- **AirVPN** (très orienté P2P et _port forwarding_).

### II.2 Utiliser un VPN gratuit compatible (avec de fortes limites)

Certains fournisseurs comme **ProtonVPN (offre gratuite)** proposent un fichier de configuration OpenVPN/WireGuard utilisable dans Gluetun, **mais** le trafic P2P (`qBittorrent`) y est bloqué — cela ne sert donc que pour du trafic web classique (ex. un scraper ou un navigateur), pas pour des téléchargements torrent.

### II.3 Se passer de Gluetun pour l'instant

C'est encore plus simple : **supprimez complètement le conteneur `gluetun`** et lancez **qBittorrent tout seul** en exposant ses ports directement dans son propre `compose.yml`.

Voici la configuration minimale :

```yaml
services:
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      # Adapter PUID/PGID à l'UID/GID de l'utilisateur 'apps' (vérifier avec `id -u` et `id -g`)
      - PUID=1001
      - PGID=1001
      - TZ=Europe/Paris
      - WEBUI_PORT=8080
    volumes:
      - ./qbittorrent:/config:Z
      - ./downloads:/downloads:Z
    ports:
      - "192.168.1.46:8080:8080"   # Interface web (accessible sur le LAN)
      - "6881:6881"                # Trafic BitTorrent TCP
      - "6881:6881/udp"            # Trafic BitTorrent UDP
    restart: unless-stopped
```

#### II.3.1 Ce qui change par rapport à la version avec Gluetun

- **Plus de `network_mode: "service:gluetun"`** ni de `depends_on:` : qBittorrent utilise directement le réseau par défaut de Podman et la connexion Internet classique.
- **Les ports `ports:` sont déplacés sur `qbittorrent`** (`8080` pour l'interface web sur `192.168.1.46`, et `6881` TCP/UDP pour les échanges BitTorrent).
- **Plus besoin de `NET_ADMIN` ni de `/dev/net/tun`**.

#### II.3.2 Pour l'appliquer et vérifier

1. **Si une stack avec Gluetun est déjà en place**, arrêtez-la (`podman-compose down`), puis modifiez votre `compose.yml` avec le bloc ci-dessus.
2. **Démarrez qBittorrent :**

   ```shell
   podman-compose up -d
   ```

   _Vérification :_ `podman ps` affiche uniquement `qbittorrent` avec le statut `Up`, et `http://192.168.1.46:8080` s'ouvre dans le navigateur (n'oubliez pas d'ouvrir le port `8080/tcp` dans `firewalld` si ce n'est pas déjà fait).

_(Note : sans VPN, l'adresse IP publique sera visible par les autres pairs sur les téléchargements BitTorrent. Ce n'est pas un problème pour des fichiers libres de droits ou des distributions Linux, mais à garder en tête selon l'usage.)_

Sans abonnement VPN :
- **Ne déployez pas Gluetun** : lancez `qBittorrent` directement en standalone (comme dans la config ci-dessus).
- Il sera toujours possible d'ajouter Gluetun plus tard en 5 minutes le jour où un fichier WireGuard ou des identifiants VPN seront disponibles, simplement en rebranchant `network_mode: "service:gluetun"` dans le `compose.yml`.

_(À noter : si l'objectif est de se connecter **à distance** au serveur `miniia` depuis l'extérieur sans exposer de ports — comme Cockpit ou Open WebUI — ce n'est pas Gluetun qu'il faut, mais un VPN entrant auto-hébergé comme **WireGuard** ou **Tailscale**, qui sont gratuits et sans abonnement.)_
