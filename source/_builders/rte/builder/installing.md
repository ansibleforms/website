---
layout: default
title: Installing and joining
parent: AnsibleForms builder
nav_order: 1
---

# Installing and joining
{: .no_toc }

Three ways to install a builder, and three ways to let it in
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: put a builder on a host, and connect it to the controller.

---

## Installing it

A builder dials the controller and the registries it pushes to; nothing needs to reach it. Install it one of three ways:

| How | Where it is described |
|---|---|
| The installer | [A builder](../../installation/installer.html#a-builder): `--role builder`, on Docker, Podman, Kubernetes or directly on the server, with BuildKit as a root service |
| The Helm chart | [A builder on Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): the chart's builder mode, `builder.enabled` |
| By hand | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) or [Podman](docker.html#podman) |

The installer and the chart give the builder a token of their own and let it ask to join, or join with a join token: see [Joining the controller](#joining-the-controller).

---

## Joining the controller

The controller lets a builder in one of three ways, as it does a [runner](../../runners/list.html#asking-to-join).

| Way | How |
|---|---|
| Added first | Open **Settings > Connections > Builders** and click **Add builder**: give it a name and an AnsibleForms credential (**Add credential** under the list makes one, with a token of at least 16 characters). Start the builder with that name as `RTE_NAME` and the credential's token as `RTE_TOKEN`: it connects at once |
| Approved by an admin | Started with a name and a token of its own, the builder asks to join and waits. An admin approves it in the notice above the list under **Builders**, after checking that the fingerprint shown is the one the installer printed |
| With a join token | A [join token](../../runners/list.html#join-tokens), made with `POST /api/v2/runner/jointoken` (`maxUses: 1` for one builder), given as `RTE_JOIN_TOKEN`: it approves the builder the first time. Then it signs in with its own `RTE_TOKEN` |

From 7.12.0 the builders waiting for approval also count in the header's [bell](../../notifications/in-the-app.html#the-bell), for the users who can see them. Adding, approving and removing a builder takes an admin.

Once approved, the builder signs in with its own `RTE_TOKEN`, which the controller keeps in its credential: keep that token with the builder.
