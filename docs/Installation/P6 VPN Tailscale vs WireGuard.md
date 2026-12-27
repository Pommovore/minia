## I. Comparatif et installation de Tailscale

Pour se connecter à distance à **`<HOSTNAME>`** sans exposer de ports sur la box Internet, **Tailscale** est nettement plus simple à installer et à administrer — et c'est surtout le seul des deux qui fonctionne nativement **sans ouvrir aucun port** sur la Livebox.

En réalité, ils ne s'opposent pas : **Tailscale utilise WireGuard sous le capot** pour le chiffrement et le transport, et ajoute par-dessus toute la couche de gestion automatique (échange de clés, traversée de NAT/box, DNS interne).

### I.1 Comparaison : WireGuard pur vs Tailscale

| **Critère** | **WireGuard (pur / auto-hébergé)** | **Tailscale** |
| --- | --- | --- |
| **Ports à ouvrir sur la box** | **1 port UDP obligatoire** (ex. `51820/udp` redirigé vers le serveur). | **Aucun port à ouvrir** (traversée NAT/CGNAT automatique). |
| **Installation & config** | Manuelle : génération des clés, fichiers `wg0.conf`, routage IP et règles pare-feu par appareil. | Très rapide : installation du client, connexion au compte, c'est prêt. |
| **IP dynamique / DNS** | Nécessite un service DDNS (ex. `mynetgear.com` / DuckDNS) si l'IP publique change. | Non nécessaire : chaque machine reçoit une IP stable et un nom interne (`MagicDNS`, ex. `<HOSTNAME>`). |
| **Dépendance externe** | **Aucune** : 100 % autonome, trafic direct de pair à pair. | Utilise les serveurs de coordination de Tailscale pour mettre les machines en relation (le trafic reste chiffré de bout en bout en direct via WireGuard). |
| **Coût** | Gratuit. | Gratuit pour un usage personnel (**plan Personal**). |

### I.2 Lequel choisir ?

- **Choisissez Tailscale** si la priorité est de **n'ouvrir absolument aucun port sur la box** et de vous connecter en 5 minutes depuis le PC, le téléphone ou en déplacement (pour SSH, Cockpit `9090`, Open WebUI `3000`, `n8n` `5678`, Home Assistant `8123`, Forgejo `3001`, etc.).
- **Choisissez WireGuard pur** si une **indépendance totale** est recherchée, sans aucun service tiers de coordination — sachant qu'il faudra obligatoirement ouvrir et rediriger un port UDP (ex. `51820`) sur la Livebox et vous appuyer sur un nom DDNS. _(Pour bénéficier des avantages de Tailscale en 100 % auto-hébergé, il existe aussi **Headscale**, une alternative open-source au serveur de coordination de Tailscale, mais elle demande un petit VPS externe avec IP publique.)_

### I.3 Installation rapide de Tailscale sur `<HOSTNAME>` (Fedora Server)

1. **Installez Tailscale** (en tant que `<USER>`) :

   ```shell
   curl -fsSL https://tailscale.com/install.sh | sh
   ```

   _Vérification :_ la commande `tailscale version` affiche le numéro de version installé.

2. **Démarrez le service et associez `<HOSTNAME>` au compte Tailscale :**

   ```shell
   sudo systemctl enable --now tailscaled
   sudo tailscale up
   ```

   Ouvrez l'URL affichée dans le terminal depuis le navigateur pour authentifier `<HOSTNAME>`. _Vérification :_ lancez `tailscale ip -4` — une adresse IP privée de type `100.x.y.z` s'affiche.

3. **Autorisez l'interface `tailscale0` dans `firewalld` :**

   Pour que vos appareils Tailscale puissent joindre tous les services de `<HOSTNAME>` (SSH, Cockpit `9090`, Open WebUI `3000`, etc.) sans exposer ces ports sur la zone publique :

   ```shell
   sudo firewall-cmd --zone=trusted --add-interface=tailscale0 --permanent
   sudo firewall-cmd --reload
   ```

4. **Désactivez l'expiration de clé pour le serveur :**

   Dans la console [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines), cliquez sur **`...`** à droite de `<HOSTNAME>` → **Disable key expiry** (évite de devoir ré-authentifier le serveur tous les 180 jours).

5. **Installez Tailscale sur le PC (`madgamer2`) ou le téléphone** et connectez-vous au même compte.

   _Vérification :_ depuis l'extérieur (par exemple en 4G/5G sur un téléphone), il est désormais possible de joindre `ssh <USER>@<HOSTNAME>` ou `https://<HOSTNAME>:9090` sans qu'aucun port ne soit ouvert sur la Livebox.

---

## II. Tailscale en mode `subnet`

Pour transformer **`<HOSTNAME>`** (Fedora Server) en **subnet router** Tailscale et accéder à tout le réseau local `192.168.1.0/24` depuis l'extérieur sans installer Tailscale sur chaque appareil, procédez en **4 étapes** : activer le routage IP sur Fedora, annoncer la route avec Tailscale, l'approuver dans la console web, puis tester.

_(Note : toutes les commandes ci-dessous se lancent sur `<HOSTNAME>` avec l'utilisateur `<USER>` via SSH ou le terminal Cockpit.)_

### II.1 Activer le routage IP (IP Forwarding) sur Fedora

Par défaut, Linux bloque le transfert de paquets réseau entre deux interfaces (`tailscale0` et la carte réseau locale). Activez-le de façon permanente.

1. Créez un fichier de configuration `sysctl` dédié :

   ```shell
   cat <<'EOF' | sudo tee /etc/sysctl.d/99-tailscale.conf
   net.ipv4.ip_forward = 1
   net.ipv6.conf.all.forwarding = 1
   EOF
   ```

2. Appliquez la configuration immédiatement :

   ```shell
   sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
   ```

3. _Vérification :_ la commande doit afficher `net.ipv4.ip_forward = 1` et `net.ipv6.conf.all.forwarding = 1` sans message d'erreur.

### II.2 Annoncer le sous-réseau `192.168.1.0/24` dans Tailscale

Indiquez à Tailscale que `<HOSTNAME>` accepte de relayer le trafic destiné au réseau local :

```shell
sudo tailscale set --advertise-routes=192.168.1.0/24
```

_(Si Tailscale n'était pas encore configuré avec `up`, utilisez `sudo tailscale up --advertise-routes=192.168.1.0/24`.)_

_Vérification :_ lancez `tailscale status` — la machine `<HOSTNAME>` doit apparaître connectée sans erreur.

### II.3 Approuver la route dans la console d'administration Tailscale

Pour des raisons de sécurité, une route annoncée par un appareil reste inactive tant qu'elle n'est pas validée manuellement.

1. Depuis un navigateur, connectez-vous à la console d'administration : [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines).
2. Repérez **`<HOSTNAME>`** dans la liste des machines (_un petit badge bleu **`Subnets`** apparaît à côté de son nom_).
3. Cliquez sur le menu **`...`** à droite de la ligne `<HOSTNAME>` → **`Edit route settings...`**.
4. Cochez la case **`192.168.1.0/24`**, puis cliquez sur **`Save`**.

_Vérification :_ de retour dans la liste **Machines**, le badge `Subnets` ne doit plus afficher d'avertissement (il confirme que la route est bien approuvée).

### II.4 Tester depuis l'extérieur

1. Depuis un téléphone (en 4G/5G, Wi-Fi désactivé) ou un PC distant connecté au compte Tailscale, essayez d'ouvrir l'adresse locale d'un appareil du réseau local qui n'a **pas** Tailscale (par exemple l'interface de la Livebox [http://192.168.1.1](http://192.168.1.1) ou un autre serveur local).
   _(Sur un client Linux distant, assurez-vous d'avoir activé `sudo tailscale set --accept-routes`.)_
2. _Vérification :_ la page doit s'afficher exactement comme depuis une connexion Wi-Fi de la maison.

_(Si jamais la connexion passe bien vers `<HOSTNAME>` mais pas vers les autres IP `192.168.1.x`, vérifiez la zone active de votre carte réseau avec `sudo firewall-cmd --get-active-zones` — souvent `FedoraServer` ou `public` — puis activez le masquerading sur cette zone : `sudo firewall-cmd --zone=<ZONE_ACTIVE> --add-masquerade --permanent && sudo firewall-cmd --reload`.)_
