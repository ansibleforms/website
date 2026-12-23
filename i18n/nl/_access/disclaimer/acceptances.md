---
layout: default
title: "Acceptaties"
parent: "Disclaimer"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Acceptaties
{: .no_toc }

Wie welke versie accepteerde, en sommige gebruikers opnieuw vragen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: het antwoord van elke gebruiker, vastgelegd voor een audit of om het opnieuw te vragen.

---

## Wie accepteerde

Het tabblad **Acceptaties** van de [pagina van een versie](versions.html#a-versions-page) toont ze, de nieuwste eerst:

| Kolom | Betekenis |
|---|---|
| **Gebruiker** | De gebruikersnaam |
| **Aanmelding** | Hoe ze zich aanmeldden: Lokaal, LDAP, Microsoft Entra ID of OpenID Connect |
| **Geaccepteerd** | Wanneer |
| **IP-adres** | Vanwaar |
| **Browser** | Hun browser |

De lijst kan worden geëxporteerd, zoals elke tabel. Stel achter een reverse proxy `TRUST_PROXY` in, zodat het adres dat van de gebruiker is en niet dat van de proxy: zie [Clientadressen](../production/reverse-proxy.html#client-addresses).

---

## Gebruikers opnieuw vragen

Vanaf 7.3.0 kunnen gekozen gebruikers worden gevraagd een versie opnieuw te accepteren, zonder iedereen te vragen:

1. Open de versie, en daarin het tabblad **Acceptaties**.
2. Gebruik **Opnieuw vragen** in het rijmenu van een gebruiker, of vink meerdere rijen aan en gebruik **Opnieuw vragen** boven de lijst.
3. Bevestig.

Hun acceptaties worden gewist, en ze krijgen de disclaimer bij hun volgende pagina of actie, zonder zich opnieuw aan te melden.

---

## In het auditlogboek

Het [auditlogboek](../production/logs.html#audit-trail) legt ook elke acceptatie, elke weigering en elke wijziging van de disclaimer vast. Een weigering staat daar, niet op het tabblad **Acceptaties**.
