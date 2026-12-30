---
layout: default
title: "Punti di approvazione"
parent: "File dei moduli"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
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

Dalla 7.3.0 l'utente che ha avviato un job non può approvarlo, nemmeno con uno dei ruoli dell'approvazione, quindi serve una seconda persona; un amministratore può sempre approvare, anche i propri job. Chi l'ha avviato, se è uno dei suoi approvatori, può comunque rifiutare il proprio job, per ritirarlo. Imposta `allowSelf: true` quando può anche approvarlo, per esempio in un modulo di test:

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

Dalla 7.12.0 un'approvazione indica i suoi approvatori con `roles`, `groups` (`<type>/<group>`) e `users` (`<type>/<username>`), uno qualsiasi dei tre. Il tipo è `local`, `ldap`, `entraid` o `oidc`, e un nome semplice è locale. Un'approvazione che non ne indica nessuno attende un admin. Con `stages` l'approvazione procede in ordine: ogni fase ha i propri approvatori, `required`, `timeout` e `onTimeout`, e facoltativamente `title`, `notifications` e `channels` propri. La fase successiva inizia quando una è approvata; un rifiuto in qualsiasi fase termina il job. Un team lead, poi 2 DBA su 3:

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

Chi ha approvato una fase non può approvarne una successiva, quindi ogni fase richiede un'altra persona; imposta `allowSameApprover: true` per consentirlo. Un admin può sempre farlo. La pagina del job mostra le fasi in catena, con i voti della fase in corso e chi deve ancora decidere. Un modulo con una sola approvazione e senza `stages` funziona come prima, come una sola fase.

Nel designer, la sezione **Chiedi approvazione** della scheda **Visuale** di un modulo modifica le fasi: **Aggiungi fase** ne aggiunge una, e ognuna ha titolo, ruoli, gruppi, utenti, quorum e timeout.

---

## Più approvatori

Dalla 7.12.0 `required` dice quante persone diverse devono approvare prima che il job venga eseguito, 1 per impostazione predefinita. Qui due dei DBA devono essere d'accordo:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- Il job resta in attesa fino ad allora, e il suo output conta i voti: `approved by alice, 1 of 2`.
- Ogni persona vota una volta. Il voto di un delegato conta per la persona che sostituisce.
- Un solo rifiuto lo respinge, per quanti abbiano approvato prima.
- Un admin conta come un approvatore.
- Un `required` superiore al numero di `users`, senza ruoli né gruppi, viene rifiutato quando si salva il modulo: non potrebbe mai essere raggiunto.

Con `stages`, ogni fase ha un `required` proprio.

---

## Un limite di tempo

Dalla 7.12.0 `timeout` dice quanti secondi il job attende la sua approvazione, e `onTimeout` cosa succede allora: `reject`, il valore predefinito, o `approve`. Questa viene rifiutata dopo un giorno:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Senza un `timeout`, o con `0`, il job attende finché qualcuno non decide o, dalla 7.14.0, fino al limite di tempo dell'istanza, quando ne ha uno.
- Con `required` superiore a 1, `onTimeout` decide qualunque sia il numero di approvazioni raccolte fino a quel momento.
- Con `stages`, ogni fase ha il proprio; una fase approvata dal suo timeout avvia la successiva.
- L'output del job lo dice, `expired after 86400 seconds` o `automatically approved after 86400 seconds`. Non è un voto.
- Una [notifica](../notifications/jobs.html) con `onEvent: [timeout]` te ne informa.

Dalla 7.14.0 un admin può impostare un limite di tempo in ore per ogni approvazione senza un proprio `timeout`: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), in **Impostazioni > Sistema > Job**, nella scheda **Limiti**. È `0` per impostazione predefinita, cioè nessun limite.

- Un job che attende così a lungo viene rifiutato, e il suo output dice `expired after 48 h (APPROVAL_MAX_HOURS)`. Viene inviato anche l'evento `timeout`.
- Un'approvazione con un `timeout` lo mantiene, più breve o più lungo, con il suo `onTimeout`.
- Con `stages`, ogni fase senza un `timeout` conta dal proprio inizio.
- Una modifica si applica senza riavvio, anche ai job già in attesa.

L'[attività di sistema](../jobs/system-tasks.html) **Termina le approvazioni scadute** controlla entrambi ogni minuto.

---

## Chi ha votato

Dalla 7.12.0 ogni voto viene conservato: chi ha approvato o rifiutato, quando, per conto di chi, e un commento facoltativo. La pagina del job li mostra in **Voti**, e restano dopo la pulizia del job. Vedi [Chi ha votato](../profile/approvals/answering.html#who-voted).

---

## In un workflow

Un [workflow](../workflows/running.html#approvals) chiede un'approvazione nei suoi nodi di approvazione, con gli approvatori, le fasi e i canali dell'`approval` del suo modulo. Un nodo può impostare un quorum e un limite di tempo propri.

---

## Chiedere in Slack, Teams, Telegram o via mail

Un'approvazione invia la sua richiesta agli indirizzi mail in `notifications` e ai [canali di notifica](../notification-channels.html) in `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

Dalla 7.12.0 il messaggio ha **Approva** e **Rifiuta**. Votano direttamente in Slack quando il canale usa un'[app Slack](../notification-channels/slack.html#voting-from-slack), e aprono l'esame del job in AnsibleForms da un webhook Slack, Microsoft Teams, Telegram e mail. Vedi [Richieste di approvazione](../notifications/approvals.html).

---

## Delega

Dalla 7.12.0 un utente assente affida le sue approvazioni a un altro utente, un gruppo o un ruolo per un periodo, da **Profilo > Approvazioni** (vedi [Approvazioni](../profile/approvals.html)). Dal primo all'ultimo giorno il delegato approva o rifiuta al suo posto in ogni fase che lo indica, e i voti del job lo dicono: `approved by john, for ldap/maria`.

- A un gruppo o un ruolo, può votare qualsiasi membro del gruppo o chi ha il ruolo, verificato al momento del voto.
- Il suo voto dice quale: `approved by john (ldap/DBAs), for ldap/maria`.
- Un utente conta una volta nel `required` di una fase, che voti lui o il suo delegato.
- Il delegato non approva mai per l'utente che ha avviato il job, a meno che non sia impostato `allowSelf`, ma può rifiutarlo per lui.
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
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
