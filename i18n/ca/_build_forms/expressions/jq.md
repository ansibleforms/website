---
layout: default
title: "Consultes jq"
parent: "Expressions"
nav_order: 7
translated_from: d10fb959ea0428b98544ec1074ecbaf377bb2e19
---

# Consultes jq
{: .no_toc }

Transforma dades amb jq, incloses les funcions integrades
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Executar una consulta JSON (jq) sobre un objecte

Transforma un objecte, per exemple el valor d'un altre camp, amb una expressió jq:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

A partir de la 7.3.0, un filtre jq s'executa com a màxim [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (30 per defecte) abans d'aturar-se, i la seva sortida es limita a 64 MB. Això s'aplica a `fn.fnJq` i a l'expressió jq de les funcions de REST, de fitxer, de credencial i de consulta a base de dades.

Un filtre ha de donar un sol valor: `.[].name` en dona diversos, que tornen com un sol text. Posa'ls dins d'una llista, `[.[].name]`.

Des de la 7.13.0 la imatge executa jq 1.8.2, que canvia algunes funcions:

- **Noves**: `trim`, `ltrim` i `rtrim` treuen els espais del voltant d'un text, `trimstr("x")` treu un text dels dos extrems, i `toboolean` converteix `"true"` o `"false"` en un booleà.
- **Més estrictes**: `tonumber` rebutja un text amb espais al voltant del número, així que escriu `trim | tonumber`. `ltrimstr` i `rtrimstr` fallen amb un valor que no és un text.

---

## Funcions JQ integrades

Les funcions REST, de fitxers, de credencials, de consultes a bases de dades i SSH accepten una consulta JSON (jq), per transformar objectes i matrius.
Quan manipules dades, potser necessites convertir bytes a KB, MB o GB, o arrodonir nombres.
Per a això, AnsibleForms inclou unes quantes funcions jq pròpies:

- **fn2KB**: de bytes a KB
- **fn2MB**: de bytes a MB
- **fn2GB**: de bytes a GB
- **fnRound0**: arrodoneix amb 0 decimals
- **fnRound1**: arrodoneix amb 1 decimal
- **fnRound2**: arrodoneix amb 2 decimals
- **fnRound**: arrodoneix amb 2 decimals

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

També pots afegir funcions jq pròpies, vegeu [Les teves pròpies funcions](remote.html#your-own-functions). La propietat de camp `jq` només transforma el resultat d'una `query`: en un camp amb una `expression`, passa el jq a la funció.
