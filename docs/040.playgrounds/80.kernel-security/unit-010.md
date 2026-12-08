---
title: Kernel Security Modules (LSM)

name: kernel-security
kind: unit
---

Every playground VM boots with a list of Linux Security Modules (LSM) - the same comma-separated list a regular Linux server
takes in its `lsm=` kernel boot parameter. Three settings control it, per machine:

| Setting | Default | What it does |
|---|---|---|
| `lsm` | `landlock,lockdown,yama,integrity` | The list of security modules the kernel boots with. |
| `selinux` | `permissive` | The SELinux mode, `permissive` or `enforcing`, for a machine with `selinux` in the list. |
| `lockdown` | - (none) | The kernel lockdown mode to boot with: `integrity` or `confidentiality`. |

The default list has the modules that every mainstream distro enables, and neither AppArmor nor SELinux.

## The LSM list

The supported modules are `landlock`, `lockdown`, `yama`, `safesetid`, `integrity`, `selinux`, `smack`, `tomoyo`, `apparmor`, and `bpf`
(`capability` is always on and doesn't need to be listed). The list is validated and put into the kernel's order,
and at most one of `selinux`, `smack`, and `apparmor` can be in it.

To get what a stock install of a particular distro boots with, extend the default list:

| List | Matches |
|---|---|
| `landlock,lockdown,yama,integrity,apparmor` | Ubuntu and Debian |
| `landlock,lockdown,yama,integrity,selinux,bpf` | Fedora and the RHEL family |
| `landlock,lockdown,yama,integrity,bpf` | Arch Linux |

## AppArmor and SELinux

Unlike the other modules, AppArmor and SELinux need userspace support from the machine's root drive image:

- **AppArmor** works with the Debian/Ubuntu-family images: `ubuntu-*`, `debian-*`, `kali-linux`, and based on them `docker`, `k3s`, `kubernetes`, and most other official images.
  The profiles shipped by the image are loaded at boot.
- **SELinux** works with the RHEL-family images: `almalinux`, `fedora`, `rockylinux`, and `podman`.
  It boots `permissive` (denials are logged but not enforced) unless the `selinux` setting says `enforcing`.
- **Neither** works with `alpine`, `archlinux`, `nixos`, and `opensuse-tumbleweed` - a list with `apparmor` or `selinux` is rejected for them.

For a [custom rootfs image](/docs/custom-playgrounds/custom-rootfs#image-requirements), the platform can't tell the family in advance -
the machine fails to start if the image lacks the requested module's userspace.

::remark-box
---
kind: info
---
The first boot with SELinux on a filesystem that isn't labeled yet (a custom image, or a persistent playground
that was running with SELinux off) relabels it, which makes that boot noticeably longer and includes an extra automatic reboot.
::

## Kernel lockdown

The `lockdown` setting boots the kernel in a [lockdown](https://man7.org/linux/man-pages/man7/kernel_lockdown.7.html) mode
(the kernel's `lockdown=` parameter; it needs `lockdown` in the LSM list, which the default has):

- `integrity` stops even root from modifying the running kernel (unsigned modules, `/dev/mem`, kexec).
- `confidentiality` also stops root from reading the kernel's memory (kprobes, most of BPF tracing).

Without the setting, the kernel isn't locked down.

## Yama and ptrace

With `yama` in the list (the default), `ptrace` follows the distro's stock setting. Where the distro restricts it (Ubuntu, for one),
a non-root user can trace only its own child processes: `strace -p <pid>` and `gdb -p <pid>` of an unrelated process
need `sudo` (or `sudo sysctl kernel.yama.ptrace_scope=0`).

## Where to set it

**When starting a playground from the browser** - in the playground's settings, next to the kernel version:
pick one of the ready-made lists or type in a list of your own, then choose the SELinux and lockdown modes.

**When starting a playground from the command line:**

```sh
labctl playground start fedora \
    --lsm landlock,lockdown,yama,integrity,selinux,bpf \
    --selinux enforcing

labctl playground start ubuntu-24-04 \
    --lockdown integrity
```

**In a manifest** of a [custom playground](/docs/custom-playgrounds/manifest-reference#machines), or in the `playground` section of a tutorial, challenge, or lesson -
under the machine's `kernel` (with or without a `kernel.source`):

```yaml
machines:
  - name: dev-machine
    kernel:
      lsm: landlock,lockdown,yama,integrity,selinux
      selinux: enforcing
      lockdown: integrity
```

**On a running playground** - a single machine can be rebooted with other settings, without restarting the whole playground.
In the browser, use the **Manage Machines** dialog. From the command line:

```sh
labctl playground machine reboot <play-id> <machine> \
    --lsm landlock,lockdown,yama,integrity,apparmor

labctl playground machine restart <play-id> <machine> \
    --lsm none   # back to the default list
```

The `--lsm` flag changes only the list (the machine keeps its SELinux and lockdown modes). Without the flag, the machine keeps everything as is.
The current list of every machine is shown by `labctl playground status <play-id>`.
