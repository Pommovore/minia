# I. Configuration de Fedora par défaut : `cockpit` &  `dhcpv6-client`
Ce sont deux services réseau activés par défaut sur Fedora Server, chacun ayant un rôle bien précis dans le pare-feu (`firewalld`) :

- **`cockpit`** (port **9090/tcp**) : c'est l'interface web d'administration du serveur (`[https://192.168.1.46:9090](https://192.168.1.46:9090)`). Elle permet de surveiller le CPU/RAM/disque, consulter les logs système, gérer les mises à jour ou ouvrir un terminal depuis un navigateur. C'est grâce à cette règle que l'accès est possible sur le réseau local.

- **`dhcpv6-client`** (port **546/udp**) : c'est le service qui permet à Fedora de recevoir automatiquement une **adresse IPv6** (et ses paramètres DNS) de la Livebox via le protocole DHCPv6. Il ne sert pas à administrer le serveur et n'expose aucune interface : il gère simplement l'obtention de l'adresse IPv6 de la machine.

# II. Autoriser l'usage des ports 80 et 443

## II.1. Ouvrir les ports 80 et 443 dans `firewalld`

Lancez ces trois commandes avec `jack` :

```shell
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

_Vérification :_ relancez la commande de contrôle :

```shell
sudo firewall-cmd --list-services
```

La sortie doit maintenant afficher :

`cockpit dhcpv6-client http https ssh`

## II.2. Autoriser Podman _rootless_ à utiliser les ports inférieurs à 1024

Pour que le conteneur **Caddy** (qui tournera sous l'utilisateur non-root `apps`) puisse écouter sur les ports `80` et `443`, exécutez également ces deux commandes :

```shell
echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/99-podman-ports.conf
sudo sysctl -p /etc/sysctl.d/99-podman-ports.conf
```

_Vérification :_ lancez `sysctl net.ipv4.ip_unprivileged_port_start` — la sortie doit afficher **`net.ipv4.ip_unprivileged_port_start = 80`**.

_(Pour vérifier aussi que les ports internes `3000` et `8731` sont bien ouverts pour le réseau local, lancez `sudo firewall-cmd --list-ports`.)_
