---
title: "Debian: preseed"

name: debian
kind: unit
---

The Debian installer takes its answers from a **preseed** file: one line per question, in the `<owner> <question> <type> <value>` format.
The file below installs a minimal Debian with an SSH server on the whole `/dev/vda` disk, with root as the only account:

```text [preseed.cfg]
# Locale and keyboard
d-i debian-installer/locale string en_US.UTF-8
d-i keyboard-configuration/xkb-keymap select us

# Network: DHCP on the only NIC
d-i netcfg/choose_interface select auto

# Mirror
d-i mirror/country string manual
d-i mirror/http/hostname string deb.debian.org
d-i mirror/http/directory string /debian
d-i mirror/http/proxy string

# Accounts: root only (the hash comes from "openssl passwd -6")
d-i passwd/root-login boolean true
d-i passwd/make-user boolean false
d-i passwd/root-password-crypted password $6$...

# Clock (the VM has no hardware clock - keep NTP on)
d-i clock-setup/utc boolean true
d-i time/zone string UTC
d-i clock-setup/ntp boolean true

# Disk: the whole /dev/vda, one root partition (plus the ESP and swap)
d-i partman-auto/disk string /dev/vda
d-i partman-auto/method string regular
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true

# Packages
d-i apt-setup/cdrom/set-first boolean false
tasksel tasksel/first multiselect standard, ssh-server
d-i pkgsel/include string curl
popularity-contest popularity-contest/participate boolean false

# Boot loader
d-i grub-installer/only_debian boolean true
d-i grub-installer/bootdev string /dev/vda

# SSH keys for root: the VM's key (web terminals) and labctl's key
d-i preseed/late_command string \
  mkdir -p -m 700 /target/root/.ssh; \
  echo 'ssh-ed25519 AAAA... iximiuz-labs@debian-01' >> /target/root/.ssh/authorized_keys; \
  echo 'ssh-ed25519 AAAA... you@laptop' >> /target/root/.ssh/authorized_keys

# Reboot without asking
d-i finish-install/reboot_in_progress note
```

Start the installer:

```sh
labctl playground machine start-installer $PLAY debian-01 --reboot \
  --kernel-args "auto=true priority=critical hostname=debian-auto url=http://172.16.0.2/preseed.cfg"
```

What the arguments do:

- `auto=true` - delays the locale and keyboard questions until the network is up and the preseed file is loaded.
- `priority=critical` - makes the installer ask only the questions that have no default (the file answers those).
- `url=...` - sets the location of the preseed file.
- `hostname=debian-auto` - sets the hostname. The installer configures it together with the network, before it downloads the file, so the hostname has to come from the command line.

About 3 minutes later, the VM reboots into the installed system:

```text
Debian GNU/Linux 13 debian-auto ttyS0

debian-auto login:
```

Good to know:

- **The console keeps working after the installation** - the installer copies `console=ttyS0` to the kernel command line of the installed system.
- **The `late_command` script runs in the installer's environment**, with the new system mounted at `/target`. Prefix a command with `in-target` to run it inside the new system instead (e.g., `in-target systemctl enable <unit>`).
- **A preseed file is not validated**: a misspelled question is silently ignored, and the installer stops to ask it on the console. If the installation doesn't finish in a few minutes, attach with `labctl console` and look at what it's waiting for.
- The complete list of the questions is in the [example preseed file](https://www.debian.org/releases/stable/example-preseed.txt) of the Debian installation guide.
