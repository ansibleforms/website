---
layout: default
title: "Sessies en tokens"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sessies en tokens
{: .no_toc }

Hoelang een aanmelding en een API-token geldig blijven, en wat ze eerder beëindigt
{: .fs-6 .fw-300 }

---

Voor beheerders: stel in hoelang gebruikers aangemeld blijven, en weet hoe je een sessie of een token meteen beëindigt.

---

## Wat toegang geeft

Alles wat AnsibleForms aanroept, toont een token, en er zijn drie soorten:

| Token | Wie het gebruikt | Hoelang het geldig is |
|---|---|---|
| Een **sessie** | Een browser, na een aanmelding | Zolang ze wordt gebruikt; standaard `24h` zonder gebruik, zie [Browsersessies](sessions-and-tokens/sessions.html) |
| Een **API-token** | Een script, een pipeline of een AI-agent, namens de gebruiker die het maakte | Het aantal dagen dat bij het maken is gekozen, standaard hoogstens `90`, of voor altijd, zie [API-tokens](sessions-and-tokens/api-tokens.html) |
| Een **token van je identity provider** | Een integratie die het token van haar gebruiker al heeft, vanaf 7.10.0 | Wat de provider eraan meegeeft, zie [JWT-authenticatie](authentication/jwt.html) |

AnsibleForms ondertekent de eerste twee met één sleutel, en houdt een lijst bij van de tokens die het beëindigde, gedeeld door elke app-node. Een sessie of een API-token kan dus altijd worden beëindigd voordat ze verloopt.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Browsersessies](sessions-and-tokens/sessions.html) | Hoe een sessie in leven blijft, hoelang ze duurt, en wanneer een nieuwe rol haar bereikt |
| [API-tokens](sessions-and-tokens/api-tokens.html) | Wie er een mag maken, hoelang het geldig is, en wiens rollen het heeft |
| [Eerder beëindigen](sessions-and-tokens/ending.html) | Een gebruiker afmelden, een token intrekken, of elke sessie in één keer beëindigen |
| [De ondertekeningssleutel](sessions-and-tokens/signing-key.html) | De sleutel achter elk token, op één node of op meerdere |
| [Problemen oplossen](sessions-and-tokens/troubleshooting.html) | Gebruikers die te vroeg worden afgemeld, en scripts die 401 als antwoord krijgen |
