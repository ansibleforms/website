---
layout: default
title: Jak przebiega zadanie
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Jak przebiega zadanie
{: .no_toc }

Od formularza do kontenera z obrazu środowiska uruchomieniowego
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: gdzie działają zadania AnsibleForms i trzy części tej sekcji, które je tam prowadzą.

---

## Od formularza do kontenera

Uruchomiony formularz staje się zadaniem, a zadanie przechodzi trzy kroki od kontrolera do playbooka, który uruchamia:

1. **Kontroler** : sprawdza formularz, zapisuje zadanie i przekazuje je runnerowi, temu, którego wskazuje formularz, lub domyślnemu dla jego typu
2. **Runner** : własny runner AnsibleForms dla playbooków i workflowów albo AWX, AAP, Ascender, Jenkins, Rundeck lub Semaphore
3. **Kontener** : runner AnsibleForms uruchamia dla zadania kontener z obrazu środowiska uruchomieniowego, usuwany po jego zakończeniu

Kontroler sam nie uruchamia żadnego playbooka. Przestarzały runner Node uruchamia zamiast tego każdy playbook we własnym kontenerze, którego
obraz jest wtedy środowiskiem uruchomieniowym, a runner innego produktu uruchamia swoje szablony i zadania tak, jak robi to ten produkt.

---

## W tej sekcji

Każda grupa tej sekcji omawia jedną z tych części:

| Grupa | Czego dotyczy |
|---|---|
| [Runnery](../runners.html) | Typy runnerów, dodawanie runnera i zatwierdzanie takiego, który prosi o dołączenie, oraz ustawienia runnera |
| [Runner AnsibleForms](../rte/runner/) | Własny runner AnsibleForms: jego tryby i ustawienia, na Dockerze, Podmanie lub Kubernetesie, i kilka takich runnerów |
| [Środowiska uruchomieniowe](../runtime-environments.html) | Co zawiera obraz zadania, definiowanie go w Projektancie, builder, rejestry |
