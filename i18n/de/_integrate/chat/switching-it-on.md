---
layout: default
title: "Einschalten"
parent: "Chat-Assistent"
nav_order: 1
translated_from: c2374b382741e05764f70d49889bac1dbcfea977
---

# Einschalten
{: .no_toc }

Den Assistenten aktivieren und Formulare darin anbieten
{: .fs-6 .fw-300 }

---

Der Assistent braucht alle vier der folgenden Punkte:

1. **`ENABLE_CHAT=1`** - die Umgebungsvariable. Auf der Einstellungsseite (Tab **Allgemein**) ein- oder ausgeschaltet, gilt sie sofort, ohne Neustart; solange sie aus ist, antworten die Chat-Endpunkte `404`. Siehe [`ENABLE_CHAT`](../customization/features.html#env_ENABLE_CHAT).
2. **Ein Modellanbieter** - Einstellungen -> System -> **Chat-Assistent**, bis 7.13 unter Verbindungen (oder der [Config-Seed](../seed) auf Kubernetes).
3. **Formulare, die teilnehmen** - `enableForChat: true` bei jedem Formular; der Assistent ignoriert alle anderen.
4. **Benutzer, die ihn verwenden dürfen** - die Rollenoption `allowChat` (Standard: true). Setzen Sie `allowChat: false` bei einer Rolle, um ihre Mitglieder auszuschließen.

Die Chat-Schaltfläche erscheint für einen Benutzer, sobald die ersten beiden und die letzte erfüllt sind; ohne ein teilnehmendes Formular hat der Assistent nichts anzubieten.
