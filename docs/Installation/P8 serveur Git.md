## I. Présentation et choix technique

Pour héberger un serveur Git personnel avec une interface web légère sur **Fedora Server** (`<HOSTNAME>`) avec **Podman** (mode _rootless_ sous l'utilisateur `apps`), la solution la plus adaptée est **Forgejo**.

- **Léger et autonome :** un seul conteneur, base de données **SQLite** intégrée (aucun serveur PostgreSQL/MySQL à maintenir) et environ 100–150 Mo de RAM.
- **Interface web complète :** dépôts, historique, comparaison de branches, _Pull Requests_, _Issues_, gestion des clés SSH et jetons d'accès.
- **Ports sans conflit sur `<HOSTNAME>` :**
  - **`3001`** pour l'interface web et Git HTTP (`3000` étant déjà utilisé par Open WebUI).
  - **`2222`** pour Git via SSH (`22` étant déjà utilisé par le SSH de Fedora).

---

## II. Installation

### II.1 Ouvrir les ports `3001` et `2222` dans `firewalld` (en tant que `<USER>`)

Pour accéder à Forgejo depuis le réseau local (`madgamer2`), autorisez les ports `3001/tcp` et `2222/tcp` dans le pare-feu Fedora :

```shell
sudo firewall-cmd --permanent --add-port=3001/tcp
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
```

_Vérification :_ `sudo firewall-cmd --list-ports` doit afficher `3001/tcp` et `2222/tcp`.

*(Ne redirigez pas ces ports sur la Livebox : le serveur Git reste privé sur le LAN / VPN.)*

### II.2 Préparer le dossier de la stack (en tant que `apps`)

_(Prérequis : `podman-compose` installé et `sudo loginctl enable-linger apps` activé.)_

Passez sur l'utilisateur `apps` et créez le dossier dédié :

```shell
sudo -iu apps
mkdir -p ~/stacks/git/data
cd ~/stacks/git
```

_Vérification :_ `pwd` affiche `/home/apps/stacks/git`.

### II.3 Créer le fichier `~/stacks/git/compose.yml`

Créez d'abord le réseau interne partagé avec Hermes (voir section VI) s'il n'existe pas encore :

```shell
podman network create --internal forgejo_internal
```

Puis créez `~/stacks/git/compose.yml` :

```shell
cat <<'EOF' > ~/stacks/git/compose.yml
services:
  forgejo:
    image: codeberg.org/forgejo/forgejo:10
    container_name: forgejo
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - TZ=Europe/Paris
    ports:
      - "3001:3000"   # Interface web & Git HTTP
      - "2222:22"     # Git SSH
    volumes:
      - ./data:/data:Z
    networks:
      - default
      - forgejo_internal
    restart: unless-stopped

networks:
  default:
  forgejo_internal:
    external: true
    name: forgejo_internal
EOF
```

_Points clés :_
- `./data:/data:Z` : stocke les dépôts Git, la base SQLite et la configuration (`app.ini`) de façon persistante, avec le label SELinux `:Z` indispensable sur Fedora.
- `forgejo_internal` (`external: true`) : réseau interne permettant à `hermes-agent` de joindre Forgejo sur `http://forgejo:3000` en circuit fermé.
- `USER_UID=1000` / `USER_GID=1000` : correspond à l'utilisateur interne `git` dans le conteneur (mappé proprement sur `apps` par Podman _rootless_).

### II.4 Démarrer Forgejo

Toujours dans `~/stacks/git` (en tant que `apps`) :

```shell
cd ~/stacks/git
podman-compose up -d
```

Suivez les logs au premier démarrage :

```shell
podman logs -f forgejo
```

_Vérification :_ `podman ps` affiche `forgejo` avec le statut `Up`. Appuyez sur `Ctrl + C` pour quitter les logs.

### II.5 Configuration initiale dans le navigateur

1. Ouvrez [http://<IP_HOST>:3001](http://<IP_HOST>:3001) depuis `madgamer2`.
2. Sur la page d'installation, vérifiez les champs suivants :
   - **Type de base de données :** `SQLite3` (déjà sélectionné par défaut).
   - **Domaine du serveur :** `<IP_HOST>`
   - **Port d'écoute SSH :** `2222`
   - **Port d'écoute HTTP :** `3000` _(port interne du conteneur, ne pas changer)_
   - **URL de base de Forgejo :** `http://<IP_HOST>:3001/`
3. Dépliez **Paramètres du compte administrateur** tout en bas pour créer votre compte admin immédiatement (recommandé).
4. Cliquez sur **Installer Forgejo**.

*(Conseil sécurité : dans **Administration du site → Configuration** ou via `~/stacks/git/data/gitea/conf/app.ini`, passez `DISABLE_REGISTRATION = true` si vous êtes le seul utilisateur.)*

---

## III. Utilisation et maintenance

### III.1 Cloner et pousser un dépôt

- **En HTTP :**
  ```shell
  git clone http://<IP_HOST>:3001/<utilisateur>/<depot>.git
  ```
- **En SSH** (après avoir ajouté votre clé publique dans **Paramètres → Clés SSH / GPG**) :
  ```shell
  git clone ssh://git@<IP_HOST>:2222/<utilisateur>/<depot>.git
  ```

### III.2 Mise à jour et sauvegarde

- **Mettre à jour Forgejo :**
  ```shell
  cd ~/stacks/git
  podman-compose pull
  podman-compose up -d
  ```
- **Sauvegarder :** tout l'état du serveur (dépôts, base SQLite, configuration) se trouve dans `~/stacks/git/data`.

---

## IV. Optionnel : Exposer Forgejo en HTTPS via Caddy

Si vous souhaitez accéder à Forgejo via un sous-domaine (ex. `git.mondomaine.fr`) derrière **Caddy** (voir [P5 serveur WEB](P5%20serveur%20WEB.md)) :

1. Ajoutez un bloc dans `~/stacks/web/Caddyfile` :
   ```caddyfile
   git.mondomaine.fr {
       route {
           crowdsec
           reverse_proxy <IP_HOST>:3001
       }
   }
   ```
2. Rechargez Caddy :
   ```shell
   podman exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```
3. Mettez à jour `ROOT_URL = https://git.mondomaine.fr/` dans `~/stacks/git/data/gitea/conf/app.ini`, puis redémarrez Forgejo (`cd ~/stacks/git && podman-compose restart`).

---

## V. Optionnel : Synchronisation périodique avec GitHub

Forgejo intègre nativement la gestion des miroirs dans les deux sens, sans avoir besoin d'écrire de script `cron` externe.

### V.1 GitHub → Forgejo (Miroir entrant / sauvegarde locale)

Utile pour conserver automatiquement une copie à jour de vos dépôts GitHub sur `<HOSTNAME>` :

1. Dans Forgejo, cliquez sur **+** (en haut à droite) → **Nouvelle migration** → **GitHub**.
2. Saisissez l'URL du dépôt GitHub (et un **Personal Access Token** GitHub si le dépôt est privé).
3. Cochez **Ce dépôt sera un miroir** (*This repository will be a mirror*).
4. Validez : Forgejo récupérera automatiquement les nouveaux commits de façon périodique (toutes les 8 heures par défaut, ajustable dans **Paramètres du dépôt → Miroirs** ou via `DEFAULT_INTERVAL` dans `app.ini`).

### V.2 Forgejo → GitHub (Miroir sortant / _Push Mirror_)

Utile pour travailler en priorité sur votre serveur local `<HOSTNAME>` tout en gardant un miroir public ou sauvegardé sur GitHub :

1. Créez un dépôt vide correspondant sur GitHub.
2. Sur GitHub, générez un **Personal Access Token (PAT)** (*Fine-grained token* avec droit **Contents: Read and write** sur le dépôt concerné).
3. Dans votre dépôt Forgejo, allez dans **Paramètres → Miroirs → Ajouter un miroir push** (*Push Mirror*).
4. Renseignez :
   - **URL du dépôt distant Git :** `https://github.com/<utilisateur>/<depot>.git`
   - **Nom d'utilisateur :** votre identifiant GitHub
   - **Mot de passe / Jeton :** le PAT généré sur GitHub
   - **Intervalle de synchronisation :** ex. `8h` ou `24h` (et cochez **Synchroniser lors du push** si vous voulez aussi une mise à jour immédiate après chaque `git push`).
5. Cliquez sur **Ajouter un miroir push** (un bouton **Synchroniser maintenant** permet de tester immédiatement).

---

## VI. Annexe : Donner accès à Forgejo à l'agent IA Hermes

Pour permettre à **Hermes Agent** ([P9 Hermes](P9%20Hermes.md)) de cloner, créer des branches et pousser du code sur Forgejo sans lui donner les droits d'administration, créez un **compte dédié limité aux dépôts concernés** et authentifiez-le par **jeton d'accès (PAT)**.

### VI.1 Créer un compte dédié `hermes-bot`

En tant que `apps` sur `<HOSTNAME>` :

```shell
podman exec -it --user git forgejo forgejo admin user create \
  --username hermes-bot \
  --email hermes@local.lan \
  --password "<MOT_DE_PASSE_FORT>" \
  --must-change-password=false
```

_(L'option `--user git` est indispensable : Forgejo refuse d'exécuter sa CLI en `root`.)_

Ensuite, dans l'interface web Forgejo (avec votre compte administrateur) :
1. Créez le dépôt du projet.
2. Dans **Paramètres du dépôt → Collaborateurs**, ajoutez `hermes-bot` avec le droit **Écriture** (*Write*).
3. _(Recommandé)_ Dans **Paramètres du dépôt → Branches**, protégez la branche `main` pour limiter `hermes-bot` aux branches de développement et aux _Pull Requests_.

### VI.2 Générer un jeton d'accès (PAT)

1. Connectez-vous à Forgejo avec le compte `hermes-bot`.
2. Ouvrez **Paramètres → Applications → Générer un nouveau jeton**.
3. Cochez uniquement les permissions nécessaires (ex. `write:repository`, et `write:issue` si l'agent doit gérer des tickets ou _Pull Requests_ via l'API).
4. Copiez le jeton généré.

### VI.3 Configurer le réseau et Git côté `hermes-agent`

1. **Accès réseau (circuit fermé via `forgejo_internal`) :**
   - Créez le réseau interne Podman (s'il n'existe pas déjà) en tant que `apps` :
     ```shell
     podman network create --internal forgejo_internal
     ```
   - Vérifiez que `forgejo_internal` est bien déclaré en réseau externe (`external: true`) dans `~/stacks/git/compose.yml` (section II.3) et dans `~/stacks/hermes/compose.yml` ([P9 Hermes](P9%20Hermes.md)), puis redémarrez les deux stacks (`podman-compose up -d`). Hermes joindra alors Forgejo sur `http://forgejo:3000`.
2. **Stockage du jeton :** déclarez `FORGEJO_URL=http://forgejo:3000` et `FORGEJO_TOKEN=<TON_JETON>` dans un fichier `.env` (`chmod 600`) référencé par `~/stacks/hermes/compose.yml` (via `env_file: [.env]`).
3. **Configuration Git dans le conteneur `hermes-agent` (en tant que `--user hermes`, UID `1000`) :**

```shell
podman exec -it --user hermes hermes-agent sh -c '
  git config --global user.name "hermes-bot" &&
  git config --global user.email "hermes@local.lan" &&
  git config --global credential.helper "store --file=/opt/data/.git-credentials" &&
  printf "http://hermes-bot:%s@forgejo:3000\n" "$FORGEJO_TOKEN" > /opt/data/.git-credentials &&
  chmod 600 /opt/data/.git-credentials
'
```

_(L'option `--user hermes` est indispensable : le processus `hermes` tourne sous l'UID `1000` et ne pourrait pas lire un `.git-credentials` créé par `root` en `600`, ni le `.gitconfig` de `/root`.)_

_Vérification :_ depuis `hermes-agent`, `git ls-remote http://forgejo:3000/<utilisateur>/<depot>.git` doit répondre sans erreur d'authentification.


