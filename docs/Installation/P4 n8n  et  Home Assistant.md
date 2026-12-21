
---
## I. Présentation
Voici une présentation des deux outils à installer à côté de `halogen-flash-server`, ainsi que de la façon dont ils travaillent ensemble sur le serveur.
### 1. **n8n** : le chef d'orchestre des automatisations et des messages

**n8n** est une version auto-hébergée, plus puissante et plus respectueuse de la vie privée de Zapier ou Make. Il fonctionne sous forme de **workflows visuels** : il suffit de relier des boîtes (des _nœuds_) entre elles pour créer des scénarios automatiques.

- **Ce qu'il sait faire :** il se connecte aux services externes (boîte mail IMAP/Gmail, Discord, Instagram, WhatsApp, flux RSS, calendrier, bases de données, APIs HTTP…).
- **Son rôle dans l'installation :**
    1. Il **écoute** les canaux de communication 24/7 (par exemple : _« un nouveau mail important arrive »_ ou _« un message est posté sur Discord »_).
    2. Il **transmet** ce contenu en local à `halogen-flash-server` pour lui demander de le résumer, le trier, le traduire ou rédiger une proposition de réponse.
    3. Il **exécute l'action** (envoyer un résumé sur Discord/WhatsApp, créer un brouillon dans la boîte mail, etc.).
- **Pourquoi c'est rassurant pour la sécurité :** l'administrateur décide exactement de ce que n8n a le droit de faire à chaque étape. Il est par exemple possible de l'obliger à _préparer un brouillon_ plutôt que d'envoyer un mail tout seul.
### 2. **Home Assistant** : le tableau de bord et le cerveau de la maison

**Home Assistant** est la référence open-source de la domotique auto-hébergée. Contrairement aux applications propriétaires de chaque marque, il centralise **tous les appareils connectés** au même endroit, en local.

  - **Ce qu'il sait faire :** piloter et surveiller des caméras (RTSP, ESP32, etc.), prises connectées, capteurs de température/mouvement, éclairages, tondeuse robot, météo locale, etc.
- **Son rôle dans l'installation :**
    1. Il **centralise** l'état de la maison sur une interface web unique (accessible sur le réseau local ou via un VPN privé) et via une app mobile.
    2. Il gère des **automatisations fiables et instantanées** qui n'ont pas besoin d'un LLM pour fonctionner (_« si un capteur détecte un mouvement à 23h, allumer la lumière et enregistrer un extrait »_).
    3. Il envoie une **alerte** à n8n (ou directement à `halogen-flash-server`) uniquement quand un événement mérite une analyse ou un résumé en langage naturel.
### Comment les deux se complètent

| **Outil**                | **Rôle principal**                              | **Exemple concret**                                                                                         |
| ------------------------ | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Home Assistant**       | Capteurs, caméras, matériel de la maison        | Détecte un mouvement devant le poulailler ou une prise qui disjoncte.                                       |
| **n8n**                  | Communication, scénarios, lien entre applis     | Reçoit l'alerte de Home Assistant, demande une reformulation à l'IA, et prévient sur Discord / WhatsApp. |
| **halogen-flash-server** | Le moteur IA (compréhension, résumé, rédaction) | Résume les mails du matin ou analyse la description d'une alerte domotique.                                 |
Les deux sont très légers en RAM comparés à un gros modèle de langage, tournent dans des conteneurs Podman isolés, et gardent les données **en local**.

---
## II. `compose.yml` pour ***n8n*** et ***Home Assistant***

Voici le fichier `compose.yml` sécurisé pour faire tourner **n8n** (orchestration des mails, Discord, Instagram, WhatsApp) et **Home Assistant** (supervision de la maison et des caméras), tous deux connectés en circuit fermé au réseau `ai_internal` de `halogen-flash-server`.
### Étape 1 : Créer les dossiers de la stack

Se connecter avec l'utilisateur dédié `apps` (`sudo -iu apps`) et créer la structure des dossiers :

```shell
mkdir -p ~/stacks/assistant/{n8n_data,homeassistant_config}
```

_Vérification :_ lancer `ls -la ~/stacks/assistant` — `n8n_data` et `homeassistant_config` appartenant à `apps` doivent apparaître.
### Étape 2 : Créer le fichier `~/stacks/assistant/compose.yml`

Ouvrir le fichier avec `nano` :

```shell
nano ~/stacks/assistant/compose.yml
```

Coller cette configuration :

```
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    security_opt:
      - no-new-privileges:true
    ports:
      # Accessible uniquement sur la machine locale (127.0.0.1).
      # Remplacer 127.0.0.1 par l'IP LAN du Bosgame M5 (ex: 192.168.1.50)
      # pour accéder à l'interface web depuis le PC principal sur le réseau local.
      - "127.0.0.1:5678:5678"
    environment:
      - TZ=Europe/Paris
      - GENERIC_TIMEZONE=Europe/Paris
      # Sécuriser les cookies de session en cas de passage derrière HTTPS plus tard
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
      # Interface web accessible uniquement en local (remplacer 127.0.0.1 par l'IP LAN si besoin)
      - "127.0.0.1:8123:8123"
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
  # Réseau dédié pour que n8n et Home Assistant communiquent entre eux
  assistant_net:
    driver: bridge
```

_Vérification :_ enregistrer avec `Ctrl + O`, `Entrée`, puis quitter avec `Ctrl + X`.
### Étape 3 : Lancer la stack et vérifier la connexion à l'IA

S'assurer d'abord que `halogen-flash-server` est bien démarré (c'est lui qui crée le réseau `ai_internal`), puis lancer :

```shell
cd ~/stacks/assistant
podman-compose pull
podman-compose up -d
```

_Vérification :_
1. Lancer `podman ps` — `n8n`, `homeassistant` et `halogen-flash-server` doivent être en statut `Up`.
2. Tester que `n8n` arrive bien à joindre `halogen-flash-server` via le réseau interne (sans passer par Internet ni par le LAN) :

    ```shell
    podman exec -it n8n wget -qO- http://halogen-flash-server:8000/v1/models
    ```
    
    La réponse JSON listant le modèle chargé sur `halogen-flash-server` doit s'afficher.
### Étape 4 : Configurer la connexion dans n8n et Home Assistant

- **Dans n8n (`http://<IP>:5678`) :**
    
    - Créer le compte administrateur local.
        
    - Ajouter un nœud **OpenAI Chat Model** (ou **Basic LLM Chain**), créer un _Credential_ de type **OpenAI API** :
        
        - **API Key :** renseigner n'importe quelle valeur (ex. `local-halogen`).
            
        - **Base URL :** `http://halogen-flash-server:8000/v1`
            
- **Dans Home Assistant (`http://<IP>:8123`) :**
    
    - Si Home Assistant doit communiquer avec `n8n` (ex. envoyer une alerte caméra pour que l'IA la résume et la poste sur Discord/WhatsApp), utiliser directement l'adresse interne `http://n8n:5678/webhook/...`.
        
    - **Remarque réseau (domotique) :** si certains objets connectés utilisent la découverte automatique locale (mDNS / SSDP / Bluetooth), noter que le mode réseau _bridge_ (isolé) ne la laisse pas passer. Il faudra alors soit ajouter ces appareils par leur adresse IP fixe, soit envisager `network_mode: host` uniquement pour Home Assistant si nécessaire.
        

### Rappel sécurité important

- **Aucun port ouvert sur la box :** ne rediriger ni le port `5678` (n8n), ni le port `8123` (Home Assistant), ni le port `8000` (IA). Pour y accéder depuis l'extérieur, passer par un VPN privé (**WireGuard** ou **Tailscale**).
- **Attention aux webhooks publics (WhatsApp / Instagram) :** s'il faut plus tard recevoir des webhooks entrants de Meta, exposer **uniquement** le chemin `/webhook/...` via le reverse proxy **Caddy** (protégé par **CrowdSec**), jamais l'interface d'administration de n8n.