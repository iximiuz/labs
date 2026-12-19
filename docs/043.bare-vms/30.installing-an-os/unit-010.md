---
title: Installer basics

name: basics
kind: unit
---

A bare VM is created with one of two kinds of images:

- **Boot image** - an installer or a live system, attached next to a blank system disk. The VM boots from the image, you install the OS to the disk (`/dev/vda`), and from then on the VM boots from the disk. This is how most systems are installed.
- **System image** - a ready-to-boot disk image of an OS that comes with no installer (e.g., Flatcar Container Linux). The image becomes the VM's system disk, grown to the size you asked for.

The images currently on offer (run `labctl vm images` for the up-to-date list):

| Family | Images |
|---|---|
| Debian | Debian 13, 12, and testing (netinst) |
| Ubuntu | Ubuntu Server 26.10, 26.04 LTS, 24.04 LTS, 22.04 LTS |
| Red Hat family | Fedora Server 45, Rocky Linux 10 and 9, AlmaLinux 10 and 9, CentOS Stream 10 and 9 |
| Alpine | Alpine Linux 3.25 |
| openSUSE | Leap 16.1, Tumbleweed |
| Arch | Arch Linux |
| BSD | FreeBSD 15.1, OpenBSD 8.0 |
| Network boot | netboot.xyz |
| Container OS | Talos Linux 1.14, Fedora CoreOS 45, openSUSE MicroOS, Kairos 4.9, Flatcar Container Linux |

## Getting the installer onto the serial console

A bare VM has no screen, and most installers assume there is one - so the first thing to do after the VM starts is to switch the installer to the serial console.
The installation guide on the VM page tells how to do this for the picked image, and offers a shortcut:

- **Start installer** (in the UI) or `labctl playground machine start-installer <run-id> vm-01` (in the CLI) types the right commands at the boot loader's command line for you.
  Expand **What the button does** in the guide to see the exact commands.
- **By hand**, it usually boils down to pressing `e` at the boot menu, adding `console=ttyS0` to the end of the kernel command line, and pressing `Ctrl+X` to boot.

Boot menus don't wait forever (some are gone in 5 seconds), so if you've missed the moment, click **Reboot & start installer** (or pass `--reboot` to the CLI command) to get back to the menu.

## What installers need to know

- **Disk** - install to the first virtio disk: `/dev/vda` on Linux, `vtbd0` on FreeBSD, `sd0` on OpenBSD. The installer image itself may show up as another disk - leave that one alone.
- **Network** - DHCP. The VM has internet access, so network installers can download packages from the distro's mirrors.
- **SSH server** - install it if the installer offers one; you'll need it for [terminal tabs and `labctl ssh`](/docs/bare-vms/getting-started#access).
- **Console** - text mode. When an installer asks for the terminal type, `xterm` (or `vt100`) is a safe choice.
- **Clock** - the VM has no hardware clock, so keep the NTP client enabled.

The rest of this lesson walks through the installation of a few systems that are different enough from each other to be worth a closer look.
