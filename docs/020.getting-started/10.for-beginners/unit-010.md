---
title: For Linux and DevOps Beginners

name: for-beginners
kind: unit
---

## Linux and Containers

At the moment, for a Linux/DevOps beginner, the best place to start at iximiuz Labs is the [hands-on Docker roadmap](/roadmaps/docker).
We recommend solving hands-on challenges from the roadmap,
starting from the top, and always following the links to the theoretical materials that most challenges include.
And of course, don't forget to check the Solution sections if you get stuck or even if you've solved the challenge -
there might be an alternative or simpler way, and the editorial solutions may shed some extra light on what's going on under the hood.

::step-video
---
kind: challenge
src: /images/challenge-solving-docker.mp4
poster: /images/challenge-solving-docker.webp
steps:
- at: 0
  title: "Read the task"
- at: 7.8
  title: "Start the playground"
  speed: 2
- at: 13.2
  title: "Need a hint?"
- at: 24
  title: "Run it in the background"
- at: 31.5
  title: "Read its logs"
- at: 35.2
  title: "Answer the question"
- at: 40.5
  title: "Re-attach to it"
- at: 45.6
  title: "Stop it with Ctrl+C"
- at: 47.8
  title: "Challenge solved!"
---
::

While going through the roadmap materials, you'll get to solve [many practical Linux problems](/challenges?filter=all&category=linux).
Some in the form of complementary challenges, some as subtasks of Docker-focused challenges.
In any case, you'll become much more fluent and confident in using the terminal and operating servers.

::image-box
---
:src: __static__/Roadmap-rev2.png
:alt: Docker Roadmap
:radius: 'lg'
---
Roadmap: [Docker The Hands-on Way](/roadmaps/docker)
::

## Networking

Another beginner-friendly portion of learning materials is the [L2 Networking Fundamentals course](/courses/computer-networking-fundamentals),
augmented by these L3 challenges:

- [Configure Routes to Connect Two Private Networks](/challenges/networking-configure-basic-routing)
- [Enable Internet Access for a Private Network with a NAT Gateway](/challenges/networking-configure-nat-gateway)

The above networking materials can be taken before, after, or in parallel with the Docker roadmap.

After getting through a couple of dozen Docker challenges and studying the networking fundamentals materials,
it's a good time to take the [Container Networking from Scratch](/tutorials/container-networking-from-scratch) tutorial.

::image-box
---
:src: __static__/bridge.png
:alt: Container Networking from Scratch tutorial
---
::

The applicability of the knowledge in it is much broader than just Docker bridge networks -
it's the foundation everyone needs before approaching the more complex Kubernetes networking model,
and it'll also come in handy while learning other virtualization tech
(e.g., Firecracker, QEMU, VirtualBox VMs, Lima, Kata Containers, etc.).

## Kubernetes

For people with prior Linux and container experience, or those who are eager to jump straight into Kubernetes,
we recommend starting with the [How Kubernetes Reinvented Virtual Machines](/tutorials/kubernetes-vs-virtual-machines) tutorial.
This tutorial provides a unique perspective that will help you connect the dots between the traditional VM model,
containers, and orchestrators like Kubernetes.

The next logical step is to take the [Docker Containers vs. Kubernetes Pods](/tutorials/containers-vs-pods) tutorial,
and finally get your hands dirty by solving [practical Kubernetes challenges](/challenges?category=kubernetes&difficulty=easy&difficulty=medium&filter=all).

::slide-show
---
slides:
- image: __static__/vm-service.png
  alt: A group of virtual machines constituting a service.
- image: __static__/deployment-2000-opt.png
  alt: Kubernetes Deployment - a means to replicate Pods.
- image: __static__/canary-2000-opt.png
  alt: A single Kubernetes Service fronting two Deployments.
---
::

## Free-form Experimentation

Finally, we need to emphasise that iximiuz Labs is not a single course but a fully-fledged learning and experimentation platform.
One of the key features of iximiuz Labs is its [Playgrounds](/playgrounds).
In essence, they are remote, preconfigured Linux VMs that are ideal for practicing Linux,
networking, Docker, or Kubernetes in a safe, controlled environment.
Most of the platform's learning materials embed a playground on the side to help you practice what you've just read,
but you can (and should) use standalone playgrounds for your learning tasks, too.

A typical example: while studying system design, you may want to explore the traditional 3-tier web app architecture,
and the best way to do it is to actually deploy an API server,
a database, and a client and explore how they interact with each other.
Luckily, there are some really good sample application collections, which you can deploy to your playground -
see [Awesome Docker Compose samples](https://github.com/docker/awesome-compose) or [Kubernetes application examples](https://github.com/kubernetes/examples).
Plus, you can find some inspiration by browsing our [Community Playgrounds](/playgrounds?filter=community) catalog.