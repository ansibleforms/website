---
layout: default
title: "Kubernetes"
parent: "Builder AnsibleForms"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Eseguire il builder in un cluster, con il chart Helm
{: .fs-6 .fw-300 }

---

Per gli amministratori che eseguono AnsibleForms su Kubernetes.

La modalità builder del chart Helm esegue un builder per release: vedi [Un builder su Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Il suo pod richiede un namespace al livello di Pod Security **privileged**, per i suoi user namespace. Dove non è consentito, esegui BuildKit come servizio a sé (il chart Helm o i manifest del progetto BuildKit) e indirizza il builder verso di esso con `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): il builder allora non richiede nessuna opzione speciale, e il suo pod gira come richiede il livello **restricted**.
