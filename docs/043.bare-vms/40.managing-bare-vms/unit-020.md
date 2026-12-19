---
title: Reboot into the installer or a rescue image

name: reboot-into-installer
kind: unit
---

By default, the VM boots from its **system disk** first and falls back to the attached **boot image** only while there is no system on the disk.
The image stays attached after the installation - like a disc left in the drive - so you can always boot from it again:
to reinstall the OS, or to repair a system that no longer boots.

## Boot from the image once

**In the UI** - open the **Machine** tab and click **Reboot into the image** (or **Start from the image** if the machine is powered off).

**In the CLI** - pass the image name to the `reboot` (or `restart`) command:

```sh
labctl playground machine reboot <run-id> vm-01 --boot-image debian-13
```

This applies to the next boot only: after that, the VM boots from its disk again.
Once the boot menu of the image is on the console, start the installer the usual way - with the **Start installer** button or `labctl playground machine start-installer`.

For a VM that is stopped, the same choice can be made in advance - tick **Boot from this image on the next start** in the VM's **Drives** settings, or run:

```sh
labctl vm update <vm-id> --boot-image debian-13
```

## Rescue a broken system

Most installer images double as rescue systems:

- **Debian** - start the installer with the `rescue/enable=true` kernel argument.
- **Fedora, Rocky Linux, AlmaLinux, CentOS Stream** - start the installer with the `inst.rescue` kernel argument.
- **Ubuntu** - open a shell from the installer's **Help** menu.
- **Any Linux** - mount the root filesystem from a shell of a live system and `chroot` into it.

Extra kernel arguments can be typed in by hand (press `e` at the boot menu) or passed to the CLI command:

```sh
labctl playground machine start-installer <run-id> vm-01 --kernel-args "inst.rescue"
```

And this is what the manual way looks like:

```sh
mount /dev/vda2 /mnt                     # your root partition (check with lsblk)
for d in dev proc sys; do mount --rbind /$d /mnt/$d; done
chroot /mnt /bin/bash
```

From there, fix `/etc/fstab`, reset a password, reinstall the boot loader, or roll back whatever change broke the boot.

## Use a different image

The rescue system doesn't have to be the installer the VM was created with. While the VM is stopped, you can attach another boot image -
for instance, Arch or Alpine make handy rescue toolkits - in the **Drives** settings of the VM, or with `labctl vm update`:

```sh
# The system disk (drive 0) plus the Alpine image - booted on the next start
labctl vm update <vm-id> --drives 0,image:alpine-3.25 --boot-image alpine-3.25
```

The same trick installs a different OS on an existing VM: attach its installer, boot from it, and install over the old system.
