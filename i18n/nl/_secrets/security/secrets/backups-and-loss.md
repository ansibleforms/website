---
layout: default
title: "Back-ups en een verloren sleutel"
parent: "Versleutelingssleutels"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Back-ups en een verloren sleutel
{: .no_toc }

Herstel op een andere host, of begin opnieuw zonder de oude sleutel
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: een back-up bevat de opgeslagen geheimen versleuteld, en nooit de sleutel die ze nodig hebben.

---

## Wat een back-up nodig heeft

Een back-up laat `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` en `ACCESS_TOKEN_SECRET` met opzet weg: wie de back-up vindt, kan de geheimen erin niet lezen. Bewaar bij elke back-up, op een andere plaats, de sleutel die in gebruik was toen hij werd gemaakt. Zie [Back-ups](../../production/backups.html).

---

## Een back-up herstellen

Wat je instelt, hangt af van de sleutel van de server waarop je herstelt:

| De server heeft | Wat te doen |
|---|---|
| De sleutel waarmee de back-up is gemaakt | Verder niets: herstel hem |
| Een andere sleutel, zoals bij een nieuwe host of een sleutel die sindsdien is gewijzigd | Herstel hem, zet `ENCRYPTION_SECRET_PREVIOUS` op de sleutel van de back-up en herstart: de herstelde geheimen worden [opnieuw versleuteld](changing.html) met de sleutel van de server |

Tot die herstart kan alles wat een opgeslagen geheim gebruikt, zich niet aanmelden.

---

## Als de sleutel verloren is

Niets kan de opgeslagen geheimen terugbrengen: AnsibleForms niet, en een back-up ook niet. Zoek eerst op de plaatsen waar een kopie kan staan:

- Het `Secret` in het cluster. De versie die de Helm-chart heeft gegenereerd, overleeft `helm uninstall`.
- Het omgevingsbestand van de app, en de back-ups van die host.
- Een container die nog draait, of een gestopte: `docker inspect <container>` toont zijn variabelen.

Zonder de sleutel weigert de server te starten, omdat hij niet kan lezen wat er is opgeslagen. Om zonder de oude geheimen verder te gaan:

1. Stop de server, en maak een kopie van de database.
2. Stel een nieuw `ENCRYPTION_SECRET` in, en bewaar er deze keer een kopie van.
3. Verwijder het merkteken van de oude sleutel uit de database:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Start de server. De opgeslagen geheimen staan er nog, maar zijn onleesbaar.
5. Voer elk geheim opnieuw in: de referenties, de webhookadressen, en de API-sleutel van de chatassistent als die geen referentie is.

{: .warning }
> Doe dit alleen als de sleutel echt weg is. Vind je hem later terug, dan kan alleen de kopie van de database uit stap 1 er nog mee worden gelezen.

Lokale gebruikers melden zich aan zoals voorheen. Geheimen die in de [config seed](../../seed/) staan, komen bij de start terug, en die van een [repository](../../repositories/config-as-code.html) bij haar volgende pull.
