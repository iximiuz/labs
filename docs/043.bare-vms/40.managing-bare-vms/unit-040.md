---
title: Clone and delete

name: clone-and-delete
kind: unit
---

## Clone

A clone is another VM with a copy of the original's disks, as they were when the VM was last stopped.
Click **Clone** on the page of a stopped VM (or on the dashboard), or run:

```sh
labctl vm clone <vm-id>
```

Clones come in handy in a few situations:

- **Checkpoints** - clone the VM before a risky exercise (repartitioning, a kernel upgrade, a boot loader experiment). If things go wrong beyond repair, delete the broken VM and carry on with the clone.
- **Golden images** - install and configure a system once, then clone it every time you need a fresh copy.
- **Fleets** - clone a VM a few times and put the clones into [one playground](/docs/bare-vms/bare-vms-in-playgrounds#multi-vm).

The clone inherits the SSH key of the original, so its terminal tabs work right away.
It also inherits everything else that should be unique per machine - the hostname, the machine ID, the SSH host keys - so change those if the clones are going to talk to each other.

## Delete

Deleting a VM is permanent: the VM goes away with everything on its disks.
Click **Delete** on the page of a stopped VM (or on the dashboard), or run:

```sh
labctl vm delete <vm-id>
```

Good to know:

- A running VM has to be stopped first. `labctl vm delete --force` skips this step (and the confirmation), destroying a VM that is running on its own as it is.
- A VM that came with a playground of its own (e.g., [Talos Linux](/docs/bare-vms/installing-an-os#talos)) is deleted together with that playground.
- A VM that you made a machine of other playgrounds can't be deleted until it's removed from them.

## Limits

- Up to 4 vCPUs, 8 GiB of RAM, and 100 GiB of disk space per VM.
- Up to 50 bare VMs per account - in practice, the storage quota (100 GiB for the saved disks of all your VMs, persistent runs, and custom playgrounds) is what sets the limit.
- A bare VM runs in one place at a time: start it again only after its current run is stopped.
- On the free tier, nothing is kept: the VM is gone as soon as its run ends.
