---
layout: default
title: "Kubernetes"
parent: "Builder d'AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Executar el builder en un clúster, amb el chart de Helm
{: .fs-6 .fw-300 }

---

Per a administradors que executen AnsibleForms a Kubernetes.

El mode builder del chart de Helm executa un builder per release: vegeu [Un builder a Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). El seu pod necessita un espai de noms al nivell **privileged** de Pod Security, pels seus espais de noms d'usuari. On això no es permet, executa BuildKit com a servei propi (el chart de Helm o els manifests del projecte BuildKit) i apunta-hi el builder amb `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): llavors el builder no necessita cap opció especial, i el seu pod s'executa com demana el nivell **restricted**.
