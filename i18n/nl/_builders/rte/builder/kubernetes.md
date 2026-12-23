---
layout: default
title: "Kubernetes"
parent: "AnsibleForms-builder"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

De builder in een cluster draaien, met de Helm-chart
{: .fs-6 .fw-300 }

---

Voor beheerders die AnsibleForms op Kubernetes draaien.

De buildermodus van de Helm-chart draait één builder per release: zie [Een builder op Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Zijn pod heeft een namespace op het Pod Security-niveau **privileged** nodig, voor zijn user namespaces. Waar dat niet mag, draai je BuildKit als een eigen service (de Helm-chart of de manifests van het BuildKit-project) en wijs je de builder ernaar met `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): de builder heeft dan geen speciale optie nodig, en zijn pod draait zoals het niveau **restricted** vraagt.
