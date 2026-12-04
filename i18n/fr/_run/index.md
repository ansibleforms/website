---
layout: default
title: Comment s'exécute un job
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Comment s'exécute un job
{: .no_toc }

D'un formulaire lancé au conteneur de l'image d'un environnement d'exécution
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : où s'exécutent les jobs d'AnsibleForms, et les trois parties de cette section qui les y mènent.

---

## D'un formulaire à un conteneur

Un formulaire lancé devient un job, et le job passe par trois étapes du contrôleur jusqu'au playbook qu'il exécute :

1. **Le contrôleur** : il vérifie le formulaire, enregistre le job et le confie à un runner, celui que nomme le formulaire ou le runner par défaut de son type
2. **Le runner** : le runner propre à AnsibleForms pour les playbooks et workflows, ou AWX, AAP, Ascender, Jenkins, Rundeck ou Semaphore
3. **Le conteneur** : le runner d'AnsibleForms démarre pour le job un conteneur de l'image d'un environnement d'exécution, supprimé à sa fin

Le contrôleur n'exécute lui-même aucun playbook. Le runner Node, déprécié, exécute plutôt chaque playbook dans son propre conteneur,
dont l'image est alors l'environnement d'exécution, et un runner d'un autre produit exécute ses modèles et jobs comme le fait ce produit.

---

## Dans cette section

Chaque groupe de cette section couvre l'une de ces parties :

| Groupe | Ce qu'il couvre |
|---|---|
| [Runners](../runners.html) | Les types de runner, l'ajout d'un runner et l'approbation de celui qui demande à rejoindre, et les paramètres d'un runner |
| [Runner AnsibleForms](../rte/runner/) | Le runner propre à AnsibleForms : ses modes et paramètres, sur Docker, Podman ou Kubernetes, et plusieurs d'entre eux |
| [Environnements d'exécution](../runtime-environments.html) | Ce que contient l'image d'un job, sa définition dans le concepteur, le builder, les registres |
