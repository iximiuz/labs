---
title: "Ubuntu Server: autoinstall"

name: ubuntu
kind: unit
---

The Ubuntu Server installer (Subiquity) is configured with an **autoinstall** config.
The installer gets the config through cloud-init, as the `autoinstall` section of a `user-data` file. With the `nocloud` data source, cloud-init downloads its files from a directory on an HTTP server,
so the helper has to serve a directory with two files:

```text
www/ubuntu/
├── meta-data     # empty, but it has to be there
└── user-data
```

```yaml [ubuntu/user-data]
#cloud-config
autoinstall:
  version: 1
  identity:
    hostname: ubuntu-auto
    username: laborant
    password: '$6$...'            # openssl passwd -6
  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - ssh-ed25519 AAAA... iximiuz-labs@ubuntu-01
      - ssh-ed25519 AAAA... you@laptop
  storage:
    layout:
      name: direct                # or "lvm"
      match:
        path: /dev/vda
  late-commands:
    - echo 'laborant ALL=(ALL) NOPASSWD:ALL' > /target/etc/sudoers.d/laborant
  shutdown: reboot
```

```sh
mkdir -p www/ubuntu && touch www/ubuntu/meta-data
```

Start the installer:

```sh
labctl playground machine start-installer $PLAY ubuntu-01 --reboot \
  --kernel-args "autoinstall 'ds=nocloud;s=http://172.16.0.2/ubuntu/'"
```

Two details in this command are easy to get wrong:

- **The single quotes around `ds=...` are required.** The arguments are typed at GRUB's command line, where an unquoted `;` ends the command.
- **The URL has to end with a slash.** Cloud-init appends the file names (`user-data`, `meta-data`) to it as they are.

The `autoinstall` argument lets the installer wipe the disk without asking for a confirmation.

The installation takes 6-7 minutes, and booting the installer's live system is the slowest part. Ubuntu doesn't set a root password, so log in as the user from the `identity` section:

```sh
labctl ssh $PLAY --machine ubuntu-01 -u laborant -- 'hostname; sudo -n id -u'
```

```text
ubuntu-auto
0
```

Good to know:

- **Give the VM 4 GiB of RAM** - the live system of the installer runs from memory.
- **The `storage.layout.match` section matters**: the installer image is a disk, too, and the target should be named explicitly.
- **The `404` responses for `vendor-data` and `network-config` in the web server's log are expected** - cloud-init looks for these optional files (and retries for a few seconds) before it moves on.
- **The console keeps working after the installation** - the installer copies `console=ttyS0` to the kernel command line of the installed system.
- The [autoinstall reference](https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html) lists all the sections of the config and their defaults.
