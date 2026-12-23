---
layout: default
title: "Goedkeuringsverzoeken"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Goedkeuringsverzoeken
{: .no_toc }

Goedkeuring vragen per mail of chat, en beslissen vanuit het bericht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Hoe het werkt

Als een job een [goedkeuringspunt](../forms/approval.html) bereikt, stopt hij en wacht hij op een beslissing. AnsibleForms stuurt dan een goedkeuringsverzoek naar de mensen die kunnen beslissen, per mail, in een chat, of allebei. Zij lezen wat de job wil doen en antwoorden vanuit het bericht zelf.

Een wijziging aan een productiedatabase, bijvoorbeeld:

1. Ann start het formulier; de job stopt bij zijn goedkeuring.
2. Het DBA-team krijgt een mail en een bericht in zijn Teams-kanaal.
3. Maria tikt op haar telefoon op **Goedkeuren**, bevestigt, en de job draait.
4. Het Teams-kanaal krijgt een korte notitie: "Job 42: approved by maria at 10:42".

---

## Wie gevraagd wordt

De goedkeuring noemt waar haar verzoek heen gaat, in twee lijsten:

- `notifications`: mailadressen die de goedkeuringsmail krijgen.
- `channels`: [meldingskanalen](../notification-channels.html) die het als bericht krijgen.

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

Een paar details:

- Een mailkanaal in `channels` stuurt de goedkeuringsmail via die server.
- Wie mag beslissen, komt uit `roles`, `groups` en `users`, niet uit deze lijsten.
- Iemand een verzoek sturen maakt hem nog geen goedkeurder.

### Met fasen

Als de goedkeuring [fasen](../forms/approval.html) heeft, vraagt elke fase zodra ze begint:

- Haar titel zegt welke fase het is: "Production database change: DBAs (fase 2 van 2)".
- Een fase mag eigen `notifications` en `channels` noemen.
- Een fase die er geen noemt, gebruikt die van de goedkeuring.

Zo kan de teamleider per mail worden gevraagd, en de DBA's later in hun eigen kanaal.

---

## Beslissen vanuit het bericht

Vanaf 7.12.0 bevat elk verzoek drie knoppen:

- **Goedkeuren**: opent de beoordeling van de job met Goedkeuren klaar.
- **Afwijzen**: opent de beoordeling van de job met Afwijzen klaar.
- **Job openen**: opent de pagina van de job.

Waar ze verschijnen:

- **Mail, Microsoft Teams en Slack**: als knoppen.
- **Telegram**: als links in de tekst.
- **Webhook**: als {% raw %}`{{approveLink}}`{% endraw %} en {% raw %}`{{rejectLink}}`{% endraw %}, voor zijn inhoud.

Goedkeuren en Afwijzen leiden naar AnsibleForms, waar de goedkeurder met één klik bevestigt. Wie niet aangemeld is, meldt zich eerst aan, ook met single sign-on, en komt in hetzelfde dialoogvenster uit. Met een [Slack-app](../notification-channels/slack.html#voting-from-slack) stemmen goedkeurders in plaats daarvan in Slack zelf.

### Waarom een link veilig is

- De link beslist niets uit zichzelf: de goedkeurder bevestigt nog.
- De stem wordt gecontroleerd als elke andere, dus alleen een goedkeurder van die fase kan hem geven.
- Een mailscanner of chatvoorbeeld die de link opent, verandert niets.
- Een link van een afgelopen fase zegt dat de goedkeuring al beslist is.

Een link ziet eruit als `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Wat de links nodig hebben

De links worden opgebouwd uit het eigen adres van de app, de **Publieke root URL** onder **Systeem > Algemeen**, op het tabblad **Server** (zie [Achter een reverse proxy](../production/reverse-proxy.html)). Zonder dat adres wordt geen goedkeuringsmail verstuurd en hebben de verzoeken in Teams, Telegram en Slack geen links. Alleen een [Slack-app](../notification-channels/slack.html#voting-from-slack) behoudt zijn Goedkeuren en Afwijzen, die in Slack stemmen.

---

## Zodra een fase beslist is

Vanaf 7.12.0 horen de kanalen ook hoe elke fase eindigde, zodat niemand een verzoek opent dat iemand anders al beantwoordde.

- **Microsoft Teams en Slack**: één kort vervolgbericht als de fase eindigt.
- **Telegram**: zijn bericht wordt bij elke stem bewerkt, en verliest aan het einde zijn links.
- **Slack-app**: zijn bericht wordt bij elke stem bewerkt, en verliest aan het einde zijn knoppen.
- **Mail en webhooks**: niets meer na het verzoek.

Een vervolgbericht zegt hoe de fase eindigde en wie besliste:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- hetzelfde voor een fase die verliep, werd afgebroken, of waarvan de job werd verwijderd.

Het komt één keer per fase, hoeveel mensen er ook stemmen, zodat een fase die drie goedkeuringen nodig heeft het kanaal niet vult. Tijden staan in de tijdzone van de app (**Instellingen > Uiterlijk > Standaardwaarden**). De stem van een vervanger zegt voor wie: "approved by john, for ldap/maria" (zie [Delegatie](../forms/approval.html)).
