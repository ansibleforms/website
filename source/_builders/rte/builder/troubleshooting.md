---
layout: default
title: Troubleshooting
parent: AnsibleForms builder
nav_order: 6
---

# Troubleshooting
{: .no_toc }

What the builder's messages mean, and what to check
{: .fs-6 .fw-300 }

---

For administrators whose builder does not start, does not join or does not push.

The builder's log says why it cannot start or join; a build's own errors are in its job's log.

| What you see | What to check |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Run it with the two security options, or set `BUILDKIT_HOST`. Under rootless Podman, add `--user 0 --privileged` |
| `violates PodSecurity`, no pod starts | Its namespace is not at the **privileged** level: label it, or set `builder.buildkitHost` |
| A dial refused with 401 | Its `RTE_NAME` or `RTE_TOKEN` is not the builder's name and its credential's token, or the join token is used up, expired or revoked |
| A dial refused with 409 | A runner, not a builder, has its name: set another `RTE_NAME` |
| `waiting for an admin to approve it` | Approve it in **Settings > Connections > Builders** |
| **Build** says `No builder is online` | Start a builder, approve it and turn it on under **Settings > Connections > Builders** |
| `cannot build linux/arm64`, or `linux/amd64` | The host has no QEMU for the other architecture: see [amd64 and arm64](architectures.html) |
| A build waits with `Waiting for a free slot` | The builder runs as many builds as it may: raise **Max concurrent builds** on its **Settings** tab, or add a builder |
| A push says `unauthorized` | The user, password or token of the registry's credential: **Test connection** on the registry checks them |
| A push says `x509: certificate signed by unknown authority` | The registry has a self-signed certificate: turn its **TLS check** off |
| `server gave HTTP response to HTTPS client` | The registry answers plain http: a registry is reached over https only |
| **Build** says `The registry '<name>' is disabled` | The registry is turned off: turn it on under **Connections > Registries** |
| `the signing key does not open with its password` | The signing key credential's password is not the key's; the image is pushed, unsigned |
