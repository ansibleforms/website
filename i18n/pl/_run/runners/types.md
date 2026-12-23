---
layout: default
title: "Typy runnerów"
parent: "Podłączanie runnera"
nav_order: 1
translated_from: a51f0cf8caa776f4ccfff84e89d4aef90d0bd6fb
---

# Typy runnerów
{: .no_toc }

Produkty, którymi może być runner, ich adres i logowanie
{: .fs-6 .fw-300 }

Krok **Typ** oferuje jeden wybór na produkt, każdy z podpowiedzią; podpowiedź AnsibleForms brzmi *Własny runner AnsibleForms, dla playbooków i workflowów*. AAP i Ascender są zapisywane jako runner typu `awx` z odmianą (`aap` lub `ascender`), której używa też config seed:

| Typ | Przykład Uri | Projekt | Uwierzytelnianie |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | `RTE_TOKEN` tego runnera |
| AAP | `https://aap.example.com/api/controller/v2` | | Token API lub użytkownik i hasło |
| Ascender | `https://ascender.example.com/api/v2` | | Token API lub użytkownik i hasło |
| AWX | `https://awx.example.com/api/v2` | | Token API lub użytkownik i hasło |
| Jenkins | `https://jenkins.example.com` | Folder, w którym są zadania (opcjonalnie) | Użytkownik i token API tego użytkownika |
| Rundeck | `https://rundeck.example.com` | Nazwa projektu | Token API użytkownika |
| Semaphore | `https://semaphore.example.com` | Id projektu, liczba w `/project/<id>` | Token API użytkownika |

Adres AWX, AAP lub Ascender zawiera ścieżkę API: `/api/v2` lub `/api/controller/v2` dla AAP 2.5 i nowszych. [Runner AnsibleForms](../rte/runner/) uruchamia każde zadanie we własnym kontenerze; przestarzały [runner Node](../rte/run.html), obraz AnsibleForms uruchomiony z `AF_ROLE=rte`, uruchamia wszystkie w swoim własnym.
