---
layout: default
title: "Costanti"
parent: "File dei moduli"
nav_order: 3
redirect_from:
  - /config/constants.html
translated_from: 555d7384632ae126f9b65af03feadf590834a207
---

# Costanti
{: .no_toc }

Valori che ogni modulo può riusare, tenuti sotto controller_constants: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per i designer: le costanti contengono i valori che molti moduli condividono, l'indirizzo di un server o una lista di datacenter, scritti una volta e indicati in qualsiasi modulo.

---

## Le costanti in un repository

Le costanti sono un'unica mappa sotto `controller_constants:`, letta dal repository con il tipo di utilizzo **Costanti**, un repository al massimo.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

Il tipo di utilizzo **Costanti** si trova sotto **Designer** nel passo **Utilizzo** di un repository (vedi [I tipi di utilizzo](config-as-code.html#the-usage-types)). Ogni file YAML del repository, con qualsiasi nome e in qualsiasi cartella, che dà `controller_constants:` al primo livello contiene delle costanti: un solo file può contenerle tutte, oppure possono essere distribuite su più file, con ogni costante data una sola volta. Un repository che non ne contiene ancora riceve le prime in `constants/constants.yaml`.

Il valore di una costante è libero: un testo, un numero, un booleano, una lista o una mappa, annidata a piacere. La sua chiave è il suo nome, unico tra le chiavi dello stesso livello.

Senza un repository per loro, le costanti sono file della cartella locale [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) dalla 7.9.0, nello stesso formato, e un **Push** nel Designer le sposta in un repository (vedi [Inviare il contenuto locale](designer.html#pushing-local-content)).

---

## Come le usano i moduli

Ogni modulo ha ogni costante, indicata come si indica un campo, in un [segnaposto](../expressions/placeholders.html): `$(SERVERX)`, o una sua parte con `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Un segnaposto entra in una costante come entra in un campo espressione: `$(VCENTER)` dà l'intera mappa (come espressione intera, solo con `runLocal: true`), `$(VCENTER.fqdn)` uno dei suoi valori, `$(DATACENTERS[0])` il primo di una lista. Un valore dei `varsFiles` del modulo si indica allo stesso modo, quindi tieni i loro nomi distinti da quelli delle costanti.

Una costante non è di per sé una extravar: il playbook riceve i campi del modulo, non le sue costanti. Per passarne una, dalla a un campo, come fa il campo `local_out` `vcenter` qui sopra (vedi [Espressioni locali](../expressions/local.html)). Un job salvato non conserva mai una costante, e legge quella del momento. Lo stesso fa un rilancio con modifiche, o con la validazione all'avvio `enforce`; ogni altro rilancio [così com'era stato eseguito](../launch-validation/relaunching.html#two-kinds-of-relaunch) invia di nuovo i valori della prima esecuzione.

---

## Modificarle nel Designer

La sezione **Costanti** del Designer modifica le costanti, con l'[opzione di ruolo](role-options.html) `allowFormDesign`; senza, sono in sola lettura. Il suo esploratore dei file elenca i file che danno `controller_constants:`, dove **Nuova cartella** e **Nuovo file** ne aggiungono uno e la × rossa su una riga ne elimina uno. Il file aperto si mostra in tre schede:

| Scheda | Cosa mostra |
|---|---|
| **Visuale** | Le costanti come struttura: **Aggiungi costante**, una chiave spostata su o giù, messa sotto la chiave sopra o tolta da sotto la sua chiave. **Aggiungi sottochiave** è in **Modifica costanti** della barra degli strumenti |
| **YAML** | Il file così com'è, con i suoi commenti, con la sola chiave principale `controller_constants:` |
| **Anteprima** | Ogni costante con il suo riferimento, `$(NAME)`, da copiare, e i moduli che la usano |

**Salva** scrive il file, e con un repository la modifica attende il suo **Push**, come ogni salvataggio del Designer (vedi [Designer e push](designer.html)). Nella sezione Moduli, **Inserisci costante** nella barra degli strumenti mette il riferimento di una costante al cursore dello YAML.
