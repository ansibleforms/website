---
layout: default
title: "Het versleutelingsgeheim"
parent: "Versleutelingssleutels"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# Het versleutelingsgeheim
{: .no_toc }

Wat het versleutelt, hoe je een goed geheim maakt, en welke servers het nodig hebben
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) is de sleutel van elk geheim dat in de database is opgeslagen.

---

## Wat het versleutelt

Elk opgeslagen geheim wordt met AES-256 versleuteld, met een eigen willekeurige startwaarde, zodat twee gelijke wachtwoorden er in de database niet hetzelfde uitzien:

| Opgeslagen geheim | Waar je het invoert |
|---|---|
| Wachtwoorden, tokens, clientsleutels en wachtwoordzinnen van sleutels | [Referenties](../../credentials.html) |
| Webhookadressen van Slack en Teams | [Meldingskanalen](../../notification-channels.html) |
| De API-sleutel van het model, als die zonder referentie is opgegeven | De [chatassistent](../../chat/) in de config seed of een repository; de app vraagt om een referentie |
| De facts en variabelen van een gepauzeerd playbook, tot zijn job eindigt | Nergens: de [checkpoints](../../jobs/pausing.html) bewaren ze |
| De wachtwoordvelden van een gestarte job, vanaf 7.13.0 | Het formulier |

De wachtwoordvelden van de jobs worden niet opnieuw versleuteld wanneer [de sleutel wijzigt](changing.html). Een herstart van een job die met de oude sleutel is gemaakt, wordt dan geweigerd, tenzij [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) die sleutel nog bevat: start het formulier opnieuw en voer het wachtwoord in.

Deze hangen er niet van af:

- **Wachtwoorden van lokale gebruikers** worden als een eenrichtingshash bewaard, dus niemand kan ze teruglezen, met of zonder de sleutel.
- **Sessies en API-tokens** worden ondertekend met [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Geheimen in een [secret store](../../secret-stores/)** blijven daar; alleen de aanmelding bij de kluis zelf staat in de database.

---

## Een goed geheim maken

Dit maakt 32 willekeurige tekens, meer past er niet in de sleutel:

```bash
openssl rand -base64 24
```

| Regel | Waarom |
|---|---|
| 32 tekens | Alleen de eerste 32 tellen. Een korter geheim wordt aangevuld met een tekst die openbaar in de broncode staat, dus het is zwakker dan het lijkt |
| Gewone letters, cijfers en leestekens, geen accenten | Met een letter met een accent erin kan er niets worden versleuteld |
| Niet hetzelfde als `ACCESS_TOKEN_SECRET` | Als er een uitlekt, verraadt het de andere niet |

---

## Instellen

Stel het in de omgeving van de server in, voordat je de eerste referentie opslaat:

| Waar de server draait | Waar je het instelt |
|---|---|
| Kubernetes | De values van de chart, een gegenereerd `Secret` of een eigen: zie [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker en Podman | Het omgevingsbestand van de app: zie [Docker](../../installation/docker.html) |
| Native installatie | `app.env`: zie [Native](../../installation/native.html) |

De instellingenpagina's weigeren het te bewerken, en de API geeft het nooit terug.

---

## Welke servers het nodig hebben

Elke server die de database leest, heeft dezelfde waarde nodig:

| Server | Heeft het nodig |
|---|---|
| Elke controller-node en de worker | Ja, hetzelfde op allemaal: zie [Schalen](../../production/scaling.html) |
| Een runner in een socketmodus, `outbound` of `inbound` | Nee |
| Een [Node-runner](../../rte/run.html) in de verouderde databasemodus die zichzelf registreert | Ja, zie [Modi](../../rte/modes.html) |

Geef het aan niets anders: met de sleutel en een kopie van de database kan iedereen elk opgeslagen geheim lezen.
