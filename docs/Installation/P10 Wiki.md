## I. Présentation de Wiki.js

**Wiki.js** est un moteur de wiki moderne open-source (Node.js + PostgreSQL) qui stocke ses pages au format **Markdown** et propose une sauvegarde Git bidirectionnelle native (compatible avec **Forgejo** et votre coffre Obsidian).

Sur `<HOSTNAME>`, Wiki.js est déployé derrière la stack web existante (**Caddy + CrowdSec + oauth2-proxy**) sur le port **`8443`** (`https://minimoi.mynetgear.com:8443`) :

- **Aucun port exposé directement** par `wikijs` ou `wiki-db` : tout le trafic passe par `caddy` sur `web_web_net`.
- **Double protection :** filtrage **CrowdSec** + authentification **Google OAuth2** (`oauth2-proxy`, même cookie `_miniia_auth` que le portail principal).
- **Certificat HTTPS Let's Encrypt :** partagé avec `minimoi.mynetgear.com`.

---

## II. Prérequis

1. La stack web (`caddy`, `crowdsec`, `oauth2-proxy`) et le réseau `web_web_net` doivent être actifs (voir [P5 serveur WEB](P5%20serveur%20WEB.md)).
2. Ouvrir le port **`8443/tcp`** dans `firewalld` sur `<HOSTNAME>` (en tant que `<USER>`) :

```shell
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --reload
```

---

## III. Installation sur `<HOSTNAME>` via Podman (en tant que `apps`)

### III.1 Préparer le dossier et le fichier `.env`

Connectez-vous sous l'utilisateur `apps` (`sudo -iu apps`) et créez la stack :

```shell
mkdir -p ~/stacks/wiki/db
cd ~/stacks/wiki

DB_PASS=$(openssl rand -hex 20)
cat <<EOF > .env
POSTGRES_DB=wiki
POSTGRES_USER=wiki
POSTGRES_PASSWORD=${DB_PASS}
EOF
chmod 600 .env
```

### III.2 Créer `~/stacks/wiki/compose.yml`

```yaml
services:
  wiki-db:
    image: docker.io/library/postgres:16-alpine
    container_name: wiki-db
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - TZ=Europe/Paris
    volumes:
      - ./db:/var/lib/postgresql/data:Z
    networks:
      - wiki_net
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wiki -d wiki"]
      interval: 10s
      timeout: 5s
      retries: 5

  wiki:
    image: ghcr.io/requarks/wiki:2
    container_name: wikijs
    depends_on:
      wiki-db:
        condition: service_healthy
    environment:
      - DB_TYPE=postgres
      - DB_HOST=wiki-db
      - DB_PORT=5432
      - DB_USER=${POSTGRES_USER}
      - DB_PASS=${POSTGRES_PASSWORD}
      - DB_NAME=${POSTGRES_DB}
      - TZ=Europe/Paris
    networks:
      - wiki_net
      - web_web_net
    restart: unless-stopped

networks:
  wiki_net:
    driver: bridge
  web_web_net:
    external: true
    name: web_web_net
```

### III.3 Démarrer la stack Wiki.js

```shell
cd ~/stacks/wiki
podman-compose up -d
podman ps --filter name=wiki
```

_Vérification :_ `wiki-db` doit afficher `Up (healthy)` et `wikijs` `Up`.

---

## IV. Exposition HTTPS via Caddy sur le port `8443`

### IV.1 Ouvrir le port `8443` dans `~/stacks/web/compose.yml`

Sous le service `caddy`, ajoutez `- "8443:8443"` dans la section `ports:` :

```yaml
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
      - "8443:8443"
```

### IV.2 Ajouter le bloc dans `~/stacks/web/Caddyfile`

```caddy
minimoi.mynetgear.com:8443 {
    log {
        output file /var/log/caddy/access.log {
            roll_size 10mb
            roll_keep 5
        }
        format json
    }

    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "SAMEORIGIN"
        Referrer-Policy "strict-origin-when-cross-origin"
        -Server
    }

    route {
        crowdsec

        handle /oauth2/* {
            reverse_proxy oauth2-proxy:4180 {
                header_up X-Real-IP {remote_host}
                header_up X-Forwarded-Uri {uri}
            }
        }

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

            reverse_proxy wikijs:3000
        }
    }
}
```

### IV.3 Appliquer la configuration Caddy (sans couper `web_web_net`)

```shell
cd ~/stacks/web
podman-compose up -d caddy
```

---

## V. Premier démarrage et utilisation

1. Connectez-vous d'abord sur **`https://minimoi.mynetgear.com`** via Google OAuth2 (pour obtenir le cookie de session `_miniia_auth`, partagé sur tous les ports du domaine).
2. Ouvrez **`https://minimoi.mynetgear.com:8443`** (ou cliquez sur la carte **`wikijs`** du portail).
3. Complétez l'assistant initial de Wiki.js :
   - E-mail et mot de passe du compte administrateur du wiki.
   - **Site URL :** `https://minimoi.mynetgear.com:8443`.

---

## VI. Maintenance et sauvegarde

- **Mettre à jour Wiki.js :**
  ```shell
  cd ~/stacks/wiki
  podman-compose pull
  podman-compose up -d
  ```
- **Sauvegarde :**
  - Base PostgreSQL dans `~/stacks/wiki/db` et configuration dans `~/stacks/wiki/.env`.
  - Sauvegarde Git native possible depuis *Administration → Stockage → Git* vers un dépôt **Forgejo** (`http://forgejo:3000/...`).
