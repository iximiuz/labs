---
title: FreeBSD and OpenBSD

name: bsd
kind: unit
---

Bare VMs are not limited to Linux. The BSDs install just fine, although each needs a bit of extra care -
their boot loaders and kernels have their own ways of dealing with a serial console and virtual hardware.

## FreeBSD

::step-video
---
kind: playground
src: __static__/bare-vm-freebsd.mp4
poster: __static__/bare-vm-freebsd.webp
steps:
- at: 0
  title: "Create a VM"
- at: 27
  title: "Start the installer"
- at: 41.9
  title: "Run bsdinstall"
- at: 65.4
  title: "Root on ZFS"
- at: 74.1
  title: "Fetch and extract the system"
  speed: 16
- at: 98.4
  title: "Finish the configuration"
- at: 101.7
  title: "Add two loader settings"
- at: 119.5
  title: "Reboot from the disk"
  speed: 8
- at: 126.5
  title: "Log in on the console"
- at: 161.3
  title: "FreeBSD is up and serving"
---
::

1. Click **Start installer** - the boot menu is there for 10 seconds only (past it, the button reboots the VM first).
   By hand: press `3` at the boot menu to escape to the loader prompt, then type:

   ```text
   set hw.pci.honor_msi_blacklist=0
   boot
   ```

2. When `bsdinstall` asks for the console type, enter `xterm`.
3. Go through the installer: hostname, distribution sets, partitioning (**Auto (ZFS)** works well - select the `vtbd0` disk with `Space`), root password, time zone, services (keep `sshd`).
4. At the very end, the installer offers to open a shell for manual configuration. **Say Yes**, and add two settings to the loader configuration of the new system:

   ```sh
   printf 'hw.pci.honor_msi_blacklist=0\nacpi_ged_load=YES\n' >> /boot/loader.conf
   ```

5. Exit the shell and reboot.

::remark-box
---
kind: warning
---
⚠️ Don't skip step 4. Without the first setting, the installed kernel finds neither the disk nor the network card of the VM.
Without the second one, FreeBSD doesn't notice the power button - the **Stop** and **Reboot** buttons then turn into a power cut after the grace period.
::

## OpenBSD

1. Click **Start installer** - the `boot>` prompt is there for 5 seconds only (past it, the button reboots the VM first).
   By hand: type `set tty com0` at the `boot>` prompt, and press `Enter` twice.
2. Follow the installer. The target disk is `sd0`, and the install sets are on the installer's own disk (`sd1`).

Things to keep in mind:

- **The system disk needs at least 40 GiB** (the default for this image). With the installer's automatic layout of a smaller disk, `/usr` is too small for the kernel relinking that follows every boot.
- **OpenBSD doesn't react to the power button.** For the installed system, **Stop** and **Reboot** are a power cut, which may leave it unbootable - run `halt -p` or `reboot` from inside the VM instead.
- **Type long commands in rather than paste them** on the serial console - or switch to an SSH terminal as soon as `sshd` is up.
