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

On paper, it's an hour's work. In practice, every step broke something. Here are the four problems I ran into, how I solved them, and the small end-of-evening reward. If you are building a headless server with a processor that has no integrated graphics, you might save your evening.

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

## Ending the evening in blue

What got me out of this evening was the method more than any trick. Without a screen, I could only see one symptom: the node doesn't show up on the network. So I moved forward one hypothesis at a time, changing a single thing between two attempts: with or without a graphics card, plugged into the router or in the rack, old or new network configuration. Each attempt ruled out one cause. And every time a machine doesn't answer, the first question to ask is still the dumbest one: did it really boot?

Once node-0 was reachable over SSH in the rack, I had earned a small reward. The motherboard has RGB LEDs, and the mount is blue: the board had to be blue too. The challenge is that there is no graphics card anymore, so no access to the BIOS or to a graphical tool. Everything happens over SSH, with **OpenRGB** on the command line.

```bash
sudo apt install openrgb
sudo modprobe i2c-dev
sudo modprobe i2c-piix4
```

On AMD boards, the RGB controller sits on the SMBus, which the kernel reserves for ACPI. You have to ask it to be less strict, by adding `acpi_enforce_resources=lax` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, then `sudo update-grub` and a reboot. After that, OpenRGB finds the controller:

```bash
sudo openrgb --list-devices
# 0: B450 I AORUS PRO WIFI-CF
#   Type: Motherboard
#   Location: /dev/i2c-0, address 0x68  (RGB Fusion 2 SMBus)
```

The "Connection attempt failed" message shown at startup is harmless: OpenRGB first tries to reach an SDK server, then falls back to local detection. Another surprise: this board has no "static" mode. A fixed color goes through the **Direct** mode:

```bash
sudo openrgb -d 0 -m direct -c 0000FF
```

And the board lights up in blue. To make it stick after a reboot, the modules are loaded at boot by `/etc/modules-load.d/openrgb.conf`:

```
i2c-dev
i2c-piix4
```

And a small systemd service, `/etc/systemd/system/leds-bleues.service`, applies the color again at every boot:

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

<!-- TO COMPLETE: confirm that the service works after a reboot. -->

![10-inch rack in the dark, the Mini-ITX node's motherboard lit in blue below the Mac mini and the switch](rack-blue-leds.jpg)

It's a perfectly useless detail for a server, and it was probably my favorite moment of the evening. After hours staring at a terminal waiting for a node that wouldn't answer, seeing the board light up in blue at the bottom of the rack, just by typing a command, is proof that everything finally works. While I was at it, I even installed **k3s** (v1.37.3, with `--cluster-init`): node-0 is `Ready`. The cluster has its first node.

## Project steps

1. [Building the rack](/post/rack-10inch/).
2. [Part 2: a 3D printed Mac mini mount](/post/rack-10inch-mac-mini/).
3. [Part 3: a 3D printed 2U Mini-ITX mount](/post/rack-10inch-mini-itx/).
4. **An evening of struggle to run my node without a screen**: this post.

Next up: choose and build the next two nodes, for a highly available control plane.
