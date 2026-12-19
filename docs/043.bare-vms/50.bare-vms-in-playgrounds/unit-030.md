---
title: A multi-bare-VM playground

name: multi-vm
kind: unit
---

A playground can have several bare VMs among its machines - handy when the thing you're building is a cluster of hand-installed nodes:
a `kubeadm` cluster on the distro of your choice, a database with replicas, a pair of load balancers with a floating IP, a storage cluster.

Every machine has to be a **separate bare VM** (a VM can be only one machine of a playground), so the fastest way to get a few similar nodes is to install one and clone it:

```sh
# 1. Install the first node and stop it
VM1=$(labctl vm create debian-13 --title "node-01" -q)
# ...start, install, set up SSH, then:
labctl vm stop $VM1

# 2. Clone it twice
VM2=$(labctl vm clone $VM1 -q)
VM3=$(labctl vm clone $VM1 -q)
```

Then put the VMs into one playground - with the **Use in a playground** button (pick the same playground for each VM), or with a manifest:

```yaml [manifest.yaml]
kind: playground
name: bare-cluster
title: Bare Cluster
playground:
  machines:
    - name: node-01
      bareVM: <VM1>
      network:
        interfaces:
          - network: local
    - name: node-02
      bareVM: <VM2>
      network:
        interfaces:
          - network: local
    - name: node-03
      bareVM: <VM3>
      network:
        interfaces:
          - network: local
  tabs:
    - kind: serial-console
      name: Console node-01
      machine: node-01
    - kind: serial-console
      name: Console node-02
      machine: node-02
    - kind: serial-console
      name: Console node-03
      machine: node-03
  accessControl:
    canList:
      - owner
    canRead:
      - owner
    canStart:
      - owner
```

```sh
labctl playground create bare-cluster --base flexbox -f manifest.yaml
```

After the first start, give each clone an identity of its own - the clones are exact copies of the original:

```sh
hostnamectl set-hostname node-02
rm -f /etc/machine-id && systemd-machine-id-setup
rm -f /etc/ssh/ssh_host_* && ssh-keygen -A
reboot
```

A few practical notes:

- **Resources add up.** A playground can have up to 5 machines, 10 vCPUs, and 16 GiB of RAM in total, so size the VMs accordingly when you create them.
- **Console and SSH commands need the machine name** when there is more than one bare VM: `labctl console <run-id> --machine node-02`, `labctl ssh <run-id> --machine node-02 -u root -i ~/.ssh/id_ed25519`.
- **Clones share the original's SSH key**, so terminal tabs work for all the nodes without another round of key authorization.
- **Managed machines can be added, too.** A [managed machine](/docs/bare-vms/bare-vms-in-playgrounds#with-managed-vms) next to the bare nodes makes a convenient admin workstation - with `kubectl`, Ansible, or `talosctl` on it and a terminal that works right away.
- **The VMs start and stop together.** While the playground is running, none of its VMs can be started on their own, and stopping the run stops (and saves) them all.
