---
layout: default
title: "Variables en un fitxer"
parent: "Secrets des de l'entorn"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variables en un fitxer
{: .no_toc }

Escriu una variable en lloc d'un secret, al config seed o a git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què fa `${VARIABLE}` en un fitxer, i en què difereixen les regles del seed i les d'un repositori.

---

## Escriure una variable

Una variable s'escriu com a `${NAME}`, amb lletres, xifres i `_` al nom:

| Escrius | Què passa |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | El valor de la variable és la contrasenya |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | No és una variable: no hi ha valors per defecte |
| `password: $LDAP_BIND_PASSWORD` | No és una variable: calen les claus |

Tria noms que diguin per a què és el secret, i que no siguin un [paràmetre del servidor](../customization/).

---

## El seed i un repositori

El [config seed](../seed/) i els fitxers d'un [repositori git](../repositories/config-as-code.html) llegeixen les variables amb regles una mica diferents:

|  | Config seed | Repositori git |
|---|---|---|
| On se substitueix `${VARIABLE}` | A tots els valors de text | Només als camps secrets, com ara `password`, `client_key` o `api_key`; a la resta es queda tal com està escrit |
| Un secret escrit en clar | S'accepta, així que procura fer servir una variable | Es rebutja, i s'indica a la sortida del pull |
| Una variable que no està definida | El servidor es nega a arrencar, i indica quina és | L'entrada es rebutja, i s'indica a la sortida del pull |
| Les variables del servidor mateix (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Es poden llegir | Es rebutgen, així que un fitxer a git no les pot llegir mai |

Un repositori és més estricte perquè hi pot fer push més gent de la que pot canviar el servidor.

---

## Canviar el secret a l'aplicació

Quan una entrada a git dona un secret com a variable, l'aplicació rebutja un valor nou escrit a la pàgina d'aquest objecte, ja que el proper pull el desfaria. [Canvia la variable](changing-a-secret.html), o l'entrada a git.

Un secret que no surt en una entrada a git conserva el valor escrit a l'aplicació.
