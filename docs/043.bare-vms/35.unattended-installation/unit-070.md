---
title: A standalone VM, reinstalling, and troubleshooting

name: standalone
kind: unit
---

## A standalone VM and a public URL

A helper machine on the same network is convenient but optional: the installer only needs a URL it can download the answer file from.
A bare VM has internet access, so for a VM that runs on its own (the only option on the free tier), any public HTTP or HTTPS URL works.

One way to get such a URL is to [expose the port](/docs/playgrounds/expose-http-ports) of a web server running in another playground:

```sh
# In any playground with the answer files served on port 80
labctl expose port <helper-run-id> 80 --public
```

```text
HTTP port helper-01:80 exposed as https://<helper-run-id>-cc5aa9.node-eu-14f6.iximiuz.com
```

Then the whole installation takes four commands:

```sh
VM=$(labctl vm create debian-13 --disk-size 10GiB -q)
PLAY=$(labctl vm start $VM -q)

labctl playground machine ssh-key $PLAY vm-01     # put this key into the answer file

labctl playground machine start-installer $PLAY vm-01 \
  --kernel-args "auto=true priority=critical hostname=debian-solo url=https://<public-host>/preseed.cfg"
```

About 3 minutes later, the installed system accepts SSH connections:

```sh
labctl ssh $PLAY -u root -- hostname
```

```text
debian-solo
```

::remark-box
---
kind: warning
---
Anyone who knows (or guesses) a public URL can read the file. An answer file with password hashes is better served from a machine of the same playground,
and a file with real secrets in it shouldn't be put on a public URL at all.
::

## Reinstalling

The boot image stays attached to the VM after the installation, so the same command reinstalls the system at any time.
The `--reboot` flag restarts the VM, boots it from the image instead of the disk, and starts the installer:

```sh
labctl playground machine start-installer $PLAY fcos-01 --reboot \
  --kernel-args "coreos.inst.install_dev=/dev/vda coreos.inst.ignition_url=http://172.16.0.2/fcos.ign coreos.inst.insecure"
```

This gives a quick loop for developing an answer file: edit the file on the helper, run the command, and check the result a few minutes later.
The web server reads the file anew on every request, so there is nothing to restart.

## Troubleshooting

An unattended installation that goes wrong usually stops and waits for an answer on the console instead of failing. There are three places to look at:

- **The web server's log** (`/tmp/http.log` on the helper). No request from the VM means that the kernel arguments didn't make it to the installer (a typo, or a missing quote), or that the URL is wrong. A `404` means a wrong path.
- **The live console.** The `labctl console <run-id> --machine <machine>` command shows where the installer is, and lets you answer the question it's stuck at.
- **The console history.** The `labctl playground machine console <run-id> <machine>` command prints everything the VM has printed, one section per boot. Look here for an error message that has already scrolled away.

The usual suspects:

| Symptom | Likely cause |
|---|---|
| The installer starts in its interactive mode | The answer file wasn't found: check the URL and, for Ubuntu, the quotes around `ds=...` and the trailing slash |
| The installer stops at a question in the middle | The answer is missing from the file (or misspelled) |
| `start-installer` fails with `Invalid kernelArgs` | The arguments have to be printable ASCII, and the complete kernel command line has to fit into 512 characters - shorten the URL |
| The installation finished, but `labctl ssh` is refused | The key (or the user) in the answer file is not the one `labctl ssh` logs in with - check the `-u` and `-i` flags |
| The installed system prints nothing on the console | `console=ttyS0` didn't make it to the installed system (see [Fedora CoreOS](/docs/bare-vms/unattended-installation#fedora-coreos)) |
