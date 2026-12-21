---
title: "Rocky Linux and the Red Hat family: Kickstart"

name: kickstart
kind: unit
---

Anaconda is the installer of Fedora, Rocky Linux, AlmaLinux, and CentOS Stream. It is automated with a **Kickstart** file, which is a list of commands, one per installation setting.
The file below installs a minimal Rocky Linux 10 on LVM:

```text [ks.cfg]
text
lang en_US.UTF-8
keyboard us
timezone UTC --utc
network --bootproto=dhcp --hostname=rocky-auto

# Where to get the packages from (the image is a network installer)
url --mirrorlist=https://mirrors.rockylinux.org/mirrorlist?arch=x86_64&repo=BaseOS-10
repo --name=AppStream --mirrorlist=https://mirrors.rockylinux.org/mirrorlist?arch=x86_64&repo=AppStream-10

# Accounts (the hash comes from "openssl passwd -6")
rootpw --iscrypted $6$...
sshkey --username=root "ssh-ed25519 AAAA... iximiuz-labs@rocky-01"
sshkey --username=root "ssh-ed25519 AAAA... you@laptop"

# Disk: the whole vda, LVM
ignoredisk --only-use=vda
zerombr
clearpart --all --initlabel
autopart --type=lvm

bootloader --append="console=ttyS0"

%packages
@^minimal-environment
%end

reboot
```

Start the installer:

```sh
labctl playground machine start-installer $PLAY rocky-01 --reboot \
  --kernel-args "inst.ks=http://172.16.0.2/ks.cfg"
```

Anaconda prints its progress on the console in plain text, and reboots the VM about 6 minutes later:

```text
Rocky Linux 10.3 (Red Quartz)
Kernel 6.12.0-264.28.1.el10_3.x86_64 on x86_64

rocky-auto login:
```

```sh
labctl ssh $PLAY --machine rocky-01 -u root -- 'lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS /dev/vda; getenforce'
```

```text
NAME                      SIZE TYPE MOUNTPOINTS
vda                        15G disk
├─vda1                    600M part /boot/efi
├─vda2                      2G part /boot
└─vda3                   12.4G part
  ├─rl_rocky--auto-root  10.9G lvm  /
  └─rl_rocky--auto-swap   1.5G lvm  [SWAP]
Enforcing
```

Good to know:

- **The example was tested on a VM with 4 GiB of RAM** (`--ram-size 4GiB`) - Anaconda needs a lot of memory.
- **The `url` and `repo` lines are specific to the distro and its release.** The images of this family are network installers with no packages on them, so the file has to name the installation source.
  For AlmaLinux, CentOS Stream, or Fedora, replace the two lines with the mirrors of that distro.
- **The `ignoredisk --only-use=vda` command protects the installer image** (the `vdb` disk) from `clearpart --all`.
- **Anaconda asks for a missing answer on the console.** If the installation seems stuck, attach with `labctl console`. Anaconda's text menu marks the items it needs with `[!]`.
- Every installed system of this family has the Kickstart file of its own installation in `/root/anaconda-ks.cfg`. It is a good starting point for a new file: install one VM [by hand](/docs/bare-vms/installing-an-os#ubuntu), and edit its file.

::remark-box
---
kind: info
---
A bare VM is a cheap way to practice Kickstart: edit the file, run `start-installer --reboot` again, and the VM is [reinstalled from scratch](/docs/bare-vms/unattended-installation#standalone) in a few minutes.
::
