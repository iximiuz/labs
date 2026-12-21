---
title: "Fedora CoreOS: Ignition"

name: fedora-coreos
kind: unit
---

Fedora CoreOS is made for unattended installations: the machine is described in an **Ignition** config, and the config is applied on the first boot of the installed system.
The [manual flow](/docs/bare-vms/installing-an-os#container-os) boots the live system and runs `coreos-installer` in its shell.
The same installer can be driven from the kernel command line, and then no shell session is needed.

**1. Describe the machine** in a [Butane](https://coreos.github.io/butane/) file:

```yaml [fcos.bu]
variant: fcos
version: 1.6.0
passwd:
  users:
    - name: core
      ssh_authorized_keys:
        - ssh-ed25519 AAAA... iximiuz-labs@fcos-01
        - ssh-ed25519 AAAA... you@laptop
storage:
  files:
    - path: /etc/hostname
      mode: 0644
      contents:
        inline: fcos-auto
kernel_arguments:
  should_exist:
    - console=ttyS0
```

::remark-box
---
kind: warning
---
Don't leave out the `kernel_arguments` section. The live system is booted with `console=ttyS0`, but the installer doesn't pass it on.
Without the section, the installed system prints nothing on the console after the boot menu.
::

**2. Compile it** into an Ignition config, next to the other files on the helper machine (`arkade` is preinstalled there):

```sh
arkade get butane
~/.arkade/bin/butane --pretty --strict < ~/www/fcos.bu > ~/www/fcos.ign
```

**3. Start the installer:**

```sh
labctl playground machine start-installer $PLAY fcos-01 --reboot \
  --kernel-args "coreos.inst.install_dev=/dev/vda coreos.inst.ignition_url=http://172.16.0.2/fcos.ign coreos.inst.insecure"
```

What the arguments do:

- `coreos.inst.install_dev=/dev/vda` - makes the live system run `coreos-installer` on its own, with this disk as the target, and reboot when it's done.
- `coreos.inst.ignition_url=...` - sets the Ignition config to embed into the installed system.
- `coreos.inst.insecure` - allows a config that is served over plain HTTP.

The installer only writes a disk image to the disk, so this installation is the fastest of the four: about 3 minutes in total.
On its first boot, the installed system applies the config, reboots once more to add the `console=ttyS0` argument, and shows a login prompt:

```text
Ignition: user-provided config was applied
fcos-auto login:
```

```sh
labctl ssh $PLAY --machine fcos-01 -u core -- 'hostname; grep -o console=ttyS0 /proc/cmdline'
```

```text
fcos-auto
console=ttyS0
```

Good to know:

- **Give the VM 4 GiB of RAM** - the live system runs from memory.
- **The Ignition config is the only way in**: with no SSH key (or password hash) in it, there is nothing to log in with, and the installation has to be repeated.
- **Fedora CoreOS updates itself.** Soon after the first boot, it downloads the latest release of its stream and reboots into it, so expect a reboot a few minutes after the installation.
- Containers, systemd units, and files can be put into the same Butane file - see the [Quadlet example](/docs/bare-vms/installing-an-os#container-os).
