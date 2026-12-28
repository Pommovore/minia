# Documentation minia

Documentation technique pour le déploiement, la sécurisation et la maintenance du serveur **Bosgame M5** sous **Fedora Server** avec **Podman**.

## Contenu

- **Études fonctionnelles** : architecture réseau, cloisonnement des services et durcissement du serveur.
- **Installation** : réglages BIOS, déploiement de `halogen-flash-server`, Open WebUI (+ SearXNG), n8n, Home Assistant, Caddy, CrowdSec, `oauth2-proxy` (authentification Google + cookie pour le portail des services), Tailscale/WireGuard, Gluetun/qBittorrent, Forgejo, Hermes Agent et Wiki.js.
- **Maintenance** : vérification de l'état du serveur (`P0`), mises à jour et automatisation des correctifs Fedora (`P1`), et configuration du pare-feu `firewalld` (`P2`).
