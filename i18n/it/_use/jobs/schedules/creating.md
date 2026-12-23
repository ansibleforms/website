---
layout: default
title: "Pianificare un modulo"
parent: "Pianificazioni"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Pianificare un modulo
{: .no_toc }

Eseguire un modulo più tardi, o ripetutamente, dal modulo stesso
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chiunque abbia un ruolo che lo consente: le azioni accanto a **Invia**, e cosa chiede ognuna.

---

## Le azioni del modulo

Un modulo può fare di più che girare subito: il menu a tendina accanto al pulsante **Invia** contiene altre tre azioni.

| Azione | Cosa fa | Opzione di ruolo |
|---|---|---|
| **Pianifica (ricorrente)** | Crea una pianificazione che esegue il modulo secondo un'espressione cron | `allowScheduledJobs` |
| **Esegui più tardi (una volta)** | Crea una pianificazione che esegue il modulo una sola volta, alla data e all'ora che scegli | `allowPlannedJobs` |
| **Salva** | Salva i valori dei campi, per ricaricarli nel modulo più tardi | `allowStoredJobs` |

Un'azione la cui opzione di ruolo è disattivata non viene mostrata. Il modulo viene validato prima di ognuna di esse, come per **Invia**. Entrambe le azioni di pianificazione creano una voce in **Job > Pianificati**; **Salva** crea una voce nella pagina **Job salvati**. La barra laterale della pagina [Job](../) le apre sotto **Futuro**, come **Pianificati** e **Salvati**. Le opzioni di ruolo sono descritte in [Opzioni dei ruoli](../../repositories/role-options.html).

{: .warning }
> Considera `allowScheduledJobs` un'opzione di livello admin. Le sue pianificazioni non appartengono all'utente che le ha create: ogni utente con l'opzione vede e può modificare tutte le pianificazioni. Una pianificazione del genere gira inoltre con diritti di admin, per qualsiasi modulo, qualunque sia l'accesso di chi l'ha creata. Concedila solo a ruoli di cui ti fideresti come amministratori.

{: .note }
> **Esegui più tardi (una volta)** richiede solo `allowPlannedJobs`. Pianifica un'esecuzione **come l'utente che la sceglie**, anche se è un admin: il server verifica che l'utente possa eseguire il modulo, e il job gira come lui, di sua proprietà, quando arriva il momento (vedi [Esecuzioni pianificate](planned-runs.html)).

---

## Pianificare un modulo

Compila il modulo, poi apri il menu a tendina accanto a **Invia** e scegli una delle azioni di pianificazione.

- **Pianifica (ricorrente)** apre **Crea pianificazione**: inserisci un **Nome** e un'**Espressione Cron** (il valore predefinito, `0 0 * * *`, gira ogni giorno a mezzanotte), poi seleziona **Crea pianificazione**.
- **Esegui più tardi (una volta)** apre **Esegui più tardi**: inserisci un **Nome** e scegli la data e l'ora in **Esegui alle**, poi seleziona **Pianifica job**.

Il nome deve essere univoco tra tutte le pianificazioni. La pianificazione conserva il nome del modulo e una copia delle extravars prodotte dal modulo in quel momento, scritte in YAML; ogni esecuzione usa quella copia, quindi modificala nella pagina della pianificazione per cambiare ciò che riceve il job. Per temporizzarla invece con una rrule, o darle una fine, apri la sua pagina e cambia la sua scheda **Pianificazione**.

![Pianificazioni](../../assets/screenshots/schedules.jpg)
