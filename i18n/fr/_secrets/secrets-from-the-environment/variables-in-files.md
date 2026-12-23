---
layout: default
title: "Variables dans un fichier"
parent: "Secrets depuis l'environnement"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variables dans un fichier
{: .no_toc }

Écrire une variable à la place d'un secret, dans le seed de configuration ou dans git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce que fait `${VARIABLE}` dans un fichier, et là où les règles du seed et d'un dépôt diffèrent.

---

## Écrire une variable

Une variable s'écrit `${NAME}`, avec des lettres, des chiffres et `_` dans son nom :

| Vous écrivez | Ce qui se passe |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | La valeur de la variable est le mot de passe |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Pas une variable : il n'y a pas de valeurs par défaut |
| `password: $LDAP_BIND_PASSWORD` | Pas une variable : les accolades sont nécessaires |

Choisissez des noms qui disent à quoi sert le secret, et qui ne sont pas un [paramètre du serveur](../customization/).

---

## Le seed et un dépôt

Le [seed de configuration](../seed/) et les fichiers d'un [dépôt git](../repositories/config-as-code.html) lisent les variables selon des règles un peu différentes :

|  | Seed de configuration | Dépôt git |
|---|---|---|
| Où `${VARIABLE}` est remplacée | Dans toute valeur textuelle | Dans les champs secrets seulement, comme `password`, `client_key` ou `api_key` ; ailleurs, elle reste telle quelle |
| Un secret écrit en clair | Accepté, veillez donc à utiliser une variable | Refusé, et nommé dans la sortie du pull |
| Une variable non définie | Le serveur refuse de démarrer, et la nomme | L'entrée est refusée, et nommée dans la sortie du pull |
| Les variables du serveur lui-même (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Peuvent être lues | Refusées, si bien qu'un fichier dans git ne peut jamais les lire |

Un dépôt est plus strict parce que plus de personnes peuvent y pousser qu'il n'y en a qui peuvent modifier le serveur.

---

## Changer le secret dans l'application

Quand une entrée dans git donne un secret sous forme de variable, l'application refuse une nouvelle valeur saisie sur la page de cet objet, puisque le prochain pull l'annulerait. [Changez la variable](changing-a-secret.html), ou l'entrée dans git.

Un secret omis dans une entrée dans git garde la valeur saisie dans l'application.
