---
layout: default
title: Goedkeuringsverzoeken
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Goedkeuringsverzoeken
{: .no_toc }

Per mail of kanaal om goedkeuring vragen, en vanuit het bericht beslissen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wie gevraagd wordt

Als een job een [goedkeuringspunt](../forms/approval.html) bereikt, wacht hij en gaat het verzoek van de goedkeuring uit:

- `notifications`: de e-mailadressen die de goedkeuringsmail krijgen;
- `channels`: de [meldingskanalen](../notification-channels.html) die het goedkeuringsbericht krijgen, Slack, Microsoft Teams, Telegram of een webhook. Een mailkanaal in de lijst stuurt de goedkeuringsmail via die server in plaats van de standaardserver.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Met [fasen](../forms/approval.html#approvers-and-stages) stuurt elke fase bij de start een eigen verzoek, met de fase in de titel ("Titel: DBAs (fase 2 van 2)"). Een fase kan eigen `notifications` en `channels` noemen; zonder die gebruikt ze die van de goedkeuring.

---

## Links Goedkeuren en Afwijzen

Vanaf 7.12.0 heeft het verzoek drie knoppen, **Goedkeuren**, **Afwijzen** en **Job openen**: op de Teams-kaart, in het Slack-bericht, in de mail, en als links in de Telegram-tekst. Een webhook krijgt de eerste twee als `{{approveLink}}` en `{{rejectLink}}`.

**Goedkeuren** en **Afwijzen** openen het beoordelingsvenster van de job met die keuze ingevuld, na een aanmelding als dat nodig is (ook single sign-on):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Een link beslist niets uit zichzelf: de goedkeurder klikt de keuze nog aan in het venster, gecontroleerd als elke andere stem, dus een mailscanner die hem opent verandert niets. Een link van een afgelopen fase zegt dat de goedkeuring al beslist is, en wie niet mag beslissen hoort dat. Zonder **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**, zie [Reverse proxy](../production/reverse-proxy.html)) hebben de berichten geen links.

---

## Zodra een fase beslist is

Vanaf 7.12.0 horen de kanalen hoe ze eindigde:

| Kanaal | Wat het krijgt |
|---|---|
| Microsoft Teams, Slack | Een kort vervolgbericht als de fase eindigt: "Job 42: approved by maria at 10:42", of afgewezen, verlopen, afgebroken, verwijderd |
| Telegram | Zijn bericht wordt bij elke stem bewerkt, met wie stemde en wanneer, en verliest zijn links Goedkeuren en Afwijzen als de fase eindigt |
| Mail, webhook | Niets meer |

De tijden staan in de tijdzone van de app (**Instellingen > Uiterlijk > Standaardwaarden**). Een vervolgbericht komt één keer per fase, hoeveel mensen er ook stemmen. De stem van een vervanger zegt voor wie: "approved by john, for ldap/maria" (zie [Delegatie](../forms/approval.html#delegation)).
