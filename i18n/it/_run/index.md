---
layout: default
title: Come gira un job
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Come gira un job
{: .no_toc }

Da un modulo avviato a un container di un ambiente di esecuzione
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dove girano i job di AnsibleForms, e le tre parti di questa sezione che li portano lì.

---

## Da un modulo a un container

Un modulo avviato diventa un job, e il job compie tre passi dal controller al playbook che esegue:

1. **Il controller** : controlla il modulo, salva il job e lo consegna a un runner, quello indicato dal modulo o il predefinito del suo tipo
2. **Il runner** : il runner proprio di AnsibleForms per playbook e workflow, oppure AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **Il container** : il runner di AnsibleForms avvia per il job un container dell'immagine di un ambiente di esecuzione, rimosso alla fine

Il controller non esegue da solo nessun playbook. Il runner Node, deprecato, esegue invece ogni playbook nel proprio container, la cui
immagine è allora l'ambiente di esecuzione, e un runner di un altro prodotto esegue i suoi template e job come fa quel prodotto.

---

## In questa sezione

Ogni gruppo di questa sezione tratta una di queste parti:

| Gruppo | Cosa tratta |
|---|---|
| [Runner](../runners.html) | I tipi di runner, aggiungerne uno e approvarne uno che chiede di unirsi, e le impostazioni di un runner |
| [Runner AnsibleForms](../rte/runner/) | Il runner proprio di AnsibleForms: modalità e impostazioni, su Docker, Podman o Kubernetes, e più runner |
| [Ambienti di esecuzione](../runtime-environments.html) | Cosa contiene l'immagine di un job, definirne una nel Designer, il builder, i registri |
