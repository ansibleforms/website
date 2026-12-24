---
layout: default
title: "In Git"
parent: "Haftungsausschluss"
nav_order: 4
translated_from: 8e9960b1f3abd3b45a3576a3ef1ca7db07a10c89
---

# In Git
{: .no_toc }

Die Versionen des Haftungsausschlusses in einem Repository oder im Seed aufbewahren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ab 7.8.0 können die Texte in Git liegen und wie jede andere Datei geprüft werden. Wer sie akzeptiert hat, bleibt nur in der App.

---

## Wo Sie sie schreiben

Beide Orte nehmen dieselben Einträge an:

| Ort | Schlüssel | Mehr dazu |
|---|---|---|
| Ein Repository mit `use_for_disclaimer` | `controller_disclaimer:` | [Konfiguration als Code](../repositories/config-as-code.html) und ihr Typ [Haftungsausschluss](../repositories/config-types.html#disclaimer) |
| Der Config-Seed | `disclaimer:`, seine Versionen unter `items:` | [Beispiel](../seed/example.html) |

Zum Beispiel in einem Repository:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## Die Felder

Eine Version wird über ihre Nummer gefunden, ändern Sie also nie die Nummer einer bereits verwendeten:

| Feld | Bedeutung |
|---|---|
| `version` | Ihre Nummer, ab 1. Erforderlich |
| `title`, `text`, `checkbox_label` | Was der Dialog zeigt: einen Titel und eine Beschriftung mit höchstens 200 Zeichen, einen Text mit höchstens 20000 |
| `enabled` | Ob Benutzer diese akzeptieren; höchstens eine Version |
| `ask_again` | Bei geändertem Titel, Text oder geänderter Beschriftung fragt `true` alle erneut, die sie akzeptiert haben |

---

## Einen Text in Git ändern

Was Sie schreiben, hängt davon ab, wer erneut gefragt werden soll:

| Was Sie möchten | Was Sie ändern |
|---|---|
| Einen Tippfehler beheben und niemanden erneut fragen | Den Text der Version |
| Den Text ändern und alle erneut fragen | Den Text, mit `ask_again: true` |
| Neue Bedingungen, und den Nachweis der alten behalten | Einen Eintrag mit der nächsten `version` und `enabled: true` hinzufügen und den alten auf `enabled: false` setzen |
