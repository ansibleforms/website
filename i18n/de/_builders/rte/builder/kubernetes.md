---
layout: default
title: "Kubernetes"
parent: "AnsibleForms-Builder"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Den Builder in einem Cluster betreiben, mit dem Helm-Chart
{: .fs-6 .fw-300 }

---

Für Administratoren, die AnsibleForms auf Kubernetes betreiben.

Der Builder-Modus des Helm-Charts betreibt einen Builder pro Release: siehe [Ein Builder auf Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes). Sein Pod braucht für seine User-Namespaces einen Namespace auf der Pod-Security-Stufe **privileged**. Wo das nicht erlaubt ist, betreiben Sie BuildKit als eigenen Dienst (mit dem Helm-Chart oder den Manifesten des BuildKit-Projekts) und verweisen den Builder mit `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`) darauf: Der Builder braucht dann keine besondere Option, und sein Pod läuft so, wie es die Stufe **restricted** verlangt.
