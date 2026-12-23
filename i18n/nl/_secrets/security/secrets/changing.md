---
layout: default
title: "De sleutel wijzigen"
parent: "Versleutelingssleutels"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# De sleutel wijzigen
{: .no_toc }

Stel hem voor het eerst in, of vervang hem, zonder een opgeslagen geheim te verliezen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: vanaf 7.3.0 versleutelt een nieuw `ENCRYPTION_SECRET` bij de volgende start elk opgeslagen geheim opnieuw. In oudere releases moet elk geheim opnieuw worden ingevoerd.

---

## Hoe het werkt

De worker doet dit bij zijn start, voordat iets anders een geheim schrijft:

1. Hij zoekt uit met welke sleutel de opgeslagen geheimen zijn versleuteld: de nieuwe, de vorige of de openbare standaardsleutel.
2. Hij ontsleutelt elk geheim met die sleutel, en versleutelt het met de nieuwe.
3. Hij slaat ze allemaal in één keer op: als er iets mislukt, wordt er niets gewijzigd en start de server niet.

Een instantie zonder `AF_ROLE` is haar eigen worker, dus haar herstart is genoeg.

---

## Wat je instelt

Dat hangt af van de sleutel die tot nu toe in gebruik is:

| Tot nu toe | Wat in te stellen |
|---|---|
| Geen `ENCRYPTION_SECRET`, dus de openbare standaardsleutel | Alleen `ENCRYPTION_SECRET`, op de nieuwe sleutel |
| Een eigen sleutel | `ENCRYPTION_SECRET` op de nieuwe sleutel, en [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) op de oude, voor één start |

---

## Stap voor stap

Voor één server, met de oude sleutel bij de hand:

1. Maak een [back-up](../../production/backups.html), en bewaar de oude sleutel in je geheimenbeheerder: de back-up is alleen met die sleutel te lezen.
2. Laat gepauzeerde playbooks aflopen. Wat ze hebben opgeslagen, wordt niet opnieuw versleuteld, dus na een herstart met de nieuwe sleutel kunnen ze niet verder.
3. Stel de variabelen in zoals hierboven, bijvoorbeeld:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Herstart de server, en zoek deze regel in zijn log:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Verwijder `ENCRYPTION_SECRET_PREVIOUS`, en herstart nog één keer.
6. Bewaar de nieuwe sleutel in je geheimenbeheerder.

---

## Met meerdere nodes

Een controller-node met de oude sleutel kan een geheim dat met de nieuwe is versleuteld niet lezen, en slaat zo'n node een referentie op, dan schrijft hij die met de oude sleutel. Wijzig ze dus allemaal samen:

1. Stop de controller-nodes en de worker.
2. Stel het nieuwe `ENCRYPTION_SECRET` in op allemaal, en `ENCRYPTION_SECRET_PREVIOUS` op de worker.
3. Start de worker, en wacht op de regel in zijn log.
4. Start de controller-nodes.
5. Geef de nieuwe sleutel aan elke [Node-runner](../../rte/run.html) in databasemodus die zichzelf registreert. Een runner in een socketmodus heeft niets nodig.

---

## Als de sleutel is uitgelekt

Een nieuwe sleutel beschermt wat vanaf nu wordt opgeslagen, niet wat al is gekopieerd. Kan iemand zowel de oude sleutel als de database of een back-up hebben gehad, wijzig dan ook de wachtwoorden en tokens zelf, in de systemen waar ze bij horen.
