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
image: main.jpg
---

Le récit d'une soirée à faire démarrer un PC sans carte graphique ni écran : un BIOS qui refuse de démarrer, une carte réseau qui change de nom, un GRUB qui attend une touche, et un câble qui ne veut rien savoir.

<!-- À COMPLÉTER : photo du nœud sur le bureau avec la R9 380, ou dans le rack (la couverture actuelle est une illustration). -->

Dans [la partie 3](/fr/post/rack-10inch-mini-itx/), le premier nœud de mon futur cluster k3s a trouvé sa place dans le rack, dans son support 2U imprimé en 3D. Il restait « juste » à installer le système. Le plan tenait en une phrase : installer Ubuntu sur le bureau avec une carte graphique empruntée, activer SSH, retirer la carte graphique et visser le nœud dans le rack.

Sur le papier, c'est l'affaire d'une heure. En pratique, chaque étape a cassé quelque chose. Voici les quatre problèmes rencontrés, et comment je les ai réglés. Si vous montez un serveur headless avec un processeur sans partie graphique, vous gagnerez peut-être votre soirée.

| | |
|---|---|
| **Machine** | node-0 : Gigabyte B450 I Aorus Pro WiFi, Ryzen 5 5600 (sans iGPU), 16 Go DDR4, NVMe Netac NV3000 |
| **Système** | Ubuntu Server, sans LVM |
| **Réseau** | netplan (backend systemd-networkd), carte Intel I211 |
| **Objectif** | Démarrer sans écran, sans GPU, et être joignable en SSH |
| **Durée** | Une soirée (et un peu plus) |

## Le point de départ

Le Ryzen 5 5600 n'a pas de partie graphique intégrée. Pour l'installation, le nœud est donc monté sur le bureau avec une vieille Radeon R9 380 et une alimentation ATX classique. J'ai installé **Ubuntu Server** plutôt que Debian, que j'avais prévu au départ, sans LVM : une partition `/` de 237 Go et une partition EFI de 1 Go. La machine s'appelle **node-0** ; les suivantes seront node-1 et node-2.

<!-- À COMPLÉTER : pourquoi Ubuntu plutôt que Debian (installeur, paquets, habitude ?). -->

Détail qui aura son importance : je l'ai installé **sans réseau branché**.

## Problème 1 : sans carte graphique, rien ne démarre

Première tentative : SSH fonctionne, j'éteins, je retire la carte graphique, je rallume. Le ventilateur tourne, la LED du bouton s'allume… et le nœud n'apparaît jamais sur le réseau. Je remets la carte graphique : tout repart.

La carte mère ne faisait tout simplement pas son POST sans carte graphique. Elle était encore en **BIOS F63b**, une version de 2022, qui semble exiger une sortie vidéo pour démarrer avec un processeur sans iGPU.

<!-- À VÉRIFIER : symptôme exact sans GPU (codes LED de debug de la carte ? bips ? rien du tout ?). -->

La solution : **mettre à jour le BIOS en F67d**, la version la plus récente proposée par Gigabyte pour cette carte au moment de la mise à jour. Au démarrage suivant, la carte affiche le message bien connu :

> New CPU installed, fTPM/PSP NV corrupted

On répond **Y** pour réinitialiser le fTPM. Sans BitLocker ni chiffrement lié au TPM, il n'y a rien à perdre. Depuis, node-0 démarre sans carte graphique.

<!-- À COMPLÉTER : méthode de mise à jour (Q-Flash depuis une clé USB, avec la carte graphique en place ?) et réglages BIOS à refaire après la mise à jour (fTPM, redémarrage au retour du courant, XMP…). -->

**À retenir** : sur une carte AM4 avec un Ryzen sans iGPU, mettez le BIOS à jour *avant* de retirer la carte graphique, pendant que vous avez encore un écran.

## Problème 2 : la carte réseau change de nom

Deuxième surprise : avec la carte graphique retirée, le nœud démarre, mais n'obtient pas d'adresse IP.

La raison tient aux **noms d'interface « prévisibles »** de Linux. Le nom `enp9s0` signifie « Ethernet, bus PCI 9, slot 0 ». Ce numéro de bus dépend des périphériques présents : retirer la carte graphique décale la numérotation, et la carte réseau Intel I211 change de nom. La configuration réseau, écrite pour `enp9s0`, ne correspond plus à rien.

<!-- À COMPLÉTER : le nom de l'interface sans GPU. -->

La solution propre avec netplan : ne plus désigner l'interface par son nom, mais par son **adresse MAC**, et lui donner un nom fixe. J'ai mis de côté les anciens fichiers de `/etc/netplan/`, puis écrit `/etc/netplan/50-lan.yaml` :

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    lan0:
      match:
        macaddress: "aa:bb:cc:dd:ee:ff"   # l'adresse MAC de votre carte
      set-name: lan0
      dhcp4: true
      dhcp6: true
```

L'adresse MAC se lit avec `ip link`. On applique avec :

```bash
sudo netplan try    # revient en arrière tout seul si on perd la main
sudo netplan apply
```

Avec ou sans carte graphique, l'interface s'appelle désormais `lan0`.

<!-- À VÉRIFIER : comparer ce fichier au vrai 50-lan.yaml de node-0 (version reconstituée). -->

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

À ce stade, node-0 démarre sans écran ni carte graphique, prend l'adresse 192.168.1.24 et répond en SSH… à condition d'être branché **directement sur la box**. Une fois vissé dans le rack, avec le câblage du rack, le lien réseau ne monte pas.

Ce dernier problème n'est pas encore réglé. Les suspects : le câble, le port du switch du rack, ou une négociation de vitesse qui échoue. Les premiers outils pour enquêter :

```bash
ip link show lan0           # NO-CARRIER = pas de lien physique
sudo ethtool lan0           # vitesse négociée, « Link detected »
```

<!-- À COMPLÉTER : la cause et la solution une fois trouvées (câble ? switch TL-SG108E ? négociation ?). -->

## Ce que je retiens

- **Mettre à jour le BIOS en premier**, tant qu'on a une carte graphique et un écran.
- **Désigner la carte réseau par son adresse MAC** dans netplan, avec `set-name`, pour ne plus dépendre de la numérotation PCI.
- **Ne pas mélanger ifupdown et netplan** : sur Ubuntu Server, c'est netplan.
- **`GRUB_RECORDFAIL_TIMEOUT`** sur tout serveur headless.
- **Tester le réseau dans sa configuration finale** : ce qui marche sur la box ne marche pas forcément derrière le câblage du rack.

Aucun de ces problèmes n'était difficile une fois identifié. Ce qui coûte la soirée, c'est qu'ils se cachent les uns derrière les autres : sans écran, une machine bloquée dans le BIOS, une interface mal nommée ou un menu GRUB invisible donnent exactement le même symptôme, un nœud qui n'apparaît pas sur le réseau.

## Les étapes du projet

1. [La fabrication du rack](/fr/post/rack-10inch/).
2. [Partie 2 : un support de Mac mini imprimé en 3D](/fr/post/rack-10inch-mac-mini/).
3. [Partie 3 : un support Mini-ITX 2U imprimé en 3D](/fr/post/rack-10inch-mini-itx/).
4. **Une soirée de galère pour faire tourner mon nœud sans écran** : cet article.

La suite : régler ce lien réseau dans le rack, puis installer k3s sur node-0.
