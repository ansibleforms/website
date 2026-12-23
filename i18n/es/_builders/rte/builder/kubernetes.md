---
layout: default
title: "Kubernetes"
parent: "Builder de AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Ejecutar el builder en un clúster, con el chart de Helm
{: .fs-6 .fw-300 }

---

Para administradores que ejecutan AnsibleForms en Kubernetes.

El modo builder del chart de Helm ejecuta un builder por release: consulta [Un builder en Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Su pod necesita un namespace con el nivel de Pod Security **privileged**, por sus namespaces de usuario. Donde eso no se permite, ejecuta BuildKit como servicio propio (el chart de Helm o los manifiestos del proyecto BuildKit) y apunta el builder a él con `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): el builder ya no necesita ninguna opción especial, y su pod se ejecuta como pide el nivel **restricted**.
