---
title: "PXE: boot the Debian installer over TFTP"

name: pxe
kind: unit
---

This unit sets up the classic PXE chain in one playground:

```text
firmware (PXE) → DHCP → TFTP: boot loader (GRUB) → TFTP: kernel and initrd → Debian installer
```

A helper machine runs `dnsmasq` as a proxy DHCP server and a TFTP server. The bare VMs have blank disks and no boot images.

## Prepare the lab

**1. Create two blank VMs.** A bare VM is always created with an image, so detach the image right away. The `--drives 0` flag leaves the VM with its system disk only:

```sh
PXE=$(labctl vm create debian-13 --disk-size 10GiB -q)
labctl vm update $PXE --drives 0

IPXE=$(labctl vm create rocky-10 --ram-size 4GiB --disk-size 15GiB -q)
labctl vm update $IPXE --drives 0
```

The second VM is for the [iPXE unit](/docs/bare-vms/network-boot#ipxe).

**2. Describe the playground** (replace the `bareVM` values with the IDs of your VMs):

```yaml [manifest.yaml]
kind: playground
name: netboot-lab
title: Netboot Lab
playground:
  machines:
    - name: helper-01
      users:
        - name: root
        - name: laborant
          default: true
      drives:
        - source: ubuntu-24-04
          mount: /
      network:
        interfaces:
          - network: local
      resources:
        cpuCount: 1
        ramSize: 1GiB
    - name: pxe-01
      bareVM: <PXE>
      network:
        interfaces:
          - network: local
    - name: ipxe-01
      bareVM: <IPXE>
      network:
        interfaces:
          - network: local
  tabs:
    - kind: terminal
      machine: helper-01
    - kind: serial-console
      name: Console pxe-01
      machine: pxe-01
    - kind: serial-console
      name: Console ipxe-01
      machine: ipxe-01
  accessControl:
    canList:
      - owner
    canRead:
      - owner
    canStart:
      - owner
```

**3. Create and start the playground:**

```sh
NAME=$(labctl playground create netboot-lab --base flexbox -f manifest.yaml -q)
PLAY=$(labctl playground start $NAME -q)
```

The helper is `172.16.0.2`, `pxe-01` is `172.16.0.3`, and `ipxe-01` is `172.16.0.4`.
The consoles of the bare VMs already show the firmware looking for a boot server. The disk has nothing to boot, so the firmware moves on to PXE:

```text
BdsDxe: failed to load Boot0002 "UEFI Misc Device" from PciRoot(0x0)/Pci(0x1,0x0): Not Found

>>Start PXE over IPv4.
```

There is no boot server yet, so the attempt fails. The VMs can stay like this while the helper is being set up.

## Set up the boot server

Run the commands of this section on the helper machine (in its terminal tab, or after `labctl ssh $PLAY --machine helper-01`).

**1. Install dnsmasq:**

```sh
sudo apt-get update
sudo apt-get install -y dnsmasq
```

The service doesn't start with its default configuration on this machine. It starts after the next steps.

**2. Download the Debian netboot files** into the directory that the TFTP server will serve.
Debian publishes them as one archive with the boot loader, its configuration, the kernel, and the initrd of the installer:

```sh
sudo mkdir -p /srv/tftp
curl -fsSL https://deb.debian.org/debian/dists/trixie/main/installer-amd64/current/images/netboot/netboot.tar.gz \
  | sudo tar -xz -C /srv/tftp
```

These are the files that matter for a UEFI machine:

```text
/srv/tftp/debian-installer/amd64/
├── bootnetx64.efi      # the boot file: a small loader that starts GRUB
├── grubx64.efi         # GRUB
├── grub/grub.cfg       # the boot menu
├── linux               # the kernel of the installer
└── initrd.gz           # the installer itself
```

**3. Configure dnsmasq:**

```ini [/etc/dnsmasq.d/pxe.conf]
# No DNS server - only DHCP (proxy mode) and TFTP
port=0
interface=eth0

# Proxy DHCP: leave the addresses to the network's own DHCP server,
# and only add the boot information to its answers
dhcp-range=172.16.0.0,proxy

# What a UEFI x86-64 client boots
pxe-service=x86-64_EFI,"Network boot",debian-installer/amd64/bootnetx64.efi

# The built-in TFTP server
enable-tftp
tftp-root=/srv/tftp

log-dhcp
```

**4. Replace the boot menu.** The stock menu of the archive starts the installer on a screen, and a bare VM has only a serial console:

```sh
cd /srv/tftp/debian-installer/amd64/grub
sudo cp grub.cfg grub.cfg.orig
```

```text [/srv/tftp/debian-installer/amd64/grub/grub.cfg]
set timeout=5

menuentry 'Install Debian (serial console)' {
    linux  /debian-installer/amd64/linux --- console=ttyS0
    initrd /debian-installer/amd64/initrd.gz
}
```

**5. Start the server:**

```sh
sudo systemctl restart dnsmasq
sudo ss -lunp | grep dnsmasq
```

```text
UNCONN 0  0  0.0.0.0:4011  0.0.0.0:*  users:(("dnsmasq",pid=1243,fd=5))
UNCONN 0  0    0.0.0.0:67  0.0.0.0:*  users:(("dnsmasq",pid=1243,fd=4))
UNCONN 0  0    0.0.0.0:69  0.0.0.0:*  users:(("dnsmasq",pid=1243,fd=7))
```

Port 67 is DHCP, port 69 is TFTP, and port 4011 is the port of the proxy DHCP service.

## Boot the VM

The firmware of `pxe-01` has given up on PXE by now, so reset the VM to make it try again:

```sh
labctl playground machine reset $PLAY pxe-01
labctl console $PLAY --machine pxe-01
```

This time the firmware gets an answer:

```text
>>Start PXE over IPv4.
  Station IP address is 172.16.0.3

  Server IP address is 172.16.0.2
  NBP filename is debian-installer/amd64/bootnetx64.efi
  NBP filesize is 1036152 Bytes
 Downloading NBP file...

  NBP file downloaded successfully.
Fetching Netboot Image debian-installer/amd64/grubx64.efi
```

The station address came from the platform's DHCP server, and the server address and the file name (NBP stands for Network Boot Program) came from dnsmasq.
GRUB shows the menu for 5 seconds, loads the kernel and the initrd, and the Debian installer asks its first question on the console.

The log of dnsmasq on the helper shows the same chain from the server's side:

```sh
sudo journalctl -u dnsmasq | grep -E 'vendor class|bootfile|tftp'
```

```text
dnsmasq-dhcp: vendor class: PXEClient:Arch:00007:UNDI:003000
dnsmasq-dhcp: bootfile name: debian-installer/amd64/bootnetx64.efi
dnsmasq-tftp: sent /srv/tftp/debian-installer/amd64/bootnetx64.efi to 172.16.0.3
dnsmasq-tftp: sent /srv/tftp/debian-installer/amd64/grubx64.efi to 172.16.0.3
dnsmasq-tftp: sent /srv/tftp/debian-installer/amd64/grub/grub.cfg to 172.16.0.3
dnsmasq-tftp: sent /srv/tftp/debian-installer/amd64/linux to 172.16.0.3
dnsmasq-tftp: sent /srv/tftp/debian-installer/amd64/initrd.gz to 172.16.0.3
```

The `Arch:00007` part of the vendor class means a UEFI x86-64 client. The `x86-64_EFI` service of the configuration matches it.
The log also has a few `not found` lines for the files that the first-stage loader looks for (`revocations_sku.efi` and the like). These files are optional.

From here, the installation can be done by hand on the console, as with [the installer image](/docs/bare-vms/installing-an-os#ubuntu).

## Make it unattended

The installer started from the network takes the same kernel arguments as the installer started from an image.
With the URL of a [preseed file](/docs/bare-vms/unattended-installation#debian) in these arguments, the installation needs no input.

**1. Serve the preseed file** over HTTP from the helper. Put the file of the previous lesson into `~/www/preseed.cfg`
(with the SSH key of this VM in it: `labctl playground machine ssh-key $PLAY pxe-01`), and start a web server:

```sh
cd ~/www && (sudo nohup python3 -m http.server 80 > /tmp/http.log 2>&1 &)
```

**2. Add the arguments** to the boot menu:

```text [/srv/tftp/debian-installer/amd64/grub/grub.cfg]
set timeout=5

menuentry 'Install Debian (unattended)' {
    linux  /debian-installer/amd64/linux auto=true priority=critical hostname=pxe-01 url=http://172.16.0.2/preseed.cfg --- console=ttyS0
    initrd /debian-installer/amd64/initrd.gz
}
```

The TFTP server reads the file on every request, so there is nothing to restart.

**3. Reset the VM** (from your machine):

```sh
labctl playground machine reset $PLAY pxe-01
```

About 5 minutes later, the VM shows the login prompt of the installed system and accepts SSH connections:

```sh
labctl ssh $PLAY --machine pxe-01 -u root -- 'hostname; lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS'
```

```text
pxe-01
NAME    SIZE TYPE MOUNTPOINTS
vda      10G disk
├─vda1  759M part /boot/efi
├─vda2  8.7G part /
└─vda3  548M part [SWAP]
```

The installer reboots the VM at the end, and the VM doesn't start the installation again:
the disk is bootable now, and the firmware tries the disk before the network.

::remark-box
---
kind: info
---
The boot menu on the helper defines what a blank VM installs. To install another system, change the menu and reset another blank VM.
::
