Pour mettre à jour **Fedora Server**, il existe deux situations : les **mises à jour courantes** (sécurité, noyau, paquets) et la **mise à niveau vers une nouvelle version majeure** de Fedora (ex. passer de Fedora 44 à Fedora 45).
Voici la marche à suivre en ligne de commande (via SSH ou directement sur le clavier).

---
## 1. Mettre à jour les paquets (maintenance courante)

C'est la commande à lancer régulièrement pour récupérer les correctifs de sécurité, les nouveaux noyaux Linux et les firmwares (très utile sur Strix Halo) :

```shell
sudo dnf upgrade --refresh
```

- L'option `--refresh` force Fedora à recharger la liste des dépôts avant de chercher les mises à jour.
- **Vérification :** `dnf` affiche `Complete!` (ou `Nothing to do.` si tout est déjà à jour).

Si le noyau Linux (`kernel`), `linux-firmware` ou `systemd` ont été mis à jour, redémarrer le serveur :

```shell
sudo reboot
```

- **Vérification :** une fois reconnecté, lancer `uname -r` pour vérifier la version du noyau actif.

---
## 2. Activer les mises à jour automatiques de sécurité (recommandé)

Pour un serveur web/torrent exposé, automatiser les correctifs de sécurité évite d'oublier une faille :

```shell
# 1. Installer l'outil
sudo dnf install -y dnf-automatic

# 2. Modifier la configuration pour appliquer les mises à jour de sécurité automatiquement
sudo sed -i 's/upgrade_type = default/upgrade_type = security/' /etc/dnf/automatic.conf
sudo sed -i 's/apply_updates = no/apply_updates = yes/' /etc/dnf/automatic.conf

# 3. Activer le timer quotidien
sudo systemctl enable --now dnf-automatic.timer
```

- **Vérification :** lancer `systemctl list-timers dnf-automatic.timer` — la prochaine exécution programmée doit apparaître.

---
## 3. Mettre à niveau vers une version majeure (ex. Fedora 44 → 45)

Environ tous les 6 mois, Fedora sort une nouvelle version majeure. La procédure est propre et gérée par `dnf` :

```shell
# 1. Mettre d'abord la version actuelle complètement à jour et redémarrer
sudo dnf upgrade --refresh
sudo reboot

# 2. Télécharger les paquets de la nouvelle version (remplacer 45 par la version cible)
sudo dnf system-upgrade download --releasever=45

# 3. Lancer la mise à niveau (le serveur va redémarrer et installer la mise à jour)
sudo dnf system-upgrade reboot
```

- **Vérification :** après le redémarrage (qui prend généralement quelques minutes), se reconnecter en SSH et lancer `cat /etc/fedora-release` pour confirmer le nouveau numéro de version.
### Penser aux conteneurs (Podman)

Les commandes `dnf` mettent à jour **le système Fedora**, pas les images des conteneurs (`halogen-flash-server`, Caddy, CrowdSec, Gluetun, qBittorrent). Pour eux, il faut lancer périodiquement dans chaque dossier de stack :

```shell
podman-compose pull && podman-compose up -d
```