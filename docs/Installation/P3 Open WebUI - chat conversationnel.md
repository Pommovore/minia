Open WebUI est l'interface la plus complète pour discuter avec un modèle réflexif en local : elle se connecte directement à l'API OpenAI de Halogen et replie automatiquement la trace de raisonnement. Voici la procédure complète, étape par étape, pour installer **Open WebUI** dans Podman (mode _rootless_ sous l'utilisateur `apps`) et le connecter au serveur **`halogen-flash-server`** sur le réseau interne `ai_internal`.

Open WebUI gère nativement la recherche web, et grâce au mode **Native (par défaut)**, c'est le modèle lui-même (`halogen-qwen3.8-flash-next`) qui décide **quand** lancer une recherche.
##### Comment fonctionne la décision automatique ?

Dans **Admin Panel → Settings → Models → Advanced Parameters → Function Calling**, Open WebUI propose deux comportements :

- **Native (par défaut) :** Open WebUI fournit au modèle deux outils intégrés : `search_web` (qui renvoie des liens et des extraits) et `fetch_url` (qui charge une page web complète dans le contexte). Si `halogen-qwen3.8-flash-next` juge qu'il n'a pas la réponse ou que l'information est trop récente, il appelle lui-même `search_web`, lit les résultats, et peut même lire une page entière avec `fetch_url` ou relancer une seconde recherche. C'est parfaitement adapté à ce modèle, qui est très à l'aise avec les _tool calls_.
    
- **Legacy :** Open WebUI génère systématiquement des requêtes web, charge tous les résultats et injecte les passages les plus pertinents _avant_ de laisser le modèle répondre.
##### Quel moteur de recherche brancher derrière Open WebUI ?

Pour que la recherche fonctionne, il faut activer **Settings → Web Search** dans l'administration d'Open WebUI et choisir un fournisseur :

- **DDGS (DuckDuckGo) :** aucune clé API, rien à installer, idéal pour tester immédiatement.
    
- **SearXNG (recommandé en auto-hébergé) :** un métamoteur open-source léger qu'il est possible de lancer en Podman sur le réseau `ai_internal` (`http://searxng:8080/search?q=<query>&format=json`). Il garde les requêtes privées et évite la dépendance à une API commerciale.
    
    - _Point clé de config :_ dans le fichier `searxng/settings.yml`, penser à ajouter `json` sous `search: formats:` (à côté de `html`) puis à redémarrer le conteneur, sinon les appels d'Open WebUI renvoient une erreur `403 Forbidden`.
        
- **APIs payantes / freemium (Tavily, Brave, Exa, etc.) :** plus fiables si les moteurs publics limitent temporairement le débit de SearXNG ou DuckDuckGo.
##### Activer la recherche dans les chats

Une fois le moteur configuré côté administrateur :
- Dans **Settings → Models** (admin), cocher **Web Search** dans les _Default Features_ du modèle pour que chaque nouvelle conversation démarre avec la recherche active.
- Il est également possible de l'activer/la désactiver au cas par cas dans la barre de saisie du chat.


---
Mode opératoire pour l'installation :
### 1. Ouvrir le port `3000` dans le pare-feu Fedora (en tant que `jack`)

Pour pouvoir ouvrir l'interface d'Open WebUI depuis le PC principal (`madgamer2`), il faut autoriser le port `3000/tcp` dans `firewalld`.

1. Se connecter en SSH sur `miniia` avec `jack` (ou via le terminal Cockpit) et lancer :
    ```shell
    sudo firewall-cmd --permanent --add-port=3000/tcp
    sudo firewall-cmd --reload
    ```
2. _Vérification :_ lancer `sudo firewall-cmd --list-ports` — `3000/tcp` doit apparaître (en plus de `8731/tcp`).
### 2. Créer le dossier de la stack Open WebUI (en tant que `apps`)

Ranger Open WebUI dans son propre dossier `~/stacks/open-webui`, séparé de `~/stacks/ai`, afin de pouvoir le mettre à jour ou le redémarrer sans couper le serveur IA.

1. Passer sur l'utilisateur `apps` :
    ```shell
    sudo -iu apps
    ```
    _Vérification :_ l'invite de commande commence maintenant par `apps@miniia:~`.
2. Créer le dossier de la stack et le sous-dossier pour sauvegarder les conversations et réglages :
    ```shell
    mkdir -p ~/stacks/open-webui/data
    cd ~/stacks/open-webui
    ```
    _Vérification :_ la commande `pwd` doit afficher `/home/apps/stacks/open-webui`.
### 3. Créer le fichier `compose.yml`

Ce fichier indique à Podman quelle image télécharger, quels dossiers partager, et comment se connecter au réseau privé `ai_internal` où tourne déjà `halogen-flash-server`.

1. Créer le fichier `compose.yml` avec la commande suivante :

    ```shell
    cat <<'EOF' > ~/stacks/open-webui/compose.yml
    services:
      open-webui:
        image: ghcr.io/open-webui/open-webui:main
        container_name: open-webui
        ports:
          - "192.168.1.46:3000:8080"
        environment:
          - OPENAI_API_BASE_URL=http://halogen-flash-server:8731/v1
          - OPENAI_API_KEY=sk-local
          - WEBUI_AUTH=true
        volumes:
          - ./data:/app/backend/data:Z
        networks:
          - ai_internal
        restart: unless-stopped
    
    networks:
      ai_internal:
        external: true
        name: ai_internal
    EOF
    ```
    
    _Ce que font les lignes importantes :_
    
    - `192.168.1.46:3000:8080` : rend le port interne `8080` d'Open WebUI accessible sur l'adresse `[http://192.168.1.46:3000](http://192.168.1.46:3000)` du réseau local.
        
    - `OPENAI_API_BASE_URL=http://halogen-flash-server:8731/v1` : indique à Open WebUI de parler directement au conteneur IA par son nom sur le réseau privé.
        
    - `./data:/app/backend/data:Z` : conserve le compte, les chats et les réglages sur le disque (le `:Z` donne les droits SELinux à Podman).
        
    - `external: true` : indique à Podman de réutiliser le réseau `ai_internal` déjà créé par la stack `ai` au lieu d'en créer un nouveau.
        
2. _Vérification :_ lancer `ls -la ~/stacks/open-webui` — le fichier `compose.yml` et le dossier `data` doivent apparaître.

### 4. Vérifier que le réseau `ai_internal` et `halogen-flash-server` sont actifs

Avant de lancer Open WebUI, vérifier que le conteneur IA tourne bien sur le réseau `ai_internal`.

1. Lancer :

    ```shell
    podman ps
    podman network ls
    ```
    
2. _Vérification :_ `halogen-flash-server` doit être listé avec le statut `Up`, et `ai_internal` doit apparaître dans la liste des réseaux.
### 5. Télécharger et démarrer Open WebUI

1. Toujours dans `~/stacks/open-webui` (en tant que `apps`), lancer :

    ```shell
    cd ~/stacks/open-webui
    podman-compose up -d
    ```
    
    _(Le `-d` signifie « détaché » : le conteneur tourne en arrière-plan.)_ _Note :_ le premier démarrage prend généralement quelques minutes, le temps de télécharger l'image d'Open WebUI.
    
2. Suivre les logs pour voir quand il est prêt :

    ```shell
    podman logs -f open-webui
    ```
    
3. _Vérification :_ attendre de voir une ligne indiquant que le serveur Uvicorn est démarré sur `[http://0.0.0.0:8080](http://0.0.0.0:8080)`, puis appuyer sur **`Ctrl + C`** pour quitter l'affichage des logs (le conteneur continue de tourner).
### 6. Premier accès et test depuis le PC (`madgamer2`)

1. Ouvrir un navigateur sur `madgamer2` et aller à l'adresse : `[http://192.168.1.46:3000](http://192.168.1.46:3000)`
    
2. Créer le **compte administrateur** (le tout premier compte créé sur Open WebUI devient automatiquement administrateur).
    
3. Une fois dans l'interface de chat, cliquer sur le sélecteur de modèle en haut à gauche et sélectionner **`halogen-qwen3.8-flash-next`**.
    
4. _Vérification :_ envoyer un message simple comme « bonjour » — le modèle doit répondre en quelques secondes.
### 7. Activer la recherche web et régler le niveau de réflexion (recommandé)

1. **Activer la recherche web (DuckDuckGo, sans clé API) :**
    
    - Cliquer sur l'icône de profil en bas à gauche → **Admin Panel** → **Settings** → **Web Search**.
        
    - Activer **Enable Web Search**, choisir **`duckduckgo`** (ou `ddgs`) dans **Web Search Engine**, puis cliquer sur **Save**.
        
    - _Vérification :_ dans un nouveau chat, une icône de recherche web (globe) apparaît ou peut être activée dans la barre de saisie.
        
2. **Alléger le temps de réflexion au quotidien :**
    
    - Par défaut, Halogen utilise `reasoning_effort: "xhigh"`. Dans **Admin Panel** → **Settings** → **Models**, sélectionner `halogen-qwen3.8-flash-next` et, dans les paramètres avancés (`Advanced Parameters`), il est possible de régler le raisonnement sur `medium` ou `low` si les réponses semblent trop longues sur des questions simples.
### Commandes utiles pour débuter avec Podman (en tant que `apps`)

- **Voir si le conteneur tourne :** `podman ps`
    
- **Voir les derniers logs en cas de souci :** `podman logs --tail 50 open-webui`
    
- **Redémarrer Open WebUI :** `cd ~/stacks/open-webui && podman-compose restart`
    
- **Mettre à jour Open WebUI plus tard :**

    ```shell
    cd ~/stacks/open-webui
    podman-compose pull
    podman-compose up -d
    ```
---
## Annexe 1 :  SearXNG
 **SearXNG** est un **métamoteur de recherche open-source et auto-hébergeable**, axé sur le respect de la vie privée.

En termes simples, au lieu d'envoyer directement les recherches à Google, DuckDuckGo ou Brave, elles sont envoyées à **un propre conteneur SearXNG**. C'est lui qui interroge plusieurs moteurs de recherche en arrière-plan, regroupe et dédoublonne les résultats, puis les renvoie — sans transmettre l'historique, les cookies ni l'adresse IP personnelle aux moteurs (ils ne voient que la requête anonyme venant du serveur).
### Pourquoi c'est intéressant dans cette installation avec Open WebUI ?

- **Vie privée :** les requêtes (et celles déclenchées automatiquement par `halogen-qwen3.8-flash-next`) ne sont pas liées à un compte ni à un profil publicitaire.
    
- **Résultats plus complets et plus fiables :** comme il agrège plusieurs sources (Google, Bing, DuckDuckGo, Wikipedia, GitHub, StackOverflow, etc.), si un moteur limite temporairement le débit ou ne trouve rien, les autres prennent le relais.
    
- **Gratuit et sans clé API :** contrairement à des services comme Tavily, Brave Search API ou Serper, il n'y a pas de quota mensuel ni de clé d'API payante à gérer.
    
- **Très léger :** c'est un petit conteneur Python qui consomme très peu de RAM et qui se branche facilement sur le réseau privé `ai_internal` pour servir uniquement Open WebUI (ou aussi un navigateur au quotidien).
    
- **Format JSON natif pour l'IA :** une fois le format `json` activé dans sa configuration, Open WebUI l'interroge directement en local via `http://searxng:8080/search?q=<query>&format=json`.
    

En résumé : c'est le complément idéal d'Open WebUI pour donner un **accès web local, privé et gratuit** à `halogen-qwen3.8-flash-next`.