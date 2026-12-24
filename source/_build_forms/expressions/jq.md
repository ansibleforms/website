---
layout: default
title: jq queries
parent: Expressions
nav_order: 7
---

# jq queries
{: .no_toc }

Reshape data with jq, including the built-in functions
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Run a JSON Query (jq) on an Object

Reshape an object, for example the value of another field, with a jq expression:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

From 7.3.0 a jq filter runs at most [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (30 by default) before it is stopped, and its output is capped at 64 MB. This applies to `fn.fnJq` and to the jq expression of the REST, file, credential and database query functions.

A filter must give one value: `.[].name` gives several, which come back as one text. Wrap them in an array, `[.[].name]`.

From 7.13.0 the image runs jq 1.8.2, which changes a few functions:

- **New**: `trim`, `ltrim` and `rtrim` remove the spaces around a text, `trimstr("x")` removes a text from both ends, and `toboolean` turns `"true"` or `"false"` into a boolean.
- **Stricter**: `tonumber` refuses a text with spaces around the number, so write `trim | tonumber`. `ltrimstr` and `rtrimstr` fail on a value that is not a text.

---

## Built-in JQ Functions

The REST, file, credential, database query and SSH functions accept a JSON query (jq), to reshape objects and arrays.  
When manipulating data, you may need to convert bytes to KB, MB or GB, or to round numbers.  
For this purpose, AnsibleForms includes a few custom jq functions:

- **fn2KB**: Bytes to KB
- **fn2MB**: Bytes to MB
- **fn2GB**: Bytes to GB
- **fnRound0**: Round with 0 decimals
- **fnRound1**: Round with 1 decimal
- **fnRound2**: Round with 2 decimals
- **fnRound**: Round with 2 decimals

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

You can add jq functions of your own too, see [Your own functions](remote.html#your-own-functions). The field property `jq` reshapes the result of a `query` only: on a field with an `expression`, pass the jq to the function instead.
