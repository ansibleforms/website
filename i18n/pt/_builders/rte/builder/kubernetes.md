---
layout: default
title: "Kubernetes"
parent: "Builder AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Correr o builder num cluster, com o Helm chart
{: .fs-6 .fw-300 }

---

Para administradores que correm o AnsibleForms em Kubernetes.

O modo builder do Helm chart corre um builder por release: consulte [Um builder em Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). O seu pod precisa de um namespace no nível **privileged** do Pod Security, para os seus user namespaces. Onde isso não é permitido, corra o BuildKit como serviço próprio (o Helm chart ou os manifestos do projeto BuildKit) e aponte o builder para ele com `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): o builder deixa então de precisar de qualquer opção especial, e o seu pod corre como o nível **restricted** exige.
