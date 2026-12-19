---
title: A bare VM alongside managed VMs

name: with-managed-vms
kind: unit
---

A hand-installed machine is often more useful with some company: a client to connect from, a server to deploy to, a jump host, a monitoring box.
Regular managed machines are perfect for these roles - they start in seconds and come with terminals, init tasks, and all the other playground features.

## From the UI

1. Stop the VM and open its page.
2. Click **Use in a playground**.
3. Pick where the VM goes:
   - **A new playground** - an empty one (just this VM, more machines can be added later), or one that starts with the machines of an existing base playground (e.g., `docker` or `k3s`).
   - **One of your playgrounds** - any of your custom playgrounds based on [flexbox](/playgrounds/flexbox).
4. Give the machine a name (this is how it's called in the playground - the VM itself doesn't know about it) and confirm.

The playground's settings page opens next: add or tune the other machines, the networks, and the tabs there, and start the playground as usual.

::remark-box
---
kind: info
---
💡 The total resources of a playground are limited (10 vCPUs, 16 GiB of RAM), so when a VM joins the machines of a base playground, the largest of them are scaled down a little to make room for it.
::

## From a manifest

In a [playground manifest](/docs/custom-playgrounds/first-custom-playground), a bare VM is a machine with the `bareVM` attribute instead of the usual users, drives, and resources -
those are the VM's own. Only the name and the network are set in the playground:

```yaml [manifest.yaml]
kind: playground
name: db-lab
title: Database Lab
playground:
  machines:
    - name: db-01
      bareVM: 6b26a06706d8b685a30c5d25   # labctl vm list
      network:
        interfaces:
          - network: local
    - name: client-01
      users:
        - name: laborant
          default: true
      drives:
        - source: ubuntu-24-04
          mount: /
      network:
        interfaces:
          - network: local
      resources:
        cpuCount: 2
        ramSize: 2GiB
  tabs:
    - kind: serial-console
      machine: db-01
    - kind: terminal
      machine: client-01
  accessControl:
    canList:
      - owner
    canRead:
      - owner
    canStart:
      - owner
```

```sh
labctl playground create db-lab --base flexbox -f manifest.yaml
```

Things to note:

- The base has to be `flexbox` - the only base playground that allows arbitrary machines.
- The `serial-console` tab kind is specific to bare machines; `terminal` tabs for a bare machine work once the SSH access is set up in the VM.
- The access control has to stay owner-only.
- A `labctl playground manifest` dump of such a playground also shows the VM's `kind: bare`, drives, and resources - for reference only: they are changed on the VM, not in the playground.

## Networking

In a playground, the bare VM is attached to the networks you list for it, and gets its address on each of them over DHCP - same as when it runs on its own.
The managed machines can reach it (and it can reach them) by IP address right away.

What a bare VM doesn't get is the name resolution that the platform sets up inside the managed machines: its own hostname is whatever you configured during the installation,
and it knows nothing about the names of its neighbors. Add the entries you need to its `/etc/hosts`.

To take the VM out of a playground, delete the machine in the playground's settings (or remove it from the manifest). The VM itself is not affected.
