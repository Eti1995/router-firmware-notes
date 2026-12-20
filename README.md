# Notes firmware — TP-Link Archer A6 v2 / C6 v2 (OpenWrt)

- **Nom d'hôte :** `rtr-c6`
- **Matériel :** TP-Link Archer C6 v2 (US) / A6 v2 (US/TW)
- **Plateforme :** `ath79/generic` (Qualcomm Atheros QCA956X ver 1 rev 0)
- **Firmware :** OpenWrt 25.12.6 (`r33311-981c978eff`) / LuCI
- **Kernel :** `6.12.112`
- **Notes :** configuration réseau et VPN anonymisées (aucun secret ni IP publique).

## Aperçu visuel

| Élément | Capture |
| --- | --- |
| Tableau de bord LuCI (`rtr-c6`) | ![Tableau de bord OpenWrt](images/openwrt-dashboard.png) |
| Boîtier du routeur | ![Routeur TP-Link](images/router-photo.jpg) 

## Comment reproduire l'installation (OpenWrt)

> **Important :** Vérifie la révision matérielle exacte sous ton routeur (`C6 v2` ou `A6 v2`, région `US` / `US/TW`). Flasher le mauvais fichier peut briquer l'appareil.

### Fichiers nécessaires (source officielle)
Récupère toujours la dernière image officielle sur le site : https://firmware-selector.openwrt.org/

- **Installation initiale (depuis le firmware TP-Link d'origine) :** image **`factory.bin`**
- **Mise à jour (si OpenWrt est déjà installé) :** image **`sysupgrade.bin`**

### Étapes générales suivies
1. **Préparation :** brancher le PC au routeur par câble Ethernet (éviter le Wi-Fi pendant le flash).
2. **Premier flash (stock → OpenWrt) :** se connecter à l'interface TP-Link, aller dans la mise à jour du firmware et sélectionner le fichier `factory.bin`.
3. **Attente et redémarrage :** laisser le routeur redémarrer complètement (ne jamais débrancher l'alimentation) puis accéder à LuCI via `http://192.168.1.1`.
4. **Configuration de base :** définir un mot de passe administrateur, renommer l'hôte (ex. `rtr-c6`), activer le Wi-Fi et sécuriser l'accès.
5. **Mises à jour ultérieures :** dans LuCI → *System* → *Backup / Flash Firmware*, utiliser uniquement le fichier `sysupgrade.bin` correspondant à la cible `ath79/generic`.
