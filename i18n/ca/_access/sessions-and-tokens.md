---
layout: default
title: "Sessions i tokens"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sessions i tokens
{: .no_toc }

Quant duren un inici de sessió i un token d'API, i què els acaba abans d'hora
{: .fs-6 .fw-300 }

---

Per a administradors: defineix quant de temps mantenen la sessió els usuaris, i aprèn a acabar una sessió o un token a l'instant.

---

## Què dona accés

Tot el que crida AnsibleForms presenta un token, i n'hi ha de tres menes:

| Token | Qui el fa servir | Quant dura |
|---|---|---|
| Una **sessió** | Un navegador, després d'un inici de sessió | Mentre es fa servir; `24h` sense ús per defecte, vegeu [Sessions del navegador](sessions-and-tokens/sessions.html) |
| Un **token d'API** | Un script, un pipeline o un agent d'IA, com l'usuari que l'ha creat | Els dies triats en crear-lo, `90` com a màxim per defecte, o per sempre, vegeu [Tokens d'API](sessions-and-tokens/api-tokens.html) |
| Un **token del teu proveïdor d'identitat** | Una integració que ja té el token del seu usuari, des de la 7.10.0 | El que li dona el proveïdor, vegeu [Autenticació JWT](authentication/jwt.html) |

AnsibleForms signa els dos primers amb una mateixa clau, i manté una llista dels que ha acabat, compartida per tots els nodes d'aplicació. Així, una sessió o un token d'API sempre es pot acabar abans que caduqui.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Sessions del navegador](sessions-and-tokens/sessions.html) | Com es manté viva una sessió, quant dura i quan li arriba un rol nou |
| [Tokens d'API](sessions-and-tokens/api-tokens.html) | Qui en pot crear un, quant viu i de qui té els rols |
| [Acabar-los abans d'hora](sessions-and-tokens/ending.html) | Tancar la sessió d'un usuari, revocar un token o acabar totes les sessions alhora |
| [La clau de signatura](sessions-and-tokens/signing-key.html) | La clau que hi ha darrere de cada token, en un node o en diversos |
| [Resolució de problemes](sessions-and-tokens/troubleshooting.html) | Usuaris que perden la sessió massa aviat, i scripts que reben un 401 |
