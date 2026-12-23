---
title: Running VMs Inside Playground VMs (Nested Virtualization)

name: nested-virtualization-in-playground
kind: unit
---

::remark-box
---
:kind: warning
---

**Playgrounds with nested virtualization are less secure than the regular ones.**

Nested virtualization exposes much more of the host's KVM to the playground VMs.
Guest-to-host escape vulnerabilities have been found in that part of KVM (see [Januscape](https://github.com/V4bel/Januscape) and [Zapscape](https://github.com/V4bel/Zapscape)).
To reduce the risk, playgrounds with nested virtualization run on dedicated servers and have [extra limitations](#limitations).
Don't keep secrets or sensitive data in them.
::

## Motivation

This recipe shows how to run virtual machines **inside** playground VMs -
useful for trying Docker's [sbx](https://docs.docker.com/ai/sandboxes/),
Kubernetes' [Agent Sandboxes](https://github.com/kubernetes-sigs/agent-sandbox),
[Kata Containers](https://katacontainers.io/),
[Incus VMs](https://linuxcontainers.org/incus/), QEMU/KVM workloads,
and other tools that need a hardware-virtualized guest.

By default, iximiuz Labs playground VMs don't see the host's CPU virtualization capabilities (Intel's VMX or AMD's SVM).
This keeps the attack surface small but also makes it impossible to spin up a "real" VM inside a playground.

To unblock nested virtualization use cases, a playground VM can ask for it explicitly with the `nestedVirt` setting.
Such a VM gets VMX/SVM and a working `/dev/kvm`.
The setting works with both VMM backends - [Firecracker](https://firecracker-microvm.github.io/) (the default)
and [Cloud Hypervisor](https://www.cloudhypervisor.org/) - and with every kernel version.

## Turning nested virtualization on

There are three ways to opt into nested virtualization:

**From the UI** - on the playground page, tick the **Nested Virtualization** setting of a VM before starting the playground.

**From the CLI** - pass the `--nested-virt` flag to `labctl playground start`
(add `--backend cloud-hypervisor` to also switch the VMM):

```sh
labctl playground start --nested-virt ubuntu-26-04
```

**In a playground manifest** - set `nestedVirt: true` on the machine:

```yaml
playground:
  machines:
    - name: dev-01
      nestedVirt: true
```

## Limitations

A playground with nested virtualization turned on for at least one of its VMs has the following limitations:

- It can run for **up to 2 hours**, and the time cannot be extended beyond that.
- It **cannot be [persistent](/docs/playgrounds/persistent-playgrounds)**. You can only destroy it, so there is no way to stop it and come back to it later.

If you already have a stopped persistent playground with nested virtualization on, you cannot restart or clone it as is.
Turn nested virtualization off in the playground's settings first. The data on its drives stays intact.

Nested virtualization is also unavailable in [bare VMs](/docs/bare-vms).

These limitations are temporary. They reduce the potential impact of the KVM vulnerabilities until nested virtualization is safe again.

## Example: Kata Containers on Kubernetes

Once the playground is up with nested virtualization on, you can install [Kata Containers](https://katacontainers.io/) on top of the cluster
and use it to launch Pods inside lightweight QEMU VMs (with hardware-assisted CPU virtualization):

1. Start a [Kubernetes Omni](/playgrounds/k8s-omni) playground with nested virtualization on:

```sh
PLAY_ID=$(labctl playground start k8s-omni --nested-virt)
```

2. SSH into the `dev-machine` VM:

```sh
labctl ssh $PLAY_ID
```

3. Install the [official Kata Containers Helm chart](https://kata-containers.github.io/kata-containers/installation/#helm-chart):

```sh
export VERSION=$(curl -sSL https://api.github.com/repos/kata-containers/kata-containers/releases/latest | jq .tag_name | tr -d '"')
export CHART="oci://ghcr.io/kata-containers/kata-deploy-charts/kata-deploy"

helm install kata-deploy "${CHART}" --version "${VERSION}"
```

4. Deploy a sandboxed Pod using the `kata-qemu` runtime class:

```sh
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx-kata-qemu
spec:
  runtimeClassName: kata-qemu
  containers:
    - name: nginx
      image: nginx:alpine
EOF
```

5. Verify that the Nginx's container is running inside a QEMU VM:

```sh
kubectl exec -it nginx-kata-qemu -- uname -a
```

```text
Linux nginx-kata-qemu 6.18.15 #1 SMP Sat May  2 16:07:11 UTC 2026 x86_64 Linux
```

The same setup also lets you experiment with the upcoming [Kubernetes Sandbox CRD](https://github.com/kubernetes-sigs/agent-sandbox) and other agent-sandboxing tooling.

## Example: Incus VMs

Nested virtualization also unlocks Incus's VM mode (`incus launch --vm`),
which can't run in a playground without it:

1. Start an [Incus playground](/playgrounds/incus) with nested virtualization on:

```sh
PLAY_ID=$(labctl playground start incus --nested-virt)
```

2. SSH into the playground's VM:

```sh
labctl ssh $PLAY_ID
```

3. Launch a nested Incus VM:

```sh
incus launch --vm images:ubuntu/24.04 my-vm
```

4. Exec into the nested VM and check the VM's kernel version:

```sh
incus exec my-vm -- uname -a
```

```text
Linux my-vm 6.8.0-111-generic #111-Ubuntu SMP PREEMPT_DYNAMIC Sat Apr 11 23:16:02 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
```

This boots a real VM under Incus inside the playground - convenient for testing kernels, init systems, or any workload that doesn't fit the container model.
