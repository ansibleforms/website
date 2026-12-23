---
layout: default
title: "Versleutelingssleutels"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Versleutelingssleutels
{: .no_toc }

De twee hoofdgeheimen, wat ze beschermen, en hoe je ze wijzigt
{: .fs-6 .fw-300 }

---

Voor beheerders: de sleutels die AnsibleForms zelf nodig heeft. De geheimen waarmee het zich bij andere systemen aanmeldt, zijn [referenties](../credentials.html), en hoe een geheim daar terechtkomt, staat op [Geheimen uit de omgeving](../secrets-from-the-environment.html).

---

## De twee hoofdgeheimen

Twee geheimen beschermen al het andere, en elk heeft een eigen taak:

| Geheim | Wat het beschermt | Als het niet is ingesteld | Als het wijzigt |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | De wachtwoorden en tokens die in de database zijn opgeslagen | Er wordt een standaardsleutel gebruikt, die openbaar in de broncode staat | De opgeslagen geheimen worden [opnieuw versleuteld](secrets/changing.html), als je ook de oude sleutel opgeeft |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | De sessies en de API-tokens | Bij elke start wordt een willekeurige sleutel gemaakt, dus elke herstart meldt iedereen af | Elke sessie en elk API-token eindigt |

Stel beide in voordat de instantie echte gegevens bevat:

1. Maak twee verschillende willekeurige waarden, voor elk één.
2. Zet ze in de omgeving van de server, nooit in een bestand dat je commit.
3. Bewaar van beide een kopie in je geheimenbeheerder: AnsibleForms toont ze nooit, en laat ze weg uit zijn back-ups.

Zolang er een ontbreekt, logt elke start een `[SECURITY]`-waarschuwing, en is de controle **Geheimen** van [Monitoring](../production/monitoring.html) oranjegeel.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Het versleutelingsgeheim](secrets/encryption-secret.html) | Wat het versleutelt, hoe je een goed geheim maakt, en welke servers het nodig hebben |
| [De sleutel wijzigen](secrets/changing.html) | Stel hem voor het eerst in, of vervang hem, zonder een opgeslagen geheim te verliezen |
| [Back-ups en een verloren sleutel](secrets/backups-and-loss.html) | Herstel op een andere host, of begin opnieuw zonder de oude sleutel |
| [Problemen oplossen](secrets/troubleshooting.html) | De meldingen bij de start, en wat je eraan doet |
| [De ondertekeningssleutel](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, in de sectie Sessies en tokens |
