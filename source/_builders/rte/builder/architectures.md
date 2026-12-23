---
layout: default
title: amd64 and arm64
parent: AnsibleForms builder
nav_order: 4
---

# amd64 and arm64
{: .no_toc }

Build images for both architectures from one host
{: .fs-6 .fw-300 }

---

For administrators whose jobs run on amd64, on arm64 or on both.

An execution environment's `arch` says what it is built for: `all` (the default) makes one image for amd64 and arm64. The builder builds its host's own architecture natively; the other one is emulated with QEMU, which the host needs registered once:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Run it again after the host restarts, or start it with the host. Emulated builds are slower, often several times, when pip compiles a package that has no wheel for that architecture. Without QEMU, a build that needs it stops and says so: set the execution environment's `arch` to the host's own, or register QEMU. On Kubernetes, register it on the nodes the builder runs on. A [native builder](../../installation/installer.html#a-native-builder) needs none of it: its BuildKit brings its own QEMU emulators.
