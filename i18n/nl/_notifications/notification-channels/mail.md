---
layout: default
title: "Mail"
parent: "Kanalen"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Mail
{: .no_toc }

Mail via een SMTP-server, en de standaardmailserver
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor het dient

Een mailkanaal is een mailserver waarlangs AnsibleForms verstuurt: de goedkeuringsverzoeken van een formulier, zijn jobmeldingen en de eigen mails van de app. Het kan een SMTP-server zijn, of vanaf 7.6.0 Microsoft 365, beschreven op [Microsoft 365](microsoft-365.html). Je kunt er meerdere hebben, bijvoorbeeld één per afdeling, en een formulier kiest er een door het in `channels:` te noemen. Een formulier dat geen mailkanaal noemt, verstuurt zijn mails via het **standaard**kanaal.

---

## Wat je eerst nodig hebt

Het adres en de poort van de mailserver, of die TLS gebruikt, en het account waarmee hij zich aanmeldt, als dat nodig is. In AnsibleForms komt dat in een referentie: onder [Verbindingen > Referenties](../credentials.html) maak je een **smtp**-referentie met de **Mail server**, de **Mail poort**, **TLS gebruiken** en de aanmelding. Een relay die mail zonder aanmelding aanneemt, krijgt een smtp-referentie met **Geen aanmelding**: alleen de server, de poort en TLS, geen gebruiker of wachtwoord.

---

## Het toevoegen

Onder **Verbindingen > Meldingen**, **Meldingskanaal toevoegen**, geef je het een naam zoals `mail-ops` en kies je het type **Mail**. Er volgen twee stappen:

- **Referenties**: de **Referentie** die je maakte, de smtp-referentie, of een Microsoft Entra ID-referentie om via Microsoft 365 te versturen. Met Entra ID verschijnt ook **Verzenden via**; zie [Microsoft 365](microsoft-365.html).
- **Afzender**: **Mail afzender**, het adres waarvan ontvangers de mail zien komen, zoals `ansibleforms@example.com`.

Het eerste mailkanaal wordt de standaard.

---

## Het standaardmailkanaal

Er is steeds één mailkanaal de standaard, in de lijst gemarkeerd met een pilletje **Standaard**. **Als standaard instellen** in het menu van een rij verplaatst dat naar een ander kanaal, net als de schakelaar **Standaard** op het tabblad **Details** van de pagina van een kanaal.

Vanaf 7.6.0 verstuurt de app geen mail zolang geen enkel mailkanaal de standaard is, of zolang het standaardkanaal is uitgeschakeld; alleen een formulier dat een eigen mailkanaal noemt, verstuurt nog via dat kanaal. Vóór 7.6.0 stonden de mailinstellingen op de instellingenpagina; de upgrade maakte er een standaardmailkanaal `default` van, met een nieuwe smtp-referentie `mail-login` voor zijn aanmelding.

---

## Oudere kanalen met een eigen server

Een kanaal dat gemaakt is voordat referenties een server bevatten, houdt zijn eigen **Mail server**, **Mail poort** en **TLS gebruiken** op zijn pagina, en meldt zich aan met de aanmelding van zijn referentie. Een kanaal zonder enige referentie is een relay: het verstuurt zonder aanmelding via de server op zijn pagina. Zodra een kanaal een referentie met een server noemt, wordt de server die op het kanaal is ingevuld vergeten.

---

## Wat het verstuurt

Een goedkeuringsverzoek is een mail met de titel en het bericht van het formulier en, vanaf 7.12.0, drie knoppen: **Goedkeuren**, **Afwijzen** en **Job openen**. Goedkeuren en Afwijzen openen de beoordeling van de job in AnsibleForms met die keuze klaar; de goedkeurder bevestigt daar nog. Een jobmelding is een mail met haar titel, haar tekst en een knop naar de job; als een job eindigt, is de tekst de uitvoer van de job. Zolang de **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**) leeg is, wordt geen van beide verstuurd en meldt het log dat, al werkt **Test versturen** wel.

---

## Als code

In een repository of in de config seed noemt een mailkanaal zijn referentie:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # het standaardmailkanaal
```

In de [config seed](../seed/) staat hetzelfde item onder `notifications:` (`notification_channels:` vóór 7.8.0, nog gelezen maar verouderd); de oude `mail_*`-sleutels onder `settings:` werken nog, maar zijn eveneens verouderd. Zie [Als code](../notifications/as-code.html).

---

## Testen

**Test versturen** vraagt om een adres en stuurt er via het kanaal zoals het is opgeslagen een testmail naartoe. Het werkt ook op een uitgeschakeld kanaal, en als het mislukt, zegt het dialoogvenster waarom.
