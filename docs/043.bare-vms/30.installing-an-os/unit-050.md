---
title: Fedora CoreOS and other container OSes

name: container-os
kind: unit
---

Container-optimized systems have no interactive installer. Instead, the machine is described in a config file -
users, SSH keys, files, systemd units - and the config is applied when the system is written to the disk or boots for the first time.

## Fedora CoreOS

The Fedora CoreOS image is a live system: it runs from memory and has the tools to install the OS to the disk.

::step-video
---
kind: playground
src: __static__/bare-vm-fedora-coreos.mp4
poster: __static__/bare-vm-fedora-coreos.webp
steps:
- at: 0
  title: "Create a VM"
- at: 27
  title: "Boot the live image"
- at: 45.5
  title: "Write a Butane config"
- at: 104.7
  title: "Compile it into an Ignition config"
- at: 120.3
  title: "Install to the disk"
- at: 136.7
  title: "Reboot into the installed system"
  speed: 9
- at: 146.4
  title: "The config is applied"
- at: 150.7
  title: "The container is already serving"
---
::

**1. Boot the live system.** Click **Start installer** - the boot menu is there for 5 seconds only (past it, the button reboots the VM first).
The live system logs you in as the `core` user on the console.

**2. Describe the machine** in a [Butane](https://coreos.github.io/butane/) file. The example below sets the hostname, authorizes an SSH key,
and runs an Nginx container as a systemd service (a [Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html) unit):

```yaml [web.bu]
variant: fcos
version: 1.6.0
passwd:
  users:
    - name: core
      ssh_authorized_keys:
        - ssh-ed25519 AAAA... you@laptop
storage:
  files:
    - path: /etc/hostname
      mode: 0644
      contents:
        inline: coreos-demo
    - path: /etc/containers/systemd/web.container
      mode: 0644
      contents:
        inline: |
          [Container]
          Image=docker.io/library/nginx:alpine
          PublishPort=80:80

          [Install]
          WantedBy=multi-user.target
```

**3. Compile it** into an Ignition config:

```sh
podman run -i --rm quay.io/coreos/butane:release --pretty --strict < web.bu > web.ign
```

**4. Install the system** to the disk, telling it to keep using the serial console, and reboot:

```sh
sudo coreos-installer install /dev/vda --console ttyS0 --ignition-file web.ign
sudo reboot
```

On the first boot from the disk, Ignition applies the config: the hostname is set, the key is authorized, and the container is up and serving.

The live system can also run the installer on its own, without a shell session - see [Fedora CoreOS: Ignition](/docs/bare-vms/unattended-installation#fedora-coreos) in the unattended installation lesson.

::remark-box
---
kind: warning
---
The Ignition config is the only way to set a password or an SSH key for the installed system - without either, there is no way to log in.
To get terminal tabs in the browser, also add [the VM's own key](/docs/bare-vms/getting-started#access) to `ssh_authorized_keys`.
::

## Flatcar Container Linux

Flatcar comes as a **system image**: there is nothing to install, and the VM boots a ready system from its disk. The system has no password or SSH key to log in with, so there are two ways in:

- Click **Log in** in the guide (it takes a reboot - the boot menu is there for a second only) to get a shell of the `core` user on the console, then set a password (`sudo passwd core`) or add an SSH key.
- Or provision the machine with Ignition: press `e` at the boot menu and add `ignition.config.url=<URL> flatcar.first_boot=1` to the kernel command line.

## openSUSE MicroOS and Kairos

- **openSUSE MicroOS** has a regular installer - click **Start installer** and follow it in the Console tab.
- **Kairos** boots into a live system with a root shell after **Start installer**. Write a cloud-config to `config.yaml`
  (at least a user in the `admin` group with a password, plus `k3s: {enabled: true}` for Kubernetes), run `kairos-agent manual-install --device /dev/vda config.yaml`, and reboot.

**Talos Linux** belongs to this family, too, but it's configured from another machine - see [Talos Linux](/docs/bare-vms/installing-an-os#talos).
