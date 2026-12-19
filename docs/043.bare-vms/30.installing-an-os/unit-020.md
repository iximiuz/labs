---
title: Ubuntu, Debian, and the Red Hat family

name: ubuntu
kind: unit
---

The classic server distros all follow the same pattern: start the installer from the boot menu, answer its questions in the Console tab, reboot into the installed system.
The [Getting Started](/docs/bare-vms/getting-started) video shows the complete Ubuntu Server installation, and the notes below cover what's different from distro to distro.

## Ubuntu Server

1. Click **Start installer** while the GRUB menu is on the screen (it's there for 30 seconds).
   By hand: press `e`, add `console=ttyS0` to the end of the line starting with `linux` (after the `---`), and press `Ctrl+X`.
2. The installer (Subiquity) asks how to draw its UI on a serial line - pick **Continue in rich mode**.
3. Go through the screens: language, keyboard, network (DHCP, nothing to change), mirror, storage layout (use the entire `/dev/vda` disk or lay it out manually - a good moment to practice LVM), your user and hostname.
4. On the SSH screen, tick **Install OpenSSH server**.
5. When the installation is complete, pick **Reboot Now**. The VM boots from its disk, and the login prompt appears on the console.

Ubuntu doesn't set a root password, so log in as the user you've created, and [authorize the SSH key](/docs/bare-vms/getting-started#access) for that user.

## Debian

1. Click **Start installer** while the boot menu is on the screen.
   By hand: highlight **Install**, press `e`, add `console=ttyS0` to the end of the line starting with `linux`, and press `Ctrl+X`.
2. Follow the text-mode installer. In the software selection step, keep **SSH server** ticked (and untick the desktop environment - there is no screen to show it on).
3. Let the installer put GRUB on the disk and reboot.

Debian is also the easiest one to install unattended - see the [preseed example](/docs/bare-vms/getting-started#cli) in the `labctl` walkthrough.

## Fedora, Rocky Linux, AlmaLinux, and CentOS Stream

1. Click **Start installer** while the boot menu is on the screen (it's there for a minute).
   By hand: highlight **Install**, press `e`, add `inst.text console=ttyS0` to the end of the line starting with `linux`, and press `Ctrl+X`.
2. The installer (Anaconda) starts in its text mode: a numbered menu where every item marked with `[!]` needs your attention.
   Usually, these are the installation destination (the `vda` disk), the root password, and the user. Type the item's number to configure it, `c` to continue, and `b` to begin the installation.
3. Press `Enter` when the installation is complete to reboot into the new system.

These are network installers, so the packages are downloaded during the installation - give it a few minutes.

::remark-box
---
kind: info
---
💡 Preparing for RHCSA? Rocky Linux and AlmaLinux are RHEL-compatible distros, so everything you practice on them - from Kickstart to resetting the root password from the GRUB menu - applies to the exam.
::

## Alpine, Arch, and openSUSE

- **Alpine Linux** boots straight to a login prompt on the console: log in as `root` (no password) and run `setup-alpine`. Keep `chrony` as the NTP client, and pick `vda` as the disk and `sys` as its mode.
- **Arch Linux** has a 15-second boot menu - click **Start installer**, then log in as `root` (no password) and proceed with the usual manual installation (or `archinstall`).
- **openSUSE Tumbleweed** runs its YaST installer in text mode after **Start installer**. **openSUSE Leap 16** uses the new Agama installer, which has no text mode: log in as `root` with the password printed above the login prompt, and drive it with the `agama` command (`agama config`, `agama install`).

::remark-box
---
kind: warning
---
⚠️ If the freshly installed system boots but prints nothing in the console, its boot loader wasn't configured for the serial line.
Reboot the VM, press `e` at the GRUB menu, add `console=ttyS0` to the kernel command line, and then make the change permanent in `/etc/default/grub`.
Most installers started with `console=ttyS0` carry the setting over to the installed system on their own.
::
