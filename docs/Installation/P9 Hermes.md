## I. Présentation de Hermes Agent

**Hermes Agent** ([hermes-agent.org/fr](https://hermes-agent.org/fr/)) est un agent IA autonome open-source développé par **Nous Research**, gratuit en auto-hébergement (vous ne payez rien pour le logiciel, et **0 € d'API** si vous le branchez sur `halogen-flash-server` en local).

Contrairement à une interface de chat classique comme **Open WebUI** (qui répond uniquement quand vous lui parlez), Hermes fonctionne comme un **agent persistant 24/7** :

- **Mémoire persistante et apprentissage :** il conserve une mémoire à long terme (faits, préférences, contexte des sessions dans SQLite et fichiers locaux) et crée ses propres **compétences (_skills_)** réutilisables à partir des tâches qu'il accomplit.
- **Passerelle multi-canaux (_Gateway_) :** vous pouvez discuter avec lui à distance depuis **Telegram, Discord, Slack ou WhatsApp**, ou directement en ligne de commande (`hermes chat`).
- **Exécution d'outils et tâches planifiées (`cron`) :** il sait exécuter des commandes shell dans son conteneur isolé, lire/écrire des fichiers, faire des recherches web et déclencher des tâches récurrentes automatiquement.
- **Compatible LLM local :** il se connecte nativement à n'importe quelle API compatible OpenAI, dont **`halogen-flash-server`** sur le réseau privé `ai_internal` (`http://halogen-flash-server:8731/v1`).

---

## II. Exemples concrets d'utilisation sur `<HOSTNAME>`

1. **Assistant personnel privé sur Telegram / Discord (connecté à Halogen)**
   - Depuis votre téléphone en déplacement, vous lui envoyez un message sur Telegram ou Discord : il répond en s'appuyant sur `halogen-qwen3.8-flash-next`, se souvient de vos projets/préférences d'une semaine sur l'autre, et garde l'ensemble des données et de l'historique sur `<HOSTNAME>`.
2. **Veille et synthèses automatisées (`cron` + _skills_)**
   - Vous lui demandez une fois : _« Chaque matin à 8h, récupère les actualités de telle source / tel flux RSS, résume les points clés en français et envoie-les-moi sur Discord »_. Hermes programme la tâche récurrente, mémorise la procédure sous forme de _skill_ et exécute la veille tout seul.

---

## III. Installation sur `<HOSTNAME>` via Podman (en tant que `apps`)

_(Prérequis : `halogen-flash-server` et le réseau `ai_internal` doivent déjà être actifs — voir [P2 Halogen-flash-server](P2%20Halogen-flash-server.md).)_

### III.1 Préparer le dossier de la stack

Connectez-vous sous l'utilisateur `apps` (`sudo -iu apps`) et créez le dossier persistant :

```shell
mkdir -p ~/stacks/hermes/data
cd ~/stacks/hermes
podman unshare chown -R 1000:1000 ~/stacks/hermes/data
```

_Vérification :_ `ls -la ~/stacks/hermes` affiche le dossier `data`.

### III.2 Assistant de configuration initial (`setup`)

Avant de lancer l'agent en arrière-plan, exécutez un conteneur temporaire interactif pour configurer le modèle IA (et vos canaux comme Telegram/Discord) :

```shell
podman run -it --rm \
  --network ai_internal \
  -v ~/stacks/hermes/data:/opt/data:Z \
  docker.io/nousresearch/hermes-agent:latest setup
```

Lors de l'assistant :
- **Fournisseur / Endpoint OpenAI personnalisé :**
  - **Base URL :** `http://halogen-flash-server:8731/v1`
  - **API Key :** `sk-local`
  - **Modèle :** `halogen-qwen3.8-flash-next`
- **Passerelle (optionnel) :** renseignez votre jeton de bot **Telegram** ou **Discord** si vous souhaitez piloter Hermes depuis votre messagerie.

### III.3 Créer le fichier `~/stacks/hermes/compose.yml`

```shell
cat <<'EOF' > ~/stacks/hermes/compose.yml
services:
  hermes:
    image: docker.io/nousresearch/hermes-agent:latest
    container_name: hermes-agent
    command: ["gateway", "run"]
    security_opt:
      - no-new-privileges:true
    environment:
      - HERMES_UID=1000
      - HERMES_GID=1000
      - TZ=Europe/Paris
    volumes:
      - ./data:/opt/data:Z
    networks:
      - ai_internal
      - forgejo_internal
    restart: unless-stopped

networks:
  ai_internal:
    external: true
    name: ai_internal
  forgejo_internal:
    external: true
    name: forgejo_internal
EOF
```

_Points clés :_
- `./data:/opt/data:Z` : persiste la configuration, la base SQLite (`state.db`), la mémoire et les _skills_ avec le label SELinux `:Z`.
- `ai_internal` (`external: true`) : permet à Hermes de joindre `http://halogen-flash-server:8731/v1` en circuit fermé sans exposer de port sur le réseau local.
- `forgejo_internal` (`external: true`) : réseau interne optionnel créé dans [P8 serveur Git](P8%20serveur%20Git.md) (`podman network create --internal forgejo_internal`) pour permettre à Hermes de joindre Forgejo sur `http://forgejo:3000` en circuit fermé.
- *(Optionnel : si vous activez le tableau de bord / API locale d'Hermes sur le port `8642`, ajoutez `ports: ["8642:8642"]` et ouvrez `8642/tcp` dans `firewalld` en tant que `<USER>`.)*

### III.4 Démarrer et vérifier

```shell
cd ~/stacks/hermes
podman-compose up -d
podman logs -f hermes-agent
```

_Vérification :_ `podman ps` affiche `hermes-agent` avec le statut `Up` (appuyez sur `Ctrl + C` pour quitter les logs).

Pour tester directement en ligne de commande depuis `<HOSTNAME>` :

```shell
podman exec -it hermes-agent hermes chat
```

---

## IV. Maintenance et sécurité

- **Mettre à jour Hermes :** les conteneurs ne s'auto-mettent pas à jour via `hermes update` ; utilisez `podman-compose` :
  ```shell
  cd ~/stacks/hermes
  podman-compose pull
  podman-compose up -d
  ```
- **Sauvegarder :** toute la mémoire, les _skills_ et la configuration se trouvent dans `~/stacks/hermes/data`.
- **Sécurité :** n'ouvrez aucun port sur la Livebox pour Hermes. Si vous utilisez Telegram ou Discord, Hermes établit une connexion sortante chiffrée sans nécessiter de port entrant ouvert sur votre box, et reste isolé dans son conteneur Podman _rootless_.

---

## V. Intégration avec un serveur Discord

Hermes se connecte à Discord via une passerelle WebSocket sortante : **aucun port n'est à ouvrir** sur la Livebox ni dans `firewalld`.

### V.1 Créer le bot sur le portail Discord

1. Rendez-vous sur le [Discord Developer Portal](https://discord.com/developers/applications) et cliquez sur **New Application** (ex. `Hermes MiniIA`).
2. Dans l'onglet **Bot** :
   - Cliquez sur **Reset Token** et copiez le **Bot Token** (à garder confidentiel).
   - Sous **Privileged Gateway Intents**, activez impérativement **Message Content Intent** (indispensable pour lire les messages) et **Server Members Intent**, puis sauvegardez.
3. Dans l'onglet **OAuth2 → URL Generator** (ou **Installation**) :
   - Cochez les scopes `bot` et `applications.commands`.
   - Cochez uniquement les permissions nécessaires : `View Channels`, `Send Messages`, `Read Message History`, `Manage Threads` *(évitez `Administrator`)*.
   - Ouvrez l'URL générée dans votre navigateur pour inviter le bot sur votre serveur Discord.

### V.2 Lier le bot à Hermes et sécuriser l'accès (en tant que `apps`)

Par sécurité (_fail-closed_), Hermes refuse par défaut de répondre aux utilisateurs non autorisés.

1. **Récupérez votre ID utilisateur Discord :** dans Discord (*Paramètres → Avancés*), activez le **Mode développeur**, puis faites un clic droit sur votre profil → **Copier l'identifiant utilisateur**.
2. **Lancez l'assistant de passerelle dans le conteneur Hermes :**
   ```shell
   podman exec -it hermes-agent hermes gateway setup
   ```
   - Sélectionnez **Discord**.
   - Collez votre **Bot Token**.
   - Renseignez votre **User ID** Discord dans la liste des utilisateurs autorisés (*Allowed Users*).
3. **Redémarrez le conteneur pour appliquer la configuration :**
   ```shell
   cd ~/stacks/hermes
   podman-compose restart
   ```

### V.3 Tester sur Discord

- **En message privé (DM) :** envoyez directement un message au bot.
- **Dans un salon du serveur :** mentionnez `@Hermes` devant votre demande (par défaut, il ne répond dans un salon public que lorsqu'il est mentionné, sauf si vous ajoutez l'ID du salon dans `DISCORD_FREE_RESPONSE_CHANNELS`).
- _En cas de bot muet :_ vérifiez les logs (`podman logs --tail 50 hermes-agent`) et assurez-vous que **Message Content Intent** est bien activé et que votre **User ID** figure dans l'allowlist.

---

## Annexe A : Différences entre `n8n` (P4) et `Hermes Agent` (P9)

Bien que **n8n** ([P4 n8n et Home Assistant](P4%20n8n%20%20et%20%20Home%20Assistant.md)) et **Hermes Agent** utilisent tous les deux `halogen-flash-server` en local, ils répondent à deux logiques très différentes :

| **Critère** | **n8n (P4)** | **Hermes Agent (P9)** |
| --- | --- | --- |
| **Logique de fonctionnement** | **Workflow visuel déterministe** : l'administrateur câble chaque étape à l'avance ; l'IA est appelée comme un maillon précis (résumer, trier, rédiger). | **Agent autonome** : l'utilisateur donne un objectif en langage naturel ; l'agent décide seul des outils à appeler, des étapes et des relances. |
| **Mémoire & apprentissage** | Sans mémoire à long terme par défaut (chaque exécution est indépendante, sauf ajout explicite d'une base). | **Mémoire persistante native** (faits, préférences, historique) et création de **_skills_** réutilisables au fil du temps. |
| **Contrôle et sécurité** | **Prévisible et encadré** : impossible qu'il sorte du scénario prévu (ex. préparer un brouillon de mail sans jamais l'envoyer). | **Plus libre / exploratoire** : exécute des commandes dans son conteneur isolé et adapte son comportement, donc moins strict qu'un workflow figé. |
| **Intégrations fortes** | Des centaines de connecteurs prêts à l'emploi : **Home Assistant**, IMAP/Gmail, calendriers, bases de données, Instagram, WhatsApp, webhooks HTTP. | Messageries conversationnelles (**Telegram, Discord, Slack, WhatsApp**), terminal/fichiers, recherche web, tâches `cron`. |
| **Interface principale** | Éditeur visuel web (`http://<IP_HOST>:5678`). | Chat via messagerie (Telegram/Discord) ou terminal (`hermes chat`). |

### Quand choisir l'un, l'autre, ou les deux ?

- **Choisissez `n8n`** pour les **automatisations fiables et répétitives** liées à vos applications et à la maison : alerte caméra Home Assistant → résumé IA → notification Discord, ou tri des mails entrants avec création de brouillons.
- **Choisissez `Hermes Agent`** comme **assistant personnel autonome** avec mémoire à long terme, capable de mener des recherches, d'exécuter des tâches ponctuelles ou de gérer une veille personnalisée depuis Telegram/Discord.
- **Les deux ensemble :** ils sont complémentaires sur `ai_internal` — vous pouvez par exemple demander à **Hermes** d'appeler un **webhook `n8n`** pour déclencher une action domotique ou envoyer un message de façon strictement encadrée par `n8n`.

---

## Annexe B : Configuration effective déployée sur `<HOSTNAME>` (`<IP_HOST>`)

Cette section récapitule l'ensemble des réglages réellement en place sur `<HOSTNAME>` (utilisateur `apps`, réseau Ethernet `eno1`).

### 1. Stack Podman (`~/stacks/hermes/compose.yml`)

```yaml
services:
  hermes:
    image: docker.io/nousresearch/hermes-agent:latest
    container_name: hermes-agent
    command: ["gateway", "run"]
    security_opt:
      - no-new-privileges:true
    environment:
      - HERMES_UID=1000
      - HERMES_GID=1000
      - TZ=Europe/Paris
    ports:
      - "9120:9120"
    volumes:
      - ./data:/opt/data:Z
      - "./scans:/opt/data/home/Documents/Scans classés:Z"
    networks:
      - ai_internal
    restart: unless-stopped

networks:
  ai_internal:
    external: true
    name: ai_internal
```

* **Redémarrage automatique :** assuré par `restart: unless-stopped` + `Linger=yes` et `podman-restart.service` côté `apps`.
* **Dossier de scans accessible sur l'hôte :** `./scans` (`~/stacks/hermes/scans/`) est monté sur `/opt/data/home/Documents/Scans classés` dans le conteneur (permissions `755`/`644`, UID `1000:1000` mappé sur `590823`), ce qui rend les PDF classés et fichiers (`Journal.md`, `.deadlines.json`, `.processed.json`) directement lisibles côté `apps`.

### 2. Modèle IA local (`~/stacks/hermes/data/config.yaml`)

```yaml
model:
  default: "halogen-qwen3.8-flash-next"
  provider: "custom"
  api_key: "sk-local"
  base_url: "http://halogen-flash-server:8731/v1"
```

### 3. Interface Web (`hermes webapp` sur le port `9120`)

* **URL :** `http://<IP_HOST>:9120`
* **Réglages dans `config.yaml` :**
  ```yaml
  webapp:
    enabled: true
    host: "0.0.0.0"
    port: 9120
  ```
* **Authentification locale (`dashboard.basic_auth`) :** obligatoire dès que l'écoute dépasse `127.0.0.1` — identifiant `admin`, mot de passe défini via `podman exec -it hermes-agent hermes webapp password`.
* **Pare-feu (`firewalld`) :** port `9120/tcp` ouvert sur `<HOSTNAME>`.

### 4. Passerelle Discord

* **Bot :** `Hermes MiniIA#3713` (avec **Message Content Intent** activé).
* **Contrôle d'accès :** allowlist configurée via `podman exec -it hermes-agent hermes gateway setup` (`@pommovore` + User ID autorisé, *Home Channel* configuré).
* **Commandes enregistrées :** slash-command `/skill` synchronisée automatiquement avec les *skills* disponibles.

### 5. Intégrations Google directes via MCP (sans passer par Nous Research)

Les deux intégrations Google utilisent **votre propre projet Google Cloud** (type *Application de bureau*) et des tokens OAuth stockés localement dans `/opt/data/gdrive/` (`~/stacks/hermes/data/gdrive/`), sans utiliser le bouton *Connect* du portail Nous Research :

* **Identifiants OAuth partagés :** `/opt/data/gdrive/gcp-oauth.keys.json` (APIs activées : **Google Drive API** et **Google Calendar API**).
* **Tokens locaux (`chmod 600`, propriétaire `hermes:hermes`) :**
  * Drive : `/opt/data/gdrive/.gdrive-server-credentials.json`
  * Calendar : `/opt/data/gdrive/gcal-tokens.json` (format multi-comptes sous la clé `"normal"`)
* **Déclaration dans `/opt/data/config.yaml` :**
  ```yaml
  mcp_servers:
    gdrive:
      command: npx
      args: ["-y", "@isaacphi/mcp-gdrive"]
      env:
        GDRIVE_CREDS_DIR: "/opt/data/gdrive"
        CLIENT_ID: "<CLIENT_ID>"
        CLIENT_SECRET: "<CLIENT_SECRET>"
    gcal:
      command: npx
      args: ["-y", "@cocal/google-calendar-mcp"]
      env:
        GOOGLE_OAUTH_CREDENTIALS: "/opt/data/gdrive/gcp-oauth.keys.json"
        GOOGLE_CALENDAR_MCP_TOKEN_PATH: "/opt/data/gdrive/gcal-tokens.json"
  ```
* **Outils exposés :**
  * **`gdrive` (6 outils) :** `gdrive_search`, `gdrive_read_file`, `gsheets_read`, `gsheets_update_cell`, `list_resources`, `read_resource`.
  * **`gcal` (17 outils) :** `create_event`, `create_events`, `update_event`, `delete_event`, `list_calendars`, `list_events`, `get_event`, `search_events`, `get_freebusy`, `respond_to_event`, `get_current_time`, etc.

### 6. Horloge système sur `<HOSTNAME>`

Pour garantir l'exactitude des tâches `cron`, des rappels et de la validation TLS/OAuth, l'horloge de `<HOSTNAME>` a été passée en UTC matériel avec synchronisation NTP active (`<USER>`) :

```shell
sudo timedatectl set-local-rtc 0
sudo timedatectl set-ntp true
```

### 7. Module Vision (`halogen-flash-server` + `vision_analyze`)

1. **Côté `halogen-flash-server` (`~/stacks/ai/compose.yml`) :**
   Le fichier vision `qwen38-flash-next-vision.hgn` n'est chargé que si la variable suivante est définie :
   ```yaml
   environment:
     - HALOGEN_VISION_TOWER=/models/qwen38-flash-next-vision.hgn
   ```
   Redémarrer `~/stacks/ai` (`podman-compose up -d`) puis vérifier que `/health` retourne `"vision":{"enabled":true}`.

2. **Côté Hermes (`/opt/data/config.yaml`) :**
   ```shell
   podman exec hermes-agent hermes config set auxiliary.vision.provider custom
   podman exec hermes-agent hermes config set auxiliary.vision.base_url http://halogen-flash-server:8731/v1
   podman exec hermes-agent hermes config set auxiliary.vision.api_key sk-local
   podman exec hermes-agent hermes config set auxiliary.vision.model halogen-qwen3.8-flash-next
   podman exec hermes-agent hermes config set auxiliary.vision.timeout 60
   ```
   *(La clé est stockée dans `.env` sous `AUXILIARY_VISION_API_KEY`.)* Redémarrer ensuite `hermes-agent` (`cd ~/stacks/hermes && podman-compose restart`).



