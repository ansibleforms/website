---
layout: default
title: "Marcadors"
parent: "Expressions"
nav_order: 1
translated_from: e06fd90e46d7092d43603f0060401df4d87a0a02
---

# Marcadors
{: .no_toc }

Fes referència a un altre camp, a una constant o a l'usuari actual amb `$(...)`
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què és un marcador

Un marcador és una referència escrita com a `$(reference)`. Se substitueix per un valor abans que s'utilitzi el text que el conté.

Els marcadors funcionen a l'`expression`, la `query` i el `default` d'un camp (amb `evalDefault` o sense), als seus límits (com ara `minValue` o `maxLength`), i també al seu `label`, `help` i `placeholder`. Un camp amb un marcador a l'`expression`, la `query` o el `default` depèn del camp que anomena: espera fins que aquest camp tingui un valor, i es torna a avaluar cada vegada que aquest valor canvia. Així es construeixen els desplegables en cascada.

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

## A què pot fer referència un marcador

Un marcador anomena un camp del formulari, o un d'aquests, que tenen tots els formularis:

| Referència | Què conté |
|---|---|
| `$(field)` | el valor d'un altre camp del formulari |
| `$(name)`, una constant | una [constant](../repositories/constants.html), o un valor dels `varsFiles` del formulari |
| `$(__user__)` | l'usuari que ha iniciat la sessió: `username`, `type`, `groups`, `roles` |
| `$(__repository__)` | el repositori des del qual es llegeix el formulari (des de la 7.8.0): el seu `name`, i el seu `path`, la seva carpeta al servidor |
| `$(__parent__.field)` | en un [subformulari](../forms/subform.html) (una fila d'una llista, un pas d'un assistent), un valor del formulari pare |

```yaml
expression: "'$(__user__.username)'"
expression: $(__user__.groups)
expression: "fn.fnReadYamlFile('$(__repository__.path)/extra_vars/my_defined_variables.yml', '.my_list')"
```

Amb `__repository__` un formulari llegeix un fitxer desat al seu repositori sense indicar el repositori ni la seva carpeta. Els seus [subformularis](../forms/subform.html) (files d'una llista, passos d'un assistent) llegeixen el del formulari, i un formulari que no és a cap repositori (la carpeta local de formularis) llegeix `name` i `path` buits. Una expressió del servidor el pren del formulari que ha carregat el servidor, mai del navegador. No donis a cap camp un dels noms reservats `__user__`, `__repository__`, `__parent__`, `__output__`, `__jobid__` o `__ansibleforms__`: el formulari n'avisa.

El formulari també avisa de qualsevol altre nom que comenci per `__`, tret dels noms de sota. Un camp amb un d'aquests noms defineix aquella opció de la tasca en llançar-la, per sobre de la propietat del mateix formulari (`__runner__` per sobre de `runner`):

- **Què s'executa, i on**: `__runner__`, `__awx__`, `__template__`, `__playbook__`, `__playbookRepository__`, `__playbookSubPath__`, `__executionEnvironment__`, `__instanceGroups__`, `__scmBranch__`
- **Com s'executa**: `__inventory__`, `__limit__`, `__tags__`, `__skipTags__`, `__check__`, `__diff__`, `__verbose__`, `__verbosity__`, `__keepExtravars__`, `__allowJinjaInExtravars__`
- **Credencials**: `__credentials__`, `__ansibleCredentials__`, `__vaultCredentials__`, `__awxCredentials__`

---

## Accedir a una part d'un valor

La notació de punt i d'índex llegeix una part d'un valor, sempre que el camí només contingui lletres, dígits, `_`, `-`, `.` i `[n]`:

| Marcador | Sobre | Dona |
|---|---|---|
| `$(field)` | un camp de text, de número o de contrasenya | el valor |
| `$(field)` | un enum de registres | la `placeholderColumn` del registre seleccionat, o si no la seva primera columna |
| `$(field.col)` | un enum de registres | aquesta columna del registre seleccionat |
| `$(field)` | un enum amb `multiple: true` | la columna triada de cada registre seleccionat, com a matriu |
| `$(field)` | una expressió, una llista o una constant | el valor sencer (una llista dona les seves files) |
| `$(field.a.b)`, `$(f[0].x)` | una expressió o una constant | aquesta part de l'objecte o de la matriu |

Un camí en un camp `list` s'ignora, i `$(mylist[0].name)` dona totes les seves files: escriu `$(mylist)[0].name` en una expressió.

Posar `placeholderColumn: "*"` en un enum fa que `$(field)` doni tot el registre seleccionat en lloc d'una sola columna.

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

## Com s'insereix el valor

La manera com s'insereix un valor al text depèn d'on es troba el marcador.

| On | Exemple | Es converteix en |
|---|---|---|
| una expressió, fora de cometes | `$(count) + 1` | un literal JavaScript: un número continua sent un número, un text es converteix en una cadena entre cometes, un objecte o una matriu en un literal |
| una expressió, tota una cadena entre cometes | `fn.fnLs('$(dir)')` | el mateix literal, cometes incloses, de manera que un valor amb una cometa no se'n pot escapar |
| una expressió, dins d'una cadena més llarga | `'$(dir)/vars'` | el text, escapat per a aquesta cadena |
| una consulta, una etiqueta, un text d'ajuda | `where city='$(city)'` | el text |

Una expressió que només és un marcador d'un objecte sencer, com ara `$(__user__)` o una constant que és un mapa, funciona amb `runLocal: true`. Al servidor falla amb un error de sintaxi, tret que estigui entre parèntesis: `($(__user__))`.

Un camp els marcadors del qual encara no es poden resoldre tots no s'avalua; amb `ignoreIncomplete: true`, un valor que falta s'insereix com a `undefined`.

### Accents greus i `${` en un valor

A partir de la 7.3.0, el valor d'un camp no es pot executar com a codi quan el servidor l'insereix en una expressió (expressions remotes, validació del llançament, MCP i xat). Un accent greu o un `${` al valor s'escriu com una seqüència d'escapament Unicode (`\u0060`, `\u0024{`), de manera que continua sent text fins i tot dins d'una plantilla literal. Les expressions del costat del servidor rebutgen del tot les plantilles literals; per a això fes servir `runLocal`.

Una expressió `runLocal` avaluada al navegador insereix el valor tal com indica la taula anterior, sense aquest escapament, així que no posis un marcador dins d'una plantilla literal en aquest cas.

---

## Vegeu també

Pàgines relacionades i entrades de les PMF:

- [Expressions locals](local.html) i [Expressions remotes](remote.html): on s'utilitzen la majoria dels marcadors
- [PMF: Desplegables en cascada](../faq.html#cascaded-dropdowns) i [Marcadors de camp](../faq.html#field-placeholders): més exemples
- [PMF: Com accedeixo a les dades del formulari pare des d'un subformulari?](../faq.html#how-do-i-access-parent-form-data-inside-a-subform)
