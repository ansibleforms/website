---
layout: default
title: "De ondertekeningssleutel"
parent: "Sessies en tokens"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# De ondertekeningssleutel
{: .no_toc }

De sleutel achter elk token, op één node of op meerdere
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: `ACCESS_TOKEN_SECRET` ondertekent elke sessie en elk API-token, dus wie het heeft, kan er zelf maken.

---

## Instellen

Stel [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) in op een lange willekeurige tekst voordat de instantie wordt gebruikt:

```bash
openssl rand -hex 32
```

Het wordt alleen in de omgeving ingesteld: de instellingenpagina's tonen of wijzigen het nooit, en back-ups laten het weg. Bewaar een kopie in je geheimenbeheerder, naast het [versleutelingsgeheim](../security/secrets.html).

---

## Als het niet is ingesteld

AnsibleForms maakt dan bij elke start een willekeurige sleutel, en logt een `[SECURITY]`-waarschuwing:

- Elke herstart meldt iedereen af.
- Elk API-token werkt na de herstart niet meer, ook tokens die nooit verlopen.
- Een node met `AF_ROLE=controller` weigert te starten.

---

## Meerdere nodes

Elke controller-node heeft hetzelfde `ACCESS_TOKEN_SECRET` nodig, zodat een token dat de ene uitgeeft door de andere wordt geaccepteerd. De lijst van beëindigde tokens staat in de database: een afmelding of intrekking op één node geldt op alle nodes. Zie [Schalen](../production/scaling.html).

---

## Wijzigen

1. Stel de nieuwe waarde in op elke app-node.
2. Herstart ze.
3. Gebruikers melden zich opnieuw aan, en de eigenaars van API-tokens maken nieuwe.

Dit raakt de wachtwoorden en referenties in de database niet: die worden beschermd door `ENCRYPTION_SECRET`.
