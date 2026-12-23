---
layout: default
title: "Opnieuw starten en audit"
parent: "Chat-assistent"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Opnieuw starten en audit
{: .no_toc }

Opnieuw starten vanuit de chat, het audittrail en de beperkingen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Opnieuw starten

Een verzoek als "Start job 1234 opnieuw" (de gebruiker moet de job-ID typen, tenzij de chat die job zelf startte), voor een job van een formulier dat meedoet, toont een voorbeeld van een herstart onder dezelfde regels als `relaunch_job` van de MCP-server, inclusief de wachtwoordregel van [launch-validatie](../launch-validation), en toont een samenvatting **Opnieuw starten**; de knop start hem één keer. "Start job 1234 opnieuw met server web02" wijzigt alleen dat veld.

---

## Audit

Elke start vanuit de chat wordt vastgelegd als **chat.launch** met de gebruiker, de job, het formulier, de provider, de payload-hash van de samenvatting die is goedgekeurd en, bij een herstart, de job die opnieuw wordt uitgevoerd. Wijzigingen in de chatinstellingen worden vastgelegd zoals elke andere wijziging van de instellingen.

---

## Beperkingen

De chatassistent doet nog niet alles wat een browser doet:

- Wachtwoorden en bestandsuploads worden niet ingevuld: een formulier dat er een nodig heeft, wordt vanuit de browser gestart.
- **Wizardformulieren** doen pas mee vanaf 7.4.1. Een optionele stap waarvoor de gebruiker geen antwoord geeft, wordt overgeslagen, en de assistent zegt dat.
- Antwoorden komen in één keer binnen; streaming wordt nog niet ondersteund.
- Het model kan een verzoek verkeerd begrijpen. De samenvattingskaart toont precies wat er wordt verstuurd; controleer die voordat je op **Starten** klikt.
