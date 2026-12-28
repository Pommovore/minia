## I. Installation

Voici un guide complet et détaillé pour mettre en place une infrastructure sécurisée sur **Fedora Server** avec **Podman**. Chaque étape est décomposée et accompagnée d'une explication du _pourquoi_ de chaque réglage.

Sur Fedora Server, la méthode la plus propre et native pour gérer des conteneurs au démarrage du PC est d'utiliser **Podman + `podman-compose`** (très proche de Docker Compose, donc plus facile à lire et à maintenir au début).

### I.0 Vue d'ensemble de l'architecture

Créez une « bulle » (conteneurs et réseau) totalement étanche sur le Bosgame M5 :

- **La bulle Web (`stack-web`)** : **Caddy** (le gardien à l'entrée qui gère le HTTPS) + **CrowdSec** (le vigile qui lit les logs et bloque les attaques) + le serveur web.

Le serveur IA (`halogen-flash-server`) restera complètement à l'écart, dans son propre coin, sans aucun lien réseau avec cette bulle. _(Pour la bulle Torrent, voir [P7 Serveur Torrent](P7%20Serveur%20Torrent.md).)_

### I.1 Étape 1 : Préparer Fedora Server et un utilisateur dédié

Créez la structure de dossiers dans `/home/apps`

Ne faites **jamais** tourner les services web en tant que `root` (l'administrateur suprême). Utilisez un utilisateur standard appelé `apps`. Si un pirate parvient à compromettre le site web, il sera bloqué dans cet utilisateur sans pouvoir toucher au système.

1. **Créer les dossiers** (connecté en SSH sous le compte `apps`) :

```shell
# À faire depuis le compte 'apps' :
mkdir -p ~/stacks/web/{caddy_data,caddy_config,crowdsec_db,crowdsec_config/acquis.d,site}
```

_Vérification :_ saisissez `ls -la ~/stacks/web` — tous les sous-dossiers créés doivent apparaître et appartenir à l'utilisateur `apps`.

2. **Autoriser les ports privilégiés (`80` et `443`) pour Podman en mode _rootless_** (depuis le compte administrateur `<USER>` avec `sudo`) :

Linux bloque par défaut l'écoute sur les ports inférieurs à `1024` pour un utilisateur standard. Exécutez ces commandes **avant** de démarrer Caddy :

```shell
echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/99-podman-ports.conf
sudo sysctl -p /etc/sysctl.d/99-podman-ports.conf
```

_Vérification :_ `sysctl net.ipv4.ip_unprivileged_port_start` doit renvoyer `net.ipv4.ip_unprivileged_port_start = 80`.

3. **Activer le redémarrage automatique des conteneurs au reboot du serveur** :

En mode _rootless_, `restart: unless-stopped` ne relance pas les conteneurs après un redémarrage tant que `apps` n'a pas de session active :

```shell
# Depuis <USER> (sudo) :
sudo loginctl enable-linger apps

# Depuis apps :
systemctl --user enable --now podman-restart.service
```

### I.2 Étape 2 : La bulle Web (Caddy + CrowdSec)

**Le concept clé :**

- **Caddy** reçoit les connexions HTTPS (port 443) et HTTP (port 80). Il obtient et renouvelle tout seul les certificats SSL (Let's Encrypt).
- **CrowdSec** est le vigile : il surveille en temps réel le fichier de logs de Caddy. Si quelqu'un essaie de scanner le serveur, de tester des mots de passe ou d'exploiter une faille, CrowdSec le détecte et le bloque automatiquement.

#### I.2.1 Création de l'image **`localhost/caddy-crowdsec:latest`**

##### I.2.1.1 Pourquoi créer cette image personnalisée ?

L'image officielle de Caddy (`docker.io/library/caddy:2-alpine`) est minimaliste : elle **ne contient pas** le module _bouncer_ nécessaire pour dialoguer avec CrowdSec. Sans cette compilation personnalisée, Caddy refuse de démarrer et affiche l'erreur :

`unrecognized global option: crowdsec`

  

Créer `localhost/caddy-crowdsec:latest` permet donc d'obtenir un binaire Caddy enrichi du plugin `caddy-crowdsec-bouncer`.

  

##### I.2.1.2 Les fichiers impliqués (dans `/home/apps/stacks/web/`)

- **`Containerfile`** : c'est la recette de construction en deux étapes (_multi-stage build_) :
    
    Dockerfile
    
    ```dockerfile
    # Étape 1 : on utilise une image de compilation pour fabriquer un Caddy sur mesure
    FROM docker.io/library/caddy:builder AS builder
    
    RUN xcaddy build \
        --with github.com/hslatman/caddy-crowdsec-bouncer/http
    
    # Étape 2 : on repart d'une image Alpine légère et on y copie uniquement le binaire compilé
    FROM docker.io/library/caddy:2-alpine
    
    COPY --from=builder /usr/bin/caddy /usr/bin/caddy
    ```
    
- **`compose.yml`** : il indique à `podman-compose` de construire cette image et de l'utiliser pour le service **`caddy`** (et non `crowdsec`) :
    
    ```
    services:
      caddy:
        build:
          context: .
          dockerfile: Containerfile
        image: localhost/caddy-crowdsec:latest
        container_name: caddy
        environment:
          - CROWDSEC_API_KEY=${CROWDSEC_API_KEY}
    ```
    
- **`.env`** : contient la clé API générée par CrowdSec pour que le module intégré à Caddy puisse s'authentifier :
    
    Extrait de code
    
    ```
    CROWDSEC_API_KEY=ta_cle_api_ici
    ```
    

##### I.2.1.3 Les commandes essentielles

- **Construire (ou mettre à jour) l'image manuellement :**
    
    Bash
    
    ```shell
    cd ~/stacks/web
    podman build -t localhost/caddy-crowdsec:latest -f Containerfile .
    ```
    
- **Vérifier que l'image existe bien en local :**
    
    Bash
    
    ```shell
    podman images localhost/caddy-crowdsec
    ```
    
- **Lancer / recréer le conteneur Caddy avec cette image :**
    
    Bash
    
    ```shell
    cd ~/stacks/web
    podman-compose up -d --force-recreate caddy
    ```
    
- **Vérifier que Caddy utilise bien la bonne image et qu'il dialogue avec CrowdSec :**
    
    Bash
    
    ```shell
    podman ps --filter name=caddy
    podman exec crowdsec cscli bouncers list
    ```
    

_(À noter pour la maintenance future : contrairement à l'image officielle qui se met à jour avec un simple `podman-compose pull`, cette image locale se met à jour en relançant la commande `podman build --no-cache -t localhost/caddy-crowdsec:latest -f Containerfile .` puis `podman-compose up -d --force-recreate caddy`.)_

#### I.2.2 Créer le fichier de configuration de Caddy (`~/stacks/web/Caddyfile`)

```
# Remplacer mondomaine.fr par le vrai nom de domaine
{
    crowdsec {
        api_url http://crowdsec:8080
        api_key {env.CROWDSEC_API_KEY}
        ticker_interval 15s
    }
}

mondomaine.fr  {
    # Logs JSON avec rotation pour CrowdSec
    log {
        output file /var/log/caddy/access.log {
            roll_size 10mb
            roll_keep 5
        }
        format json
    }

    # En-têtes de sécurité HTTP
    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        -Server
    }

    # Vérification CrowdSec puis serveur de fichiers statiques
    route {
        crowdsec
        root * /srv/site
        file_server
    }
}
```

#### I.2.3 Créer le fichier `~/stacks/web/compose.yml`

```yaml
# "services" liste tous les conteneurs (applications) qui vont tourner ensemble.
services:

  # =========================================================================
  # SERVICE 1 : CADDY (Le serveur web / reverse proxy)
  # =========================================================================
  caddy:
    # L'image est reconstruite pour utiliser Crowdsec
    build:
      context: .
      dockerfile: Containerfile
    image: localhost/caddy-crowdsec:latest
    # Un nom lisible pour repérer le conteneur dans "podman ps" ou les logs.
    container_name: caddy

    environment:
      # clé obtenue via 'podman exec crowdsec cscli bouncers add caddy-bouncer'
      - CROWDSEC_API_KEY=${CROWDSEC_API_KEY}

    # SÉCURITÉ : Le système interne du conteneur est en lecture seule.
    # Même si un attaquant rentre dans Caddy, il ne peut rien modifier ni installer.
    # Seuls les volumes montés sans ":ro" ci-dessous restent modifiables.
    read_only: true

    # SÉCURITÉ : Empêche tout programme dans le conteneur d'obtenir des droits
    # supérieurs (comme devenir root).
    security_opt:
      - no-new-privileges:true

    # PORTS : Fait le lien entre la machine hôte (à gauche) et le conteneur (à droite).
    # Syntaxe : "PORT_SUR_FEDORA:PORT_DANS_CADDY"
    # Note : ip_unprivileged_port_start=80 étant déjà réglé sur Fedora,
    # il est possible de remplacer par "80:80" et "443:443".
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"

    # VOLUMES (La clé de la PERSISTANCE !)
    # Par défaut, un conteneur est jetable : quand on le supprime/met à jour,
    # tout ce qu'il a créé à l'intérieur disparaît.
    # Les volumes relient un dossier/volume du serveur Fedora (à gauche)
    # à un dossier à l'intérieur du conteneur (à droite).
    #
    # Options à la fin :
    #   :ro = Read Only (lecture seule : le conteneur peut lire, pas modifier)
    #   :Z  = Indispensable sur Fedora (SELinux) pour autoriser le conteneur
    #         à accéder aux fichiers de l'hôte.
    volumes:
      # 1. Bind mount (fichier) : la config Caddy est sur Fedora (./Caddyfile).
      #    Elle se modifie depuis le terminal et Caddy la lit en lecture seule (:ro).
      - ./Caddyfile:/etc/caddy/Caddyfile:ro,Z

      # 2. Bind mount (dossier) : les pages HTML/CSS sont dans ./site sur Fedora.
      #    Lecture seule (:ro) pour que le serveur web ne puisse pas altérer le site.
      - ./site:/srv/site:ro,Z

      # 3. Bind mount (persistance critique) : Caddy y stocke les certificats SSL
      #    (Let's Encrypt). Sans ça, à chaque redémarrage il redemanderait un certificat
      #    et la limite de Let's Encrypt finirait par être atteinte.
      - ./caddy_data:/data:Z

      # 4. Bind mount (persistance) : Configuration interne générée par Caddy.
      - ./caddy_config:/config:Z

      # 5. Volume nommé (partagé entre deux conteneurs) :
      #    Caddy n'utilise pas un dossier "./..." mais un volume géré par Podman
      #    appelé "caddy_logs" (déclaré tout en bas du fichier).
      #    Il écrit ses journaux d'accès ici.
      - caddy_logs:/var/log/caddy:Z

    # Connecte Caddy au réseau virtuel interne "web_net" pour parler à CrowdSec.
    networks:
      - web_net

    # Redémarre automatiquement le conteneur s'il plante ou si le serveur reboot
    # (sauf s'il a été arrêté volontairement avec "podman stop").
    restart: unless-stopped

  # =========================================================================
  # SERVICE 2 : CROWDSEC (Le gardien de sécurité)
  # =========================================================================
  crowdsec:
    image: docker.io/crowdsecurity/crowdsec:latest
    container_name: crowdsec

    # Variables d'environnement : permettent de configurer le conteneur au démarrage.
    environment:
      # Quelles règles de détection télécharger (logs Caddy + failles web courantes).
      - COLLECTIONS=crowdsecurity/caddy crowdsecurity/http-cve
      # Fuseau horaire pour que les heures des alertes correspondent à la France.
      - TZ=Europe/Paris

    volumes:
      # Bind mount (persistance critique) : La base de données SQLite de CrowdSec
      # (historique des alertes, IP bannies, décisions). Sans ça, il repart à zéro
      # à chaque mise à jour de l'image.
      - ./crowdsec_db:/var/lib/crowdsec/data:Z

      # Bind mount (persistance) : les fichiers de config CrowdSec, les règles
      # et les clés API des bouncers créés avec "cscli".
      - ./crowdsec_config:/etc/crowdsec:Z

      # Volume nommé partagé : C'est exactement le même volume "caddy_logs"
      # dans lequel Caddy écrit !
      # CrowdSec le monte en LECTURE SEULE (:ro) : il lit les logs pour repérer
      # les attaques, mais ne peut jamais les modifier ou les effacer.
      - caddy_logs:/var/log/caddy:ro,Z

    networks:
      - web_net

    restart: unless-stopped

# =========================================================================
# RÉSEAU VIRTUEL
# =========================================================================
networks:
  # Crée un réseau privé virtuel nommé "web_net".
  # Les conteneurs qui y sont branchés peuvent se contacter par leur nom
  # (ex: "http://crowdsec:8080") sans rien exposer sur le réseau local 192.168.1.x.
  web_net:
    driver: bridge

# =========================================================================
# VOLUMES NOMMÉS (gérés par Podman)
# =========================================================================
volumes:
  # Déclare le volume nommé "caddy_logs" utilisé par Caddy et CrowdSec.
  # Contrairement à un dossier "./...", c'est Podman qui gère son emplacement
  # sur le disque (en rootless : ~/.local/share/containers/storage/volumes/).
  # Il est persistant et survit même si les deux conteneurs sont supprimés.
  caddy_logs:
```

_Notes importantes :_

- **`read_only: true` et `:ro`** : Caddy n'a pas le droit de modifier son propre code ni les fichiers du site web (`./site:/srv/site:ro,Z`). Même si une faille était trouvée, un attaquant ne pourrait pas y déposer de virus ou modifier la page d'accueil.
    
- **`no-new-privileges:true`** : bloque toute tentative d'élévation de privilèges à l'intérieur du conteneur.

#### I.2.4 Configurer l'acquisition des logs CrowdSec et le site de test

1. **Indiquez à CrowdSec de lire les logs de Caddy** en créant `~/stacks/web/crowdsec_config/acquis.d/caddy.yaml` :

```yaml
filenames:
  - /var/log/caddy/*.log
labels:
  type: caddy
```

2. **Créez une page d'accueil minimale** dans `~/stacks/web/site/index.html` pour tester le serveur :

```html
<!DOCTYPE html>
<html lang="fr">
<head><meta charset="utf-8"><title>MiniIA</title></head>
<body><h1>Serveur Web opérationnel</h1></body>
</html>
```

#### I.2.5 Démarrer la bulle et générer la clé API CrowdSec

Caddy a besoin de la clé `CROWDSEC_API_KEY` dans `.env` pour démarrer : lancez donc **CrowdSec en premier** pour générer cette clé.

```shell
cd ~/stacks/web

# 1. Démarrer CrowdSec seul pour initialiser l'API
podman-compose up -d crowdsec

# 2. Générer la clé API pour le bouncer Caddy
podman exec crowdsec cscli bouncers add caddy-bouncer
```

Copiez la clé affichée dans `~/stacks/web/.env` :

```shell
CROWDSEC_API_KEY=coller_la_cle_generee_ici
```

Puis démarrez l'ensemble de la bulle :

```shell
podman-compose up -d
```

_Vérification :_ saisissez `podman ps` — les deux conteneurs (`caddy` et `crowdsec`) doivent afficher le statut `Up`. Puis lancez `podman exec -it crowdsec cscli collections list` pour vérifier que la collection `crowdsecurity/caddy` est bien chargée.

### I.3 Étape 3 : Le pare-feu Fedora (`firewalld`)

Ouvrez les ports HTTP (`80/tcp`) et HTTPS (`443/tcp` et `443/udp` pour HTTP/3) dans le pare-feu Fedora depuis le compte administrateur (`<USER>` avec `sudo`) :

```shell
# Ouvrir les ports 80 et 443 dans le pare-feu
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=443/udp

# Appliquer les changements
sudo firewall-cmd --reload
```

_Vérification :_ lancez `sudo firewall-cmd --list-all` — `http https` doit apparaître dans `services` et `443/udp` dans `ports`.

### I.4 Étape 4 : Vérifier la détection et le blocage CrowdSec

Avec cette configuration, CrowdSec **détecte** les attaques dans `/var/log/caddy/access.log` et le module intégré à Caddy (`caddy-crowdsec-bouncer`) **bloque** directement les IP malveillantes en renvoyant une erreur `403 Forbidden`.

_Vérification :_ après avoir visité le site une ou deux fois, saisissez :

```shell
podman exec -it crowdsec cscli bouncers list
podman exec -it crowdsec cscli metrics
```

Le bouncer `caddy-bouncer` doit apparaître comme actif, et des statistiques de lecture du fichier `/var/log/caddy/access.log` doivent s'afficher.

### I.5 Résumé des réflexes à garder

1. **Ne redirigez jamais le port 22 (SSH) sur la box Internet.** Utilisez uniquement les ports 80 et 443 si le site doit être public.
2. **Pour mettre à jour les conteneurs** (toutes les semaines ou tous les mois) :
    ```shell
    cd ~/stacks/web
    podman-compose pull crowdsec
    podman build --no-cache -t localhost/caddy-crowdsec:latest -f Containerfile .
    podman-compose up -d --force-recreate
    ```
3. **Pour vérifier les logs en cas de souci** : `podman logs caddy` ou `podman logs crowdsec`.

---

## II. Configuration de la Livebox et du serveur

Pour ouvrir et rediriger uniquement les ports **80** et **443** vers **`<HOSTNAME>`** (`<IP_HOST>`), il faut intervenir à deux endroits : **sur la Livebox** (pour que le trafic venu d'Internet arrive jusqu'à `<HOSTNAME>`) et **sur Fedora** (`firewalld`, pour que le serveur accepte ce trafic).

### II.1 Fixer l'IP locale de `<HOSTNAME>` et rediriger les ports 80/443 sur la Livebox

1. **Connectez-vous à l'interface d'administration de la Livebox** : ouvrez un navigateur sur le réseau local et allez sur [http://192.168.1.1](http://192.168.1.1). Utilisez le mot de passe administrateur (souvent indiqué sur l'étiquette au dos ou sous la Livebox s'il n'a pas été modifié). _Vérification :_ le tableau de bord de la Livebox s'affiche.
    
2. **Fixez l'adresse IP `<IP_HOST>` (bail DHCP statique)** _(Indispensable pour que la Livebox ne donne pas une autre IP à `<HOSTNAME>` après une coupure de courant)._
    
    - Allez dans **Mes équipements** (ou **Réseau → DHCP** selon le modèle de Livebox).
        
    - Sélectionnez **`<HOSTNAME>`**, activez l'option d'**IP fixe / bail statique** et vérifiez qu'il est bien associé à **`<IP_HOST>`**, puis enregistrez.
        
    - _Vérification :_ `<HOSTNAME>` apparaît avec la mention IP statique / fixe dans la liste DHCP.
        
3. **Créez les règles de redirection (NAT/PAT)**
    
    - Allez dans **Réseau → NAT/PAT** (sur certaines Livebox récentes : **Paramètres avancés → NAT/PAT**).
        
    - Créez une première règle pour **HTTP** :
        
        - **Application / Service :** HTTP (ou `caddy-http`)
            
        - **Port interne :** `80`
            
        - **Port externe :** `80`
            
        - **Protocole :** `TCP`
            
        - **Équipement / IP de destination :** `<HOSTNAME>` (`<IP_HOST>`)
            
    - Créez une seconde règle pour **HTTPS** :
        
        - **Application / Service :** HTTPS (ou `caddy-https`)
            
        - **Port interne :** `443`
            
        - **Port externe :** `443`
            
        - **Protocole :** `TCP`
            
        - **Équipement / IP de destination :** `<HOSTNAME>` (`<IP_HOST>`)
            
    - Cliquez sur **Ajouter / Enregistrer** pour chaque règle.
        
    - _Vérification :_ le tableau NAT/PAT affiche bien ces **deux seules lignes** pointant vers `<HOSTNAME>` (`<IP_HOST>`), et aucun autre port (`22`, `9090`, `3000`, `8731`) n'y figure.
        

### II.2 Vérifier `firewalld` et les ports privilégiés sur Fedora

Si les étapes **I.1** et **I.3** ont déjà été appliquées, vérifiez simplement depuis `<USER>` que le pare-feu et le paramètre système sont bien actifs :

```shell
sudo firewall-cmd --list-services
sysctl net.ipv4.ip_unprivileged_port_start
```

La sortie doit afficher **`http`** et **`https`** dans la liste des services autorisés, et **`net.ipv4.ip_unprivileged_port_start = 80`**.

### II.3 Tester que la redirection fonctionne (une fois Caddy démarré)

Depuis un **Pixel 8 en 4G/5G** (Wi-Fi désactivé et Tailscale coupé), ouvrez [https://mondomaine.fr](https://mondomaine.fr) (en remplaçant par le vrai nom de domaine) dans le navigateur : si la page répond avec un certificat HTTPS valide, c'est que la chaîne **Livebox → `firewalld` → Caddy** fonctionne correctement.

### II.4 Explications détaillées
Pour visualiser l'architecture mise en place sur `<HOSTNAME>`, la meilleure analogie est celle d'un **immeuble de bureaux avec un accueil et un service de sécurité**.

#### II.4.1 Le schéma global

```
Internet / Wi-Fi local
         │
         ▼  (Ports 80 et 443)
┌────────────────────────────────────────────────────────┐
│  Serveur Fedora (<HOSTNAME> - <IP_HOST>)                │
│                                                        │
│  ┌────────────────── Réseau privé : web_net ────────┐  │
│  │                                                  │  │
│  │   ┌───────────────────────┐   1. Écrit les logs  │  │
│  │   │        CADDY          │ ──────────────────┐  │  │
│  │   │  (L'agent d'accueil)  │                   ▼  │  │
│  │   │  + module "Bouncer"   │             [caddy_logs]
│  │   └───────────────────────┘             (volume) │  │
│  │      ▲     │      ▲                           │  │  │
│  │      │     │      │ 3. Vérifie qui est banni  │  │  │
│  │      │     │      └─────────────────┐   2. Lit les  │
│  │      │     │ (Sert index.html)      │      logs  │  │
│  │      │     ▼                        ▼         ▼  │  │
│  │      │  [./site]           ┌──────────────────┐  │  │
│  │      │  (les pages)        │    CROWDSEC      │  │  │
│  │      │                     │  (Le cerveau /   │  │  │
│  │      │                     │   détective)     │  │  │
│  │      │                     └──────────────────┘  │  │
│  └──────┼───────────────────────────────────────────┘  │
└─────────┼──────────────────────────────────────────────┘
          │
          ▼
   Navigateur du visiteur (200 OK ou 403 Bloqué)
```

#### II.4.2 Les briques Podman (images, conteneurs, réseaux, volumes)

- **L'image** est la _recette_ (ou le modèle figé). On a dû créer une image locale `localhost/caddy-crowdsec:latest` avec un `Containerfile` parce que l'image officielle de Caddy (`caddy:2-alpine`) ne contient pas le module nécessaire pour parler à CrowdSec.
    
- **Le conteneur** est le _programme en cours d'exécution_ créé à partir de cette image. Il est isolé et jetable : si on le supprime pour le mettre à jour, tout ce qu'il a créé à l'intérieur disparaît.
    
- **Le réseau virtuel (`web_net`)** est une _ligne téléphonique interne_. Seuls `caddy` et `crowdsec` y sont branchés : `caddy` peut appeler `http://crowdsec:8080` sans que CrowdSec soit exposé sur le réseau Wi-Fi ou sur Internet.
    
- **Les volumes (`./site`, `./caddy_data`, `caddy_logs`, etc.)** sont des _tiroirs persistants_ posés sur le disque dur de `<HOSTNAME>`. C'est ce qui survit quand on détruit ou met à jour un conteneur.
    

#### II.4.3 Le rôle de chaque acteur

- **Caddy (le concierge / serveur web)** C'est la **seule** porte d'entrée ouverte sur les ports `80` (HTTP) et `443` (HTTPS).
    
    - Il reçoit les visiteurs.
        
    - Il gère automatiquement les certificats HTTPS (le cadenas vert via Let's Encrypt) dès que le domaine pointera vers `<HOSTNAME>`.
        
    - Il distribue les fichiers de `./site` (l'`index.html`) — et plus tard, il pourra aussi servir de _reverse proxy_ pour rediriger des sous-domaines vers les autres applications (qBittorrent, etc.).
        
- **CrowdSec (le détective de sécurité)** Il ne bloque personne directement et ne reçoit aucun visiteur. Son seul travail est **d'analyser**.
    
    - Il lit les journaux d'activité de Caddy pour repérer les comportements suspects (scans de failles, tentatives répétées).
        
    - Il croise ça avec la liste noire communautaire (les IP déjà repérées comme malveillantes ailleurs dans le monde).
        
    - Il tient à jour une liste de décisions : _« l'IP X est bannie pendant 4 heures »_.
        
- **Le Bouncer (`caddy-cs-bouncer`, le vigile intégré à Caddy)** C'est le module compilé dans l'image Caddy.
    
    - Il se connecte à CrowdSec grâce à la clé API (`CROWDSEC_API_KEY` stockée dans `.env`).
        
    - Il joue le rôle de **bras armé** : c'est lui qui applique concrètement les décisions de CrowdSec en fermant la porte aux IP bannies.
        

#### II.4.4 Ce qui se passe concrètement quand un visiteur arrive

1. **Enregistrement :** un visiteur ouvre une page. Caddy écrit une ligne JSON (qui, quand, quelle page, quel code HTTP) dans le volume partagé **`caddy_logs`** (`/var/log/caddy/access.log`).
    
2. **Analyse :** CrowdSec lit ce même volume **`caddy_logs`** en lecture seule (`:ro`). S'il détecte une attaque, il ajoute l'IP du visiteur dans sa base de données (`./crowdsec_db`) comme « bannie ».
    
3. **Synchronisation :** toutes les 15 secondes (`ticker_interval 15s`), le bouncer dans Caddy interroge CrowdSec via le réseau interne `web_net` pour récupérer la liste des IP bannies.
    
4. **Décision :**
    
    - Si l'IP est **propre** → Caddy laisse passer et renvoie l'`index.html` (`200 OK`).
        
    - Si l'IP est **sur la liste** → le bouncer coupe court et renvoie immédiatement une erreur **`403 Forbidden`** (sans même servir la page).
        

#### II.4.5 Pourquoi on a dû faire toutes ces manipulations ?

Chaque étape corrigée correspondait à un maillon de cette chaîne :

  

- **Conflit de port `8080`** : qBittorrent utilisait déjà ce port, donc on a basculé Caddy sur `80`/`443`.
    
- **Image `caddy:2-alpine` vs `localhost/caddy-crowdsec:latest`** : l'image officielle ne contenait pas le vigile (_bouncer_), d'où l'erreur `unrecognized global option: crowdsec`.
    
- **`build:` déplacé sous `caddy:`** : le `Containerfile` devait construire Caddy avec le bouncer, pas écraser CrowdSec.
    
- **Clé API `.env`** : c'est le badge d'accès qui prouve à CrowdSec que la demande de la liste des bannis vient bien de Caddy.
    
- **Erreurs `acme_client` (Let's Encrypt)** : tant que `<HOSTNAME>` est sur le Wi-Fi et que la Livebox ne renvoie pas encore les ports `80`/`443` vers `<IP_HOST>`, Caddy ne peut pas prouver à Let's Encrypt qu'il est bien propriétaire de `mondomaine.fr`.

---

## III. Protéger l'accès par authentification Google (`oauth2-proxy` & cookie)

Pour restreindre l'accès à la page d'accueil des services (`./site/index.html`) sans jamais exposer la liste des conteneurs aux visiteurs non connectés, on place le service **`oauth2-proxy`** derrière **Caddy** sur le réseau privé `web_net`.

### III.1 Principe de fonctionnement

1. **Vérification du cookie (`forward_auth`) :** à chaque requête, Caddy interroge `oauth2-proxy:4180/oauth2/auth` en interne pour vérifier la présence d'un cookie de session chiffré valide (`_miniia_auth`).
2. **Absence de cookie (`401`) :** Caddy sert la page publique `./public/login.html` affichant un grand smiley, le message **« MiniIA est vivant ! »** et un bouton **Connexion** (`/oauth2/start?rd=/`).
3. **Identification Google :** le visiteur s'authentifie via Google OAuth 2.0. Si son adresse e-mail figure dans la liste blanche `allowed-emails.txt`, `oauth2-proxy` délivre le cookie de session (`HttpOnly`, `Secure`, `SameSite=Lax`, valable 7 jours) et redirige vers `/`.
4. **Accès autorisé :** Caddy sert la page protégée `./site/index.html` (liste Bootstrap des services Podman), avec l'adresse e-mail connectée et un bouton **Déconnexion** (`/oauth2/sign_out?rd=/`).

> **Prérequis Google OAuth 2.0 :** Google impose un **nom de domaine en HTTPS** (ex. `https://mondomaine.fr`) pour l'URI de redirection ; une IP locale brute (`<IP_HOST>`) n'est pas acceptée en production.

---

### III.2 Créer les identifiants OAuth 2.0 chez Google

1. Rendez-vous sur [Google Cloud Console](https://console.cloud.google.com/) → **APIs & Services → Credentials**.
2. Créez un **OAuth 2.0 Client ID** de type **Web application**.
3. Dans **Authorized redirect URIs**, ajoutez :
   ```text
   https://mondomaine.fr/oauth2/callback
   ```
4. Notez le **Client ID** et le **Client Secret**.

---

### III.3 Préparer les fichiers sur `<HOSTNAME>` (en tant que `apps`)

Créez le dossier `public` pour la page de connexion et copiez les fichiers HTML (`web/index.html` et `web/login.html` du dépôt) :

```shell
mkdir -p ~/stacks/web/public
```

- Placez la page des services dans `~/stacks/web/site/index.html`.
- Placez la page d'attente non authentifiée (« MiniIA est vivant ! ») dans `~/stacks/web/public/login.html`.

Créez la liste blanche des comptes Google autorisés (`~/stacks/web/allowed-emails.txt`) :

```shell
cat <<'EOF' > ~/stacks/web/allowed-emails.txt
ton.email@gmail.com
EOF
```

Générez la clé secrète de chiffrement du cookie (32 octets encodés en base64 URL-safe) :

```shell
python3 -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(32)).decode())'
```

Ajoutez les variables OAuth2 dans `~/stacks/web/.env` :

```ini
CROWDSEC_API_KEY=ta_cle_api_ici
OAUTH2_PROXY_CLIENT_ID=1234567890-xxxxxxxxxxxxxxxx.apps.googleusercontent.com
OAUTH2_PROXY_CLIENT_SECRET=GOCSPX-xxxxxxxxxxxxxxxxxxxxxxxx
OAUTH2_PROXY_COOKIE_SECRET=cle_generee_ci_dessus
```

---

### III.4 Mettre à jour `compose.yml` et `Caddyfile`

#### 1. Dans `~/stacks/web/compose.yml`

- Ajoutez le montage de `./public` dans les `volumes:` du service **`caddy`** :
  ```yaml
  - ./public:/srv/public:ro,Z
  ```
- Ajoutez le service **`oauth2-proxy`** sous `services:` :
  ```yaml
  oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:v7.6.0
    container_name: oauth2-proxy
    environment:
      - OAUTH2_PROXY_PROVIDER=google
      - OAUTH2_PROXY_CLIENT_ID=${OAUTH2_PROXY_CLIENT_ID}
      - OAUTH2_PROXY_CLIENT_SECRET=${OAUTH2_PROXY_CLIENT_SECRET}
      - OAUTH2_PROXY_COOKIE_SECRET=${OAUTH2_PROXY_COOKIE_SECRET}
      - OAUTH2_PROXY_REDIRECT_URL=https://mondomaine.fr/oauth2/callback
      - OAUTH2_PROXY_COOKIE_NAME=_miniia_auth
      - OAUTH2_PROXY_COOKIE_SECURE=true
      - OAUTH2_PROXY_COOKIE_HTTPONLY=true
      - OAUTH2_PROXY_COOKIE_SAMESITE=lax
      - OAUTH2_PROXY_COOKIE_EXPIRE=168h
      - OAUTH2_PROXY_COOKIE_REFRESH=1h
      - OAUTH2_PROXY_HTTP_ADDRESS=0.0.0.0:4180
      - OAUTH2_PROXY_REVERSE_PROXY=true
      - OAUTH2_PROXY_SET_XAUTHREQUEST=true
      - OAUTH2_PROXY_SKIP_PROVIDER_BUTTON=true
      - OAUTH2_PROXY_AUTHENTICATED_EMAILS_FILE=/etc/oauth2-proxy/allowed-emails.txt
    volumes:
      - ./allowed-emails.txt:/etc/oauth2-proxy/allowed-emails.txt:ro,Z
    networks:
      - web_net
    restart: unless-stopped
  ```

#### 2. Dans `~/stacks/web/Caddyfile`

Remplacez le bloc `route` par celui-ci (voir aussi [web/Caddyfile](../../web/Caddyfile)) :

```caddy
    route {
        crowdsec

        # Endpoints OAuth2 (login, callback Google, userinfo, sign_out)
        handle /oauth2/* {
            reverse_proxy oauth2-proxy:4180 {
                header_up X-Real-IP {remote_host}
                header_up X-Forwarded-Uri {uri}
            }
        }

        # Vérification du cookie sur toutes les autres requêtes
        handle {
            forward_auth oauth2-proxy:4180 {
                uri /oauth2/auth
                header_up X-Real-IP {remote_host}
                copy_headers X-Auth-Request-User X-Auth-Request-Email

                @error status 401
                handle_response @error {
                    rewrite * /login.html
                    root * /srv/public
                    file_server
                }
            }

            root * /srv/site
            file_server
        }
    }
```

---

### III.5 Démarrer et vérifier

```shell
cd ~/stacks/web
podman-compose up -d
podman ps
```

_Vérifications :_
1. `podman ps` affiche `caddy`, `crowdsec` et `oauth2-proxy` avec le statut `Up`.
2. En navigation privée sur `https://mondomaine.fr`, la page **« MiniIA est vivant ! »** s'affiche avec le smiley et le bouton **Connexion**.
3. Après connexion avec un compte autorisé dans `allowed-emails.txt`, le cookie `_miniia_auth` est créé dans le navigateur et la liste des services Podman s'affiche.
4. Cliquer sur **Déconnexion** (`/oauth2/sign_out?rd=/`) supprime le cookie et ramène sur la page **« MiniIA est vivant ! »**.

---

## Annexe : Architecture d'accès à distance (Portail Web + VPN Tailscale)

Plutôt que d'exposer chaque application derrière un reverse proxy public (ce qui pose des problèmes de sécurité pour **Cockpit** ou de compatibilité de sous-dossiers `/xxx/` pour **Open WebUI** ou **Home Assistant** avec un nom DDNS sans sous-domaines), l'architecture retenue sépare **l'accès public authentifié** et **l'accès privé par VPN**.

### 1. Schéma d'ensemble

```mermaid
flowchart LR
    U["Client distant (PC / Mobile)"]
    U -- "HTTPS :443 / :8443" --> B["Livebox"]
    B --> C["Caddy (CrowdSec + Google OAuth2)"]
    C -- ":443" --> P["Portail (site/index.html)"]
    C -- ":8443" --> W["Wiki.js"]
    U -. "Tunnel VPN Tailscale (tailscale0 / trusted)" .-> T["<HOSTNAME> (100.93.127.19)"]
    P -. "Liens vers 100.93.127.19:PORT" .-> T
    T --> S["Cockpit :9090, Hermes :9120, Open WebUI :3000,<br/>Forgejo :3001, n8n :5678, HA :8123,<br/>qBittorrent :8080, Halogen :8731, TRELLIS.2 :8188"]
```

### 2. Répartition des flux

* **Exposés sur Internet (derrière Caddy + CrowdSec + Google OAuth2) :**
  * `https://minimoi.mynetgear.com` (`443`) → Portail Web (`~/stacks/web/site/index.html`).
  * `https://minimoi.mynetgear.com:8443` (`8443`) → **Wiki.js** (voir [P10 Wiki](P10%20Wiki.md)).
* **Accessibles uniquement via Tailscale (`100.93.127.19`) ou LAN (`<IP_HOST>`) :**
  * Tous les conteneurs écoutent sur `0.0.0.0`, et l'interface `tailscale0` est placée dans la zone `trusted` de `firewalld` (voir [P6 VPN Tailscale vs WireGuard](P6%20VPN%20Tailscale%20vs%20WireGuard.md)) :

| Service | Port | Accès distant (Tailscale) | Accès LAN |
| :--- | :--- | :--- | :--- |
| **Cockpit (Fedora)** | `9090` | `https://100.93.127.19:9090` | `https://<IP_HOST>:9090` |
| **Hermes Webapp** | `9120` | `http://100.93.127.19:9120` | `http://<IP_HOST>:9120` |
| **Open WebUI** | `3000` | `http://100.93.127.19:3000` | `http://<IP_HOST>:3000` |
| **Forgejo (Git)** | `3001` | `http://100.93.127.19:3001` | `http://<IP_HOST>:3001` |
| **n8n** | `5678` | `http://100.93.127.19:5678` | `http://<IP_HOST>:5678` |
| **Home Assistant** | `8123` | `http://100.93.127.19:8123` | `http://<IP_HOST>:8123` |
| **qBittorrent** | `8080` | `http://100.93.127.19:8080` | `http://<IP_HOST>:8080` |
| **Halogen Flash Server** | `8731` | `http://100.93.127.19:8731` | `http://<IP_HOST>:8731` |
| **TRELLIS.2 (ComfyUI)** | `8188` | `http://100.93.127.19:8188` | `http://<IP_HOST>:8188` |

### 3. Redirection dynamique dans le portail (`~/stacks/web/site/index.html`)

* La barre de navigation du portail intègre un sélecteur **Tailscale (`100.93.127.19`) / LAN (`<IP_HOST>`)** mémorisé dans le navigateur (`localStorage`).
* Par défaut, lorsque le portail est ouvert depuis `https://minimoi.mynetgear.com`, tous les liens des cartes (et le bouton **Cockpit Podman**) pointent automatiquement vers l'IP Tailscale **`100.93.127.19`** : il suffit que le client ait Tailscale actif pour ouvrir chaque service directement dans le navigateur.

