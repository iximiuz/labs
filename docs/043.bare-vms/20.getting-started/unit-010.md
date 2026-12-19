---
title: Your first bare VM in the browser

name: browser
kind: unit
---

The life of a bare VM always follows the same steps:

1. **Create** the VM - pick an installer (or a ready system disk image) and size the machine.
2. **Install** the OS through the serial console.
3. **Set up SSH access** to get regular web terminals and `labctl ssh`.
4. **Use** the machine like any other server.
5. **Stop** it when you're done, and **start** it again later - with its disks exactly as you left them.

Here is the whole flow in three and a half minutes, with Ubuntu Server as an example:

::step-video
---
kind: playground
src: __static__/bare-vm-ubuntu.mp4
poster: __static__/bare-vm-ubuntu.webp
steps:
- at: 0
  title: "Create a VM"
- at: 26.5
  title: "Start the installer"
- at: 32.5
  title: "Install Ubuntu"
- at: 72.5
  title: "Boot from the disk"
- at: 89.5
  title: "Set up SSH access"
- at: 118.3
  title: "Use it like any other server"
- at: 146.8
  title: "Attach from your own terminal"
- at: 163.3
  title: "Stop the VM"
- at: 181.1
  title: "Start, clone, or reuse it later"
- at: 198.6
  title: "Pick up where you left off"
---
::

## Create the VM

Open [/new/bare-vm](/new/bare-vm) (or pick **Bare VM** on the [/new](/new) page) and make three choices:

- **Installer or disk image** - the images are grouped by family: Debian, Ubuntu, Red Hat family, Alpine, openSUSE, Arch, BSD, Network boot, and Container OS.
- **Machine** - up to 4 vCPUs, 8 GiB of memory, and a 100 GiB disk.
- **Title** (optional) - how the VM is listed on your dashboard.

Click **Create and start**. The first start of an image on a server may take a minute or two - the image has to be downloaded, and the boot screen shows the progress.

## Install the OS

The VM page opens with two panes: the **Console** tab (the VM's serial console) on the left and the **Getting started** guide for the picked image on the right.

Since the VM has no screen, the installer has to be told to use the serial console. For most images, this takes a single click:
press **Start installer** in the guide while the boot menu is still on the screen, and the platform types the right boot commands for you.
If the VM is already past its boot menu, the button turns into **Reboot & start installer**.

From this point on, it's the stock installer of the OS - follow its prompts in the Console tab.
Two pieces of advice that apply to almost every installer:

- **Say yes to the SSH server** when the installer offers one - you'll need it in the next step.
- **Install to `/dev/vda`** - it's the VM's (blank) system disk.

When the installer finishes and reboots the machine, the VM boots from its disk - log in on the console with the credentials you've just created.

See [How to Install an OS](/docs/bare-vms/installing-an-os) for the per-system walkthroughs.

## Set up SSH access

The serial console is good enough for an installer, but for day-to-day work you'll want regular terminals.
Click **Set up SSH access** in the guide and follow the dialog:

1. Make sure an SSH server is running in the VM (`openssh-server` on most distros).
2. Copy the command from the dialog and run it on the console **as the user you want to log in as** - it adds the VM's own public key to `~/.ssh/authorized_keys`.
3. Type the login name and click **Open terminal**.

From now on, terminal tabs can be opened for this VM just like for any other playground machine.
The key stays with the VM (and with its clones), so this needs to be done only once.

## Stop and start again

When you're done, click the power button in the top right corner of the page and pick **Stop**:
the platform presses the VM's power button, waits for the OS to shut down, and saves the disks.
For a clean shutdown of a system that doesn't react to the power button, run `sudo poweroff` in the VM first.

A stopped VM keeps its disks. You'll find all your VMs on the dashboard, under [Playgrounds → Bare VMs](/dashboard#playgrounds/bare-vms):
from there (or from the VM's own page), a VM can be started again, cloned, reconfigured, or deleted.

::remark-box
---
kind: warning
---
Mind the difference between the two options of the power button: **Stop** keeps what's on the VM's disks for later, while **Destroy** permanently deletes the VM, with everything on its disks.
On the free tier, there is nothing to keep: stopping the VM is the end of it.
::
