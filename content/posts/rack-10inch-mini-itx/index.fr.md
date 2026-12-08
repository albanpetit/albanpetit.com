---
title: "Mini Rack, partie 3 : un support Mini-ITX 2U imprimé en 3D"
slug: rack-10inch-mini-itx
lang: fr
date: 2026-12-07
lastmod: 2026-12-08
description: "Un support 2U imprimé en 3D pour une carte mère Mini-ITX et son alimentation dans mon rack 10 pouces, ports en façade, avec un emplacement pour carte PCIe ou disques."
tags:
  - Home lab
  - Impression 3D
  - CAO
  - SolidCraft
project: Mini Rack
image: main.jpg
---

Le rack 10 pouces ([la présentation du projet](/fr/post/rack-10inch/)) a accueilli sa première machine avec [le support du Mac mini](/fr/post/rack-10inch-mac-mini/). La suivante est plus ambitieuse : le premier nœud d'un futur **cluster Kubernetes (k3s)**, que je veux faire tourner sur trois machines. Ce cluster reprendra les services qui tournent aujourd'hui sur le Mac mini, qui deviendra le serveur de mes services personnels et n'hébergera plus mes projets publics.

Plutôt qu'un mini PC, ce premier nœud est un vrai PC en **Mini-ITX** : une carte mère de 17 × 17 cm, un processeur de bureau et de la RAM standard. Il n'existe pas de boîtier tout fait pour mettre ça dans un rack 10 pouces de 29 cm de profondeur. J'ai donc dessiné le mien : un support 2U qui porte la carte, son alimentation et un emplacement libre, pour une carte d'extension ou des disques selon les besoins.

![Nœud Mini-ITX installé dans le rack 10 pouces, au-dessus du Mac mini, vu de dessus avec le ventirad et l'alimentation](rack-mini-itx-installed.jpg)

<a class="repo-card" href="https://github.com/albanpetit/homelab/tree/main/mcad/itx-rack-mount" target="_blank" rel="noopener noreferrer">
  <svg class="repo-card-icon" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0 0 16 8c0-4.42-3.58-8-8-8z"/></svg>
  <span class="repo-card-body">
    <span class="repo-card-name">albanpetit/homelab</span>
    <span class="repo-card-desc">Modèle SolidCraft et export 3MF du support</span>
  </span>
  <svg class="repo-card-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 6l6 6-6 6"/></svg>
</a>

| | |
|---|---|
| **Période** | Novembre à décembre 2026 |
| **Format** | 2 U, façade 10 pouces, 290 mm de profondeur au plus |
| **Carte mère** | Mini-ITX (Gigabyte B450 I Aorus Pro WiFi) |
| **Alimentation** | Module DC-ATX (type picoPSU) et alimentation 12 V 150 W au format LRS-150-12 |
| **Pièces** | Le support avant (carte et façade) et une pièce arrière qui porte l'alimentation |
| **Emplacement modulaire** | Carte PCIe low profile, rack à disques durs (à venir) ou rien |
| **Visserie** | Inserts M3 × 6 pour la carte, vis M5 et écrous en T pour le rack |
| **Impression** | PLA bleu, sur une Bambu Lab A1, une dizaine d'heures |
| **Conception** | SolidCraft, gabarits de test imprimés |

## Le matériel du nœud

Le nœud est monté presque entièrement en occasion, pour tenir un budget serré :

- **Carte mère** : Gigabyte B450 I Aorus Pro WiFi, trouvée sur Leboncoin avec sa plaque I/O et son antenne, et un BIOS assez récent pour les Ryzen 5000.
- **Processeur** : AMD Ryzen 5 5600, 6 cœurs et 12 threads, avec son ventirad d'origine, le **Wraith Stealth**. Il ne fait que 54 mm de haut : il passe en 2U.
- **Mémoire** : 2 × 8 Go de DDR4 **Corsair Vengeance LPX**, que j'avais déjà en stock.
- **Stockage** : un SSD NVMe **Netac NV3000** de 250 Go.
- **Alimentation** : un module DC-ATX qui se branche directement sur la prise 24 broches de la carte, alimenté en 12 V par une alimentation à découpage de 150 W.

Le Ryzen 5 5600 n'a pas de partie graphique intégrée. Pour le premier démarrage et l'installation du système, j'ai donc monté le nœud sur le bureau avec une vieille carte graphique (une R9 380) et une alimentation ATX classique : le module DC-ATX ne peut pas alimenter une carte graphique de près de 200 W. Une fois le système installé et SSH activé, la carte graphique repart dans son carton et le nœud tourne sans écran.

Le processeur est arrivé avec quelques broches tordues, que j'ai redressées une à une. Au premier démarrage, tout est détecté : processeur, 16 Go de RAM en dual channel. Pour en avoir le cœur net, j'ai lancé un stress test de 15 minutes depuis une clé live Linux :

```bash
stress-ng --cpu 12 --vm 2 --vm-bytes 75% --timeout 15m --verify
```

Aucune erreur, et le processeur reste autour de **70 °C** avec le Wraith Stealth. Il est sain.

## Le cahier des charges

- **2 U** : le ventirad, la carte et la plaque I/O doivent tenir dans 88,9 mm de haut.
- **Ports en façade** : comme pour le Mac mini, toute la connectique doit rester accessible par l'avant du rack.
- **Alimentation intégrée** : l'alimentation est dans le même support, pour que le nœud ne sorte qu'un câble secteur.
- **290 mm de profondeur au plus** : c'est la profondeur du rack, et je ne voulais pas l'allonger.
- **Un emplacement modulaire** : de la place à côté de la carte pour ajouter, selon les besoins, une carte PCIe low profile (une carte réseau, par exemple) ou des disques durs.

Pour le point de départ, je me suis inspiré du modèle [2U Mini-ITX Motherboard 10" Rack Panel with PCIe](https://makerworld.com/en/models/2254969) publié sur MakerWorld : façade 2U, plateau, ports I/O en façade et emplacement PCIe. Je l'ai entièrement redessiné dans **SolidCraft**, pour l'adapter à mon rack, à ma carte et à mon alimentation.

## Caler la façade sur un rack en profilés 20x20

La première impression ne rentrait pas dans le rack. Les dimensions standard d'un rack 10 pouces donnent un entraxe de **236,5 mm** entre les trous de fixation, mais elles supposent des rails fins. Sur mon rack, les vis vont dans les écrous en T, au centre de la rainure des profilés 20x20, et chaque profilé avance de 10 mm vers l'intérieur. La règle devient : **entraxe des trous = espace entre les montants + 20 mm**.

Mesuré sur le rack, l'entraxe réel est de **242,25 mm**, pour environ 222 mm entre les montants. Une fois la façade recalée dessus, avec des trous oblongs de 5,5 mm de large pour les vis M5, le plateau de 220 mm passe avec un peu plus d'un millimètre de jeu de chaque côté.

## Des gabarits pour caler les perçages

Une carte Mini-ITX se fixe par quatre trous, en rectangle de 157,48 × 154,94 mm. Sur le papier, c'est simple. En pratique, il faut placer ces trous au bon endroit par rapport à la façade, pour que la plaque I/O tombe pile dans sa découpe. Et la position des trous par rapport aux ports est facile à prendre à l'envers.

Plutôt que de réimprimer tout le support à chaque essai, j'ai imprimé des **gabarits de test** : un cadre de 1,5 mm d'épaisseur, quatre bossages avec des pions qui entrent dans les trous de la carte, et un mur avec la découpe I/O. Chacun s'imprime en une demi-heure environ, à plat et sans support. Le test est rapide : les quatre pions entrent dans les trous, et la plaque I/O tombe dans la fenêtre sans frotter.

Il en a fallu six :

- **v1** : les trous sont en miroir. Le trou le plus proche du bord I/O est du mauvais côté.
- **v2 et v3** : les trous sont trop près de la façade. D'après la spécification ATX, les trous côté I/O sont à **12,27 mm** de la face intérieure du panneau arrière : la carte est en retrait et ce sont ses ports qui dépassent.
- **v4** : les pions tombent dans les trous. Le placement de la carte est bon.
- **v5** : la carte monte de 2 mm (bossages de 6,5 mm), la fenêtre de la façade aussi, et sa barre du haut disparaît pour s'imprimer sans support.
- **v6** : un dernier décalage de 2 mm de la fenêtre. Validé.

Le modèle final reprend les perçages du gabarit v6, recule la carte de 2 mm derrière la façade et la pousse au maximum d'un côté. Cela libère environ 35 mm de l'autre côté, au droit du slot PCIe : c'est l'emplacement modulaire. Les quatre bossages reçoivent des **inserts filetés M3 × 6**, posés à chaud.

La version v5, imprimée en noir avant les derniers ajustements, a servi à présenter la vraie carte dans le support.

![Version v5 du support imprimée en noir, avec la carte mère Mini-ITX présentée sur ses bossages](black-prototype-motherboard.jpg)

![Pièce avant du support imprimée en PLA bleu, avec sa façade 2U et ses fentes d'aération](front-piece-printed.jpg) ![Pièce avant du support vue de côté, avec les quatre bossages et leurs inserts filetés](front-piece-inserts.jpg)

## Un emplacement modulaire : carte PCIe ou disques durs

Les 35 mm libérés à côté de la carte ne sont pas réservés à un seul usage. Le plateau porte, sous cet emplacement, des **inserts filetés** qui servent de points de fixation. Selon ses besoins, on y installe :

- une **carte PCIe low profile**, simple ou double slot, tenue par son équerre dans la façade ;
- un **rack à disques durs**, vissé sur ces mêmes inserts ;
- ou **rien du tout**, si le nœud n'a besoin ni de l'un ni de l'autre.

<!-- À COMPLÉTER : pas encore de CAO pour le rack à disques ; format des disques (2,5 ou 3,5 pouces) et nombre à préciser quand il sera dessiné. -->
<!-- À VÉRIFIER : préciser le nombre et la taille des inserts de l'emplacement modulaire (M3 ?). -->

### Le cas de la carte PCIe low profile

En 2U, une carte graphique standard est exclue : il faudrait au moins 111 mm de haut, pour 88,9 mm au total. Une carte **low profile** (69 mm de haut au plus) passe, à condition de placer exactement sa fenêtre et la fixation de son équerre dans la façade.

Mes premières cotes venaient d'un modèle trouvé en ligne, et elles étaient fausses. Je les ai reprises en important dans SolidCraft des modèles 3D de référence, une [carte PCIe low profile avec son équerre](https://grabcad.com/library/generic-pci-express-cards-1) et une [carte mère Mini-ITX](https://grabcad.com/library/mini-itx-motherboard-3), puis en les comparant à la spécification microATX 1.2. Deux pièges au passage :

- Sur une équerre **low profile**, l'encoche de la vis est du côté opposé à la carte, à l'inverse d'une équerre pleine hauteur.
- La carte mère flotte d'environ un demi-millimètre sur ses vis M3 : toutes les marges autour de l'équerre font au moins 1 mm.

La façade a maintenant deux fenêtres, pour une carte low profile simple ou double slot. Les équerres se vissent dans des inserts M3 × 3, avec des vis **M3 × 4** à tête bombée : une vis de 5 mm toucherait le fond du trou.

## L'alimentation : picoPSU et alimentation 12 V

Pour alimenter le nœud, j'ai d'abord pensé à une alimentation **SFX**, comme dans les petits boîtiers de PC. Mais la carte finit à 188 mm de la façade, et il ne reste que 102 mm jusqu'au fond du rack. Le boîtier d'une SFX (100 mm) passerait de justesse, pas ses prises modulaires : quelle que soit l'orientation, l'ensemble dépassait. Avec l'alimentation SFX, l'assemblage dessiné dans SolidCraft faisait 318 mm de long, pour 290 mm disponibles.

J'ai donc gardé l'idée de départ : un module **DC-ATX** (type picoPSU), qui se branche directement sur la prise 24 broches de la carte, et une alimentation à découpage **12 V de 150 W** au format de la Mean Well LRS-150-12 (159 × 97 × 30 mm). Elle est posée à plat, en travers, juste derrière la carte. Il reste 2 mm entre les deux, et 3 mm avant la limite des 290 mm.

![Module DC-ATX de type picoPSU avec ses câbles d'alimentation SATA et Molex](dc-atx-module.jpg)

Le support est en **deux pièces** : la pièce avant porte la façade et la carte, la pièce arrière porte l'alimentation et se visse derrière, sur des inserts. L'alimentation est à cheval sur la jonction, ce qui rigidifie l'ensemble. Pour un futur nœud avec une carte graphique low profile, seule la pièce arrière changera, pour recevoir une alimentation plus puissante.

![Pièce avant et pièce arrière du support côte à côte, l'alimentation 12 V posée dans la pièce arrière](front-rear-pieces.jpg) ![Pièce arrière avec l'alimentation 12 V, devant la pièce avant du support](rear-piece-psu.jpg)

Le module DC-ATX attend du 12 V sur une prise PCIe 6 broches. J'ai coupé cette prise et vissé les fils directement sur le bornier de l'alimentation : trois fils sur le +V, trois sur le −V. Côté secteur, un câble d'alimentation coupé à la bonne longueur, terre comprise.

Mon alimentation est un **clone** de LRS-150-12, acheté en connaissance de cause et à remplacer par une vraie Mean Well. Si vous faites pareil : branchez la terre, mesurez le 12 V à vide avant de raccorder la carte, et capotez le bornier 230 V.

## Le bouton d'alimentation

Un PC a besoin d'un bouton pour démarrer. La façade reçoit un **bouton métal de 12 mm, momentané, avec un anneau LED**, en haut à gauche, au-dessus des ports. Ses fils sont branchés sur le connecteur de façade de la carte mère : l'interrupteur sur Power Switch, l'anneau sur Power LED. Dans le BIOS, l'option de redémarrage au retour du courant permet aussi au nœud de repartir seul après une coupure.

![Bouton métal de 12 mm à anneau LED posé sur le tapis de découpe](power-button.jpg) ![Bouton démonté avec ses écrous et les fils préparés pour le connecteur de façade](power-button-wiring.jpg)

![Bouton d'alimentation monté en haut à gauche de la façade, au-dessus de la découpe I/O](power-button-front-panel.jpg)

## Le montage

La carte se visse sur ses quatre inserts, la plaque I/O dans la découpe de la façade. Viennent ensuite le module DC-ATX sur la prise 24 broches, l'alimentation dans la pièce arrière et le câble secteur. Les fentes de la façade laissent entrer l'air, qui traverse la carte puis l'alimentation vers l'arrière du rack, où sont les ventilateurs.

![Carte mère vissée dans le support, avec le ventirad Wraith Stealth, la RAM et les fils du bouton](assembly-cooler-wiring.jpg) ![Support complet vu de dessus, la carte mère devant et l'alimentation 12 V derrière](assembly-psu-motherboard.jpg)

![Nœud assemblé vu de trois quarts avant, la plaque I/O dans la façade](assembly-front-panel.jpg) ![Nœud assemblé vu de l'arrière, avec l'alimentation et le câble secteur](assembly-power-cable.jpg)

![Nœud Mini-ITX assemblé sur l'établi, vu de face avec le bouton d'alimentation et les fentes d'aération](node-assembled.jpg)

## Le résultat

Le nœud prend sa place dans le rack, juste au-dessus du Mac mini, et se visse sur les montants avec des vis M5 dans les écrous en T. Tous les ports sont en façade, le bouton aussi, et un seul câble secteur part vers la multiprise du rack.

![Face avant du rack avec le nœud Mini-ITX 2U installé au-dessus du Mac mini](rack-front-mini-itx.jpg)

Une seule petite gêne : les ports sont à environ 17 mm en retrait derrière la façade, et il faut parfois un petit tournevis pour déverrouiller une prise RJ45.

Les rendus ci-dessous montrent l'assemblage complet dans SolidCraft : le support en deux pièces, une carte mère Mini-ITX, l'alimentation à l'arrière et une carte PCIe low profile dans l'emplacement modulaire. La carte mère et la carte PCIe sont des modèles 3D génériques, qui servent à vérifier les cotes : ce n'est pas exactement ma B450.

![Rendu CAO du support Mini-ITX 2U dans SolidCraft, avec la carte mère, l'alimentation 12 V et une carte PCIe low profile](main.jpg) ![Rendu CAO du support vu de l'avant, la carte PCIe low profile dans l'emplacement modulaire à côté de la plaque I/O](cad-render-pcie.jpg)

## Les étapes du projet

1. [La fabrication du rack](/fr/post/rack-10inch/).
2. [Partie 2 : un support de Mac mini imprimé en 3D](/fr/post/rack-10inch-mac-mini/).
3. **Un support Mini-ITX 2U** : cet article. Le premier nœud du cluster k3s, avec son alimentation intégrée.

La suite : installer le système et k3s sur ce premier nœud, puis choisir les deux suivants.
