---
title: Console, SSH, and ports

name: access
kind: unit
---

There are two ways into a bare VM: the serial console, which is always there, and SSH, which works once the installed system runs an SSH server.

## Serial console

The console needs nothing from the system inside the VM - not even a network - so it works from the firmware's very first line, boot menus and installers included.

- **In the browser** - the **Console** tab of the VM page.
- **From your terminal** - `labctl console <run-id>` (detach with `Ctrl+]`).

If the console stays silent after the boot menu, the system is most likely printing to a screen that the VM doesn't have.
On Linux, press `e` at the GRUB menu and add `console=ttyS0` to the end of the kernel command line (the line starting with `linux`), then press `Ctrl+X` to boot.
To make the fix permanent, add the same argument to the boot loader's configuration of the installed system
(e.g., `GRUB_CMDLINE_LINUX` in `/etc/default/grub`, followed by `update-grub` or `grub2-mkconfig`).

## SSH

Nothing in a bare VM is set up by the platform, so the keys are yours to manage. There are two of them to know about:

- **The VM's key** - what the web terminals log in with. Its public half is shown in the **Set up SSH access** dialog
  (and printed by `labctl playground machine ssh-key <run-id> vm-01`). Authorize it for every user you want to open terminal tabs as.
- **Your own key** - what `labctl ssh` logs in with. Authorize any public key of yours in the VM and pass its private half with `-i`:

```sh
labctl ssh <run-id> -u root -i ~/.ssh/id_ed25519
```

Without `-i`, `labctl` uses its own key, `~/.ssh/iximiuz_labs_user`. If you authorize this one in the VM, `labctl cp` and `labctl ide` start working as well.

Regular SSH clients and the tools built on top of them (`scp`, `rsync`, Ansible, VS Code Remote) can reach the VM through `labctl ssh-proxy`:

```sh
labctl ssh-proxy <run-id> --user root -i ~/.ssh/id_ed25519
```

See [How to SSH into Playgrounds](/docs/playgrounds/how-to-ssh) for more details on the SSH access.

::remark-box
---
kind: info
---
💡 Logging in as root with a key works with OpenSSH's default `PermitRootLogin prohibit-password` setting, so there is usually nothing to change in `sshd_config`.
::

## Ports

Services running in a bare VM can be reached the same way as in any other playground:

- [Expose an HTTP(S) port](/docs/playgrounds/expose-http-ports) to get a public URL for a web app running in the VM.
- [Forward a local port](/docs/playgrounds/forward-local-ports) with `labctl port-forward <run-id> -L 8080:80` - this works for any port the VM listens on at its own address, even without an SSH server in the VM.
- [Forward a remote port](/docs/playgrounds/forward-remote-ports) through the VM's SSH server: `labctl port-forward <run-id> -u root -i ~/.ssh/id_ed25519 -R 9090:127.0.0.1:3000`.

## What doesn't work

Since no platform agent runs inside a bare VM, the features that rely on it are not available:
init tasks and startup files, the IDE and Explorer tabs, and streaming the system journal to the Play Debug Console.
The serial console and - once you set it up - SSH cover everything else.
