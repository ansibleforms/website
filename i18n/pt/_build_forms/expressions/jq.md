---
layout: default
title: "Consultas jq"
parent: "Expressões"
nav_order: 7
translated_from: 593475949e2149e9437ec5e2778a69a6693835d0
---

# Consultas jq
{: .no_toc }

Remodelar dados com jq, incluindo as funções incorporadas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Executar uma consulta JSON (jq) sobre um objeto

Remodele um objeto, por exemplo o valor de outro campo, com uma expressão jq:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

A partir da 7.3.0, um filtro jq é executado no máximo durante [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (30 por predefinição) antes de ser parado, e a sua saída está limitada a 64 MB. Isto aplica-se a `fn.fnJq` e à expressão jq das funções de REST, ficheiro, credencial e consulta à base de dados.

Um filtro tem de dar um único valor: `.[].name` dá vários, que são devolvidos como um só texto. Ponha-os num array, `[.[].name]`.

A partir da 7.13.0 a imagem usa o jq 1.8.2, que muda algumas funções:

- **Novas**: `trim`, `ltrim` e `rtrim` removem os espaços à volta de um texto, `trimstr("x")` remove um texto de ambas as pontas, e `toboolean` transforma `"true"` ou `"false"` num booleano.
- **Mais rigorosas**: `tonumber` recusa um texto com espaços à volta do número, por isso escreva `trim | tonumber`. `ltrimstr` e `rtrimstr` falham com um valor que não é um texto.

---

## Funções jq incorporadas

As funções de REST, ficheiros, credenciais, consultas a bases de dados e SSH aceitam uma consulta JSON (jq), para transformar objetos e arrays.
Ao manipular dados, pode ser necessário converter bytes em KB, MB ou GB, ou arredondar números.
Para isso, o AnsibleForms inclui algumas funções jq personalizadas:

- **fn2KB**: Bytes para KB
- **fn2MB**: Bytes para MB
- **fn2GB**: Bytes para GB
- **fnRound0**: Arredondar com 0 casas decimais
- **fnRound1**: Arredondar com 1 casa decimal
- **fnRound2**: Arredondar com 2 casas decimais
- **fnRound**: Arredondar com 2 casas decimais

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

Também pode adicionar funções jq próprias, consulte [As suas próprias funções](remote.html#your-own-functions). A propriedade de campo `jq` só transforma o resultado de uma `query`: num campo com uma `expression`, passe antes o jq à função.
