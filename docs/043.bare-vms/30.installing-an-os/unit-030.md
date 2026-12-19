---
title: Talos Linux

name: talos
kind: unit
---

[Talos Linux](https://www.talos.dev/) is an immutable, API-driven Kubernetes OS: it has no shell and no SSH server, and it's configured from **another machine** with `talosctl`.
That's why a bare VM created with the Talos image comes in a playground of its own - the VM (`vm-01`) plus a small Ubuntu helper machine (`helper-01`) on the same network.
Starting the VM starts this playground, with the VM's console and the helper's terminal side by side.

::step-video
---
kind: playground
src: __static__/bare-vm-talos.mp4
poster: __static__/bare-vm-talos.webp
steps:
- at: 0
  title: "Create a VM with a helper"
- at: 31.7
  title: "Console and helper terminal"
- at: 42.4
  title: "Talos in maintenance mode"
- at: 52.2
  title: "Install talosctl"
- at: 67.3
  title: "Generate the machine config"
- at: 82.3
  title: "Apply the config"
- at: 102
  title: "Bootstrap etcd"
- at: 119.5
  title: "Kubernetes comes up"
  speed: 8
- at: 133.5
  title: "Fetch the kubeconfig"
- at: 148.8
  title: "The cluster is ready"
---
::

**1. Create the VM** with the `talos-1.14` image - 2 vCPUs and 4 GiB of memory is a good size for a single-node cluster.
In the CLI, `--playground-name` gives the VM's playground a name of your choice:

```sh
VM=$(labctl vm create talos-1.14 --ram-size 4GiB --playground-name talos-lab -q)
PLAY=$(labctl vm start $VM -q)
```

**2. Wait for the maintenance mode.** There is no installer to start: Talos boots off the image on its own and prints the VM's IP address on the console (`172.16.0.2` in the examples below).

**3. Install `talosctl`** on the helper machine (use its terminal tab, or run `labctl ssh $PLAY --machine helper-01`):

```sh
curl -sL https://talos.dev/install | sh
```

**4. Generate the machine config.** Two flags matter here: the install disk is `/dev/vda`,
and the installer image should be the one that keeps the serial console on - otherwise, the installed system goes silent after its boot menu:

```sh
talosctl gen config demo https://172.16.0.2:6443 \
  --install-disk /dev/vda \
  --install-image factory.talos.dev/metal-installer/ab1024449cff00f2e27caee13298635e8fd178c6079d4de34a9370a55a54b938:v1.14.7
```

::remark-box
---
kind: info
---
💡 The long ID is an [Image Factory](https://factory.talos.dev/) schematic with a single customization - `console=ttyS0` among the extra kernel arguments.
The boot image of the VM is built from the same schematic. Keep the version tag in sync with the version of your `talosctl`.
::

**5. Apply the config** to the node. Talos installs itself to the disk and reboots:

```sh
talosctl apply-config --insecure --nodes 172.16.0.2 --file controlplane.yaml
```

**6. Bootstrap the cluster** once the node is back, and wait for Kubernetes to come up:

```sh
export TALOSCONFIG=$PWD/talosconfig
talosctl config endpoint 172.16.0.2
talosctl config node 172.16.0.2

talosctl bootstrap
talosctl health
```

**7. Fetch the kubeconfig** and take the cluster for a spin:

```sh
talosctl kubeconfig
arkade get kubectl && sudo mv ~/.arkade/bin/kubectl /usr/local/bin/

kubectl get nodes
```

`talosctl dashboard` gives a live overview of the node right in the helper's terminal.

::remark-box
---
kind: warning
---
⚠️ The VM and its helper playground belong together: `labctl vm stop` stops the whole playground run (keeping the disks of both machines),
and deleting the VM deletes the playground, too.
::
