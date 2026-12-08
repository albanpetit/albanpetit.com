---
title: "Mini Rack, partie 4 : une soirée de galère pour faire tourner mon nœud sans écran"
slug: rack-10inch-headless-node
lang: fr
date: 2026-12-08
description: "BIOS qui refuse de démarrer sans GPU, carte réseau qui change de nom, GRUB qui attend une touche : les pièges d'un serveur Ubuntu headless, et leurs solutions."
tags:
  - Home lab
  - Linux
  - Ubuntu
  - Réseau
project: Mini Rack
---

Le récit d'une soirée à faire démarrer un PC sans carte graphique ni écran : un BIOS qui refuse de démarrer, une carte réseau qui change de nom, un GRUB qui attend une touche, et un faux problème de câble.

Dans [la partie 3](/fr/post/rack-10inch-mini-itx/), le premier nœud de mon futur cluster k3s a trouvé sa place dans le rack, dans son support 2U imprimé en 3D. Il restait « juste » à installer le système. Le plan tenait en une phrase : installer Ubuntu sur le bureau avec une carte graphique empruntée, activer SSH, retirer la carte graphique et visser le nœud dans le rack.

Sur le papier, c'est l'affaire d'une heure. En pratique, chaque étape a cassé quelque chose. Voici les quatre problèmes rencontrés, comment je les ai réglés, et la petite récompense de fin de soirée. Si vous montez un serveur headless avec un processeur sans partie graphique, vous gagnerez peut-être votre soirée.

| | |
|---|---|
| **Machine** | node-0 : Gigabyte B450 I Aorus Pro WiFi, Ryzen 5 5600 (sans iGPU), 16 Go DDR4, NVMe Netac NV3000 |
| **Système** | Ubuntu Server, sans LVM |
| **Réseau** | netplan (backend systemd-networkd), carte Intel I211 |
| **Objectif** | Démarrer sans écran, sans GPU, et être joignable en SSH |
| **Durée** | Une soirée (et un peu plus) |

## Le point de départ

Le Ryzen 5 5600 n'a pas de partie graphique intégrée. Pour l'installation, le nœud est donc monté sur le bureau avec une vieille Radeon R9 380 et une alimentation ATX classique. J'ai installé **Ubuntu Server** plutôt que Debian, que j'avais prévu au départ, par habitude, sans LVM : une partition `/` de 237 Go et une partition EFI de 1 Go. La machine s'appelle **node-0** ; les suivantes seront node-1 et node-2.

Détail qui aura son importance : je l'ai installé **sans réseau branché**.

## Problème 1 : sans carte graphique, rien ne démarre

Première tentative : SSH fonctionne, j'éteins, je retire la carte graphique, je rallume. Le ventilateur tourne, la LED du bouton s'allume… et le nœud n'apparaît jamais sur le réseau. Je remets la carte graphique : tout repart.

La carte mère ne faisait tout simplement pas son POST sans carte graphique : pas de bip, pas de code d'erreur, elle ne démarrait pas, c'est tout. Elle était encore en **BIOS F63b**, une version de 2022, qui semble exiger une sortie vidéo pour démarrer avec un processeur sans iGPU.

La solution : **mettre à jour le BIOS en F67d**, la version la plus récente proposée par Gigabyte pour cette carte au moment de la mise à jour. Je l'ai flashée avec **Q-Flash**, depuis une clé USB, la carte graphique encore en place. Au démarrage suivant, la carte affiche le message bien connu :

> New CPU installed, fTPM/PSP NV corrupted

On répond **Y** pour réinitialiser le fTPM. Sans BitLocker ni chiffrement lié au TPM, il n'y a rien à perdre. La mise à jour remet aussi les réglages du BIOS à zéro : il faut repasser sur ceux qui comptent pour un serveur, comme le fTPM, le redémarrage automatique au retour du courant et le profil XMP de la RAM. Depuis, node-0 démarre sans carte graphique.

**À retenir** : sur une carte AM4 avec un Ryzen sans iGPU, mettez le BIOS à jour *avant* de retirer la carte graphique, pendant que vous avez encore un écran.

## Problème 2 : la carte réseau change de nom

Deuxième surprise : avec la carte graphique retirée, le nœud démarre, mais n'obtient pas d'adresse IP.

La raison tient aux **noms d'interface « prévisibles »** de Linux. Le nom `enp9s0` signifie « Ethernet, bus PCI 9, slot 0 ». Ce numéro de bus dépend des périphériques présents : retirer la carte graphique décale la numérotation, et la carte réseau Intel I211 change de nom. La configuration réseau, écrite pour `enp9s0`, ne correspond plus à rien. Quel nom a-t-elle pris sans la carte graphique ? Impossible de le savoir : sans carte graphique, pas d'écran pour le lire.

La solution propre avec netplan : ne plus désigner l'interface par son nom, mais par son **adresse MAC**, et lui donner un nom fixe. J'ai mis de côté les anciens fichiers de `/etc/netplan/`, puis écrit `/etc/netplan/50-lan.yaml` :

```yaml
network:
  version: 2
  ethernets:
    lan0:
      match:
        macaddress: "aa:bb:cc:dd:ee:ff"   # l'adresse MAC de votre carte
      set-name: lan0
      dhcp4: true
      dhcp6: true
```

L'adresse MAC se lit avec `ip link`. Pas besoin de préciser `renderer: networkd` : c'est le backend par défaut sur Ubuntu Server. On applique avec :

```bash
sudo netplan try    # revient en arrière tout seul si on perd la main
sudo netplan apply
```

Avec ou sans carte graphique, l'interface s'appelle désormais `lan0`.

## Le détour par ifupdown

Avant d'en arriver là, j'ai perdu un moment avec **ifupdown**, le vieux système de `/etc/network/interfaces`, installé à la main en pensant qu'il gérait le réseau. Sur Ubuntu Server, ce n'est plus le cas depuis longtemps : c'est **netplan** qui génère la configuration, appliquée par **systemd-networkd**. Avoir les deux en même temps ne fait qu'ajouter de la confusion.

Pour savoir qui gère le réseau sur une machine :

```bash
ls /etc/netplan/
networkctl status
```

Si `networkctl` liste vos interfaces comme « configured », c'est networkd, et c'est netplan qu'il faut modifier. ifupdown peut repartir : `sudo apt purge ifupdown`.

## Problème 3 : GRUB attend une touche

Pendant ces essais, j'ai éteint le nœud plusieurs fois à la sauvage, au bouton. Et au démarrage suivant, toujours rien sur le réseau.

Ubuntu a un mécanisme appelé **recordfail** : si le démarrage précédent ne s'est pas terminé correctement, GRUB affiche son menu et **attend indéfiniment** qu'on choisisse une entrée. Avec un écran, c'est pratique. Sans écran, la machine reste bloquée pour toujours sur un menu que personne ne voit.

La solution : fixer un délai pour ce cas-là, dans `/etc/default/grub` :

```bash
GRUB_RECORDFAIL_TIMEOUT=0
```

Puis :

```bash
sudo update-grub
```

Avec `0`, GRUB démarre immédiatement, même après un arrêt brutal. Une valeur de quelques secondes laisse le temps d'intervenir si on branche un écran un jour. C'est un réglage à faire sur **tout serveur Ubuntu headless**, avant même d'en avoir besoin.

## Problème 4 : ça marche sur la box, pas dans le rack

À ce stade, node-0 prenait l'adresse 192.168.1.24 et répondait en SSH… à condition d'être branché **directement sur la box**, sur le bureau. Une fois vissé dans le rack, avec le câblage du rack, plus rien : pas de lien réseau.

J'ai d'abord soupçonné le câble, le port du switch du rack ou une négociation de vitesse qui échoue, et sorti les outils habituels :

```bash
ip link show lan0           # NO-CARRIER = pas de lien physique
sudo ethtool lan0           # vitesse négociée, « Link detected »
```

Le réseau n'y était pour rien. Sur le bureau, la carte graphique était encore en place ; dans le rack, il n'y en a pas. Et sans carte graphique, avec l'ancien BIOS, le nœud ne démarrait pas du tout : c'était le problème 1 sous un autre déguisement. Une machine qui ne démarre pas ne monte aucun lien réseau, et vu de l'extérieur, cela ressemble à s'y méprendre à un câble défectueux. Une fois le BIOS mis à jour, le problème a disparu avec le reste.

## Finir la soirée en bleu

Ce qui m'a sorti de cette soirée, c'est la méthode plus que l'astuce. Sans écran, je ne voyais qu'un seul symptôme : le nœud n'apparaît pas sur le réseau. J'ai donc avancé une hypothèse à la fois, en changeant une seule chose entre deux essais : avec ou sans carte graphique, branché sur la box ou dans le rack, ancienne ou nouvelle configuration réseau. Chaque essai éliminait une cause. Et à chaque fois qu'une machine ne répond pas, la première question à se poser reste la plus bête : est-ce qu'elle a vraiment démarré ?

Une fois node-0 joignable en SSH dans le rack, j'avais bien mérité une petite récompense. La carte mère a des LED RGB, et le support est bleu : il fallait que la carte le soit aussi. Le défi, c'est qu'il n'y a plus de carte graphique, donc plus d'accès au BIOS ni à un logiciel graphique. Tout se fait en SSH, avec **OpenRGB** en ligne de commande.

```bash
sudo apt install openrgb
sudo modprobe i2c-dev
sudo modprobe i2c-piix4
```

Sur les cartes AMD, le contrôleur RGB est sur le bus SMBus, que le noyau réserve à l'ACPI. Il faut lui demander d'être moins strict, en ajoutant `acpi_enforce_resources=lax` à `GRUB_CMDLINE_LINUX_DEFAULT` dans `/etc/default/grub`, puis `sudo update-grub` et un redémarrage. Après ça, OpenRGB trouve le contrôleur :

```bash
sudo openrgb --list-devices
# 0: B450 I AORUS PRO WIFI-CF
#   Type: Motherboard
#   Location: /dev/i2c-0, address 0x68  (RGB Fusion 2 SMBus)
```

Le message « Connection attempt failed » qui s'affiche au lancement est sans gravité : OpenRGB essaie d'abord de joindre un serveur SDK, puis passe à la détection locale. Autre surprise : cette carte n'a pas de mode « static ». La couleur fixe passe par le mode **Direct** :

```bash
sudo openrgb -d 0 -m direct -c 0000FF
```

Et la carte s'allume en bleu. Pour que ça tienne après un redémarrage, les modules sont chargés au démarrage par `/etc/modules-load.d/openrgb.conf` :

```
i2c-dev
i2c-piix4
```

Et un petit service systemd, `/etc/systemd/system/leds-bleues.service`, réapplique la couleur à chaque démarrage :

```ini
[Unit]
Description=LED bleues
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/openrgb -d 0 -m direct -c 0000FF

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now leds-bleues
```

<!-- À COMPLÉTER : confirmer que le service fonctionne après un redémarrage. -->

![Rack 10 pouces dans la pénombre, la carte mère du nœud Mini-ITX éclairée en bleu sous le Mac mini et le switch](rack-blue-leds.jpg)

C'est un détail parfaitement inutile pour un serveur, et c'est sans doute le moment que j'ai préféré de la soirée. Après des heures à fixer un terminal en attendant un nœud qui ne répondait pas, voir la carte s'allumer en bleu au fond du rack, juste en tapant une commande, c'est la preuve que tout fonctionne enfin. Dans la foulée, j'ai même installé **k3s** (v1.37.3, avec `--cluster-init`) : node-0 est `Ready`. Le cluster a son premier nœud.

## Les étapes du projet

1. [La fabrication du rack](/fr/post/rack-10inch/).
2. [Partie 2 : un support de Mac mini imprimé en 3D](/fr/post/rack-10inch-mac-mini/).
3. [Partie 3 : un support Mini-ITX 2U imprimé en 3D](/fr/post/rack-10inch-mini-itx/).
4. **Une soirée de galère pour faire tourner mon nœud sans écran** : cet article.

La suite : choisir et monter les deux nœuds suivants, pour un control plane en haute disponibilité.
