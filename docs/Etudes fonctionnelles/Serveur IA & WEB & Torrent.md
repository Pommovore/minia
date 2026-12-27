Ce PC servira d'un serveur IA, WEB et torrent autohébergé. 

**Fedora Server** (avec **Podman**) reste le choix idéal pour le Bosgame M5. En revanche, faire cohabiter un **serveur IA local** (très gourmand en RAM, avec des conteneurs ayant accès au GPU `/dev/dri` et `/dev/kfd`) et des **services exposés sur Internet** (serveur web + torrent) sur la même machine demande une architecture très stricte, surtout après une attaque.

Voici l'architecture et les mesures concrètes pour sécuriser au maximum l'ensemble :

---
## 1. La règle d'or : cloisonner les rôles

L'erreur classique serait d'exposer le serveur IA sur le web ou de mélanger les réseaux Docker/Podman. Séparez hermétiquement deux mondes :

- **Zone interne (LAN / VPN uniquement)** : `halogen-flash-server`. Aucun port ouvert vers Internet.
- **Zone exposée (DMZ virtuelle)** : le serveur web et le client torrent.
---
### 2. Conteneurisation sans privilèges (Podman Rootless + SELinux)

L'un des plus gros avantages de **Fedora Server** pour la sécurité est qu'il embarque **SELinux en mode `Enforcing`** et **Podman** nativement :

- **Podman en mode _rootless_** : faites tourner les conteneurs web et torrent sous un utilisateur dédié non-privilégié (par exemple `svc-web` ou `svc-torrent`). Si une faille est exploitée dans une appli web, l'attaquant se retrouve enfermé dans un conteneur sans droits `root` sur l'hôte.
- **Réseaux isolés** : créez un réseau Podman distinct pour le web et un autre pour le torrent, complètement séparés de `halogen-flash-server`.
- **Maintenir SELinux actif** : ne désactivez jamais SELinux. Utilisez le flag `:Z` sur les volumes montés pour que les conteneurs ne puissent lire que leur propre dossier.
- **Lecture seule** : dès que possible, lancez les conteneurs web avec `--read-only` (en ne montant en écriture que les dossiers de logs/cache/données nécessaires).

---
## 3. Sécuriser la partie Torrent (le point le plus exposé)

Un client torrent (qBittorrent, Transmission, Deluge) établit des centaines de connexions directes avec des pairs inconnus :
- **Isolez-le dans un VPN** (idéalement avec un conteneur **Gluetun** en WireGuard) et configurez le client torrent pour utiliser _uniquement_ la pile réseau de Gluetun (`network_mode: service:gluetun` / `--network container:gluetun`). Cela fait office de _kill-switch_ matériel : si le VPN coupe, le trafic s'arrête net et l'IP domestique reste masquée.
- **Interface Web du torrent** : ne l'exposez **jamais** directement sur Internet. Accédez-y uniquement en local ou via un VPN privé (WireGuard / Tailscale).

---
## 4. Sécuriser la partie Serveur Web (réduire la surface d'attaque)

- **Zéro port SSH ou admin ouvert** : fermez le port 22 sur la box. Administrez le Bosgame M5 uniquement en local ou via un VPN personnel (**WireGuard** ou **Tailscale**).
- **Reverse proxy strict** : placez un reverse proxy léger en frontal (ex. **Caddy** ou **Traefik** dans un conteneur) pour gérer le HTTPS (TLS) automatiquement et ne laissez passer que les domaines/chemins prévus.
- **Masquer l'IP et filtrer** : si les services web sont publics, passer par un tunnel (comme **Cloudflare Tunnel** ou un petit VPS en frontal avec **CrowdSec**) évite d'ouvrir les ports 80/443 directement sur la Livebox.
- **CrowdSec** : plus moderne que Fail2ban, il analyse les logs du reverse proxy et bloque automatiquement les IP connues pour des scans ou tentatives d'exploitation (en mode collaboratif).
- **Authentification Google (`oauth2-proxy`)** : protège l'accès aux pages sensibles (comme le portail des services) via `forward_auth` dans Caddy, un cookie de session chiffré (`HttpOnly`, `Secure`, `SameSite=Lax`) et une liste blanche stricte d'adresses Google autorisées. En l'absence de cookie valide, seule une page d'accueil publique minimale est affichée.
- **Pare-feu (`firewalld`)** : n'autorisez que le strict nécessaire. Sur Fedora, `firewalld` est actif par défaut.

---
## 5. Hygiène de l'OS (Fedora Server)

- **SSH durci** : désactivez l'authentification par mot de passe (`PasswordAuthentication no`) et la connexion root (`PermitRootLogin no`), utilisez des clés SSH `ed25519` uniquement.
- **Mises à jour automatiques** : activez `dnf-automatic` pour que les failles de sécurité du noyau et des paquets soient corrigées automatiquement.
- **Sauvegardes 3-2-1** : en cas d'antécédent d'attaque ou d'exposition sur Internet, prévoyez une sauvegarde automatisée et chiffrée (ex. `restic` ou `borg`) des données critiques (configurations, bases de données, fichiers web) vers un autre support ou un autre serveur.
