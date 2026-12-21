---
title: "Network boot methods: PXE, iPXE, and UEFI HTTP boot"

name: overview
kind: unit
---

A bare VM can boot off the network, with no boot image attached.
Its firmware learns the location of a boot program from a DHCP server, downloads the program, and runs it.

There are three common ways to do it:

| | PXE | iPXE | UEFI HTTP boot |
|---|---|---|---|
| What it is | A network boot client built into the firmware | An open-source boot program with a network stack and a scripting language of its own | A newer network boot client built into the firmware |
| How it finds what to boot | DHCP: the answer names a TFTP server and a file | DHCP, or a script that names the files | DHCP: the answer has a URL |
| How it downloads the files | TFTP | HTTP, HTTPS, TFTP, and more | HTTP or HTTPS |
| Where it comes from | The firmware | Usually loaded by the firmware over PXE | The firmware |

**PXE** (Preboot eXecution Environment) is the oldest of the three. The firmware sends a DHCP request that identifies it as a PXE client,
gets the address of a TFTP server and the name of a boot file in the answer, downloads the file, and starts it.
The boot file is usually a boot loader (GRUB, for instance), and it downloads its configuration, a kernel, and an initrd from the same TFTP server.
TFTP is slow, and the behavior of the PXE client can't be changed.

The **iPXE** boot program has neither limitation. The firmware can load it over PXE like any other boot file.
Once it runs, iPXE downloads files over HTTP, and it is controlled by scripts: a script can set kernel arguments, pick files by the machine's MAC address, or show a menu.
The firmware's PXE client is only used to get iPXE into memory.

**UEFI HTTP boot** puts the HTTP download into the firmware itself: the DHCP answer has a URL instead of a TFTP server and a file name.
It needs no TFTP server and no intermediate boot program.

## What a bare VM supports

| | Supported |
|---|---|
| PXE over IPv4 | Yes |
| iPXE | Yes: loaded over PXE, or booted from the [netboot.xyz](/docs/bare-vms/installing-an-os#netboot) image, which is a build of iPXE |
| UEFI HTTP boot | No: the firmware of a bare VM has no HTTP boot client |
| PXE over IPv6 | No |
| Secure Boot | No |

The firmware of a bare VM tries its boot options in a fixed order:

1. The drives (the system disk and the attached boot images).
2. PXE over IPv4.
3. The built-in EFI shell.

So a VM boots off the network when none of its drives is bootable. This is the case for a VM with a blank disk and no boot image attached.
An installed VM can be sent to the network once with `efibootmgr` (see [the iPXE unit](/docs/bare-vms/network-boot#ipxe)).

## How it differs from the unattended installation

The [previous lesson](/docs/bare-vms/unattended-installation) started the installer from a boot image attached to the VM. A network boot changes where the installer comes from and what starts it:

| | Unattended installation | Network boot |
|---|---|---|
| The installer comes from | A boot image attached to the VM | A server on the network |
| The installation is started by | The `start-installer` command, which types the boot commands at the image's boot menu | A reset of the VM: the firmware finds the boot server on its own |
| The kernel arguments are set | In the `--kernel-args` flag of the command | In the boot loader's configuration (or the iPXE script) on the server |
| The answer file | Downloaded by the installer over HTTP | The same |
| A helper machine | Optional: a public URL works too | Required: DHCP and TFTP work only within the VM's network |

The examples of this lesson boot the Debian and the Rocky Linux installers with the answer files of the previous lesson, so the result is the same installed system.

::remark-box
---
kind: info
---
A network boot needs a helper machine on the VM's network, so it takes a playground with a bare VM in it. This requires a [paid plan](/pricing).
::

## Proxy DHCP

In a typical setup, the DHCP server that gives a machine its address also tells it what to boot.
In a playground, the DHCP server belongs to the platform: it gives every machine its address, and it can't be configured.

PXE supports **proxy DHCP** for this case. A second DHCP server on the network answers only PXE clients, and its answers have only the boot information and no address.
The firmware combines the two answers: the address from the platform's server and the boot file from the proxy.
The `dnsmasq` server can work as a proxy DHCP server and a TFTP server at the same time, and this is what the helper machine of this lesson runs.
