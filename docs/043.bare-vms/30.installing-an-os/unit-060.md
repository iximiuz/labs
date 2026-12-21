---
title: Anything else - network boot

name: netboot
kind: unit
---

An OS that is not in the image catalog can often still be installed.
The **netboot.xyz** image (the **Network boot** family) boots the installers and live systems of dozens of distros straight off the network.

The video below installs [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) this way,
then creates an LXC container in it and opens the Proxmox web UI through an exposed HTTPS port:

::step-video
---
kind: playground
src: __static__/bare-vm-netboot-proxmox.mp4
poster: __static__/bare-vm-netboot-proxmox.webp
steps:
- at: 0
  title: "Create a VM with netboot.xyz"
- at: 31.4
  title: "Set console=ttyS0"
- at: 49.9
  title: "Pick Proxmox VE"
- at: 64.5
  title: "Download the installer"
  speed: 30
- at: 70.6
  title: "Go through the installer"
- at: 113.8
  title: "Install and reboot"
  speed: 16
- at: 124.9
  title: "Boot from the disk"
- at: 135.5
  title: "Download a container template"
- at: 154.7
  title: "Create an LXC container"
- at: 175
  title: "Expose port 8006"
- at: 193
  title: "The Proxmox web UI"
---
::

The steps:

1. **Create a VM with the `netboot-xyz` image.** Network installers are usually loaded into memory in full, so be generous with RAM - Proxmox VE, for instance, needs 8 GiB (and a 40 GiB disk).
2. **Tell netboot.xyz about the serial console** - before picking anything else, go to **Utilities → Kernel cmdline params**, enter `console=ttyS0`, and press `Esc` to get back to the main menu. The setting is applied to whatever is booted next.
3. **Pick the system** under **Linux Network Installs** (or **Live CDs**) - a text-mode installer where there is a choice.
4. **Install as usual** - to `/dev/vda`, with the network settings from DHCP.

::remark-box
---
kind: warning
---
Not every netboot.xyz entry works on a serial-only machine. Some installers don't pass the extra kernel parameters on (their console stays silent),
and some live systems are too large to fit in the VM's memory. If the console prints nothing for a few minutes, **Reset** the VM and try another entry or version.
::

Other ways to get a system that is not in the catalog:

- **Bootstrap it from a live system.** Boot the Arch or Alpine image, partition the disk by hand, and install the target system with its own bootstrap tool (`debootstrap`, `pacstrap`, a stage3 tarball, and so on).
- **Write a disk image.** Boot any live system, download a raw disk image of the target OS, and `dd` it to `/dev/vda`.
- **Boot it off your own boot server.** A VM with no image attached boots over PXE. See [Network Boot with PXE and iPXE](/docs/bare-vms/network-boot) for the setup.

In all of these cases, remember to enable the serial console (`console=ttyS0`) in the boot loader configuration of the new system.
