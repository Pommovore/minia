# miniia

Documentation technique du serveur auto-hébergé **miniia** : un **Bosgame M5** (AMD Ryzen AI Max+ 395 / Strix Halo, 128 Go de RAM) sous **Fedora Server** avec **Podman**, qui fait tourner à la fois un serveur IA local, un serveur web sécurisé et un client torrent sortant par VPN.

- Site publié : [https://Pommovore.github.io/minia/](https://Pommovore.github.io/minia/)
- Dépôt : [https://github.com/Pommovore/minia](https://github.com/Pommovore/minia)

## Ce que fait le serveur

Le serveur héberge plusieurs services en conteneurs Podman (mode _rootless_), cloisonnés par rôle et par réseau :

| Service | Rôle |
| ------- | ---- |
| `halogen-flash-server` | Serveur IA local (API compatible OpenAI) avec accès GPU ROCm |
| **Open WebUI** (+ SearXNG) | Interface de chat conversationnel connectée à l'IA, avec recherche web privée |
| **n8n** | Automatisations (mails, Discord, WhatsApp, webhooks) |
| **Home Assistant** | Domotique auto-hébergée |
| **Hermes Agent** | Agent IA autonome avec mémoire persistante, _skills_ et passerelle Discord |
| **Caddy** + **CrowdSec** + **oauth2-proxy** | Reverse proxy HTTPS, blocage des attaques et portail des services protégé par Google OAuth2 + cookie |
| **Gluetun** + **qBittorrent** | Torrent sortant exclusivement par VPN WireGuard (_kill-switch_) |
| **Forgejo** | Serveur Git léger avec interface web et miroirs GitHub |
| **Wiki.js** | Wiki personnel Markdown (+ PostgreSQL), exposé sur `:8443` derrière Caddy + Google OAuth2 |
| **Tailscale** / **WireGuard** | Accès distant sans exposition de ports sur la box |

L'architecture privilégie la sécurité : aucun port d'administration exposé sur Internet, SELinux actif, conteneurs non-privilégiés en lecture seule quand c'est possible, accès distants uniquement via VPN.

## Contenu du dépôt

```
docs/
├── index.md                      Page d'accueil de la documentation
├── Etudes fonctionnelles/        Architecture, cloisonnement des services, durcissement
├── Installation/                 Procédures pas à pas :
│   ├── P1 Réglages BIOS          Allocation VRAM (GTT), Secure Boot, TDP
│   ├── P2 Halogen-flash-server   Serveur IA, limite mémoire GPU, annexes (disque, crash, pare-feu)
│   ├── P3 Open WebUI             Chat conversationnel branché sur l'IA (+ SearXNG)
│   ├── P4 n8n et Home Assistant  Automatisations et domotique
│   ├── P5 serveur WEB            Caddy, CrowdSec, oauth2-proxy (Google + cookie), Livebox, firewalld
│   ├── P6 VPN                    Tailscale vs WireGuard, subnet router
│   ├── P7 Serveur Torrent        Gluetun + qBittorrent (avec ou sans VPN)
│   ├── P8 serveur Git            Forgejo, reverse proxy Caddy et miroirs GitHub
│   ├── P9 Hermes                 Agent IA autonome, passerelle Discord, comparatif n8n
│   └── P10 Wiki                  Wiki.js + PostgreSQL derrière Caddy (:8443) + Google OAuth2
└── Maintenance/
    ├── P0 Check de l'état du serveur  Commandes de diagnostic et santé système/conteneurs
    ├── P1 Maintenir Fedora            Mises à jour de Fedora, correctifs automatiques
    └── P2 Firewall                    Services par défaut et règles firewalld
web/                              Portail Bootstrap des services Podman et config oauth2-proxy/Caddy
mkdocs.yml                        Configuration du site (MkDocs Material)
.github/workflows/ci.yml          Déploiement automatique sur GitHub Pages
```

## Prévisualiser le site en local

Le site est généré avec [MkDocs Material](https://squidfunk.github.io/mkdocs-material/). Installez la dépendance puis lancez le serveur local :

```shell
pip install mkdocs-material
mkdocs serve
```

Ouvrez ensuite [http://127.0.0.1:8000](http://127.0.0.1:8000) dans votre navigateur.

## Publication

Le site est déployé automatiquement sur GitHub Pages par GitHub Actions (`.github/workflows/ci.yml`) à chaque push sur la branche `main`.
