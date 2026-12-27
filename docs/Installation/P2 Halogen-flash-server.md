## Installation

Pour installer **`halogen-flash-server`** sur le **Bosgame M5 (Ryzen AI Max+ 395 / Strix Halo, 128 Go)** sous **Fedora Server 45** dans une architecture sécurisée, l'objectif est de le faire tourner :

1. Avec **Podman** (en utilisateur non-privilégié `apps`, comme les autres stacks) pour isoler le serveur IA.
2. En **réseau strictement interne** (accessible uniquement sur le LAN/VPN ou par les conteneurs `Open WebUI` / `n8n` / `Home Assistant`, jamais exposé sur Internet).
3. Avec les **permissions GPU AMD (`/dev/dri` et `/dev/kfd`)** et la bonne **limite mémoire GTT** côté Linux.

Voici la procédure complète étape par étape.

---
### Étape 0 : ajouter user `apps`

```shell
# 1. Créer un utilisateur sans droits administrateur
sudo useradd -m -s /bin/bash apps

# 2. Autoriser les conteneurs de cet utilisateur à rester actifs même après déconnexion
sudo loginctl enable-linger apps

# 3. Passer sur cet utilisateur et activer le redémarrage automatique des conteneurs au reboot
sudo -iu apps
systemctl --user enable --now podman-restart.service
```

Ensuite, installez `podman-compose` (si ce n'est pas déjà fait) depuis un compte admin :


```shell
# À faire depuis le compte normal (sudo) :
sudo dnf install -y podman-compose
``` 

---
### Étape 1 : Augmenter la limite mémoire GPU (GTT) dans Fedora Server

Maintenant que le BIOS est réglé au minimum (`512M` / `1G`), indiquez au noyau Linux (`kernel 7.3.9`) qu'il a le droit d'allouer une grande partie des 128 Go à l'iGPU Radeon 8060S via GTT (par défaut Fedora limite souvent autour de ~64 à 92 Go).
Depuis le compte administrateur (`<USER>` avec `sudo`), lancez :

```shell
# Définit le plafond GTT à ~110 Go (exprimé en pages de 4 Ko : 110 * 1024 * 1024 / 4 = 28835840)
# Cela laisse ~18 Go de marge confortable pour Fedora, n8n, Home Assistant, Caddy, CrowdSec et Torrent.
sudo grubby --update-kernel=ALL --args="ttm.pages_limit=28835840 ttm.page_pool_size=28835840"
```

Redémarrez ensuite pour appliquer le paramètre :

```shell
sudo reboot
```

_Vérification :_ après redémarrage, lancez `cat /proc/cmdline` — `ttm.pages_limit=28835840` doit apparaître dans la ligne de commande du noyau.

### Étape 2 : Autoriser l'utilisateur `apps` à accéder au GPU AMD

Pour que Podman en mode _rootless_ (sous l'utilisateur `apps`) puisse utiliser l'accélération ROCm/HIP du Ryzen AI Max+ 395, il doit appartenir aux groupes système `video` et `render`.

Depuis le compte administrateur (`sudo`) :

```shell
# 1. Ajouter 'apps' aux groupes GPU
sudo usermod -aG video,render apps

# 2. Vérifier que le dossier de la stack IA existe pour 'apps'
sudo -iu apps
mkdir -p ~/stacks/ai/models
```

_Vérification :_ lancez `id apps` — la sortie doit inclure `video` et `render`.

> [!WARNING] Espace disque par défaut sur Fedora Server
> Par défaut, Fedora Server limite souvent la partition `/` (où se trouve `/home/apps`) à **15 Go** en LVM. Comme le modèle pèse ~110 Go, vérifiez l'espace libre avec `df -h /` avant de lancer le téléchargement. Si vous n'avez que ~15 Go, suivez d'abord l'**Annexe I (Problème d'espace disque)**.

### Étape 3 : Créer le `compose.yml` pour `halogen-flash-server`

Connectez-vous en tant qu'utilisateur `apps` (`sudo -iu apps`), puis créez le fichier `~/stacks/ai/compose.yml` avec `nano` :

```shell
nano ~/stacks/ai/compose.yml
```

Collez cette configuration :

```yaml
services:
  halogen:
    image: ghcr.io/peonist-ai/halogen-flash-server:0.23.9
    container_name: halogen-flash-server
    security_opt:
      - seccomp=unconfined
      - label=disable
    devices:
      - /dev/kfd:/dev/kfd
      - /dev/dri:/dev/dri
    group_add:
      - keep-groups
    ipc: host
    ulimits:
      memlock:
        soft: -1
        hard: -1
    ports:
      # Port officiel 8731, exposé sur l'IP LAN (remplacer par 127.0.0.1 si accès uniquement local/conteneurs)
      - "<IP_HOST>:8731:8731"
    volumes:
      # Lecture-écriture (:Z) obligatoire le temps du téléchargement
      - ./models:/models:Z
    environment:
      - HALOGEN_DOWNLOAD=peonist-ai/halogen-qwen3.8-flash-next
    networks:
      - ai_internal
    restart: unless-stopped

networks:
  ai_internal:
    name: ai_internal
    driver: bridge
```

_Vérification :_ enregistrez avec `Ctrl + O`, `Entrée`, puis quittez `nano` avec `Ctrl + X`. Lancez `ls -la ~/stacks/ai/` pour confirmer la présence de `compose.yml`.

### Étape 4 : Télécharger l'image et lancer le serveur

Toujours sous l'utilisateur `apps` :

```shell
cd ~/stacks/ai
podman-compose pull
podman-compose up -d
```

_Vérification :_

1. Lancez `podman ps` — le conteneur `halogen-flash-server` doit être en statut `Up`.
    
2. Lancez `podman logs -f halogen-flash-server` (`Ctrl + C` pour quitter) pour suivre l'initialisation du GPU `gfx1151` et le chargement du modèle.
    
3. Une fois prêt, testez l'API compatible OpenAI :

   ```shell
   curl http://<IP_HOST>:8731/v1/models
   ```

   Une réponse JSON listant le modèle actif doit s'afficher.

### Étape 5 : Relier les autres services en toute sécurité

- **Pour `Open WebUI`, `n8n` et `Home Assistant` (24/7) :** dans leur fichier `compose.yml`, ajoutez simplement `ai_internal` comme réseau externe (`external: true`). Ils pourront ainsi joindre le serveur IA à l'adresse `http://halogen-flash-server:8731/v1` **sans jamais passer par le réseau local ni Internet**.
    
- **Pour l'agent de dev (OpenCode / Roo Code depuis un autre PC) :** n'ouvrez **jamais** le port `8731` sur la box Internet. En cas de développement depuis un PC principal sur le réseau local, utilisez `http://<IP_HOST>:8731/v1` (en ayant ouvert `8731/tcp` dans `firewalld`, voir **Annexe III**), ou passez par un tunnel SSH (`ssh -L 8731:127.0.0.1:8731 <USER>@<IP_HOST>`).

*(Une fois le modèle téléchargé, vous pouvez verrouiller le conteneur en mode hors-ligne en suivant les réglages de l'**Annexe II** : passage de `./models:/models:ro,Z` et retrait de `HALOGEN_DOWNLOAD`.)*

---
---
# Annexe

## I. Problème d'espace disque :
log de `podman` :
```shell
podman logs -f halogen-flash-server
```

```text
halogen: /models has 7.0 GiB free and the download needs about 110.6 GiB more. Nothing was downloaded.
  Free space on the models volume, or mount a larger one, and start again.
halogen: oom_score_adj 0 -> 500: if the host runs out of memory, the kernel ends this server before the desktop session or the container runtime (HALOGEN_OOM_SCORE_ADJ=0 leaves it)
```
C'est un grand classique de **Fedora Server** : même sur un SSD de 2 To, l'installateur limite par défaut la partition système `/` (où se trouve `/home/apps`) à **15 Go seulement**, et laisse tout le reste du disque en espace libre non alloué dans le groupe de volumes **LVM**. C'est pour cela que `/models` ne voit que 7 Go de libres.

Voici comment arrêter la boucle et étendre la partition à chaud (sans rien effacer ni réinstaller) :
### 1. Arrêter le conteneur qui boucle

Depuis l'utilisateur **`apps`** :

```shell
cd ~/stacks/ai
podman-compose down
exit
```

_Vérification :_ l'invite de commande doit revenir sur `<USER>@<HOSTNAME>:~$` (le compte administrateur).
### 2. Vérifier l'espace libre disponible sur le SSD

Depuis **`<USER>`** (avec `sudo`), vérifiez la taille actuelle de `/` et l'espace libre dans LVM :

```shell
df -h /
sudo vgs
```

_Vérification :_

- `df -h /` affiche le chemin exact de la partition système dans la première colonne (généralement `/dev/mapper/fedora-root` ou `/dev/mapper/fedora_miniia-root`) et une taille d'environ `15G`.
- `sudo vgs` affiche une colonne **`VFree`** avec près de **1,8 To** d'espace libre disponible.
### 3. Étendre la partition système avec tout l'espace libre

Remplacez `/dev/mapper/fedora-root` ci-dessous par le chemin exact affiché par `df -h /` à l'étape précédente :

```shell
sudo lvextend -r -l +100%FREE /dev/mapper/fedora-root
```

_(L'option `-r` agrandit automatiquement le système de fichiers en même temps que le volume, sans redémarrage. Pour n'ajouter que 500 Go afin de garder de la réserve, remplacez `-l +100%FREE` par `-L +500G`.)_

_Vérification :_ relancez `df -h /` — la taille totale et l'espace disponible (`Avail`) doivent maintenant afficher plus de **1,8 To** (ou +500 Go si une taille fixe a été choisie).
### 4. Relancer `halogen-flash-server`

Repassez sur l'utilisateur **`apps`** et relancez le téléchargement :

```shell
sudo -iu apps
cd ~/stacks/ai
podman-compose up -d
podman logs -f halogen-flash-server
```

_Vérification :_ l'erreur d'espace disque disparaît et les logs doivent maintenant afficher la progression du téléchargement en Go toutes les 30 secondes (`Ctrl + C` pour quitter l'affichage des logs sans arrêter le téléchargement).

Si `sudo vgs` ne renvoie rien (ce qui voudrait dire que le disque n'a pas été partitionné en LVM mais en partitions classiques ou Btrfs), vérifiez le résultat de `lsblk -f` et `df -h` pour déterminer la commande exacte adaptée.

## II. Problème de crash et verrouillage hors-ligne du modèle

L'utilisateur `apps` doit appartenir aux groupes `video` et `render`. Si vous rencontrez un `segfault` dans `libhsa-runtime64.so.1` (ou si vous souhaitez verrouiller la configuration maintenant que le modèle est téléchargé), vérifiez ces **3 points** dans `~/stacks/ai/compose.yml` :

1. **Vérifiez qu'il n'y a pas de `HSA_OVERRIDE_GFX_VERSION=11.5.1`** : sur un Strix Halo (`gfx1151`), `halogen-flash-server 0.23.9` supporte nativement l'architecture. Forcer `HSA_OVERRIDE_GFX_VERSION` peut perturber `libhsa-runtime64.so.1` et provoquer un crash.
    
2. **Désactivez `SELinux` uniquement pour ce conteneur** (`seccomp=unconfined` et `label=disable` sous `security_opt:`, déjà inclus à l'Étape 3) : évite tout blocage SELinux sur `/dev/kfd`.
    
3. **Verrouillez le modèle déjà téléchargé** : retirez `HALOGEN_DOWNLOAD=...` et passez le volume en lecture seule (`./models:/models:ro,Z`) pour que le conteneur n'ouvre plus aucune connexion vers Internet.
    

### Les lignes à modifier dans `compose.yml`

Remplacez uniquement ces 3 blocs dans le fichier `~/stacks/ai/compose.yml` :

  

```yaml
    security_opt:
      - seccomp=unconfined
      - label=disable
```

```yaml
    volumes:
      - ./models:/models:ro,Z
```

```yaml
    environment: []
    # (Il est également possible de supprimer complètement la section environment: puisque HALOGEN_DOWNLOAD et HSA_OVERRIDE_GFX_VERSION ne sont plus nécessaires)
```

### Tester et vérifier

**1. Appliquez la modification et relancez :** Utilisateur `apps`.


```shell
cd ~/stacks/ai
podman-compose down
podman-compose up -d
```

_Vérification :_ `podman ps` affiche `halogen-flash-server` avec le statut `Up`.

**2. Suivez les logs de démarrage :** Diagnostic.

```shell
podman logs -f halogen-flash-server
```

_Vérification :_ Le conteneur doit dépasser l'étape `preparing weights` sans afficher `Segmentation fault` et indiquer qu'il écoute sur le port `8731` (`Ctrl + C` pour quitter l'affichage des logs).

**3. Vérifiez que le serveur répond :** Test API.

```shell
curl http://<IP_HOST>:8731/health
curl http://<IP_HOST>:8731/v1/models
```

_Vérification :_ Les deux commandes renvoient une réponse JSON valide avec la version `0.23.9` et le modèle actif.

_(Si jamais le `segfault` dans `libhsa-runtime64.so.1` persiste malgré tout, vérifiez les refus SELinux avec `sudo ausearch -m avc -ts recent` depuis `<USER>`.)_

## III. Firewall

Si le test `curl` échoue depuis un autre PC avec une réponse quasi instantanée (`8 ms: Couldn't connect to server`), le port `8731` est probablement bloqué par le pare-feu **firewalld** actif par défaut sur Fedora Server (ou bien le conteneur écoute sur une autre IP).

Voici comment identifier et débloquer cela en 2 étapes :

1. **Vérifiez que le serveur répond bien en local sur `<HOSTNAME>`** Connecté sur `<HOSTNAME>` (en `<USER>` ou `apps`), testez :
    ```shell
    curl http://<IP_HOST>:8731/health
    ```
    _Vérification :_ si cette commande renvoie du JSON (`"version": "0.23.9"`), le serveur fonctionne parfaitement et c'est bien le pare-feu qui bloque `madgamer2`. Si elle échoue aussi, vérifiez `podman ps` et `podman logs --tail 20 halogen-flash-server` en tant que `apps`.
2. **Ouvrez le port `8731/tcp` dans le pare-feu Fedora** Sur `<HOSTNAME>`, en tant que `<USER>` :
    ```shell
    sudo firewall-cmd --permanent --add-port=8731/tcp
    sudo firewall-cmd --reload
    ```
    _Vérification :_ lancez `sudo firewall-cmd --list-ports` — `8731/tcp` doit apparaître dans la liste.
3. **Retestez depuis `madgamer2`**
    ```shell
    curl http://<IP_HOST>:8731/health
    ```
    _Vérification :_ la réponse JSON de `halogen-flash-server` doit maintenant être reçue.

_(Astuce sécurité : pour que le port `8731` ne soit accessible que depuis le réseau local `192.168.1.0/24` et jamais depuis un autre réseau, la règle de base reste sûre tant que le port `8731` n'est pas redirigé sur la Livebox.)_
