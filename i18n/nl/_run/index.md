---
layout: default
title: Hoe een job draait
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Hoe een job draait
{: .no_toc }

Van een gestart formulier tot een container van een runtime-omgeving
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: waar de jobs van AnsibleForms draaien, en de drie delen van deze sectie die ze daarheen brengen.

---

## Van een formulier naar een container

Een gestart formulier wordt een job, en de job zet drie stappen van de controller naar het playbook dat hij draait:

1. **De controller** : hij controleert het formulier, slaat de job op en geeft hem aan een runner, die het formulier noemt of de standaard van zijn type
2. **De runner** : de eigen runner van AnsibleForms voor playbooks en workflows, of AWX, AAP, Ascender, Jenkins, Rundeck of Semaphore
3. **De container** : de runner van AnsibleForms start voor de job een container met het image van een runtime-omgeving, verwijderd aan het einde

De controller draait zelf geen playbook. De Node-runner, verouderd, draait in plaats daarvan elk playbook in zijn eigen container, waarvan het image
dan de runtime-omgeving is, en een runner van een ander product draait zijn templates en jobs zoals dat product dat doet.

---

## In deze sectie

Elke groep van deze sectie behandelt een van die delen:

| Groep | Wat er aan bod komt |
|---|---|
| [Runners](../runners.html) | De typen runners, er een toevoegen en er een goedkeuren die vraagt om lid te worden, en de instellingen van een runner |
| [AnsibleForms-runner](../rte/runner/) | De eigen runner van AnsibleForms: zijn modi en instellingen, op Docker, Podman of Kubernetes, en meerdere ervan |
| [Runtime-omgevingen](../runtime-environments.html) | Wat het image van een job bevat, er een definiëren in de Designer, de builder, de registries |
