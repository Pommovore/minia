Ce guide regroupe les commandes essentielles pour vérifier en quelques minutes la bonne santé du serveur **`<HOSTNAME>`** (`<IP_HOST>`), de **Fedora Server**, des **conteneurs Podman** et de chaque **service applicatif**.

---

## I. Check express (en 1 minute)

À lancer depuis **`<USER>`** (système + pare-feu), puis depuis **`apps`** (conteneurs + APIs) :

```shell
# 1. En tant que <USER> : santé système & pare-feu
uptime && free -h && df -h /
sudo systemctl --failed
sudo firewall-cmd --list-services && sudo firewall-cmd --list-ports
tailscale status
```

```shell
# 2. En tant que apps : conteneurs & endpoints locaux
sudo -iu apps
podman ps
curl -s http://<IP_HOST>:8731/health && echo ""
curl -I http://127.0.0.1:3000
curl -I http://127.0.0.1:5678
curl -I http://127.0.0.1:8123
curl -I http://<IP_HOST>:8080
```

Si tout est `Up`, `0 loaded units listed` et `200 OK` / JSON valide, le serveur est en bonne santé.

---

## II. Santé du système Fedora (en tant que `<USER>`)

### II.1 Ressources, mémoire et espace disque

```shell
uptime          # Charge moyenne et durée depuis le dernier redémarrage
free -h         # RAM disponible / utilisée (128 Go total)
df -h /         # Espace disque disponible sur la partition système
sudo vgs        # Espace libre restant dans le groupe de volumes LVM
```

_Points d'attention :_
- Surveiller `Avail` sur `/` (le modèle IA pèse ~110 Go + téléchargements Torrent + données Docker/Podman).
- Pour vérifier l'espace consommé par les images/volumes Podman (en tant que `apps`) : `podman system df`.

### II.2 Paramètres noyau (GPU, ports Podman, routage VPN)

```shell
cat /proc/cmdline | grep ttm.pages_limit          # Doit afficher ttm.pages_limit=28835840 (P2)
sysctl net.ipv4.ip_unprivileged_port_start        # Doit afficher = 80 (P5)
sysctl net.ipv4.ip_forward                        # Doit afficher = 1 si Tailscale subnet router actif (P6)
```

### II.3 Services système et persistance `apps`

```shell
sudo systemctl --failed                           # Aucun service ne doit être en échec
sudo systemctl status cockpit.socket --no-pager   # Interface admin Cockpit (port 9090)
sudo systemctl status tailscaled --no-pager       # VPN Tailscale (P6)
loginctl show-user apps -p Linger                 # Doit afficher Linger=yes (redémarrage auto sans session)
```

### II.4 Pare-feu (`firewalld`) et SELinux

```shell
sudo firewall-cmd --list-all
sudo firewall-cmd --get-active-zones
```

_Valeurs attendues sur `<HOSTNAME>` :_
- **Services :** `cockpit dhcpv6-client http https ssh`
- **Ports :** `3000/tcp 5678/tcp 8080/tcp 8123/tcp 8731/tcp 443/udp` *(+ `3001/tcp 2222/tcp` si Forgejo P8 est installé)*
- **Zone `trusted` :** interface `tailscale0` (si Tailscale P6 est configuré)

En cas de doute sur un blocage SELinux récent :
```shell
sudo ausearch -m avc -ts recent
```

En cas d'erreur système depuis le dernier boot :
```shell
sudo journalctl -p err -b --no-pager
```

---

## III. Santé des conteneurs Podman (en tant que `apps`)

Passez sous l'utilisateur dédié :

```shell
sudo -iu apps
```

### III.1 État global, ressources et réseaux

```shell
podman ps -a                                      # Tous les conteneurs doivent être "Up"
podman stats --no-stream                          # Consommation CPU / RAM en direct
podman network ls                                 # Doit lister ai_internal, assistant_net, web_net
systemctl --user status podman-restart.service    # Service de relance automatique au reboot
```

_Conteneurs attendus selon les modules installés :_
- **P2 :** `halogen-flash-server`
- **P3 :** `open-webui` *(+ `searxng` si installé)*
- **P4 :** `n8n`, `homeassistant`
- **P5 :** `caddy`, `crowdsec`, `oauth2-proxy`
- **P7 :** `qbittorrent` *(+ `gluetun` si VPN actif)*
- **P8 :** `forgejo` *(si installé)*

---

## IV. Vérification service par service

### IV.1 Serveur IA `halogen-flash-server` (P2)

```shell
curl -s http://<IP_HOST>:8731/health
curl -s http://<IP_HOST>:8731/v1/models
```
_Attendu :_ JSON indiquant la version (`0.23.9`) et le modèle actif (`halogen-qwen3.8-flash-next`).

### IV.2 Open WebUI (P3)

```shell
curl -I http://127.0.0.1:3000
```
_Attendu :_ `HTTP/1.1 200 OK`.

### IV.3 `n8n` et `Home Assistant` (P4)

```shell
curl -I http://127.0.0.1:5678
curl -I http://127.0.0.1:8123

# Vérifier que n8n joint bien l'IA en circuit fermé sur ai_internal :
podman exec n8n wget -qO- http://halogen-flash-server:8731/v1/models
```
_Attendu :_ réponses HTTP valides et JSON du modèle IA depuis l'intérieur de `n8n`.

### IV.4 Serveur Web `Caddy`, sécurité `CrowdSec` et `oauth2-proxy` (P5)

```shell
podman exec crowdsec cscli bouncers list           # caddy-bouncer doit être présent et actif
podman exec crowdsec cscli collections list       # crowdsecurity/caddy et http-cve chargées
podman exec crowdsec cscli metrics                # Lignes lues dans /var/log/caddy/access.log
podman exec crowdsec cscli decisions list         # IP actuellement bannies (s'il y en a)
podman logs --tail 20 oauth2-proxy                # Vérifier l'absence d'erreurs OAuth2 / cookie
```

_Tests externes :_
- Depuis un téléphone en 4G/5G (Wi-Fi et Tailscale coupés) en navigation privée, vérifier que `https://minimoi.mynetgear.com` répond avec un cadenas HTTPS valide et affiche la page **« MiniIA est vivant ! »** avec le bouton **Connexion** (absence de cookie `_miniia_auth`).
- Après connexion avec un compte Google autorisé (`allowed-emails.txt`), vérifier que le cookie `_miniia_auth` est créé et que la page liste bien les services Podman.

### IV.5 VPN `Tailscale` (P6)

```shell
tailscale status
tailscale ip -4
```
_Attendu :_ `<HOSTNAME>` connecté avec son IP `100.x.y.z` et route `192.168.1.0/24` active si configurée en _subnet router_.

### IV.6 Serveur Torrent `qBittorrent` / `Gluetun` (P7)

```shell
curl -I http://<IP_HOST>:8080
```
Si `gluetun` est déployé, vérifier que le trafic sort bien par le VPN (et non par l'IP de la box) :
```shell
podman exec gluetun wget -qO- https://ipinfo.io/ip
```

### IV.7 Serveur Git `Forgejo` (P8, si installé)

```shell
curl -I http://<IP_HOST>:3001
```

---

## V. Diagnostic rapide en cas de problème

Si un conteneur est en erreur ou redémarre en boucle (`Restarting` ou `Exited`) :

```shell
podman logs --tail 50 <nom_du_conteneur>
```
Exemples : `podman logs --tail 50 caddy`, `podman logs --tail 50 halogen-flash-server`, `podman logs --tail 50 open-webui`.
