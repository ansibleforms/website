---
layout: default
title: "Een goedkeuring beantwoorden"
parent: "Goedkeuringen"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Een goedkeuring beantwoorden
{: .no_toc }

Keur een job goed of wijs hem af in de app, in Slack, of vanuit een bericht in Teams, Telegram of je mail
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor iedereen die jobs goedkeurt: waar de verzoeken je bereiken, hoe je antwoordt, en wat je antwoord doet.

---

## De jobs die op je wachten

Een formulier kan een [goedkeuringspunt](../../forms/approval.html) hebben: zijn job stopt daar, met status `approve`, tot de mensen die het noemt, hebben geantwoord. Je merkt het op meerdere plaatsen:

- **De bel** in de kopbalk telt de jobs die wachten op een goedkeuring die je mag geven (zie [In de app](../../notifications/in-the-app.html)).
- **Jobs > Wacht op goedkeuring** toont ze.
- **Een bureaubladmelding**, als je die hebt aangezet (zie [Meldingen](../notifications.html)).
- **Een bericht** in Slack, Microsoft Teams, Telegram of je mail, als het formulier er daar een naartoe stuurt.

---

## Waar je kunt antwoorden

Vanaf 7.12.0 bevat een bericht ook **Goedkeuren** en **Afwijzen**, zodat je kunt beginnen waar je het leest:

| Waar | Wat Goedkeuren en Afwijzen doen |
|---|---|
| **De app** | Beslissen in de beoordeling van de job, met een opmerking als je wilt |
| **Slack**, via een Slack-app | Stemmen in Slack zelf, nadat Slack je om bevestiging vraagt |
| **Slack**, via een webhook | Openen de beoordeling van de job in AnsibleForms, waar je bevestigt |
| **Microsoft Teams** | Openen de beoordeling van de job in AnsibleForms, waar je bevestigt |
| **Telegram** | Openen de beoordeling van de job in AnsibleForms, waar je bevestigt; het zijn links in de tekst |
| **Mail** | Openen de beoordeling van de job in AnsibleForms, waar je bevestigt |
| **Een bureaubladmelding**, in Chrome en Edge | Stemmen meteen, zonder de app te openen |

Ben je niet aangemeld, dan brengt een link je eerst langs de aanmelding, en daarna naar de beoordeling. Een link waarvan de goedkeuring al beslist is, zegt dat en wijzigt niets.

Een admin kiest hoe Slack werkt bij het toevoegen van het kanaal (zie [Stemmen vanuit Slack](../../notification-channels/slack.html#voting-from-slack)). Om in Slack te stemmen heeft je Slack-account hetzelfde e-mailadres nodig als je AnsibleForms-gebruiker. Meld je je aan via een directory of single sign-on, dan moet je je al eens bij AnsibleForms hebben aangemeld. Hoe elk bericht eruitziet, staat op [Goedkeuringsverzoeken](../../notifications/approvals.html).

---

## Goedkeuren of afwijzen

**Goedkeuring beoordelen**, op de pagina van de job of in zijn rijmenu, toont wat er wordt gevraagd, het formulier, wie de job startte en wanneer. Het toont ook hoeveel goedkeuringen er tot nu toe zijn en wanneer het verloopt, als het formulier die instelt of, vanaf 7.14.0, de instantie een [tijdslimiet](../../forms/approval.html#a-time-limit) heeft.

| Antwoord | Wat er gebeurt |
|---|---|
| **Goedkeuren** | De job gaat verder, of wacht op de andere goedkeurders of op zijn volgende fase |
| **Afwijzen** | De job eindigt als `rejected`, wat de andere goedkeurders ook zeiden. In een [workflow](../../workflows/running.html#approvals) mislukt alleen de goedkeuring, en gaat de workflow verder langs haar *bij fout*-koppelingen |

Vanaf 7.12.0 kun je een **Opmerking** toevoegen, zoals een ticketnummer of de reden van een afwijzing. Ze wordt bij je stem bewaard. Een stem vanuit Slack of vanuit een bureaubladmelding heeft geen opmerking.

Je stemt één keer over een goedkeuring, en kunt je stem daarna niet meer wijzigen.

---

## Wat je niet kunt goedkeuren

In twee gevallen kan een goedkeurder worden geweigerd, zodat meer dan één persoon naar een job kijkt:

- **Een job die je zelf hebt gestart**, tenzij het formulier `allowSelf` instelt. Ben je een van de goedkeurders, dan kun je hem nog wel afwijzen, om hem in te trekken.
- **Een tweede fase van dezelfde job** (vanaf 7.12.0), als je een eerdere hebt goedgekeurd, tenzij het formulier `allowSameApprover` instelt.

Geen van beide geldt voor een admin, die elke job mag goedkeuren.

---

## Meerdere goedkeurders, fasen en tijdslimieten

Vanaf 7.12.0 kan een formulier om meer dan één antwoord vragen, of om een antwoord binnen een bepaalde tijd:

- **Meerdere goedkeurders**: de job wacht tot genoeg verschillende mensen hebben goedgekeurd, zoals 2 van de 3. Eén afwijzing is genoeg om hem te weigeren.
- **Fasen**: de ene groep keurt na de andere goed, zoals een teamleider en daarna de DBA's. Je wordt gevraagd zodra jouw fase begint.
- **Een tijdslimiet**: als niemand op tijd beslist, wordt de job vanzelf afgewezen of goedgekeurd, zoals het formulier aangeeft.

Als je weg bent, kan iemand anders voor je antwoorden: zie [Je goedkeuringen delegeren](delegating.html). Hoe een formulier de rest instelt, staat op [Goedkeuringspunten](../../forms/approval.html#approvers-and-stages).

---

## Wie heeft gestemd

Vanaf 7.12.0 toont de pagina van de job de **Stemmen**: wie goedkeurde of afwees, wanneer, voor wie als het een gedelegeerde was, en de opmerking erbij. Bij fasen toont ze elke fase en hoe die ervoor staat.

De uitvoer van de job meldt het ook, zoals `approved by maria, 1 of 2`, en `in Slack` voor een stem die daar is gegeven. Telegram, en Slack als het via zijn app werkt, bewerken hun bericht bij elke stem; Teams en een Slack-webhook krijgen één kort bericht als een fase is beslist.

De stemmen overleven de job: ze blijven bewaard als hij wordt opgeruimd. Een admin, of iedereen die het auditlogboek mag zien, leest ze allemaal in de API met `GET /api/v2/approval-votes`.
