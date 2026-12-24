---
layout: default
title: "jq-query's"
parent: "Expressies"
nav_order: 7
translated_from: 593475949e2149e9437ec5e2778a69a6693835d0
---

# jq-query's
{: .no_toc }

Gegevens omvormen met jq, inclusief de ingebouwde functies
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Een JSON-query (jq) uitvoeren op een object

Vorm een object om, bijvoorbeeld de waarde van een ander veld, met een jq-expressie:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

Vanaf 7.3.0 draait een jq-filter hooguit [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (standaard 30) voordat hij wordt gestopt, en de uitvoer is begrensd op 64 MB. Dit geldt voor `fn.fnJq` en voor de jq-expressie van de functies voor REST, bestanden, referenties en databasequery's.

Een filter moet één waarde geven: `.[].name` geeft er meerdere, die als één tekst terugkomen. Zet ze in een array, `[.[].name]`.

Vanaf 7.13.0 draait het image jq 1.8.2, dat enkele functies wijzigt:

- **Nieuw**: `trim`, `ltrim` en `rtrim` verwijderen de spaties rond een tekst, `trimstr("x")` verwijdert een tekst aan beide uiteinden, en `toboolean` maakt van `"true"` of `"false"` een boolean.
- **Strenger**: `tonumber` weigert een tekst met spaties rond het getal, dus schrijf `trim | tonumber`. `ltrimstr` en `rtrimstr` mislukken op een waarde die geen tekst is.

---

## Ingebouwde jq-functies

De functies voor REST, bestanden, referenties, databasequery's en SSH accepteren een JSON-query (jq), om objecten en arrays om te vormen.
Bij het bewerken van gegevens moet je soms bytes omrekenen naar KB, MB of GB, of getallen afronden.
Daarvoor heeft AnsibleForms een paar eigen jq-functies:

- **fn2KB**: bytes naar KB
- **fn2MB**: bytes naar MB
- **fn2GB**: bytes naar GB
- **fnRound0**: afronden op 0 decimalen
- **fnRound1**: afronden op 1 decimaal
- **fnRound2**: afronden op 2 decimalen
- **fnRound**: afronden op 2 decimalen

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

Je kunt ook eigen jq-functies toevoegen, zie [Je eigen functies](remote.html#your-own-functions). De veldeigenschap `jq` vormt alleen het resultaat van een `query` om: geef bij een veld met een `expression` de jq in plaats daarvan aan de functie mee.
