---
title: "iPXE: boot the Rocky Linux installer over HTTP"

name: ipxe
kind: unit
---

This unit extends the [PXE setup](/docs/bare-vms/network-boot#pxe) with iPXE. The firmware still starts with PXE, but the only file it downloads over TFTP is iPXE itself.
Then iPXE gets a script, a kernel, and an initrd over HTTP:

```text
firmware (PXE) → DHCP → TFTP: ipxe.efi → DHCP → HTTP: script → HTTP: kernel and initrd → Rocky Linux installer
```

The example boots the Rocky Linux installer with the [Kickstart file](/docs/bare-vms/unattended-installation#kickstart) of the previous lesson, on the `ipxe-01` VM of the same playground.

## Set up the boot server

Run the commands of this section on the helper machine.

**1. Get iPXE** and put its UEFI build into the TFTP directory:

```sh
sudo apt-get install -y ipxe
sudo cp /usr/lib/ipxe/ipxe.efi /srv/tftp/
```

**2. Change the dnsmasq configuration.** The firmware and iPXE both send DHCP requests, and they have to get different answers:
the firmware gets `ipxe.efi`, and iPXE gets the URL of its script. If iPXE got `ipxe.efi` again, it would load itself in a loop.
The requests of iPXE carry the `iPXE` user class, and dnsmasq can tell the two clients apart by it:

```ini [/etc/dnsmasq.d/pxe.conf]
# No DNS server - only DHCP (proxy mode) and TFTP
port=0
interface=eth0

# Proxy DHCP: leave the addresses to the network's own DHCP server,
# and only add the boot information to its answers
dhcp-range=172.16.0.0,proxy

# iPXE sets the iPXE user class in its DHCP requests
dhcp-userclass=set:ipxe,iPXE

# The firmware gets iPXE (over TFTP), and iPXE gets its script (over HTTP)
pxe-service=tag:!ipxe,x86-64_EFI,"iPXE",ipxe.efi
pxe-service=tag:ipxe,x86-64_EFI,"iPXE script",http://172.16.0.2/boot.ipxe

# The built-in TFTP server
enable-tftp
tftp-root=/srv/tftp

log-dhcp
```

```sh
sudo systemctl restart dnsmasq
```

**3. Download the kernel and the initrd** of the Rocky Linux installer into the directory of the web server:

```sh
mkdir -p ~/www/rocky && cd ~/www/rocky
MIRROR=https://download.rockylinux.org/pub/rocky/10/BaseOS/x86_64/os
curl -fsSLO $MIRROR/images/pxeboot/vmlinuz
curl -fsSLO $MIRROR/images/pxeboot/initrd.img
```

**4. Write the iPXE script:**

```text [~/www/boot.ipxe]
#!ipxe

set helper http://172.16.0.2
set mirror https://download.rockylinux.org/pub/rocky/10/BaseOS/x86_64/os

echo Booting the Rocky Linux installer from ${helper}
kernel ${helper}/rocky/vmlinuz initrd=initrd.img inst.stage2=${mirror} inst.ks=${helper}/ks.cfg inst.text console=ttyS0
initrd ${helper}/rocky/initrd.img
boot
```

The kernel arguments do the following:

- The `initrd=initrd.img` argument tells the kernel which of the downloaded files is its initrd. A UEFI kernel started by iPXE needs it.
- The `inst.stage2=...` argument sets the location of the installer's main part. The kernel and the initrd only start the installer, and the rest of it is downloaded from the mirror.
- The `inst.ks=...` argument sets the location of the Kickstart file.
- The `inst.text console=ttyS0` arguments put the installer on the serial console, in text mode.

**5. Put the Kickstart file** of the previous lesson into `~/www/ks.cfg`, with the SSH key of this VM in it (`labctl playground machine ssh-key $PLAY ipxe-01`).
If the web server of the PXE unit is not running yet, start it:

```sh
cd ~/www && (sudo nohup python3 -m http.server 80 > /tmp/http.log 2>&1 &)
```

## Boot the VM

Reset the VM (from your machine) and open its console:

```sh
labctl playground machine reset $PLAY ipxe-01
labctl console $PLAY --machine ipxe-01
```

The firmware downloads iPXE, and iPXE takes over:

```text
>>Start PXE over IPv4.
  Station IP address is 172.16.0.4

  Server IP address is 172.16.0.2
  NBP filename is ipxe.efi
  NBP filesize is 1043968 Bytes
 Downloading NBP file...

  NBP file downloaded successfully.
iPXE initialising devices...ok

iPXE 1.21.1+git-20220113.fbbdc3926-0ubuntu2 -- Open Source Network Boot Firmware -- https://ipxe.org
Features: DNS HTTP HTTPS iSCSI NFS TFTP VLAN SRP AoE EFI Menu

Press Ctrl-B for the iPXE command line...
Configuring (net0 06:00:ac:10:00:04)...... ok
net0: 172.16.0.4/255.255.255.0 gw 172.16.0.1
Next server: 172.16.0.2
Filename: http://172.16.0.2/boot.ipxe
http://172.16.0.2/boot.ipxe... ok
boot.ipxe : 324 bytes [script]
Booting the Rocky Linux installer from http://172.16.0.2
http://172.16.0.2/rocky/vmlinuz... ok
http://172.16.0.2/rocky/initrd.img... ok
```

The log of dnsmasq has both DHCP exchanges. The first one has no `ipxe` tag, and the second one has it:

```text
dnsmasq-dhcp: tags: eth0
dnsmasq-dhcp: bootfile name: ipxe.efi
dnsmasq-tftp: sent /srv/tftp/ipxe.efi to 172.16.0.4
dnsmasq-dhcp: user class: iPXE
dnsmasq-dhcp: tags: ipxe, eth0
dnsmasq-dhcp: bootfile name: http://172.16.0.2/boot.ipxe
```

The log of the web server (`/tmp/http.log`) has the rest:

```text
172.16.0.4 - - [21/Dec/2026 18:17:43] "GET /boot.ipxe HTTP/1.1" 200 -
172.16.0.4 - - [21/Dec/2026 18:17:43] "GET /rocky/vmlinuz HTTP/1.1" 200 -
172.16.0.4 - - [21/Dec/2026 18:17:44] "GET /rocky/initrd.img HTTP/1.1" 200 -
```

Anaconda then runs the Kickstart file, and about 6 minutes after the reset the VM shows the login prompt of the installed system:

```sh
labctl ssh $PLAY --machine ipxe-01 -u root -- 'hostname; lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS'
```

```text
rocky-auto
NAME                     SIZE TYPE MOUNTPOINTS
vda                       15G disk
├─vda1                   600M part /boot/efi
├─vda2                     2G part /boot
└─vda3                  12.4G part
  ├─rl_rocky--auto-root 10.9G lvm  /
  └─rl_rocky--auto-swap  1.5G lvm  [SWAP]
```

## Boot an installed VM off the network again

An installed VM boots from its disk, because the firmware tries the disk first. To send it to the network once (for a reinstall, for instance),
set the `BootNext` variable of the firmware from the installed system. First, find the number of the PXE boot entry:

```sh
efibootmgr | grep PXE
```

```text
Boot0003* UEFI PXEv4 (MAC:0600AC100003)
```

Then pick it for the next boot, and reboot:

```sh
efibootmgr -n 0003
systemctl reboot
```

The VM boots off the network once, and the boot order stays as it was.

::remark-box
---
kind: warning
---
With the configurations of this lesson, a network boot means a reinstall: the boot server starts an unattended installer, and the installer wipes the disk without asking.
::

## Good to know

- **Press `Ctrl+B` during the iPXE banner** to get the iPXE command line. The `dhcp`, `ifstat`, `route`, and `chain <url>` commands help to debug a boot chain step by step.
- **One iPXE script can serve many machines.** It has variables (`${mac}`, `${ip}`), conditions, and menus, so one script can give different machines different systems.
- **A new script takes effect on the next boot.** The web server reads the files on every request.
- **The [netboot.xyz](/docs/bare-vms/installing-an-os#netboot) image is iPXE, too.** It boots a build of iPXE from a drive instead of the network, with a set of menus that are downloaded from the project's site. It needs no helper machine, so it also works for a VM that runs on its own.
- **Stop the playground** when you're done (`labctl playground stop $PLAY`). The disks of the VMs are saved, and the installed VMs can be started on their own, without the helper.
