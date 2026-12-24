---
layout: default
title: "Segnaposto"
parent: "Espressioni"
nav_order: 1
translated_from: aa265320dc2490f7185948581aa9176e6559de8c
---

# Segnaposto
{: .no_toc }

Fare riferimento a un altro campo, a una costante o all'utente corrente con `$(...)`
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Che cos'è un segnaposto

Un segnaposto è un riferimento scritto come `$(reference)`. Viene sostituito da un valore prima che il testo che lo contiene venga usato.

I segnaposto funzionano in `expression`, `query` e `default` di un campo (con o senza `evalDefault`), nei suoi limiti (come `minValue` o `maxLength`), e in `label`, `help` e `placeholder`. Un campo la cui `expression`, `query` o `default` contiene un segnaposto dipende dal campo che nomina: attende finché quel campo ha un valore, e viene valutato di nuovo ogni volta che quel valore cambia. È così che si costruiscono i menu a tendina a cascata.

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

## A cosa può fare riferimento un segnaposto

Un segnaposto nomina un campo del modulo, oppure uno di questi, che ogni modulo ha:

| Riferimento | Cosa contiene |
|---|---|
| `$(field)` | il valore di un altro campo del modulo |
| `$(name)`, una costante | una [costante](../repositories/constants.html), o un valore dai `varsFiles` del modulo |
| `$(__user__)` | l'utente che ha effettuato l'accesso: `username`, `type`, `groups`, `roles` |
| `$(__repository__)` | il repository da cui viene letto il modulo (dalla 7.8.0): il suo `name`, e il suo `path`, la sua cartella sul server |
| `$(__parent__.field)` | in un [sottomodulo](../forms/subform.html) (una riga di lista, un passo di wizard), un valore del modulo padre |

```yaml
expression: "'$(__user__.username)'"
expression: $(__user__.groups)
expression: "fn.fnReadYamlFile('$(__repository__.path)/extra_vars/my_defined_variables.yml', '.my_list')"
```

Con `__repository__` un modulo legge un file tenuto nel suo repository senza indicare il repository né la sua cartella. I suoi [sottomoduli](../forms/subform.html) (righe di una lista, passi di un wizard) leggono quello del modulo, e un modulo che non si trova in nessun repository (la cartella locale dei moduli) legge `name` e `path` vuoti. Un'espressione lato server lo prende dal modulo caricato dal server, mai dal browser. Non dare a nessun campo uno dei nomi riservati `__user__`, `__repository__`, `__parent__`, `__output__`, `__jobid__` o `__ansibleforms__`: il modulo lo segnala con un avviso.

Il modulo avvisa anche di ogni altro nome che inizia con `__`, tranne i nomi qui sotto. Un campo con uno di questi imposta quell'opzione del job all'avvio, al posto della proprietà del modulo stesso (`__runner__` al posto di `runner`):

- **Cosa gira, e dove**: `__runner__`, `__awx__`, `__template__`, `__playbook__`, `__playbookRepository__`, `__playbookSubPath__`, `__executionEnvironment__`, `__instanceGroups__`, `__scmBranch__`
- **Come gira**: `__inventory__`, `__limit__`, `__tags__`, `__skipTags__`, `__check__`, `__diff__`, `__verbose__`, `__verbosity__`, `__keepExtravars__`, `__allowJinjaInExtravars__`
- **Credenziali**: `__credentials__`, `__ansibleCredentials__`, `__vaultCredentials__`, `__awxCredentials__`

---

## Accedere a una parte del valore

La notazione a punti e a indici legge una parte di un valore, purché il percorso contenga solo lettere, cifre, `_`, `-`, `.` e `[n]`:

| Segnaposto | Su | Restituisce |
|---|---|---|
| `$(field)` | un campo di testo, numero o password | il valore |
| `$(field)` | un enum di record | la `placeholderColumn` del record selezionato, altrimenti la sua prima colonna |
| `$(field.col)` | un enum di record | quella colonna del record selezionato |
| `$(field)` | un enum con `multiple: true` | la colonna scelta di ogni record selezionato, come array |
| `$(field)` | un'espressione, una lista o una costante | l'intero valore (una lista restituisce le sue righe) |
| `$(field.a.b)`, `$(f[0].x)` | un'espressione o una costante | quella parte dell'oggetto o dell'array |

Un percorso su un campo `list` viene ignorato, `$(mylist[0].name)` dà tutte le sue righe: scrivi `$(mylist)[0].name` in un'espressione.

Impostando `placeholderColumn: "*"` su un enum, `$(field)` restituisce l'intero record selezionato invece di una colonna.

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

## Come viene inserito il valore

Il modo in cui un valore viene scritto nel testo dipende da dove si trova il segnaposto.

| Dove | Esempio | Diventa |
|---|---|---|
| un'espressione, fuori dagli apici | `$(count) + 1` | un letterale JavaScript: un numero resta un numero, un testo diventa una stringa tra apici, un oggetto o un array un letterale |
| un'espressione, l'intera stringa tra apici | `fn.fnLs('$(dir)')` | lo stesso letterale, apici compresi, così un valore che contiene un apice non può uscirne |
| un'espressione, dentro una stringa più lunga | `'$(dir)/vars'` | il testo, con l'escape per quella stringa |
| una query, un'etichetta, un testo di aiuto | `where city='$(city)'` | il testo |

Un'espressione che è solo un segnaposto di un intero oggetto, come `$(__user__)` o una costante che è una mappa, funziona con `runLocal: true`. Sul server fallisce con un errore di sintassi, a meno che non sia tra parentesi tonde: `($(__user__))`.

Un campo i cui segnaposto non possono ancora essere risolti tutti non viene valutato; con `ignoreIncomplete: true` un valore mancante viene invece scritto come `undefined`.

### Backtick e `${` in un valore

Dalla 7.3.0 il valore di un campo non può essere eseguito come codice quando il server lo scrive in un'espressione (espressioni remote, validazione all'avvio, MCP e chat). Un backtick o `${` nel valore viene scritto come escape unicode (`\u0060`, `\u0024{`), così resta testo anche dentro un template literal. Le espressioni lato server rifiutano del tutto i template literal; per quelli usa `runLocal`.

Un'espressione `runLocal` valutata nel browser inserisce il valore come indicato nella tabella sopra, senza quell'escape, quindi lì non mettere un segnaposto dentro un template literal.

---

## Vedi anche

Pagine correlate e voci delle FAQ:

- [Espressioni locali](local.html) e [Espressioni remote](remote.html): dove si usa la maggior parte dei segnaposto
- [FAQ: Menu a tendina a cascata](../faq.html#cascaded-dropdowns) e [Segnaposto dei campi](../faq.html#field-placeholders): altri esempi
- [FAQ: Come accedo ai dati del modulo padre dentro un sottomodulo?](../faq.html#how-do-i-access-parent-form-data-inside-a-subform)
