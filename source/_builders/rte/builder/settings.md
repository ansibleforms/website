---
layout: default
title: Settings
parent: AnsibleForms builder
nav_order: 5
---

# Settings
{: .no_toc }

The builder's environment variables, and builds in parallel
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: what a builder reads when it starts, and how many builds it runs at once.

---

## Settings

Each setting is an environment variable of the builder's container; only `CONTROLLER_URL` and `RTE_TOKEN` are required.

| Variable | What it sets |
|---|---|
| `CONTROLLER_URL` | The controller's address, as people open it |
| `RTE_NAME` | Its name under **Builders** (default `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | The token of its credential, at least 16 characters |
| `RTE_JOIN_TOKEN` | Only for a builder not added under **Builders** first: a join token that approves it the first time |
| `CONTROLLER_TLS_VERIFY` | `0` accepts the controller's self-signed certificate, in one trusted network only |
| `NODE_EXTRA_CA_CERTS` | A PEM file with the CA that signed the controller's certificate, for a private one |
| `BUILDKIT_HOST` | Another BuildKit to build with; empty, its own rootless one |
| `BUILDKIT_SNAPSHOTTER` | Under rootless Podman only: its buildkitd's snapshotter (`overlayfs`), `native` or `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Its spool, its builds' files and BuildKit's cache (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | How many builds it runs at once (1), while its page's **Max concurrent builds** is left unchanged |
| `HTTPS_PROXY`, `NO_PROXY` | The proxy it dials the controller through. The steps of a build (`apt-get`, `pip`, `ansible-galaxy`) do not get it: they need a way out of their own |
| `PORT` | Its `/live` and `/ready` (8000) |
| `LISTEN_HOST` | The address `/live` and `/ready` listen on (every one, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (default), `warning` or `error` |

---

## Builds in parallel

A builder runs one build at a time by default; the others wait as running jobs for a free slot, and fail after `RTE_QUEUE_MINUTES` (60 by default). To build in parallel, add builders, or raise **Max concurrent builds** on the builder's **Settings** tab (Connections > Builders > the builder), on a host with the CPU, memory and disk for them: each build pulls its base images and installs its collections and packages, and the other architecture runs under QEMU, much slower. The field shows 1, or the builder's own `BUILDER_MAX_JOBS` when it sets one; a number saved there wins over `BUILDER_MAX_JOBS` and reaches the builder at once, without a restart.

---

## The builder's page

A builder of **Settings > Connections > Builders** opens on a page of its own, with **Test connection**, **Delete** and **Save** at the top:

| Tab | What it holds |
|---|---|
| Details | Its name, its description, its connection and its version, then **Enabled**: turned off, no build goes to it, and it stays connected |
| Settings | **Max concurrent builds** |
| Credentials | The AnsibleForms credential whose token it signs in with |
| Builds | The builds it ran, each with its image, the reference it was pushed as and its status; a row opens the build's job |

A build goes to the builder that is online with the fewest builds running, and is refused when none is online.
