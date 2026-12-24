---
layout: default
title: "Slack"
parent: "Kanalen"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: bfe1e7a09fb89a8eabaa7c04bcea1c40e961a4b7
---

# Slack
{: .no_toc }

Een bericht in een Slack-kanaal, via een inkomende webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor het dient

Een Slack-kanaal post berichten in één kanaal van je Slack-workspace, bijvoorbeeld `#ops`: een mislukte nachtelijke patchrun, of een goedkeuringsverzoek waarop het team vanaf de telefoon kan reageren. AnsibleForms post via een inkomende webhook, een geheim adres dat Slack je voor dat kanaal geeft, zodat Slack AnsibleForms nooit hoeft te bereiken.

Het post op een van twee manieren, zijn **Bezorging**. Een **Inkomende webhook** is het eenvoudigst: de knoppen Goedkeuren en Afwijzen openen AnsibleForms, waar de goedkeurder bevestigt. Een **Slack-app** laat goedkeurders vanaf 7.12.0 in Slack zelf stemmen, zoals [Stemmen vanuit Slack](#voting-from-slack) uitlegt.

---

## De webhook maken in Slack

Een inkomende webhook hoort bij een Slack-app, die je één keer voor je workspace maakt:

1. Kies op [api.slack.com/apps](https://api.slack.com/apps) **Create New App**, dan **From scratch**, en kies je workspace.
2. Zet onder **Incoming Webhooks** **Activate Incoming Webhooks** aan.
3. Kies **Add New Webhook to Workspace**, kies het kanaal, zoals `#ops`, en sta het toe.
4. Kopieer de webhook-URL. Die begint met `https://hooks.slack.com/services/`.

Elk Slack-kanaal heeft een eigen webhook nodig: voor `#ops` en `#dba-approvals` voeg je twee webhooks en twee kanalen toe in AnsibleForms.

---

## Het toevoegen

Onder **Verbindingen > Meldingen**, **Meldingskanaal toevoegen**, geef je het een naam zoals `ops-slack` en kies je het type **Slack**. Houd in de stap **Bezorging** (vanaf 7.12.0) **Inkomende webhook** aan. De stap **Webhook** vraagt om één ding, de **Webhook**: plak de URL die je kopieerde.

Iedereen die dat adres heeft, kan in je kanaal posten, dus AnsibleForms behandelt het als een geheim: het wordt versleuteld opgeslagen en na het opslaan nooit meer getoond. Om het te wijzigen, plak je een nieuw adres.

---

## Wat het post

Elk bericht heeft zijn titel vet, zijn tekst, en knoppen eronder:

- Een [jobmelding](../notifications/jobs.html) heeft één knop, naar de job.
- Een [goedkeuringsverzoek](../notifications/approvals.html) heeft vanaf 7.12.0 **Goedkeuren**, **Afwijzen** en **Job openen**. Goedkeuren en Afwijzen openen de beoordeling van de job in AnsibleForms met die keuze klaar; de goedkeurder bevestigt daar nog, na aanmelding als dat nodig is.
- Als een goedkeuringsfase beslist is, komt er een kort vervolgbericht, zoals "Job 42: approved by maria at 10:42", met een knop naar de job (vanaf 7.12.0). Een bericht dat via een webhook is gepost, kan achteraf niet worden gewijzigd, dus via het vervolgbericht hoort het kanaal de uitkomst.

Zonder **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**) hebben de berichten geen knoppen, omdat er geen adres is om naar te linken. Alleen Goedkeuren en Afwijzen van een Slack-app blijven, omdat die in Slack stemmen.

---

## Als code

In een repository of in de config seed komt de webhook uit een omgevingsvariabele, zodat hij nooit in git staat:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Zie [Als code](../notifications/as-code.html).

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, post een testbericht in het Slack-kanaal. De test gebruikt het kanaal zoals het is opgeslagen, dus sla je wijzigingen eerst op, en hij werkt ook op een uitgeschakeld kanaal. Als hij mislukt, zegt het dialoogvenster waarom.

---

## Stemmen vanuit Slack

Vanaf 7.12.0 kan een Slack-kanaal via een Slack-app posten in plaats van via een webhook. Zijn goedkeuringsverzoeken hebben dan de knoppen **Goedkeuren** en **Afwijzen**, die in Slack zelf stemmen, nadat Slack de goedkeurder om bevestiging vraagt. Het bericht wordt bij elke stem bewerkt, zoals "Approved by maria at 10:42. 1 of 2 approvals.", en verliest zijn knoppen zodra de fase beslist is.

Niets op internet hoeft AnsibleForms te bereiken. AnsibleForms opent zelf een verbinding met Slack (Slack noemt dat Socket Mode), en de klikken komen daarover terug.

### De Slack-app maken

1. Kies op [api.slack.com/apps](https://api.slack.com/apps) **Create New App**, dan **From an app manifest**, en kies je workspace.
2. Plak het manifest hieronder en maak de app.
3. Maak onder **Basic Information** een **App-Level Token** met de scope `connections:write`. Het begint met `xapp-`.
4. Installeer de app onder **Install App** in je workspace en kopieer het **Bot User OAuth Token**. Het begint met `xoxb-`.
5. Nodig in het Slack-kanaal de bot uit met `/invite @AnsibleForms` en kopieer daarna de ID van het kanaal onderaan zijn details, zoals `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Maak één Slack-app per AnsibleForms-instantie. Slack geeft elke klik aan slechts één verbinding van een app, dus een test- en een productie-instantie die één app delen, zouden elk klikken missen.

### Haar toevoegen in AnsibleForms

Bewaar eerst elk token in een referentie van het type **api** onder **Verbindingen > Referenties**, met het token als wachtwoord: één voor het bot-token, één voor het app-token. Voeg dan het kanaal toe met het type **Slack** en de bezorging **Slack-app**. Het vraagt om de referentie **Bot-token** en de referentie **App-token**, en daarna om de **Kanaal-ID**.

Na het opslaan toont de pagina van het kanaal zijn **Verbinding**: verbonden, of waarom niet. **Test versturen** controleert beide tokens en post een testbericht, zodat een bot die niet in het kanaal is uitgenodigd meteen opvalt.

### Wie stemt

Wie klikt, is de AnsibleForms-gebruiker met hetzelfde e-mailadres als zijn Slack-account: een lokale gebruiker, of een gebruiker van een directory of single sign-on die zich al eens bij AnsibleForms aanmeldde. Zijn stem telt als een stem in de app: de goedkeurders van de goedkeuring, delegaties, het aantal benodigde goedkeuringen en de regel dat een aanvrager zijn eigen job niet goedkeurt, gelden allemaal. De uitvoer van de job meldt het, zoals "approved by maria, in Slack".

Als een klik niet kan tellen, ziet alleen wie klikte in Slack waarom: zijn e-mailadres past bij geen enkele gebruiker, meerdere gebruikers hebben het, hij is geen goedkeurder van deze fase, of de fase is al beslist.

### Als code

Een kanaal met een Slack-app noemt zijn twee referenties, hier ernaast gedeclareerd, met de tokens in omgevingsvariabelen:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Een Slack-app-kanaal roept `https://slack.com/api` aan. Stel voor een andere Slack, zoals GovSlack, `api_url` erop in op het adres van de Web API ervan: het heeft geen veld in de app.
