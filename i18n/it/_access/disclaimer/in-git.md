---
layout: default
title: "In git"
parent: "Disclaimer"
nav_order: 4
translated_from: 8e9960b1f3abd3b45a3576a3ef1ca7db07a10c89
---

# In git
{: .no_toc }

Tenere le versioni del disclaimer in un repository o nel seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: i testi possono stare in git, revisionati come ogni altro file, dalla 7.8.0. Chi li ha accettati resta solo nell'app.

---

## Dove scriverle

Entrambi i posti accettano le stesse voci:

| Posto | Chiave | Per saperne di più |
|---|---|---|
| Un repository con `use_for_disclaimer` | `controller_disclaimer:` | [Configurazione come codice](../repositories/config-as-code.html) e il suo tipo [Disclaimer](../repositories/config-types.html#disclaimer) |
| Il config seed | `disclaimer:`, con le sue versioni sotto `items:` | [Esempio](../seed/example.html) |

Per esempio, in un repository:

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

## I campi

Una versione viene trovata dal suo numero, quindi non cambiare mai il numero di una già in uso:

| Campo | Significato |
|---|---|
| `version` | Il suo numero, a partire da 1. Obbligatorio |
| `title`, `text`, `checkbox_label` | Ciò che mostra la finestra di dialogo: un titolo e un'etichetta di al massimo 200 caratteri, un testo di al massimo 20000 |
| `enabled` | Se gli utenti accettano questa; una versione al massimo |
| `ask_again` | Con un titolo, un testo o un'etichetta modificati, `true` chiede di nuovo a tutti quelli che l'avevano accettata |

---

## Modificare un testo in git

Cosa scrivere dipende da chi deve ricevere di nuovo la richiesta:

| Cosa vuoi fare | Cosa cambiare |
|---|---|
| Correggere un refuso, senza chiedere di nuovo a nessuno | Il testo della versione |
| Cambiare il testo, e chiedere di nuovo a tutti | Il testo, con `ask_again: true` |
| Nuove condizioni, conservando la registrazione di quelle vecchie | Aggiungi una voce con il `version` successivo ed `enabled: true`, e imposta quella vecchia a `enabled: false` |
