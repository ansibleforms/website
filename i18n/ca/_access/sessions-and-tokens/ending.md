---
layout: default
title: "Acabar-los abans d'hora"
parent: "Sessions i tokens"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Acabar-los abans d'hora
{: .no_toc }

Tancar la sessió d'un usuari, revocar un token o acabar totes les sessions alhora
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: un token normalment s'acaba quan caduca. Aquests esdeveniments l'acaben a l'instant, a tots els nodes d'aplicació.

---

## Què els acaba abans d'hora

Cada esdeveniment acaba un inici de sessió, un token d'API o tot el que té l'usuari:

| Esdeveniment | Què acaba |
|-------|-----------|
| **Tanca la sessió** | Només aquell inici de sessió: el seu access token i el seu refresh token. Els altres navegadors i tokens d'API de l'usuari continuen |
| Un canvi de contrasenya, fet per l'usuari o per un admin | Totes les sessions i tots els tokens d'API de l'usuari, a tots els dispositius |
| L'interruptor **Permet l'inici de sessió** d'un usuari desactivat, o un usuari local suprimit | Totes les sessions i tots els tokens d'API de l'usuari |
| **Tanca les sessions** a la pàgina d'un [usuari extern](../users-and-groups/external.html) (LDAP o SSO) | Totes les sessions i tots els tokens d'API de l'usuari; pot tornar a iniciar sessió tret que estigui bloquejat |
| **Revoca** en un token d'API | Només aquell token d'API |

Un token d'un proveïdor d'[Autenticació JWT](../authentication/jwt.html) no és d'AnsibleForms: ni **Tanca les sessions** ni una revocació l'acaben. Desactivar **Permet l'inici de sessió** de l'usuari el rebutja en 30 segons com a màxim; si no, dura fins que caduca segons el proveïdor.

---

## Quin has de fer servir

Tria el més petit que resolgui el cas:

| Situació | Què cal fer |
|---|---|
| Un usuari ha deixat un navegador obert en algun lloc | Un usuari LDAP o SSO: **Tanca les sessions**. Un usuari local: posa una contrasenya nova, a la seva pàgina |
| Un usuari deixa l'empresa | Desactiva **Permet l'inici de sessió**: vegeu [Bloquejar un inici de sessió](../users-and-groups/blocking-a-sign-in.html) |
| S'ha filtrat un token d'API | Tria **Revoca**, a la pestanya **Tokens d'API** de l'usuari, i crea'n un de nou |
| No saps què s'ha filtrat | [Acaba totes les sessions alhora](#ending-every-session-at-once) |

Només un admin pot fer això a un compte que el rol admin nomena: vegeu [Comptes que donen admin](../users-and-groups/admin-accounts.html).

---

## Des d'un script

Un script acaba el seu propi token d'API tancant-hi la sessió, per exemple al final d'un pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

L'script d'un admin llista i revoca els tokens d'un usuari, o en tanca les sessions, amb aquestes crides:

| Crida | Què fa |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Llista els tokens d'API d'un usuari local, cadascun amb el seu `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | En revoca un |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | La mateixa llista per a un usuari extern, amb `ldap`, `azuread` o `oidc` com a origen |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | En revoca un |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Acaba totes les sessions i tots els tokens d'API d'un usuari extern |

---

## Acabar totes les sessions alhora

Canviar [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) acaba totes les sessions i tots els tokens d'API de la instància a la propera arrencada. Tothom torna a iniciar sessió, i cada script necessita un token d'API nou. Vegeu [La clau de signatura](signing-key.html).
