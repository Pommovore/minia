## I. Présentation

Voici une présentation des deux outils à installer à côté de `halogen-flash-server`, ainsi que de la façon dont ils travaillent ensemble sur le serveur.

### I.1 **n8n** : le chef d'orchestre des automatisations et des messages

**n8n** est une version auto-hébergée, plus puissante et plus respectueuse de la vie privée de Zapier ou Make. Il fonctionne sous forme de **workflows visuels** : il suffit de relier des boîtes (des _nœuds_) entre elles pour créer des scénarios automatiques.

- **Ce qu'il sait faire :** il se connecte aux services externes (boîte mail IMAP/Gmail, Discord, Instagram, WhatsApp, flux RSS, calendrier, bases de données, APIs HTTP…).
- **Son rôle dans l'installation :**
  1. Il **écoute** les canaux de communication 24/7 (par exemple : _« un nouveau mail important arrive »_ ou _« un message est posté sur Discord »_).
  2. Il **transmet** ce contenu en local à `halogen-flash-server` pour lui demander de le résumer, le trier, le traduire ou rédiger une proposition de réponse.
  3. Il **exécute l'action** (envoyer un résumé sur Discord/WhatsApp, créer un brouillon dans la boîte mail, etc.).
- **Pourquoi c'est rassurant pour la sécurité :** l'administrateur décide exactement de ce que n8n a le droit de faire à chaque étape. Il est par exemple possible de l'obliger à _préparer un brouillon_ plutôt que d'envoyer un mail tout seul.

### I.2 **Home Assistant** : le tableau de bord et le cerveau de la maison

**Home Assistant** est la référence open-source de la domotique auto-hébergée. Contrairement aux applications propriétaires de chaque marque, il centralise **tous les appareils connectés** au même endroit, en local.

- **Ce qu'il sait faire :** piloter et surveiller des caméras (RTSP, ESP32, etc.), prises connectées, capteurs de température/mouvement, éclairages, tondeuse robot, météo locale, etc.
- **Son rôle dans l'installation :**
  1. Il **centralise** l'état de la maison sur une interface web unique (accessible sur le réseau local ou via un VPN privé) et via une app mobile.
  2. Il gère des **automatisations fiables et instantanées** qui n'ont pas besoin d'un LLM pour fonctionner (_« si un capteur détecte un mouvement à 23h, allumer la lumière et enregistrer un extrait »_).
  3. Il envoie une **alerte** à n8n (ou directement à `halogen-flash-server`) uniquement quand un événement mérite une analyse ou un résumé en langage naturel.

### I.3 Comment les deux se complètent

| **Outil**                | **Rôle principal**                              | **Exemple concret**                                                                                      |
| ------------------------ | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Home Assistant**       | Capteurs, caméras, matériel de la maison        | Détecte un mouvement devant le poulailler ou une prise qui disjoncte.                                    |
| **n8n**                  | Communication, scénarios, lien entre applis     | Reçoit l'alerte de Home Assistant, demande une reformulation à l'IA, et prévient sur Discord / WhatsApp. |
| **halogen-flash-server** | Le moteur IA (compréhension, résumé, rédaction) | Résume les mails du matin ou analyse la description d'une alerte domotique.                              |

Les deux sont très légers en RAM comparés à un gros modèle de langage, tournent dans des conteneurs Podman isolés, et gardent les données **en local**.

---

## II. Installation de `n8n` et `Home Assistant`

Voici le fichier `compose.yml` sécurisé pour faire tourner **n8n** (orchestration des mails, Discord, Instagram, WhatsApp) et **Home Assistant** (supervision de la maison et des caméras), tous deux connectés en circuit fermé au réseau `ai_internal` de `halogen-flash-server`.

### II.1 Ouvrir les ports `5678` et `8123` dans `firewalld` (en tant que `<USER>`)

Pour accéder aux interfaces web de `n8n` (`5678`) et `Home Assistant` (`8123`) depuis votre PC principal (`madgamer2`) sur le réseau local, autorisez ces ports dans le pare-feu Fedora :

```shell
sudo firewall-cmd --permanent --add-port=5678/tcp
sudo firewall-cmd --permanent --add-port=8123/tcp
sudo firewall-cmd --reload
```

_Vérification :_ `sudo firewall-cmd --list-ports` doit afficher `5678/tcp` et `8123/tcp`.

### II.2 Créer les dossiers de la stack et ajuster les permissions (en tant que `apps`)

_(Prérequis : `podman-compose` installé et `sudo loginctl enable-linger apps` activé lors de l'installation de Halogen en P2.)_

Connectez-vous avec l'utilisateur dédié `apps` (`sudo -iu apps`) et créez la structure des dossiers :

```shell
mkdir -p ~/stacks/assistant/{n8n_data,homeassistant_config}
```

L'image `n8n` tourne sous l'utilisateur interne `node` (UID `1000`). En Podman _rootless_, donnez les droits à cet UID sur `n8n_data` pour éviter une erreur `EACCES: permission denied` au démarrage :

```shell
podman unshare chown -R 1000:1000 ~/stacks/assistant/n8n_data
```

_Vérification :_ lancez `ls -la ~/stacks/assistant` — `n8n_data` et `homeassistant_config` doivent apparaître.

### II.3 Créer le fichier `~/stacks/assistant/compose.yml`

Ouvrez le fichier avec `nano` :

```shell
nano ~/stacks/assistant/compose.yml
```

Collez cette configuration :

```yaml
services:
  n8n:
    image: ghcr.io/n8n-io/n8n:latest
    container_name: n8n
    security_opt:
      - no-new-privileges:true
    ports:
      # Accessible sur le LAN (<IP_HOST>), localhost et VPN (filtré par firewalld)
      - "5678:5678"
    environment:
      - TZ=Europe/Paris
      - GENERIC_TIMEZONE=Europe/Paris
      # Nécessaire tant que n8n est utilisé en HTTP sur le LAN (passer à true derrière HTTPS/Caddy)
      - N8N_SECURE_COOKIE=false
      # Désactiver les statistiques/télémétries envoyées vers l'extérieur
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_PERSONALIZATION_ENABLED=false
    volumes:
      # Le ":Z" autorise SELinux (Fedora) à laisser le conteneur lire/écrire ce dossier
      - ./n8n_data:/home/node/.n8n:Z
    networks:
      - ai_internal
      - assistant_net
    restart: unless-stopped

  homeassistant:
    image: ghcr.io/home-assistant/home-assistant:stable
    container_name: homeassistant
    security_opt:
      - no-new-privileges:true
    ports:
      # Accessible sur le LAN (<IP_HOST>), localhost et VPN (filtré par firewalld)
      - "8123:8123"
    environment:
      - TZ=Europe/Paris
    volumes:
      - ./homeassistant_config:/config:Z
    networks:
      - ai_internal
      - assistant_net
    restart: unless-stopped

networks:
  # Réseau interne déjà créé par la stack de halogen-flash-server
  ai_internal:
    external: true
    name: ai_internal
  # Réseau dédié pour que n8n et Home Assistant communiquent entre eux
  assistant_net:
    driver: bridge
```

_Vérification :_ enregistrez avec `Ctrl + O`, `Entrée`, puis quittez avec `Ctrl + X`.

### II.4 Lancer la stack et vérifier la connexion à l'IA

Assurez-vous d'abord que `halogen-flash-server` est bien démarré (c'est lui qui crée le réseau `ai_internal`), puis lancez :

```shell
cd ~/stacks/assistant
podman-compose pull
podman-compose up -d
```

_Vérification :_
1. Lancez `podman ps` — `n8n`, `homeassistant` et `halogen-flash-server` doivent être en statut `Up`.
2. Testez que `n8n` arrive bien à joindre `halogen-flash-server` via le réseau interne (sans passer par Internet ni par le LAN) :

   ```shell
   podman exec -it n8n wget -qO- http://halogen-flash-server:8731/v1/models
   ```

   La réponse JSON listant le modèle chargé sur `halogen-flash-server` doit s'afficher.

### II.5 Configurer la connexion dans `n8n` et `Home Assistant`

- **Dans `n8n` ([http://<IP_HOST>:5678](http://<IP_HOST>:5678)) :**
  - Créez le compte administrateur local.
  - Ajoutez un nœud **OpenAI Chat Model** (ou **Basic LLM Chain**), créez un _Credential_ de type **OpenAI API** :
    - **API Key :** renseignez n'importe quelle valeur (ex. `local-halogen`).
    - **Base URL :** `http://halogen-flash-server:8731/v1`

- **Dans `Home Assistant` ([http://<IP_HOST>:8123](http://<IP_HOST>:8123)) :**
  - Si Home Assistant doit communiquer avec `n8n` (ex. envoyer une alerte caméra pour que l'IA la résume et la poste sur Discord/WhatsApp), utilisez directement l'adresse interne `http://n8n:5678/webhook/...`.
  - **Remarque réseau (domotique) :** si certains objets connectés utilisent la découverte automatique locale (mDNS / SSDP / Bluetooth), notez que le mode réseau _bridge_ (isolé) ne la laisse pas passer. Ajoutez alors ces appareils par leur adresse IP fixe. Si vous passez `homeassistant` en `network_mode: host`, retirez ses blocs `ports:` et `networks:` (incompatibles avec `network_mode: host`) et utilisez `http://127.0.0.1:5678/webhook/...` pour joindre `n8n`.

### II.6 Rappel sécurité important

- **Aucun port ouvert sur la box :** ne redirigez ni le port `5678` (n8n), ni le port `8123` (Home Assistant), ni le port `8731` (IA). Pour y accéder depuis l'extérieur, passez par un VPN privé (**WireGuard** ou **Tailscale**).
- **Attention aux webhooks publics (WhatsApp / Instagram) :** s'il faut plus tard recevoir des webhooks entrants de Meta, exposez **uniquement** le chemin `/webhook/...` via le reverse proxy **Caddy** (protégé par **CrowdSec**), jamais l'interface d'administration de n8n.

---

## Annexe 1 : Connexion de la caméra ampoule Wi-Fi SYMYNELEC 2K (2,4 GHz)

Les caméras ampoules **SYMYNELEC 2K Wi-Fi 2,4 GHz** (compatibles Alexa) reposent sur l'écosystème matériel **Tuya / Smart Life**. Pour les intégrer proprement à **Home Assistant** sur `<HOSTNAME>`, le choix de l'application lors de l'appairage initial est déterminant.

### 1. Appairage Wi-Fi (astuce importante : préférer `Smart Life`)

L'application officielle *Symynelec* est une version OEM fermée de Tuya dont les comptes ne sont pas toujours acceptés par l'intégration Home Assistant.

1. **Installez l'application `Smart Life`** (ou *Tuya Smart*) sur votre téléphone plutôt que l'application *Symynelec* *(si la caméra a déjà été associée à l'appli Symynelec, maintenez le bouton **Reset** de la caméra enfoncé ~5 secondes jusqu'au bip de réinitialisation)*.
2. **Passez votre téléphone sur le Wi-Fi `2,4 GHz` de la Livebox** : cette caméra ne supporte pas le `5 GHz`. Si votre Livebox fusionne les bandes `2,4 GHz` et `5 GHz` sous le même nom, séparez-les temporairement dans [http://192.168.1.1](http://192.168.1.1) le temps de l'appairage.
3. Vissez l'ampoule caméra, remettez le courant et attendez ~1 minute (rotation de calibrage + signal sonore d'attente).
4. Dans **Smart Life**, appuyez sur **`+` → Ajouter un appareil → Caméra de sécurité intelligente (Wi-Fi)**, saisissez le mot de passe du Wi-Fi `2,4 GHz`, puis présentez le **QR code** affiché sur l'écran du téléphone à 15–20 cm devant l'objectif jusqu'au bip de confirmation.

### 2. Fixer l'adresse IP de la caméra sur la Livebox

Comme `homeassistant` tourne dans un conteneur Podman en réseau _bridge_ (`assistant_net`), il est indispensable que la caméra conserve toujours la même adresse IP locale :

1. Ouvrez [http://192.168.1.1](http://192.168.1.1) → **Réseau → DHCP** (ou **Mes équipements**).
2. Repérez la caméra nouvellement connectée, notez son adresse IP (ex. `192.168.1.60`) et activez un **bail DHCP statique**.

### 3. Intégrer la caméra dans Home Assistant (`http://<IP_HOST>:8123`)

Selon la version du firmware de votre caméra SYMYNELEC, deux méthodes existent (testez la **Méthode A** en priorité).

#### Méthode A — En local via `ONVIF` / `RTSP` (recommandée si disponible)

Certains firmwares SYMYNELEC 2K proposent une option **ONVIF** locale, ce qui évite toute dépendance au cloud :

1. Dans l'application mobile → **Paramètres de la caméra (`...`)**, cherchez le menu **ONVIF**.
2. S'il est présent, activez **ONVIF** et définissez un **mot de passe local** (l'utilisateur par défaut est `admin`).
3. Dans Home Assistant, allez dans **Paramètres → Appareils et services → Ajouter une intégration → ONVIF** :
   - **Hôte :** l'IP fixe de la caméra (ex. `192.168.1.60`)
   - **Port :** généralement `8000`, `80` ou `8899` *(pour trouver le port ouvert depuis `<HOSTNAME>` : `nc -zv 192.168.1.60 80 554 8000 8554 8899`)*
   - **Utilisateur :** `admin`
   - **Mot de passe :** le mot de passe ONVIF défini à l'étape 2.
4. *(Alternative RTSP directe via l'intégration **Caméra générique**) :* utilisez une URL de type `rtsp://admin:<MOT_DE_PASSE>@192.168.1.60:8554/main` (flux HD) ou `/sub` (flux fluide).

*(Bonus sécurité : en mode 100 % ONVIF/RTSP local, vous pouvez bloquer l'accès Internet sortant de la caméra dans le contrôle d'accès de la Livebox tout en gardant le flux vidéo sur Home Assistant et via Tailscale.)*

#### Méthode B — Via l'intégration `Tuya` (si le menu ONVIF est absent)

Si votre révision matérielle n'affiche pas d'option ONVIF dans les réglages de la caméra :

1. Assurez-vous que la caméra est bien appairée dans l'application **Smart Life** (étape 1).
2. Dans Home Assistant, allez dans **Paramètres → Appareils et services → Ajouter une intégration → Tuya**.
3. Saisissez votre **Code utilisateur** Smart Life (*Moi → icône engrenage → Compte et sécurité → Code utilisateur*), puis validez.
4. Scannez le **QR code** affiché par Home Assistant depuis l'application **Smart Life** (*Moi → icône scanner QR en haut à droite*).
5. La caméra remonte automatiquement dans Home Assistant avec son flux vidéo, la commande de la lampe LED (vision nocturne couleur), la détection de mouvement et les commandes PTZ supportées.

### 4. Relier la détection de mouvement à `n8n` et l'IA (`halogen-flash-server`)

Une fois la caméra intégrée dans Home Assistant, vous pouvez créer une automatisation (**Paramètres → Automatisations**) déclenchée lorsque l'entité de détection de mouvement passe à `Détecté`, qui envoie une requête HTTP POST (ou une capture d'écran) vers `http://n8n:5678/webhook/alerte-camera` pour que `n8n` la fasse résumer/analyser et vous notifie sur Discord.

