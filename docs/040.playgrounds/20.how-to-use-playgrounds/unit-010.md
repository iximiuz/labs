---
title: From the Browser

name: browser
kind: unit
---

Starting a playground from the browser is the easiest way.

1. Navigate to the [Playgrounds](/playgrounds) page.
2. Find a playground you like and click on its card.
3. On the next page, click on the **Start Playground** button.
4. Wait for the playground to warm up and boot (usually 5-60 seconds).
5. Use the opened web terminal with an SSH session to the playground.

::step-video
---
kind: playground
src: /images/playground-tour.mp4
poster: /images/playground-tour.webp
steps:
- at: 0
  title: "Start a playground"
- at: 2.8
  title: "Boot four VMs"
- at: 7.6
  title: "Run kubectl"
- at: 17.9
  title: "Open the explorer"
- at: 24.3
  title: "Explore the cluster"
---
::

Once the playground is up and running, you can run arbitrary shell commands, install software,
build containers, reboot the VMs, and do most other things you can do on a regular Linux server.

Two notable exceptions are:

- You cannot reinstall the operating system of playground VMs
- Upgrading the kernel of playground VMs is not supported yet

If you need an alternative Linux distribution, check the [Linux category](https://labs.iximiuz.com/playgrounds?category=linux)
of the Playgrounds catalog - it has a wide range of Linux distributions to choose from. For more advanced users,
brining your own rootfs image is also supported.

You can also choose between the supported kernel versions during the playground start process.
The currently available kernel versions are:

- **5.10**
- **6.1**
- **6.12** (experimental)
- **6.18** (experimental)

Next to the kernel version, you can pick a **Linux Security Module (LSM)** for each VM - by default, playground VMs boot with none:

- **AppArmor** - for Debian/Ubuntu-based playgrounds
- **SELinux** (permissive or enforcing) - for RHEL-family playgrounds (AlmaLinux, Fedora, Rocky Linux, Podman)

The same choice is available from the command line (`labctl playground start <playground> --lsm apparmor`),
and the LSM of a single VM can be switched later without restarting the whole playground -
via the **Manage Machines** dialog of a running playground or with `labctl playground machine reboot <play-id> <machine> --lsm <lsm>`.