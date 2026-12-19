---
title: What is a bare VM

name: what-is-a-bare-vm
kind: unit
---

A regular playground machine is a **managed VM**: the platform supplies the kernel and builds the root filesystem from an image
that comes prepared for it - with an SSH server for the web terminals to log in through, and a small agent that runs init tasks and powers the rest of the conveniences.
This is what makes playgrounds start in seconds - but it also means that the boot process, the kernel, and the disk layout are not yours to change.

A **bare VM** is the opposite: a virtual machine with nothing preinstalled and nothing managed inside.
It boots like a physical server - UEFI firmware first, then a boot loader, then whatever kernel that boot loader loads -
and you get it with a blank disk and an installer image attached.
You pick the OS, run its stock installer, choose the disk layout, create the users, and set up SSH access.
From the firmware's first line to the login prompt, everything is under your control.

| | Managed VM | Bare VM |
|---|---|---|
| Boot | A platform-supplied kernel, started directly | UEFI firmware → boot loader → the OS's own kernel |
| System | A ready-to-use rootfs image | A blank disk plus an installer (or a ready system disk image) |
| OS choice | Linux images from the [catalog](https://github.com/iximiuz/labs/tree/main/playgrounds) or [your own OCI image](/docs/custom-playgrounds/custom-rootfs) | Any OS with an installer that can run on a serial console - Linux, BSD, immutable container OSes |
| First access | Web terminal (and `labctl ssh`) out of the box | Serial console; SSH after you set it up |
| Automation | [Init tasks](/docs/custom-playgrounds/init-tasks), startup files, IDE and other [tabs](/docs/custom-playgrounds/ui-tabs) | None - nothing of the platform runs in the guest |
| Lifecycle | A fresh copy on every playground start | Your own machine: stop it, start it later, clone it |

A few important facts about Bare VMs:

- **The VM has no screen** - only a serial console, which the playground page shows in the **Console** tab. Until the installed system runs an SSH server, the console is the only way in.
- **The VM gets its network settings over DHCP**, so installers configure the network on their own and can download packages right away.
- **Disks are regular virtio block devices** (`/dev/vda`, `/dev/vdb`, ...) that you partition and format yourself. The firmware settings (the UEFI boot entries) are kept between restarts, too.
- **The machine is x86-64 and boots via UEFI.** Secure Boot and legacy BIOS boot are not available.
- **A bare VM runs in one place at a time** - it's one machine with one set of disks, not a template to start copies from.

::remark-box
---
kind: warning
---
On the free tier, a bare VM lives for a single run - once it's stopped, the VM is gone, with everything on its disks (and the VM may get less CPU, memory, and disk than you ask for).
[Paid plans](/pricing) keep the disks of a stopped VM, so you can come back to it later, and let you use bare VMs as [machines of your playgrounds](/docs/bare-vms/bare-vms-in-playgrounds).
::
