---
title: Standalone bare VM vs. playground

name: standalone-vs-playground
kind: unit
---

A bare VM can run in two ways:

- **On its own** - this is what the **Start** button and `labctl vm start` do. Under the hood, it's still a playground run, just a minimal one: a single machine named `vm-01` and its **Console** tab.
- **As a machine of a playground** - next to regular (managed) machines or other bare VMs, on the playground's networks, with the playground's tabs.

In both cases, it's the same VM with the same disks - a playground only borrows it for the time of a run.
Whatever you change on the disks while the VM runs in a playground is there when you start the VM on its own again, and the other way around.

| | Standalone | In a playground |
|---|---|---|
| Machines | Just the VM (`vm-01`) | Up to 5 machines, bare and managed |
| Start | **Start** on the VM's page, `labctl vm start <vm-id>` | Start the playground, `labctl playground start <name>` |
| Stop | `labctl vm stop <vm-id>` | Stop the playground run, `labctl playground stop <run-id>` |
| Machine name and network | Fixed | Set in the playground |
| CPU, RAM, drives | Set on the VM's page | Set on the VM's page |

## The rules of the game

A bare VM is one machine with one set of disks, and this has a few consequences for the playgrounds it's a part of:

- **The playground is private.** Only you can see and start it - a VM can't be handed out to other users. To share a setup, share the instructions (or the answer file) to reproduce it.
- **One active run at a time.** While the VM is running - on its own or in a playground - it can't be started anywhere else. Stop the current run first.
- **The run is stopped, not destroyed.** Stopping is what saves the VM's disks, so a running playground with a bare VM in it can't be destroyed - stop it first.
  A stopped run also keeps the disks of the other machines of the playground, and can be [restarted later](/docs/playgrounds/persistent-playgrounds).
- **No platform automation for the bare machine.** Init tasks, startup files, and IDE or Explorer tabs can only target the managed machines of the playground. The bare machine gets a **Console** tab - and terminal tabs, after you [set up SSH access](/docs/bare-vms/getting-started#access).
- **A run with a bare VM can't be saved as a custom playground** - clone the VM instead.

::remark-box
---
kind: warning
---
Using bare VMs in playgrounds requires a [paid plan](/pricing): on the free tier, a VM doesn't outlive its first run, so there is nothing to put into a playground.
::
