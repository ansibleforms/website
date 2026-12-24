---
layout: default
title: "jq-Abfragen"
parent: "Ausdrücke"
nav_order: 7
translated_from: d10fb959ea0428b98544ec1074ecbaf377bb2e19
---

# jq-Abfragen
{: .no_toc }

Daten mit jq umformen, einschließlich der integrierten Funktionen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Eine JSON-Abfrage (jq) auf einem Objekt ausführen

Formen Sie ein Objekt, etwa den Wert eines anderen Felds, mit einem jq-Ausdruck um:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

Ab 7.3.0 läuft ein jq-Filter höchstens [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (standardmäßig 30), bevor er gestoppt wird, und seine Ausgabe ist auf 64 MB begrenzt. Das gilt für `fn.fnJq` und für den jq-Ausdruck der Funktionen für REST, Dateien, Anmeldedaten und Datenbankabfragen.

Ein Filter muss einen einzigen Wert liefern: `.[].name` liefert mehrere, die als ein Text zurückkommen. Fassen Sie sie in ein Array, `[.[].name]`.

Ab 7.13.0 führt das Image jq 1.8.2 aus, das einige Funktionen ändert:

- **Neu**: `trim`, `ltrim` und `rtrim` entfernen die Leerzeichen um einen Text, `trimstr("x")` entfernt einen Text an beiden Enden, und `toboolean` macht aus `"true"` oder `"false"` einen Wahrheitswert.
- **Strenger**: `tonumber` lehnt einen Text mit Leerzeichen um die Zahl ab, schreiben Sie also `trim | tonumber`. `ltrimstr` und `rtrimstr` schlagen bei einem Wert fehl, der kein Text ist.

---

## Integrierte jq-Funktionen

Die REST-, Datei-, Anmeldedaten-, Datenbankabfrage- und SSH-Funktionen akzeptieren eine JSON-Abfrage (jq), um Objekte und Arrays umzuformen.
Beim Bearbeiten von Daten müssen Sie eventuell Bytes in KB, MB oder GB umrechnen oder Zahlen runden.
Dafür bringt AnsibleForms einige eigene jq-Funktionen mit:

- **fn2KB**: Bytes in KB
- **fn2MB**: Bytes in MB
- **fn2GB**: Bytes in GB
- **fnRound0**: auf 0 Dezimalstellen runden
- **fnRound1**: auf 1 Dezimalstelle runden
- **fnRound2**: auf 2 Dezimalstellen runden
- **fnRound**: auf 2 Dezimalstellen runden

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

Sie können auch eigene jq-Funktionen hinzufügen, siehe [Eigene Funktionen](remote.html#your-own-functions). Die Feldeigenschaft `jq` formt nur das Ergebnis einer `query` um: Bei einem Feld mit einer `expression` übergeben Sie das jq stattdessen der Funktion.
