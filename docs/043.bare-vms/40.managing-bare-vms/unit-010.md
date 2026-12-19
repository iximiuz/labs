---
title: Power controls

name: power
kind: unit
---

A bare VM has the same controls as a physical server: a power button and a reset button.
You'll find them on the **Machine** tab of the VM page (**Manage machine** in the `···` menu), and in the `labctl playground machine` commands.

| Action | What it does | CLI |
|---|---|---|
| **Reboot** | Presses the power button, waits for the OS to shut down, starts the VM again | `labctl playground machine reboot <run-id> vm-01` |
| **Stop** | Presses the power button and leaves the VM powered off (the run keeps going) | `labctl playground machine stop <run-id> vm-01` |
| **Start** | Powers a stopped VM on | `labctl playground machine restart <run-id> vm-01` |
| **Reset** | Restarts the VM at once, without asking the OS - the reset button of a PC | `labctl playground machine reset <run-id> vm-01` |

Since there is no platform agent in the guest, **Reboot** and **Stop** can only signal the OS through the (virtual) power button.
The OS gets 90 seconds to shut down gracefully (tune it with `--grace-period`), and after that the power is cut.

Not every system reacts to the power button: installers, live systems, and boot menus usually don't, and neither does OpenBSD.
Hence two rules of thumb:

- **Whenever possible, run `reboot` or `poweroff` from inside the VM** - it's faster and safer for the filesystems. A powered-off VM is started again with the **Start** button.
- **If the VM hangs or sits in a boot menu, use Reset** - there is nothing to shut down gracefully anyway.

## Stopping the machine vs. stopping the VM

Don't confuse powering the machine off with stopping the bare VM as a whole:

- A **powered-off machine** still belongs to an active run: it keeps its place on the server, and can be powered on in a second.
- A **stopped VM** (the **Stop** option of the page's power button, or `labctl vm stop <vm-id>`) has no active run: its disks are saved to the platform's storage, and the next start of the VM restores them.

The saved disks of a stopped VM count towards your storage quota (100 GiB), together with your persistent playground runs and custom playgrounds.
The usage of each VM is shown on the [dashboard](/dashboard#playgrounds/bare-vms).
