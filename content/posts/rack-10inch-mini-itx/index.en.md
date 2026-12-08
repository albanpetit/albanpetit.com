---
title: "Mini Rack, part 3: a 3D printed 2U Mini-ITX mount"
slug: rack-10inch-mini-itx
lang: en
date: 2026-12-07
lastmod: 2026-12-08
description: "A 3D printed 2U mount to fit a Mini-ITX motherboard and its power supply in my 10-inch rack, ports facing front, with a modular bay for a PCIe card or drives."
tags:
  - Homelab
  - 3D Printing
  - CAD
  - SolidCraft
project: Mini Rack
image: main.jpg
---

The 10-inch rack ([the project overview](/post/rack-10inch/)) welcomed its first machine with [the Mac mini mount](/post/rack-10inch-mac-mini/). The next one is more ambitious: the first node of a future **Kubernetes cluster (k3s)**, which I want to run on three machines. This cluster will take over the services that run on the Mac mini today, which will become the server for my personal services and will no longer host my public projects.

Rather than a mini PC, this first node is a real **Mini-ITX** PC: a 17 × 17 cm motherboard, a desktop processor and standard RAM. There is no off-the-shelf case to put that in a 10-inch rack 29 cm deep. So I designed my own: a 2U mount that holds the board, its power supply and a free bay, for an expansion card or drives as needed.

![Mini-ITX node installed in the 10-inch rack, above the Mac mini, seen from above with the cooler and the power supply](rack-mini-itx-installed.jpg)

<a class="repo-card" href="https://github.com/albanpetit/homelab/tree/main/mcad/itx-rack-mount" target="_blank" rel="noopener noreferrer">
  <svg class="repo-card-icon" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0 0 16 8c0-4.42-3.58-8-8-8z"/></svg>
  <span class="repo-card-body">
    <span class="repo-card-name">albanpetit/homelab</span>
    <span class="repo-card-desc">SolidCraft model and 3MF export of the mount</span>
  </span>
  <svg class="repo-card-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 6l6 6-6 6"/></svg>
</a>

| | |
|---|---|
| **Period** | November to December 2026 |
| **Format** | 2U, 10-inch front panel, 290 mm deep at most |
| **Motherboard** | Mini-ITX (Gigabyte B450 I Aorus Pro WiFi) |
| **Power** | DC-ATX module (picoPSU style) and a 12 V 150 W LRS-150-12 format power supply |
| **Parts** | The front piece (board and front panel) and a rear piece that holds the power supply |
| **Modular bay** | Low profile PCIe card, hard drive cage (coming) or nothing |
| **Hardware** | M3 × 6 inserts for the board, M5 screws and T-nuts for the rack |
| **Printing** | Blue PLA, on a Bambu Lab A1, about ten hours |
| **Design** | SolidCraft, printed test jigs |

## The node's hardware

The node is built almost entirely from second-hand parts, to stay within a tight budget:

- **Motherboard**: Gigabyte B450 I Aorus Pro WiFi, found on Leboncoin with its I/O shield and antenna, and a BIOS recent enough for Ryzen 5000.
- **Processor**: AMD Ryzen 5 5600, 6 cores and 12 threads, with its stock cooler, the **Wraith Stealth**. It is only 54 mm tall: it fits in 2U.
- **Memory**: 2 × 8 GB of **Corsair Vengeance LPX** DDR4, which I already had in stock.
- **Storage**: a 250 GB **Netac NV3000** NVMe SSD.
- **Power**: a DC-ATX module that plugs straight into the board's 24-pin socket, fed with 12 V by a 150 W switching power supply.

The Ryzen 5 5600 has no integrated graphics. For the first boot and the system install, I set the node up on my desk with an old graphics card (an R9 380) and a regular ATX power supply: the DC-ATX module cannot power a graphics card drawing close to 200 W. Once the system was installed and SSH enabled, the graphics card went back in its box and the node runs headless.

The processor arrived with a few bent pins, which I straightened one by one. On the first boot, everything is detected: processor, 16 GB of RAM in dual channel. To be sure, I ran a 15-minute stress test from a Linux live USB stick:

```bash
stress-ng --cpu 12 --vm 2 --vm-bytes 75% --timeout 15m --verify
```

No errors, and the processor stays around **70 °C** with the Wraith Stealth. It is healthy.

## The requirements

- **2U**: the cooler, the board and the I/O shield must fit in 88.9 mm of height.
- **Ports at the front**: as with the Mac mini, all the connectors must stay reachable from the front of the rack.
- **Built-in power supply**: the power supply sits in the same mount, so that only one mains cable comes out of the node.
- **290 mm deep at most**: that is the depth of the rack, and I did not want to extend it.
- **A modular bay**: room next to the board to add, as needed, a low profile PCIe card (a network card, for example) or hard drives.

As a starting point, I took inspiration from the [2U Mini-ITX Motherboard 10" Rack Panel with PCIe](https://makerworld.com/en/models/2254969) model published on MakerWorld: 2U front panel, tray, I/O ports at the front and a PCIe slot. I redesigned it completely in **SolidCraft**, to fit my rack, my board and my power supply.

## Fitting the front panel to a 2020 extrusion rack

The first print did not fit in the rack. The standard dimensions of a 10-inch rack give a spacing of **236.5 mm** between the mounting holes, but they assume thin rails. On my rack, the screws go into the T-nuts, in the middle of the slot of the 20x20 extrusions, and each extrusion sticks out 10 mm inwards. The rule becomes: **hole spacing = space between the uprights + 20 mm**.

Measured on the rack, the actual spacing is **242.25 mm**, for about 222 mm between the uprights. Once the front panel was adjusted to it, with 5.5 mm wide slotted holes for the M5 screws, the 220 mm tray fits with a little over a millimeter of clearance on each side.

## Test jigs to place the holes

A Mini-ITX board is held by four holes, in a 157.48 × 154.94 mm rectangle. On paper, that is simple. In practice, those holes have to be in the right place relative to the front panel, so that the I/O shield lands exactly in its cutout. And the position of the holes relative to the ports is easy to get backwards.

Rather than reprinting the whole mount for each attempt, I printed **test jigs**: a 1.5 mm thick frame, four bosses with pins that go into the board's holes, and a wall with the I/O cutout. Each one prints in about half an hour, flat and without supports. The test is quick: the four pins go into the holes, and the I/O shield drops into the window without rubbing.

It took six of them:

- **v1**: the holes are mirrored. The hole closest to the I/O edge is on the wrong side.
- **v2 and v3**: the holes are too close to the front panel. According to the ATX specification, the holes on the I/O side are **12.27 mm** from the inner face of the rear panel: the board sits back and it is its ports that stick out.
- **v4**: the pins drop into the holes. The board placement is right.
- **v5**: the board moves up 2 mm (6.5 mm bosses), so does the front panel window, and its top bar goes away so it prints without supports.
- **v6**: one last 2 mm shift of the window. Approved.

The final model reuses the holes of the v6 jig, moves the board 2 mm back behind the front panel and pushes it as far as possible to one side. That frees about 35 mm on the other side, in line with the PCIe slot: that is the modular bay. The four bosses take **M3 × 6 threaded inserts**, heat-set.

The v5 version, printed in black before the last adjustments, was used to test-fit the real board in the mount.

![v5 version of the mount printed in black, with the Mini-ITX motherboard test-fitted on its bosses](black-prototype-motherboard.jpg)

![Front piece of the mount printed in blue PLA, with its 2U front panel and ventilation slots](front-piece-printed.jpg) ![Front piece of the mount seen from the side, with the four bosses and their threaded inserts](front-piece-inserts.jpg)

## A modular bay: PCIe card or hard drives

The 35 mm freed next to the board are not reserved for a single use. Under this bay, the tray has **threaded inserts** that serve as mounting points. Depending on the need, it takes:

- a **low profile PCIe card**, single or dual slot, held by its bracket in the front panel;
- a **hard drive cage**, screwed onto those same inserts;
- or **nothing at all**, if the node needs neither.

<!-- TO COMPLETE: no CAD yet for the drive cage; drive format (2.5 or 3.5 inch) and count to specify once it is designed. -->
<!-- TO CHECK: specify the number and size of the modular bay inserts (M3?). -->

### The low profile PCIe card case

In 2U, a standard graphics card is out of the question: it would need at least 111 mm of height, out of 88.9 mm in total. A **low profile** card (69 mm tall at most) fits, provided its window and the fastening of its bracket are placed exactly in the front panel.

My first dimensions came from a model found online, and they were wrong. I redid them by importing reference 3D models into SolidCraft, a [low profile PCIe card with its bracket](https://grabcad.com/library/generic-pci-express-cards-1) and a [Mini-ITX motherboard](https://grabcad.com/library/mini-itx-motherboard-3), then comparing them with the microATX 1.2 specification. Two pitfalls along the way:

- On a **low profile** bracket, the screw notch is on the side opposite the card, the reverse of a full-height bracket.
- The motherboard floats by about half a millimeter on its M3 screws: every margin around the bracket is at least 1 mm.

The front panel now has two windows, for a single or dual slot low profile card. The brackets screw into M3 × 3 inserts, with **M3 × 4** button head screws: a 5 mm screw would hit the bottom of the hole.

## Power: picoPSU and a 12 V power supply

To power the node, I first thought of an **SFX** power supply, as in small PC cases. But the board ends 188 mm from the front panel, which leaves only 102 mm to the back of the rack. The body of an SFX unit (100 mm) would barely fit, its modular sockets would not: whatever the orientation, the whole thing stuck out. With the SFX unit, the assembly drawn in SolidCraft was 318 mm long, for 290 mm available.

So I kept the original idea: a **DC-ATX** module (picoPSU style), which plugs straight into the board's 24-pin socket, and a **12 V 150 W** switching power supply in the Mean Well LRS-150-12 format (159 × 97 × 30 mm). It lies flat, crosswise, right behind the board. There are 2 mm left between the two, and 3 mm before the 290 mm limit.

![picoPSU-style DC-ATX module with its SATA and Molex power cables](dc-atx-module.jpg)

The mount comes in **two pieces**: the front piece holds the front panel and the board, the rear piece holds the power supply and screws on behind it, into inserts. The power supply straddles the joint, which stiffens the whole thing. For a future node with a low profile graphics card, only the rear piece will change, to take a more powerful power supply.

![Front and rear pieces of the mount side by side, the 12 V power supply sitting in the rear piece](front-rear-pieces.jpg) ![Rear piece with the 12 V power supply, in front of the front piece of the mount](rear-piece-psu.jpg)

The DC-ATX module expects 12 V on a 6-pin PCIe plug. I cut that plug off and screwed the wires straight onto the power supply's terminal block: three wires on +V, three on −V. On the mains side, a power cord cut to length, earth included.

My power supply is a **clone** of the LRS-150-12, bought knowingly and to be replaced with a genuine Mean Well. If you do the same: connect the earth, measure the 12 V with no load before connecting the board, and cover the 230 V terminal block.

## The power button

A PC needs a button to start. The front panel takes a **12 mm metal momentary button with an LED ring**, top left, above the ports. Its wires go to the motherboard's front panel header: the switch on Power Switch, the ring on Power LED. In the BIOS, the restore-on-AC-power-loss option also lets the node start again on its own after a power cut.

![12 mm metal button with LED ring lying on the cutting mat](power-button.jpg) ![Button taken apart with its nuts and the wires prepared for the front panel header](power-button-wiring.jpg)

![Power button mounted at the top left of the front panel, above the I/O cutout](power-button-front-panel.jpg)

## Assembly

The board screws onto its four inserts, the I/O shield in the front panel cutout. Then come the DC-ATX module on the 24-pin socket, the power supply in the rear piece and the mains cable. The slots in the front panel let air in, which flows over the board then the power supply towards the back of the rack, where the fans are.

![Motherboard screwed into the mount, with the Wraith Stealth cooler, the RAM and the button wires](assembly-cooler-wiring.jpg) ![Complete mount seen from above, the motherboard at the front and the 12 V power supply behind](assembly-psu-motherboard.jpg)

![Assembled node seen from the front three-quarter, the I/O shield in the front panel](assembly-front-panel.jpg) ![Assembled node seen from the back, with the power supply and the mains cable](assembly-power-cable.jpg)

![Assembled Mini-ITX node on the workbench, front view with the power button and the ventilation slots](node-assembled.jpg)

## The result

The node takes its place in the rack, right above the Mac mini, and screws onto the uprights with M5 screws into the T-nuts. All the ports are at the front, and so is the button, and a single mains cable runs to the rack's power strip.

![Front of the rack with the 2U Mini-ITX node installed above the Mac mini](rack-front-mini-itx.jpg)

Only one small annoyance: the ports sit about 17 mm back behind the front panel, and unlatching an RJ45 plug sometimes takes a small screwdriver.

The renders below show the complete assembly in SolidCraft: the two-piece mount, a Mini-ITX motherboard, the power supply at the back and a low profile PCIe card in the modular bay. The motherboard and the PCIe card are generic 3D models, used to check the dimensions: it is not exactly my B450.

![CAD render of the 2U Mini-ITX mount in SolidCraft, with the motherboard, the 12 V power supply and a low profile PCIe card](main.jpg) ![CAD render of the mount seen from the front, the low profile PCIe card in the modular bay next to the I/O shield](cad-render-pcie.jpg)

## Project steps

1. [Building the rack](/post/rack-10inch/).
2. [Part 2: a 3D printed Mac mini mount](/post/rack-10inch-mac-mini/).
3. **A 2U Mini-ITX mount**: this post. The first node of the k3s cluster, with its built-in power supply.

Next: install the system and k3s on this first node, then pick the next two.
