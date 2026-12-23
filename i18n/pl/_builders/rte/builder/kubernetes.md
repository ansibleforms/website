---
layout: default
title: "Kubernetes"
parent: "Builder AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Uruchamianie buildera w klastrze, za pomocą chartu Helm
{: .fs-6 .fw-300 }

---

Dla administratorów, którzy uruchamiają AnsibleForms na Kubernetes.

Tryb builder chartu Helm uruchamia jeden builder na wydanie: zobacz [Builder na Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Jego pod potrzebuje przestrzeni nazw na poziomie Pod Security **privileged**, dla swoich przestrzeni nazw użytkownika. Gdzie to niedozwolone, uruchom BuildKit jako osobną usługę (chart Helm lub manifesty projektu BuildKit) i wskaż go builderowi przez `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): builder nie potrzebuje wtedy żadnej specjalnej opcji, a jego pod działa tak, jak wymaga poziom **restricted**.
