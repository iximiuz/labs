---
title: How an unattended installation works

name: how-it-works
kind: unit
---

Most OS installers can run unattended: the installer reads the answers to its questions from a file.
The file is a **preseed** file for Debian, an **autoinstall** config for Ubuntu, a **Kickstart** file for the Red Hat family, and an **Ignition** config for Fedora CoreOS.
Fleets of physical servers are provisioned this way. On a bare VM, the same mechanism reduces the installation to a few `labctl` commands.

An unattended installation needs three things:

1. **An answer file.** It describes the disk layout, the accounts, the packages, and the SSH keys of the future system.
2. **A URL the installer can download the file from.** It can be an HTTP server on a machine next to the VM, or any public URL.
3. **Kernel arguments that point the installer at the URL.** They are passed with the `--kernel-args` flag of the `start-installer` command:

```sh
labctl playground machine start-installer <run-id> <machine> \
  --kernel-args "<what the installer needs to find its answer file>"
```

The command types the same boot commands as the **Start installer** button at the boot loader's command line, and adds your arguments to the kernel command line.
From there, the installer downloads the answer file, partitions the disk, installs the system, and reboots into it. No console session is needed, but the console shows the progress.

| System | Answer file | Kernel arguments |
|---|---|---|
| [Debian](/docs/bare-vms/unattended-installation#debian) | preseed | `auto=true priority=critical url=http://<host>/preseed.cfg` |
| [Ubuntu&nbsp;Server](/docs/bare-vms/unattended-installation#ubuntu) | autoinstall&nbsp;(cloud&#8209;init&nbsp;`user-data`) | `autoinstall 'ds=nocloud;s=http://<host>/<dir>/'` |
| [Rocky&nbsp;Linux](/docs/bare-vms/unattended-installation#kickstart) and&nbsp;the&nbsp;rest of&nbsp;the&nbsp;Red&nbsp;Hat&nbsp;family | Kickstart | `inst.ks=http://<host>/ks.cfg` |
| [Fedora&nbsp;CoreOS](/docs/bare-vms/unattended-installation#fedora-coreos) | Ignition | `coreos.inst.install_dev=/dev/vda coreos.inst.ignition_url=http://<host>/config.ign coreos.inst.insecure` |

All four flows were tested with the images from the catalog (`debian-13`, `ubuntu-26.04`, `rocky-10`, `fedora-coreos-45`).
It takes 3 to 7 minutes from the `start-installer` command to a system that accepts `labctl ssh`.

## What goes into every answer file

Whatever the format, an answer file for a bare VM has to cover the same few points:

- **The disk is `/dev/vda`.** The installer image shows up as a disk of its own (`/dev/vdb`), so name the target explicitly.
- **The network is configured with DHCP.**
- **The SSH server and the keys.** Without a key in the answer file, the serial console is the only way into the installed system. Authorize two keys:
  the VM's own key, which the web terminals log in with, and the key of your `labctl`, which `labctl ssh` uses by default:

  ```sh
  labctl playground machine ssh-key <run-id> <machine>   # the VM's key
  cat ~/.ssh/iximiuz_labs_user.pub                       # labctl's key
  ```

- **The serial console of the installed system.** Most installers started with `console=ttyS0` carry the argument over to the system they install. Fedora CoreOS doesn't, so its config has to set the argument.
- **A password** (optional). It lets you log in on the console when SSH doesn't work. Answer files take a hash of the password:

  ```sh
  openssl passwd -6
  ```

- **A reboot at the end.** The installer should reboot without waiting for a confirmation.

::remark-box
---
kind: info
---
The extra arguments are typed at the boot loader's command line as they are, so its quoting rules apply (see the [Ubuntu example](/docs/bare-vms/unattended-installation#ubuntu)),
and the complete kernel command line has to fit into 512 characters. The BSD images take no extra arguments.
::
