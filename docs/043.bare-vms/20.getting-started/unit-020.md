---
title: The same workflow with labctl

name: cli
kind: unit
---

Everything the UI does is also available from the command line via the `labctl vm` commands
(see [How to Use Playgrounds](/docs/playgrounds/how-to-use-playgrounds#cli) for installing and authenticating `labctl`).
The walkthrough below installs Debian, but it works the same way for any other image.

**1. Pick an image.** The names in the first column are what `labctl vm create` expects:

```sh
labctl vm images
```

```text
NAME                 TITLE                                      KIND          NEEDS HELPER
debian-13            Debian 13.8 netinst                        boot-image
ubuntu-26.04         Ubuntu Server 26.04.1 LTS                  boot-image
rocky-10             Rocky Linux 10.3 (network install)         boot-image
freebsd-15.1         FreeBSD 15.1                               boot-image
talos-1.14           Talos Linux 1.14.7 (metal)                 boot-image    yes
flatcar-4757         Flatcar Container Linux 4757.2.4 (stable)  system-image
...
```

**2. Create the VM.** The command prints the ID of the new VM (with `-q`, it prints only the ID):

```sh
VM=$(labctl vm create debian-13 --title "My Debian box" \
  --cpu-count 2 --ram-size 4GiB --disk-size 20GiB -q)
```

**3. Start it.** A running bare VM is a playground run with a single machine called `vm-01` in it.
The `labctl vm start` command prints the ID of this run, and the playground-level commands (`console`, `ssh`, `port-forward`) expect this ID:

```sh
PLAY=$(labctl vm start $VM -q)
```

**4. Start the installer.** This command does the same as the **Start installer** button:
it types the image's boot commands at the boot loader's command line, so that the installer shows up on the serial console:

```sh
labctl playground machine start-installer $PLAY vm-01
```

If the VM is already past its boot menu, add `--reboot` to get back to it.

**5. Attach to the serial console** and go through the installer (press `Ctrl+]` to detach - the VM keeps running):

```sh
labctl console $PLAY
```

When the installer asks, create the root password, install the SSH server, and let it reboot the machine at the end.

**6. Authorize an SSH key.** Log in on the console as root and add a public key of yours to `~/.ssh/authorized_keys`
(pasting into `labctl console` works just fine):

```sh
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAA... you@laptop' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**7. SSH into the VM.** No public IP is needed because `labctl` tunnels the connection:

```sh
labctl ssh $PLAY -u root -i ~/.ssh/id_ed25519
```

**8. Stop the VM** when you're done, and start it again whenever you need it:

```sh
labctl vm stop $VM
labctl vm list
```

```text
VM ID                     TITLE          IMAGE      RESOURCES                     STATUS   LINK
6b26a06706d8b685a30c5d25  My Debian box  debian-13  2 vCPU, 4GiB RAM, 20GiB disk  STOPPED  https://labs.iximiuz.com/bare-vms/6b26a06706d8b685a30c5d25
```

```sh
PLAY=$(labctl vm start $VM -q)    # a new run - with the same disks
```

**9. Delete the VM** when it's no longer needed (add `--force` to skip the confirmation, or to delete a VM that is still running):

```sh
labctl vm delete $VM
```

::remark-box
---
kind: info
---
The run ID changes with every start of the VM, while the VM ID stays the same.
Use the VM ID with `labctl vm ...` commands, and the run ID with everything else.
::

## Unattended installations

Steps 4-6 can be replaced with a single command if the installer supports answer files.
The `start-installer` command takes extra kernel arguments, and they can point the installer at a preseed, Kickstart, or autoinstall config served over HTTP:

```sh
# Debian
labctl playground machine start-installer $PLAY vm-01 \
  --kernel-args "auto=true priority=critical url=http://<host>/preseed.cfg"

# Fedora, Rocky Linux, AlmaLinux, CentOS Stream
labctl playground machine start-installer $PLAY vm-01 \
  --kernel-args "inst.ks=http://<host>/ks.cfg"
```

Put the SSH key and the `console=ttyS0` kernel argument for the installed system into the answer file, and the VM comes up ready for `labctl ssh` without any manual steps.
The arguments are typed as they are at the boot loader's command line, so the boot loader's quoting rules apply. The BSD images don't support extra arguments.

See [Unattended OS Installation](/docs/bare-vms/unattended-installation) for the complete flow, with tested answer files for Debian, Ubuntu, Rocky Linux, and Fedora CoreOS.

## Command cheat sheet

```sh
labctl vm images                    # installers and system disk images
labctl vm create <image> [flags]    # --title, --cpu-count, --ram-size, --disk-size
labctl vm list                      # your VMs and their states (-o json for the details)
labctl vm start <vm-id>             # prints the run ID; --open to open the VM page in the browser
labctl vm stop <vm-id>              # shut down, keeping what's on the disks
labctl vm update <vm-id> [flags]    # --title, --drives, --boot-image
labctl vm clone <vm-id>             # another VM with a copy of the disks
labctl vm delete <vm-id>            # delete the VM for good

labctl console <run-id>             # attach to the serial console
labctl playground machine start-installer <run-id> vm-01
labctl playground machine reboot|stop|restart|reset <run-id> vm-01
labctl playground machine ssh-key <run-id> vm-01
```

::remark-box
---
kind: info
---
AI agents can drive bare VMs, too: the [Labs MCP](/docs/labs-mcp/what-is-labs-mcp) server has tools to create and start VMs, start installers,
and read from and type at the serial console. This is enough for an agent to install an OS on its own.
::
