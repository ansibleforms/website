---
layout: default
title: "Een runner verbinden"
nav_order: 2
has_children: true
has_toc: false
permalink: /runners.html
translated_from: a00624bcf872fb00e4bf315ca3f8c91b944a3e54
---

# Runners
{: .no_toc }

Waar jobs draaien: de AnsibleForms-runner, AWX, AAP, Ascender en andere
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: voeg de runners toe waarop je jobs draaien, kies de standaard van elk type, keur de runners goed die vragen om aan te sluiten, en test ze.

---

## In deze sectie

Elke stap heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Typen runners](runners/types.html) | De producten die een runner kan zijn, hun adres en aanmelding |
| [Een runner toevoegen](runners/list.html) | Wie er een mag toevoegen, de lijst, de standaard van elk type, en een runner goedkeuren die vraagt om aan te sluiten |
| [Runnerinstellingen](runners/runner-page.html) | De tabbladen van een runner, de instellingen van de runner van AnsibleForms, en Verbinding testen |

---

## Hoe het werkt

Sinds versie 7 draait de app zelf niets: elke job draait op een **runner**, toegevoegd onder **Verbindingen > Runners**. Het type van een formulier bepaalt welk type runner het nodig heeft:

| Formuliertype | Draait op een runner van het type | Wat er draait |
|---|---|---|
| `ansible` | AnsibleForms | Een playbook, in een container van een uitvoeringsomgeving |
| `awx` | AWX, van elke variant | Een job- of workflowtemplate |
| `aap` | AWX, van elke variant | Een job- of workflowtemplate |
| `ascender` | AWX, van elke variant | Een job- of workflowtemplate |
| `semaphore` | Semaphore | Een template van Semaphore UI |
| `rundeck` | Rundeck | Een Rundeck-job |
| `jenkins` | Jenkins | Een Jenkins-job |

AWX, AAP en Ascender zijn varianten van één type runner, met samen één standaardrunner: een `aap`-formulier dat geen runner noemt, draait op die standaardrunner, welke variant dat ook is.

Een formulier van het type `workflow` of `subform` heeft geen eigen runner: elk knooppunt van een [workflow](workflows/) kiest zijn eigen runner. Een knooppunt met een `runner:` draait op die runner (die van AnsibleForms, of een template of job op AWX, Semaphore, Rundeck of Jenkins), elk ander op de standaardrunner van AnsibleForms, zodat de knooppunten van één job op verschillende runners kunnen draaien. Het formulier `multistep`, verouderd sinds 7 en vervangen door workflows, werkt op dezelfde manier: elk van zijn stappen draait op de runner die het eigen type nodig heeft.

Een formulier kiest zijn runner op een van twee manieren:

- **Op naam**: `runner: <name>` op het formulier, op een workflownode, of op een stap van een verouderd multistep-formulier (ook in de formulierinstellingen van de designer). De runner moet van het type zijn dat het formulier nodig heeft, anders mislukt de job. Het oudere `awx: <name>` werkt nog, logt een waarschuwing over veroudering, en verdwijnt in 8.
- **Als standaard**: een formulier dat geen runner noemt, draait op de standaardrunner van zijn type. Zonder standaardrunner mislukt de job met een bericht dat zegt welk type runner je moet toevoegen.

Een runner die onder **Verbindingen > Runners** is uitgeschakeld, krijgt geen job, niet op naam en niet als standaard: de job mislukt en zegt dat je hem moet inschakelen of een andere runner moet noemen (zie [Standaard en Ingeschakeld](runners/list.html#default-and-enabled)).

