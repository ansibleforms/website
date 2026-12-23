---
layout: default
title: Kubernetes
parent: AnsibleForms builder
nav_order: 3
---

# Kubernetes
{: .no_toc }

Run the builder in a cluster, with the Helm chart
{: .fs-6 .fw-300 }

---

For administrators who run AnsibleForms on Kubernetes.

The Helm chart's builder mode runs one builder per release: see [A builder on Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Its pod needs a namespace at the **privileged** Pod Security level, for its user namespaces. Where that is not allowed, run BuildKit as its own service (the BuildKit project's Helm chart or manifests) and point the builder at it with `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): the builder then needs no special option, and its pod runs as the **restricted** level asks.
