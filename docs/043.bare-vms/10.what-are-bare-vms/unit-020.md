---
title: Key use cases

name: use-cases
kind: unit
---

## Linux certification practice

The system administration exams - LFCS, RHCSA, LPIC, and the like - expect you to be comfortable with the parts of a Linux system that a managed VM hides.
On a bare VM, they are all there to practice on:

- **Installation** - run the stock installer of the exam's distro (Rocky or AlmaLinux for RHCSA, Ubuntu or Debian for LFCS) and make every choice yourself.
- **Boot process** - edit GRUB entries and kernel parameters, switch systemd targets, reset a forgotten root password, repair a system that no longer boots.
- **Storage** - partition disks, build LVM volumes and software RAID, grow filesystems, fix a broken `/etc/fstab`. [Extra blank disks](/docs/bare-vms/managing-bare-vms#drives) can be attached at any time.
- **Kernel and modules** - install another kernel, build a custom one, tune module loading and `sysctl` settings, switch SELinux or AppArmor modes.
- **Recovery** - break things on purpose, then [boot the installer image again](/docs/bare-vms/managing-bare-vms#reboot-into-installer) in its rescue mode and repair the system.

::remark-box
---
kind: tip
---
The machine is disposable, so mistakes are cheap. Take a [clone](/docs/bare-vms/managing-bare-vms#clone-and-delete) before a risky exercise, and you can start over from it in a minute.
::

## Trying out operating systems

The image catalog has installers for Debian, Ubuntu, Fedora, Rocky Linux, AlmaLinux, CentOS Stream, openSUSE, Arch, and Alpine,
as well as for FreeBSD and OpenBSD.
With [netboot.xyz](/docs/bare-vms/installing-an-os#netboot), you can also boot the installers of the distros that are not in the catalog.

## Immutable and API-driven systems

Talos Linux, Fedora CoreOS, Flatcar Container Linux, openSUSE MicroOS, and Kairos are installed and configured in their own ways:
with machine configs, Ignition files, or cloud-configs. A bare VM lets you go through the real bare-metal provisioning flow of these systems
[without leaving the browser](/docs/bare-vms/installing-an-os#talos).

## Building a system from scratch

With a blank disk and a live system to boot from, you can do an Arch-style manual install, assemble a custom distro, or test your own installer and provisioning scripts,
including [unattended installs](/docs/bare-vms/unattended-installation) with preseed, Kickstart, or autoinstall.

## A long-lived machine of your own

Unlike a regular playground, a bare VM doesn't start afresh every time. Stop it when you're done, and it starts later with its disks as you left them.
It can also become a [machine of a custom playground](/docs/bare-vms/bare-vms-in-playgrounds) - for instance, a database server that you installed and tuned by hand, sitting next to a few regular machines.
