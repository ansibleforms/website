---
layout: default
title: "Referenties"
parent: "Expressies"
nav_order: 5
translated_from: f953531f912e8ca0a0e65dc813bb9d0be67cc72f
---

# Referenties
{: .no_toc }

Een opgeslagen referentie lezen in een expressie
{: .fs-6 .fw-300 }

---

Lees een opgeslagen referentie op naam of via een reguliere expressie, met een terugvaloptie:

```javascript
fn.fnCredentials('credentialname_or_regex','fallback_credentialname_or_regex')

// Try to use `fnRestBasic` and `fnRestJwtSecure` if possible, this avoids passwords and tokens going over the network.

// output : a credential object with all properties (user, password, host, port)
```

Eerst wordt de exacte naam geprobeerd. Heeft geen enkele referentie die naam, dan wordt de naam als reguliere expressie gebruikt, en daarna wordt de terugvaloptie geprobeerd. Vanaf 7.9.0 wordt een uitgeschakelde referentie geweigerd, met de melding `The credential '<name>' is disabled`.

Vanaf 7.6.0 kan een referentie van het type Gebruiker en wachtwoord of API ook een `host` en `port` dragen, zie [Typen referenties](../credentials/types.html#host-and-port-of-a-login).

#### Beperkt per rol

Wanneer een van de [rollen](../repositories/roles/fields.html#limits-on-credentials-secret-stores-and-runners) van de gebruiker `credentials` opsomt, geeft `fn.fnCredentials` alleen een referentie terug die zo'n rol toestaat: de patronen van de rol worden vergeleken met de naam van de gevonden referentie (op naam, via reguliere expressie of via de terugvaloptie), en elke andere wordt geweigerd. Rollen zonder die lijst beperken het niet, en een admin wordt nooit beperkt.

#### Referenties uit een secret store

Een referentie die een [secret store](../secret-stores/) noemt, haalt haar `user` en `password` tijdens de uitvoering uit die store. `fn.fnCredentials('myapp')` blijft ongewijzigd werken.

Een geheim kan ook zonder referentierij worden gelezen, overal waar een naam van een referentie wordt geaccepteerd (ook in `fnRestBasic`, `fnRestJwtSecure` en de headervervangingen van `fnRestAdvanced`):

```javascript
fn.fnCredentials('secret:vault:secret/ontap')   // secret:<store>:<reference>
fn.fnCredentials('vault:secret/ontap')          // the store named `vault`
```

De sleutels van het geheim worden gekoppeld zoals beschreven onder [Sleutelnamen](../secret-stores/#key-names). Een geheim met een andere vorm wordt omgevormd met een `jq`-expressie als derde argument:

```javascript
// secret: { "creds": { "u": "admin", "p": "Netapp12" } }
fn.fnCredentials('vault:secret/weird','','.creds | { user: .u, password: .p }')
```
