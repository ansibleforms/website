---
layout: default
title: "Passwörter"
parent: "Start-Validierung"
nav_order: 5
translated_from: 4cd3ef37c226aa4027fc81021ea1dce3bd9be947
---

# Passwörter
{: .no_toc }

Wie Passwortfelder validiert, gespeichert und aus APIs herausgehalten werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ein Passwortfeld wird wie jedes andere Feld validiert. Sein Wert bleibt jedoch auf dem Server und wird nie an einen Client zurückgegeben.

---

## Wo ein Passwort aufbewahrt wird

Der Server speichert das Passwort mit dem Job, in seinen Extravars:

* Eine **Genehmigung** kann den Job dann mit dem Passwort fortsetzen, das der Benutzer eingegeben hat.
* Ein **Neustart wie gelaufen** kann es wiederverwenden, wenn die Start-Validierung nicht `enforce` ist.

Ab 7.13.0 wird das Passwort verschlüsselt gespeichert, mit [`ENCRYPTION_SECRET`](../security/secrets/encryption-secret.html), und erst entschlüsselt, wenn der Job an seinen Runner geht. Ein vorher gespeicherter Job behält sein Passwort, wie es war. Lässt sich ein Passwort nicht mehr entschlüsseln, weil sich das Secret geändert hat, wird der Neustart wie gelaufen des Jobs abgelehnt: Starten Sie das Formular erneut und geben Sie es ein.

Das gespeicherte Passwort wird nur auf dem Server verwendet.

---

## Was die APIs zurückgeben

Keine API gibt jemals ein Passwort zurück:

* Ein Job, der über die REST-API oder `get_job` des MCP-Servers gelesen wird, maskiert jedes `password`-Feld seines Formulars, auch in Listenzeilen und YAML-Unterformularen.
* `MASK_EXTRAVARS_REGEX` (Standard `password|secret|token`) maskiert zusätzlich jede Extravar, deren Name passt, für Secrets, die keine Passwortfelder sind.
* Ab 7.13.0 zeigen Titel oder Nachricht einer Genehmigung, die ein Passwortfeld nennen, `$(field)`, in der Genehmigungsanfrage dessen Maske.

---

## Was ein Neustart erhält

Um einen Neustart vorauszufüllen, erhält der Browser die Roh-Formulardaten des Jobs. Diese Daten enthalten nie ein Passwort, auch nicht in Listenzeilen oder YAML-Unterformularen, sodass der Benutzer das Passwort erneut eingibt.

Ein Passwortfeld, das die Abhängigkeiten des Formulars ausblenden, wird nicht gebraucht und muss nicht erneut eingegeben werden.
