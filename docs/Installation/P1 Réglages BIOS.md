Sur un **Bosgame M5 (AMD Ryzen AI Max+ 395 / Strix Halo)**, le réglage le plus important pour `halogen-flash-server` concerne la **mémoire vidéo dédiée (UMA Frame Buffer Size)**. Contrairement à une carte graphique classique, la mémoire est unifiée : réserver trop de VRAM en dur dans le BIOS (64 Go ou 96 Go) prive Linux du _page cache_ et de la RAM système indispensables aux performances.

Voici les réglages à effectuer dans le BIOS avant de démarrer Fedora Server :

## 1.Entrer dans le BIOS : Au démarrage.

Allumer le mini-PC et appuyer de façon répétée sur la touche **`Suppr` (`Del`)** ou **`F2`** (selon la révision du BIOS Bosgame) dès l'apparition du logo.

_Vérification :_ L'écran de configuration UEFI/BIOS s'affiche.
  
## 2.Passer l'allocation VRAM (UMA) au minimum : Réglage critique.

Aller dans **`Advanced` → `AMD CBS` → `NBIO Common Options` → `GFX Configuration`** (ou un menu similaire comme `Integrated Graphics`). Repérer **`UMA Frame Buffer Size`** (ou `iGPU Configuration`) et le régler sur **`Manual` / `UMA_SPECIFIED`**, puis choisir la **valeur minimale explicite : `512M`** (ou `1G` / `2G` maximum si 512M n'est pas proposé). Ne surtout pas laisser sur `Auto` ni sur `64G`/`96G`.

_Vérification :_ Le champ affiche bien une petite valeur fixe (`512M`, `1G` ou `2G`). Sous Linux, `halogen-flash-server` et le pilote AMD alloueront automatiquement toute la RAM nécessaire de façon dynamique via **GTT** (Graphics Translation Table).

## 3.Vérifier le profil d'alimentation / TDP (optionnel) : Performance vs silence.

Dans **`Advanced` → `AMD CBS` → `SMU Common Options`** (ou un onglet `Power` / `Performance` propre à Bosgame), il est possible de vérifier le mode de puissance. Un profil équilibré ou performance maximise le débit de tokens de l'iGPU Radeon 8060S, au prix d'un ventilateur plus audible en charge.

_Vérification :_ Le profil choisi correspond au compromis bruit/performance souhaité.
  
## 4.Désactiver Secure Boot (si nécessaire pour des pilotes tiers) :**Sécurité / compatibilité.

Dans l'onglet **`Security`** ou **`Boot`**, vérifier **`Secure Boot`**. Avec Fedora Server et les pilotes `amdgpu` natifs du noyau, laisser Secure Boot actif fonctionne généralement très bien, mais en cas de blocage de module noyau non signé lors des tests, il sera toujours possible de revenir ici pour le désactiver.

_Vérification :_ La machine démarre sans erreur `Verification failed` sur la clé USB Fedora Server.

## 5.Enregistrer et redémarrer : Finalisation.

Aller dans **`Save & Exit` → `Save Changes and Reset`** (ou appuyer sur **`F10`** et confirmer).

_Vérification :_ Une fois Fedora Server démarré, contrôler que toute la RAM (ex. ~125 Go sur un modèle 128 Go) est bien visible par le système avec la commande `free -h`.
### Un petit rappel pour la suite sous Fedora Server

Une fois le BIOS réglé au minimum (`512M` / `1G`), la **limite de mémoire utilisable par le GPU (GTT)** se gère côté Linux (via le paramètre noyau `amdttm.pages_limit` / `ttm.pages_limit` avec `grubby`), et non plus dans le BIOS. Cela permet d'allouer dynamiquement jusqu'à la quasi-totalité des 128 Go au serveur IA tout en laissant le système respirer pour le serveur web et le client torrent.
