---
layout: default
title: "Kubernetes"
parent: "Builder AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Exécuter le builder dans un cluster, avec le chart Helm
{: .fs-6 .fw-300 }

---

Pour les administrateurs qui exécutent AnsibleForms sur Kubernetes.

Le mode builder du chart Helm exécute un builder par release : voir [Un builder sur Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Son pod a besoin d'un namespace au niveau Pod Security **privileged**, pour ses espaces de noms utilisateur. Là où ce n'est pas permis, exécutez BuildKit comme service à part (le chart Helm ou les manifestes du projet BuildKit) et dirigez-y le builder avec `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`) : le builder n'a alors besoin d'aucune option spéciale, et son pod tourne comme le demande le niveau **restricted**.
