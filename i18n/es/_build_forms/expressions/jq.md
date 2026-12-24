---
layout: default
title: "Consultas jq"
parent: "Expresiones"
nav_order: 7
translated_from: d10fb959ea0428b98544ec1074ecbaf377bb2e19
---

# Consultas jq
{: .no_toc }

Transforma datos con jq, incluidas las funciones integradas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ejecutar una consulta JSON (jq) sobre un objeto

Transforma un objeto, por ejemplo el valor de otro campo, con una expresión jq:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

Desde la 7.3.0, un filtro jq se ejecuta como máximo [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (30 por defecto) antes de detenerse, y su salida se limita a 64 MB. Esto se aplica a `fn.fnJq` y a la expresión jq de las funciones de REST, archivo, credencial y consulta a base de datos.

Un filtro debe dar un solo valor: `.[].name` da varios, que vuelven como un único texto. Ponlos en un array, `[.[].name]`.

Desde la 7.13.0 la imagen usa jq 1.8.2, que cambia algunas funciones:

- **Nuevas**: `trim`, `ltrim` y `rtrim` quitan los espacios alrededor de un texto, `trimstr("x")` quita un texto de ambos extremos, y `toboolean` convierte `"true"` o `"false"` en un booleano.
- **Más estrictas**: `tonumber` rechaza un texto con espacios alrededor del número, así que escribe `trim | tonumber`. `ltrimstr` y `rtrimstr` fallan con un valor que no es un texto.

---

## Funciones jq integradas

Las funciones de REST, archivos, credenciales, consultas a bases de datos y SSH aceptan una consulta JSON (jq), para dar otra forma a objetos y arrays.
Al manipular datos, puede que necesites convertir bytes a KB, MB o GB, o redondear números.
Para ello, AnsibleForms incluye algunas funciones jq propias:

- **fn2KB**: bytes a KB
- **fn2MB**: bytes a MB
- **fn2GB**: bytes a GB
- **fnRound0**: redondea con 0 decimales
- **fnRound1**: redondea con 1 decimal
- **fnRound2**: redondea con 2 decimales
- **fnRound**: redondea con 2 decimales

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

También puedes añadir funciones jq propias, consulta [Tus propias funciones](remote.html#your-own-functions). La propiedad de campo `jq` solo transforma el resultado de una `query`: en un campo con una `expression`, pasa el jq a la función.
