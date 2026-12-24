---
layout: default
title: "A git"
parent: "Avís legal"
nav_order: 4
translated_from: 4e2fe204af1656830a6e4334185ea5497beedb22
---

# A git
{: .no_toc }

Desar les versions de l'avís legal en un repositori o al config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: des de la 7.8.0 els textos poden viure a git, revisats com qualsevol altre fitxer. Qui els ha acceptat es desa només a l'aplicació.

---

## On escriure'ls

Tots dos llocs admeten els mateixos elements:

| Lloc | Clau | Més informació |
|---|---|---|
| Un repositori amb `use_for_disclaimer` | `controller_disclaimer:` | [Configuració com a codi](../repositories/config-as-code.html) i el seu tipus [Avís legal](../repositories/config-types.html#disclaimer) |
| El config seed | `disclaimer:`, amb les versions sota `items:` | [Exemple](../seed/example.html) |

Per exemple, en un repositori:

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

## Els camps

Una versió es troba pel seu número, així que no canviïs mai el número d'una que ja es fa servir:

| Camp | Significat |
|---|---|
| `version` | El seu número, a partir de l'1. Obligatori |
| `title`, `text`, `checkbox_label` | Què mostra el diàleg: un títol i una etiqueta de 200 caràcters com a màxim, un text de 20000 com a màxim |
| `enabled` | Si els usuaris accepten aquesta; com a màxim una versió |
| `ask_again` | Amb un títol, un text o una etiqueta modificats, `true` ho torna a demanar a tothom que l'havia acceptat |

---

## Canviar un text a git

El que has d'escriure depèn de a qui s'ha de tornar a demanar:

| Què vols | Què has de canviar |
|---|---|
| Corregir una errada, i no tornar-ho a demanar a ningú | El text de la versió |
| Canviar el text, i tornar-ho a demanar a tothom | El text, amb `ask_again: true` |
| Condicions noves, i conservar el registre de les antigues | Afegeix una entrada amb el `version` següent i `enabled: true`, i posa l'antiga a `enabled: false` |
