---
title: An install lab in one playground

name: install-lab
kind: unit
---

The most convenient place for an answer file is a machine on the same network as the VM.
A playground can have both kinds of machines: a regular (managed) machine that serves the files over HTTP, and the bare VMs that are being installed.
The files never leave the playground's network.

::remark-box
---
kind: info
---
Using bare VMs in playgrounds requires a [paid plan](/pricing).
On the free tier (or for a single VM), start the VM on its own and [serve the answer file from a public URL](/docs/bare-vms/unattended-installation#standalone) instead.
::

**1. Create the VMs.** A new VM can be put into a playground right away. It doesn't have to be started on its own first:

```sh
DEBIAN=$(labctl vm create debian-13 --disk-size 10GiB -q)
ROCKY=$(labctl vm create rocky-10 --ram-size 4GiB --disk-size 15GiB -q)
```

**2. Describe the playground.** It has a small `helper-01` machine and the two bare VMs (replace the `bareVM` values with the IDs of your VMs):

```yaml [manifest.yaml]
kind: playground
name: install-lab
title: Install Lab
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
    - name: debian-01
      bareVM: <DEBIAN>
      network:
        interfaces:
          - network: local
    - name: rocky-01
      bareVM: <ROCKY>
      network:
        interfaces:
          - network: local
  tabs:
    - kind: terminal
      machine: helper-01
    - kind: serial-console
      name: Console debian-01
      machine: debian-01
    - kind: serial-console
      name: Console rocky-01
      machine: rocky-01
  accessControl:
    canList:
      - owner
    canRead:
      - owner
    canStart:
      - owner
```

A playground can have up to 5 machines (with 10 vCPUs and 16 GiB of RAM in total), so there is room for two more VMs.

**3. Create and start the playground.** The `create` command prints the final name of the playground (it gets a random suffix), and `start` prints the ID of the run:

```sh
NAME=$(labctl playground create install-lab --base flexbox -f manifest.yaml -q)
PLAY=$(labctl playground start $NAME -q)
```

The machines get their addresses in the order of the manifest: `helper-01` is `172.16.0.2`, `debian-01` is `172.16.0.3`, and so on
(the helper's `/etc/hosts` has the complete list). In the meantime, the bare VMs show the boot menus of their installers. Leave them there for now.

**4. Put the answer files on the helper and serve them over HTTP.** Collect the files in a local `www` directory
(the next units have a tested example for every system), copy it over, and start a web server in it:

```sh
labctl cp -r ./www $PLAY:~/www --machine helper-01

labctl ssh $PLAY --machine helper-01 -- \
  'cd ~/www && (sudo nohup python3 -m http.server 80 > /tmp/http.log 2>&1 &); sleep 1; curl -sI localhost/preseed.cfg | head -1'
```

```text
HTTP/1.0 200 OK
```

Of course, the files can also be written right in the helper's terminal tab.

**5. Start the installers** with the kernel arguments that point at the helper:

```sh
labctl playground machine start-installer $PLAY debian-01 --reboot \
  --kernel-args "auto=true priority=critical hostname=debian-auto url=http://172.16.0.2/preseed.cfg"

labctl playground machine start-installer $PLAY rocky-01 --reboot \
  --kernel-args "inst.ks=http://172.16.0.2/ks.cfg"
```

The `--reboot` flag takes the machine back to its boot menu first. By now, the menus of most images have timed out and booted their default entries.

**6. Watch (or don't).** The installations run on their own, in parallel. There are two ways to follow them:

```sh
# The live console of a VM (Ctrl+] to detach)
labctl console $PLAY --machine debian-01

# Who has downloaded what
labctl ssh $PLAY --machine helper-01 -- 'cat /tmp/http.log'
```

```text
172.16.0.5 - - [21/Dec/2026 16:42:33] "GET /ks.cfg HTTP/1.1" 200 -
172.16.0.3 - - [21/Dec/2026 16:42:34] "GET /preseed.cfg HTTP/1.1" 200 -
```

When a VM shows the login prompt of the installed system on its console, it's ready:

```sh
labctl ssh $PLAY --machine debian-01 -u root -- 'hostname; lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS'
```

```text
debian-auto
NAME    SIZE TYPE MOUNTPOINTS
vda      10G disk
├─vda1  759M part /boot/efi
├─vda2  8.7G part /
└─vda3  548M part [SWAP]
vdb     758M disk
├─vdb1  758M part
└─vdb2  3.6M part
```

**7. Stop the playground** to save the disks of the VMs:

```sh
labctl playground stop $PLAY
```

From this point on, every VM is a regular bare VM with an installed system:
start it on its own with `labctl vm start`, [clone it](/docs/bare-vms/managing-bare-vms#clone-and-delete), or keep using it in this (or another) playground.
