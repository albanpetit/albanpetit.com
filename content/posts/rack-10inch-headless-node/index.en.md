---
title: "Mini Rack, part 4: an evening of struggle to run my node without a screen"
slug: rack-10inch-headless-node
lang: en
date: 2026-12-08
description: "A BIOS that won't boot without a GPU, a network card that changes its name, GRUB waiting for a key: the traps of a headless Ubuntu server, and how to fix them."
tags:
  - Homelab
  - Linux
  - Ubuntu
  - Networking
project: Mini Rack
---

The story of an evening spent getting a PC to boot without a graphics card or a screen: a BIOS that refuses to boot, a network card that changes its name, a GRUB waiting for a key, and a cable problem that wasn't one.

In [part 3](/post/rack-10inch-mini-itx/), the first node of my future k3s cluster found its place in the rack, in its 3D printed 2U mount. All that was left was "just" installing the system. The plan fit in one sentence: install Ubuntu on the desk with a borrowed graphics card, enable SSH, remove the graphics card and screw the node into the rack.

On paper, it's an hour's work. In practice, every step broke something. Here are the four problems I ran into, and how I solved them. If you are building a headless server with a processor that has no integrated graphics, you might save your evening.

| | |
|---|---|
| **Machine** | node-0: Gigabyte B450 I Aorus Pro WiFi, Ryzen 5 5600 (no iGPU), 16 GB DDR4, Netac NV3000 NVMe |
| **System** | Ubuntu Server, without LVM |
| **Network** | netplan (systemd-networkd backend), Intel I211 card |
| **Goal** | Boot without a screen, without a GPU, and be reachable over SSH |
| **Time** | One evening (and a bit more) |

## The starting point

The Ryzen 5 5600 has no integrated graphics. For the installation, the node was therefore set up on the desk with an old Radeon R9 380 and a regular ATX power supply. I installed **Ubuntu Server** rather than Debian, which I had originally planned, out of habit, without LVM: a 237 GB `/` partition and a 1 GB EFI partition. The machine is called **node-0**; the next ones will be node-1 and node-2.

A detail that will matter later: I installed it **with no network plugged in**.

## Problem 1: without a graphics card, nothing boots

First attempt: SSH works, I shut down, remove the graphics card, power back on. The fan spins, the button LED lights up… and the node never shows up on the network. I put the graphics card back: everything works again.

The motherboard simply wasn't completing its POST without a graphics card: no beep, no error code, it just didn't boot. It was still on **BIOS F63b**, a 2022 version, which seems to require a video output to boot with a processor that has no iGPU.

The fix: **update the BIOS to F67d**, the most recent version Gigabyte offered for this board at the time of the update. I flashed it with **Q-Flash**, from a USB stick, with the graphics card still in place. On the next boot, the board shows the well-known message:

> New CPU installed, fTPM/PSP NV corrupted

Answer **Y** to reset the fTPM. Without BitLocker or TPM-bound encryption, there is nothing to lose. The update also resets the BIOS settings: you have to go back over the ones that matter for a server, such as the fTPM, automatic power on after AC loss and the RAM's XMP profile. Since then, node-0 boots without a graphics card.

**Takeaway**: on an AM4 board with a Ryzen that has no iGPU, update the BIOS *before* removing the graphics card, while you still have a screen.

## Problem 2: the network card changes its name

Second surprise: with the graphics card removed, the node boots, but doesn't get an IP address.

The reason lies in Linux's **"predictable" interface names**. The name `enp9s0` means "Ethernet, PCI bus 9, slot 0". That bus number depends on the devices present: removing the graphics card shifts the numbering, and the Intel I211 network card changes its name. The network configuration, written for `enp9s0`, no longer matches anything. What name did it take without the graphics card? No way to know: without a graphics card, there is no screen to read it on.

The clean fix with netplan: stop referring to the interface by its name, use its **MAC address** instead, and give it a fixed name. I set the old files in `/etc/netplan/` aside, then wrote `/etc/netplan/50-lan.yaml`:

```yaml
network:
  version: 2
  ethernets:
    lan0:
      match:
        macaddress: "aa:bb:cc:dd:ee:ff"   # your card's MAC address
      set-name: lan0
      dhcp4: true
      dhcp6: true
```

The MAC address is shown by `ip link`. No need to set `renderer: networkd`: it is the default backend on Ubuntu Server. Apply with:

```bash
sudo netplan try    # rolls back on its own if you lose access
sudo netplan apply
```

With or without a graphics card, the interface is now called `lan0`.

## The ifupdown detour

Before getting there, I lost some time with **ifupdown**, the old `/etc/network/interfaces` system, installed by hand because I thought it managed the network. On Ubuntu Server, that hasn't been the case for a long time: **netplan** generates the configuration, and **systemd-networkd** applies it. Having both at once only adds confusion.

To find out what manages the network on a machine:

```bash
ls /etc/netplan/
networkctl status
```

If `networkctl` lists your interfaces as "configured", it's networkd, and netplan is what you need to edit. ifupdown can go: `sudo apt purge ifupdown`.

## Problem 3: GRUB waits for a key

During these tests, I shut the node down the hard way several times, with the power button. And on the next boot, still nothing on the network.

Ubuntu has a mechanism called **recordfail**: if the previous boot didn't finish properly, GRUB shows its menu and **waits forever** for someone to pick an entry. With a screen, that's handy. Without one, the machine stays stuck forever on a menu nobody can see.

The fix: set a timeout for that case, in `/etc/default/grub`:

```bash
GRUB_RECORDFAIL_TIMEOUT=0
```

Then:

```bash
sudo update-grub
```

With `0`, GRUB boots immediately, even after a hard shutdown. A value of a few seconds leaves time to step in if you ever plug in a screen. It's a setting to apply on **every headless Ubuntu server**, before you even need it.

## Problem 4: it works on the router, not in the rack

At this point, node-0 got the address 192.168.1.24 and answered over SSH… as long as it was plugged **straight into the ISP router**, on the desk. Once screwed into the rack, with the rack's cabling, nothing: no network link.

I first suspected the cable, the rack switch port or a failing speed negotiation, and got out the usual tools:

```bash
ip link show lan0           # NO-CARRIER = no physical link
sudo ethtool lan0           # negotiated speed, "Link detected"
```

The network had nothing to do with it. On the desk, the graphics card was still in place; in the rack, there is none. And without a graphics card, on the old BIOS, the node didn't boot at all: it was problem 1 in disguise. A machine that doesn't boot brings up no network link, and from the outside, that looks exactly like a faulty cable. Once the BIOS was updated, this problem went away with the rest.

## What I take away

- **Update the BIOS first**, while you still have a graphics card and a screen.
- **Refer to the network card by its MAC address** in netplan, with `set-name`, so you no longer depend on PCI numbering.
- **Don't mix ifupdown and netplan**: on Ubuntu Server, it's netplan.
- **`GRUB_RECORDFAIL_TIMEOUT`** on every headless server.
- **Check that the machine boots before blaming the network**: without a screen, a node that doesn't boot looks like a faulty cable.

None of these problems was hard once identified. What costs the evening is that they hide behind one another: without a screen, a machine stuck in the BIOS, a misnamed interface or an invisible GRUB menu all give exactly the same symptom, a node that doesn't show up on the network.

## Project steps

1. [Building the rack](/post/rack-10inch/).
2. [Part 2: a 3D printed Mac mini mount](/post/rack-10inch-mac-mini/).
3. [Part 3: a 3D printed 2U Mini-ITX mount](/post/rack-10inch-mini-itx/).
4. **An evening of struggle to run my node without a screen**: this post.

Next up: install k3s on node-0.
