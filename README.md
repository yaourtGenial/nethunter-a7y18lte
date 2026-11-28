# Kernel Kali NetHunter pour Galaxy A7 2018

Un kernel [Kali NetHunter](https://www.kali.org/docs/nethunter/) compilé de zéro pour le **Samsung Galaxy A7 2018** (SM-A750F, Exynos 7885, `a7y18lte`, Linux 4.4.218), un appareil que NetHunter ne prend pas en charge officiellement.

> **Statut :** le kernel compile et se lie sans erreur, l'archive flashable est produite. Il n'a **pas encore été testé sur l'appareil**.

## Objectif

Transformer un vieux téléphone en plateforme de test d'intrusion mobile : attaques HID (BadUSB), passerelle réseau USB, et audit Wi-Fi avec une carte externe.

## Ce que j'ai activé

| Fonction | Détail |
|---|---|
| **Clavier HID / BadUSB** | `CONFIG_USB_CONFIGFS_F_HID` et `CONFIG_USB_F_HID`. C'est l'option clé qui manquait au kernel d'origine |
| Gadgets USB | Ethernet (RNDIS), stockage de masse, port série (CDC-ACM) |
| Pile Wi-Fi | `cfg80211`, `mac80211`, extensions sans fil |
| **Pilote RTL8812AU** | Version aircrack-ng (mode moniteur et injection de paquets), compilée **dans** le kernel |

Le pilote est intégré au kernel et non chargé en module, parce que ce kernel est **monolithique** (`CONFIG_MODULES` désactivé) : aucun `.ko` ne peut y être chargé.

Le Wi-Fi interne du téléphone (Samsung SCSC) ne gère ni le mode moniteur ni l'injection. C'est une limite matérielle et pilote qu'aucun kernel ne corrige. L'audit Wi-Fi passe donc par une carte USB externe (RTL8812AU, 8811AU ou 8814AU) branchée en OTG.

## Les difficultés

Le kernel d'origine se compilait avec GCC 4.9. Je l'ai compilé avec **GCC 15.2**, nativement en arm64 sous Kali WSL2 sur un PC Windows ARM : pas d'émulation x86, pas de chaîne de compilation croisée. Quatre correctifs ont été nécessaires, tous appliqués par un script idempotent :

1. **WireGuard neutralisé** : le dossier `net/wireguard/` est vide dans le dépôt source, et le build tentait de le télécharger à chaque `make`.
2. **`-Werror` retiré** de sept Makefiles de pilotes : GCC 15 lève des avertissements que GCC 4.9 ne connaissait pas.
3. **Bug dans `f_hid.c`** : `hidg_disable()` utilisait un membre de structure inexistant (`read_spinlock` au lieu de `spinlock`). Ce code n'avait jamais été compilé dans cet arbre, puisque l'option HID était désactivée.
4. **Rétroportage du pilote RTL8812AU** : il appelait `cfg80211_connect_bss()`, qui n'existe qu'à partir de Linux 4.7. J'ai réécrit les deux appels avec l'API antérieure `cfg80211_connect_result()`.

## Reproductibilité

- **Source** : [prashantpaddune/android_kernel_samsung_a7y18lte](https://github.com/prashantpaddune/android_kernel_samsung_a7y18lte), defconfig `exynos7885-a7y18lte_defconfig`
- **Build** : `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image dtbs`, avec `ANDROID_MAJOR_VERSION=q` et `PLATFORM_VERSION=10` (base One UI / Android 10)
- **Livrable** : une archive [AnyKernel3](https://github.com/osm0sis/AnyKernel3) à flasher depuis TWRP, avec l'image du kernel et les DTB des trois révisions de carte

## Prochaines étapes

1. Déverrouiller le bootloader, installer TWRP et faire une sauvegarde complète.
2. Flasher le kernel, puis vérifier : démarrage, attaques HID depuis l'appli NetHunter, interface réseau USB, mode moniteur et injection avec la carte externe (`iw list`, `airodump-ng`, `aireplay-ng --test`).
3. Si l'appareil démarre sans écran ni capteurs, ajuster l'emplacement des DTB dans l'archive : c'est le point le moins vérifié.

## Code source

Les scripts de build sont dans un dépôt privé, disponible sur demande.
