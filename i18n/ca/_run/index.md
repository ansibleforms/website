---
layout: default
title: Com s'executa una tasca
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Com s'executa una tasca
{: .no_toc }

D'un formulari llançat a un contenidor de la imatge d'un entorn d'execució
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: on s'executen les tasques d'AnsibleForms, i les tres parts d'aquesta secció que les hi porten.

---

## D'un formulari a un contenidor

Un formulari llançat es converteix en una tasca, i la tasca fa tres passos des del controlador fins al playbook que executa:

1. **El controlador** : comprova el formulari, desa la tasca i la lliura a un runner, el que nomena el formulari o el predeterminat del seu tipus
2. **El runner** : el runner propi d'AnsibleForms per a playbooks i workflows, o AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **El contenidor** : el runner d'AnsibleForms inicia per a la tasca un contenidor de la imatge d'un entorn d'execució, que s'elimina en acabar

El controlador no executa cap playbook ell mateix. El runner de Node, obsolet, executa en canvi cada playbook al seu propi contenidor,
la imatge del qual és llavors l'entorn d'execució, i un runner d'un altre producte executa les seves plantilles i tasques com ho fa aquell producte.

---

## En aquesta secció

Cada grup d'aquesta secció tracta una d'aquestes parts:

| Grup | Què hi trobaràs |
|---|---|
| [Runners](../runners.html) | Els tipus de runner, com afegir-ne un i aprovar-ne un que demana unir-se, i la configuració d'un runner |
| [Runner d'AnsibleForms](../rte/runner/) | El runner propi d'AnsibleForms: els seus modes i la seva configuració, a Docker, Podman o Kubernetes, i diversos runners |
| [Entorns d'execució](../runtime-environments.html) | Què conté la imatge d'una tasca, com definir-ne una al Dissenyador, el builder, els registres |
