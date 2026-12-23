---
layout: default
title: "In git e nell'API"
parent: "Pianificazioni"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# In git e nell'API
{: .no_toc }

Le pianificazioni tenute in un repository git, e i loro campi nell'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori e gli script: le pianificazioni dall'esterno dell'app.

---

## Pianificazioni in un repository git

Dalla 7.8.0 le pianificazioni possono anche essere tenute in un repository git, come voci di una lista `controller_schedules:` nei suoi file YAML. Al massimo un repository ha l'uso **Pianificazioni**: le sue voci vengono lette in **Job > Pianificati** a ogni pull, temporizzate da un `cron`, una `rrule` o un `one_time_run`, e una pianificazione creata o modificata nell'app viene riscritta nel suo file, in attesa del push del repository. La sua fine si limita sempre a disattivare una pianificazione del genere, ed eliminarla nell'app rimuove anche la sua voce dal file. Vedi [Repository Git](../../repositories/).

---

## Nell'API

Dalla 7.8.0 una pianificazione dell'API ha tre campi di tempistica, di cui esattamente uno impostato: `cron`, `rrule` o `one_time_run`.

| Campo | Contiene |
|---|---|
| `cron` | Un'espressione cron |
| `rrule` | Una regola di ricorrenza, su una riga |
| `one_time_run` | Il momento della sua unica esecuzione, un orario ISO 8601 con il suo offset o `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | La sua fine: `never`, `date` o `count`, la sua data, il suo numero di esecuzioni, e `disable` o `remove` |
| `remove_after_run` | Una pianificazione una tantum: `false` la conserva, disattivata, dopo la sua esecuzione |

{: .warning }
> La coppia che l'API accettava prima della 7.8.0, `one_time_run: true` con `run_at`, è deprecata dalla 7.8.0 e rimossa nella 8. Viene ancora letta come `one_time_run` in quel momento, con un avviso nel log del server; `one_time_run: false` con un cron viene letto come quel cron.
