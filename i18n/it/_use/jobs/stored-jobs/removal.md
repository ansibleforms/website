---
layout: default
title: "Quando viene rimosso"
parent: "Job salvati"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Quando viene rimosso
{: .no_toc }

In una data, dopo giorni senza uso, o mai
{: .fs-6 .fw-300 }

---

Per gli utenti che salvano job, e per l'admin che imposta un limite per tutti.

Ogni job salvato indica quando viene rimosso: mai, in una data, o dopo un certo numero di giorni senza uso.

| Scelta | Cosa fa |
|---|---|
| **Mai** | Lo conserva finché qualcuno non lo elimina. Non offerta mentre `STORED_JOB_UNUSED_DAYS` è impostata |
| **In una data** | Lo rimuove in quella data |
| **Se inutilizzato per N giorni** | Lo rimuove quando nessun job è stato avviato da esso per quel numero di giorni |

Un admin può impostare [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Impostazioni > Sistema > Generale**, scheda **Conservazione**). In quel caso viene rimosso ogni job salvato rimasto inutilizzato per quel numero di giorni, i giorni propri di un job salvato possono solo essere meno, la finestra Salva parte da quel valore, e un job da rimuovere in una certa data viene rimosso anche prima se resta inutilizzato così a lungo. I giorni contano dall'ultimo uso o, per un job salvato mai usato, da quando è stato salvato. Il suo valore predefinito, 0, non ne rimuove mai uno perché inutilizzato.

L'[attività di sistema](../system-tasks.html) **Rimuovi i job salvati inutilizzati** li rimuove, ogni giorno alle 04:00 per impostazione predefinita (in `LOG_TZ`), alla prima scadenza tra la loro data e i loro giorni.
