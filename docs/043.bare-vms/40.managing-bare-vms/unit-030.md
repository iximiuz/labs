---
title: Drives

name: drives
kind: unit
---

A new bare VM has two drives: the system disk and the boot image it was created with (or just the system disk, if it was made from a system image).
You can change this set while the VM is stopped - click **Drives** on the VM's page, or use `labctl vm update --drives`.

What can be done:

- **Add blank disks** - to practice partitioning, LVM, software RAID, or filesystems. New disks need to be set up from inside the VM.
- **Attach or detach boot images** - detach the installer when it's no longer needed, or attach another one to [rescue or reinstall](/docs/bare-vms/managing-bare-vms#reboot-into-installer) the system.
- **Pick another system disk** - any disk can be made the system disk. The previous one becomes a regular disk and keeps its data.
- **Reorder the drives** - mind that the order defines the device names in the VM (`vda`, `vdb`, ...) and the order the firmware tries the boot images in.
- **Remove disks** - removing a disk deletes all the data on it.

In the CLI, the `--drives` flag lists **all** the drives of the VM in the desired order, the system disk first. Each drive is one of:

- `N` - the VM's existing drive number `N`, as it is (`0` is the system disk, see `labctl vm list -o json`)
- `disk:SIZE` - a new blank disk
- `image:NAME` - a boot image

```sh
# Add two 10 GiB disks to a VM with a system disk and a boot image
labctl vm update <vm-id> --drives 0,1,disk:10GiB,disk:10GiB

# Detach the boot image, keep the system disk only
labctl vm update <vm-id> --drives 0

# Make the second disk the system disk
labctl vm update <vm-id> --drives 1,0
```

::remark-box
---
kind: warning
---
A drive left out of the `--drives` list is removed. For a disk, this means losing everything on it.
::

A single disk can be up to 100 GiB, and so can all the disks of a VM together. The CPU and memory of a VM are set when it's created.
