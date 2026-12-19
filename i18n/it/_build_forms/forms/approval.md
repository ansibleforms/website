---
layout: default
title: Punti di approvazione
parent: "Tipi di modulo"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# Punti di approvazione
{: .no_toc }

Mettere in pausa un job finché qualcuno non lo approva
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Come funziona

Un punto di approvazione mette in pausa il job nel suo punto del modulo finché un approvatore non risponde:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Approvare il proprio job

Dalla 7.3.0 l'utente che ha avviato un job non può approvarlo, nemmeno con uno dei ruoli dell'approvazione, quindi serve una seconda persona; un amministratore può sempre approvare, anche i propri job. Chi l'ha avviato può comunque rifiutare (ritirare) il proprio job. Imposta `allowSelf: true` quando può anche approvarlo, per esempio in un modulo di test:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Approvatori e fasi

Dalla 7.12.0 un'approvazione indica i suoi approvatori con `roles`, `groups` locali (`local/<group>`) e `users` (`<type>/<username>`, un nome semplice è locale), uno qualsiasi dei tre. Con `stages` l'approvazione procede in ordine: ogni fase ha i propri approvatori, `required`, `timeout` e `onTimeout`, e un `title` facoltativo. La fase successiva inizia quando una è approvata; un rifiuto in qualsiasi fase termina il job. Un team lead, poi 2 DBA su 3:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Chi ha approvato una fase non può approvarne una successiva, quindi ogni fase richiede un'altra persona; imposta `allowSameApprover: true` per consentirlo. La pagina del job mostra le fasi in catena, con i voti della fase in corso e chi deve ancora decidere. Un modulo con una sola approvazione e senza `stages` funziona come prima, come una sola fase.

Nel designer, la sezione **Chiedi approvazione** della scheda **Visuale** di un modulo modifica le fasi: **Aggiungi fase** ne aggiunge una, e ognuna ha titolo, ruoli, gruppi, utenti, quorum e timeout.

---

## Delega

Dalla 7.12.0 un utente assente affida le sue approvazioni a un altro utente, un gruppo o un ruolo per un periodo, da **Profilo > Approvazioni** (vedi [Approvazioni](../profile/approvals.html)). Dal primo all'ultimo giorno il delegato approva o rifiuta al suo posto in ogni fase che lo indica, e i voti del job lo dicono: `approved by john, for ldap/maria`.

- A un gruppo o un ruolo, può votare qualsiasi membro del gruppo o chi ha il ruolo, verificato al momento del voto.
- Il suo voto dice quale: `approved by john (ldap/DBAs), for ldap/maria`.
- Un utente conta una volta nel `required` di una fase, che voti lui o il suo delegato.
- Il delegato non vota mai per l'utente che ha avviato il job, a meno che non sia impostato `allowSelf`.
- Un delegato non può passare ad altri ciò che gli è stato delegato, e un utente bloccato non delega né è delegato.

---

## Attributi

Gli attributi di un punto di approvazione:

<table>
  <thead>
    <tr>
      <th>Attributo</th>
      <th>Commenti</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obbligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / univoco</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">aggiunto nella versione {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Esempi

Esempi di punti di approvazione, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definizione, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
