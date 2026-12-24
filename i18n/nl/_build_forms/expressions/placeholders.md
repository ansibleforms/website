---
layout: default
title: "Placeholders"
parent: "Expressies"
nav_order: 1
translated_from: aa265320dc2490f7185948581aa9176e6559de8c
---

# Placeholders
{: .no_toc }

Verwijs naar een ander veld, een constante of de huidige gebruiker met `$(...)`
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat een placeholder is

Een placeholder is een verwijzing in de vorm `$(reference)`. Die wordt door een waarde vervangen voordat de tekst waarin hij staat wordt gebruikt.

Placeholders werken in `expression`, `query` en `default` van een veld (met of zonder `evalDefault`), in de limieten ervan (zoals `minValue` of `maxLength`), en in `label`, `help` en `placeholder`. Een veld waarvan `expression`, `query` of `default` een placeholder bevat, hangt af van het veld dat de placeholder noemt: het wacht tot dat veld een waarde heeft, en wordt opnieuw geëvalueerd telkens als die waarde verandert. Zo bouw je trapsgewijze keuzelijsten.

```yaml
- name: city
  type: enum
  values: [Amsterdam, Brussels]
- name: datacenter
  type: enum
  dbConfig: CMDB            # a database of Connections > Databases
  query: select name from cmdb.datacenter where city='$(city)'
```

---

## Waarnaar een placeholder kan verwijzen

Een placeholder noemt een veld van het formulier, of een van deze, die elk formulier heeft:

| Verwijzing | Wat erin zit |
|---|---|
| `$(field)` | de waarde van een ander veld van het formulier |
| `$(name)`, een constante | een [constante](../repositories/constants.html), of een waarde uit de `varsFiles` van het formulier |
| `$(__user__)` | de aangemelde gebruiker: `username`, `type`, `groups`, `roles` |
| `$(__repository__)` | de repository waaruit het formulier wordt gelezen (sinds 7.8.0): haar `name`, en haar `path`, haar map op de server |
| `$(__parent__.field)` | in een [subformulier](../forms/subform.html) (een rij van een lijst, een stap van een wizard), een waarde van het bovenliggende formulier |

```yaml
expression: "'$(__user__.username)'"
expression: $(__user__.groups)
expression: "fn.fnReadYamlFile('$(__repository__.path)/extra_vars/my_defined_variables.yml', '.my_list')"
```

Met `__repository__` leest een formulier een bestand uit zijn repository zonder de repository of haar map te noemen. Zijn [subformulieren](../forms/subform.html) (lijstrijen, wizardstappen) lezen die van het formulier, en een formulier in geen enkele repository (de lokale formulierenmap) leest `name` en `path` leeg. Een serverexpressie haalt de waarde uit het formulier dat de server heeft geladen, nooit van de browser. Geef geen enkel veld een van de gereserveerde namen `__user__`, `__repository__`, `__parent__`, `__output__`, `__jobid__` of `__ansibleforms__`: het formulier waarschuwt ervoor.

Het formulier waarschuwt ook voor elke andere naam die met `__` begint, behalve de namen hieronder. Een veld met een van deze namen stelt die optie van de job in bij het starten, vóór de eigen eigenschap van het formulier (`__runner__` vóór `runner`):

- **Wat er draait, en waar**: `__runner__`, `__awx__`, `__template__`, `__playbook__`, `__playbookRepository__`, `__playbookSubPath__`, `__executionEnvironment__`, `__instanceGroups__`, `__scmBranch__`
- **Hoe het draait**: `__inventory__`, `__limit__`, `__tags__`, `__skipTags__`, `__check__`, `__diff__`, `__verbose__`, `__verbosity__`, `__keepExtravars__`, `__allowJinjaInExtravars__`
- **Referenties**: `__credentials__`, `__ansibleCredentials__`, `__vaultCredentials__`, `__awxCredentials__`

---

## Een deel van een waarde lezen

Met punt- en indexnotatie lees je een deel van een waarde, zolang het pad alleen letters, cijfers, `_`, `-`, `.` en `[n]` bevat:

| Placeholder | Op | Geeft |
|---|---|---|
| `$(field)` | een tekst-, getal- of wachtwoordveld | de waarde |
| `$(field)` | een enum met records | de `placeholderColumn` van het geselecteerde record, anders de eerste kolom |
| `$(field.col)` | een enum met records | die kolom van het geselecteerde record |
| `$(field)` | een enum met `multiple: true` | de gekozen kolom van elk geselecteerd record, als array |
| `$(field)` | een expressie, lijst of constante | de hele waarde (een lijst geeft haar rijen) |
| `$(field.a.b)`, `$(f[0].x)` | een expressie of constante | dat deel van het object of de array |

Een pad op een `list`-veld wordt genegeerd, `$(mylist[0].name)` geeft al zijn rijen: schrijf `$(mylist)[0].name` in een expressie.

Met `placeholderColumn: "*"` op een enum geeft `$(field)` het hele geselecteerde record in plaats van één kolom.

```yaml
- name: city
  type: enum
  dbConfig: CMDB
  query: select id, name from cmdb.city
  valueColumn: name
  placeholderColumn: id        # $(city) gives the id; $(city.name) still gives the name
- name: servers
  type: expression
  expression: "[{name: 'web1'}, {name: 'web2'}]"
  runLocal: true
- name: first_server
  type: expression
  expression: $(servers[0].name)   # 'web1'
  runLocal: true
```

---

## Hoe de waarde wordt ingevoegd

Hoe een waarde in de tekst wordt ingevoegd, hangt af van waar de placeholder staat.

| Waar | Voorbeeld | Wordt |
|---|---|---|
| een expressie, buiten aanhalingstekens | `$(count) + 1` | een JavaScript-literal: een getal blijft een getal, een tekst wordt een string tussen aanhalingstekens, een object of array een literal |
| een expressie, een volledige string tussen aanhalingstekens | `fn.fnLs('$(dir)')` | dezelfde literal, aanhalingstekens inbegrepen, zodat een waarde met een aanhalingsteken erin niet kan ontsnappen |
| een expressie, binnen een langere string | `'$(dir)/vars'` | de tekst, ge-escaped voor die string |
| een query, een label, een helptekst | `where city='$(city)'` | de tekst |

Een expressie die alleen uit een placeholder van een heel object bestaat, zoals `$(__user__)` of een constante die een map is, werkt met `runLocal: true`. Op de server mislukt ze met een syntaxisfout, tenzij ze tussen ronde haken staat: `($(__user__))`.

Een veld waarvan nog niet alle placeholders kunnen worden opgelost, wordt niet geëvalueerd; met `ignoreIncomplete: true` wordt een ontbrekende waarde in plaats daarvan als `undefined` ingevoegd.

### Backticks en `${` in een waarde

Vanaf 7.3.0 kan een veldwaarde niet als code draaien wanneer de server haar in een expressie invoegt (remote expressies, launch-validatie, MCP en chat). Een backtick of `${` in de waarde wordt als unicode-escape geschreven (`\u0060`, `\u0024{`), zodat het tekst blijft, zelfs binnen een template literal. Expressies aan de serverkant weigeren template literals helemaal; gebruik daarvoor `runLocal`.

Een `runLocal`-expressie die in de browser wordt geëvalueerd, voegt de waarde in zoals de tabel hierboven zegt, zonder die escape, dus zet daar geen placeholder binnen een template literal.

---

## Zie ook

Gerelateerde pagina's en FAQ-items:

- [Lokale expressies](local.html) en [Remote expressies](remote.html): waar de meeste placeholders worden gebruikt
- [FAQ: Trapsgewijze keuzelijsten](../faq.html#cascaded-dropdowns) en [Placeholders in velden](../faq.html#field-placeholders): meer voorbeelden
- [FAQ: Hoe krijg ik toegang tot de gegevens van het bovenliggende formulier in een subformulier?](../faq.html#how-do-i-access-parent-form-data-inside-a-subform)
