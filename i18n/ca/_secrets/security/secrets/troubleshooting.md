---
layout: default
title: "Resolució de problemes"
parent: "Claus de xifratge"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Resolució de problemes
{: .no_toc }

Els missatges en arrencar, i què cal fer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: els missatges sobre la clau són al registre del servidor, que és el del worker quan `AF_ROLE` divideix el servidor. La majoria comencen amb `[SECURITY]`.

---

## Els missatges

Cadascun diu si s'ha canviat alguna cosa:

| Missatge | Què cal fer |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Només és un avís. [Defineix una clau](encryption-secret.html#setting-it): els secrets desats es tornen a xifrar amb ella |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | El servidor no arrenca, i no s'ha canviat res. Defineix `ENCRYPTION_SECRET_PREVIOUS` amb la clau antiga, o torna a posar la clau antiga |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | La resta del missatge diu per què. Els secrets encara tenen la clau antiga |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Res: ha funcionat |

---

## No s'ha canviat la clau, però el servidor es nega a arrencar

Llavors el valor que arriba al servidor no és el que et penses:

| Què cal comprovar | Per què |
|---|---|
| Cometes al voltant del valor | `docker run --env-file` les fa part de la clau |
| Un `$` al valor | Docker Compose el substitueix: posa el valor entre cometes simples |
| Un salt de línia al final | Un `Secret` fet amb `echo` en conté un: fes servir `printf '%s'` |
| Un altre fitxer o `Secret` | El contenidor nou en llegeix un altre que abans |

Trobaràs més informació a [Secrets des de l'entorn](../../secrets-from-the-environment/troubleshooting.html).

---

## Falla cada inici de sessió en un altre sistema

LDAP, els runners i els repositoris rebutgen tots alhora la seva contrasenya quan un node llegeix els secrets amb una altra clau:

- **En un sol node**: no té el mateix `ENCRYPTION_SECRET` que els altres.
- **Després d'una restauració**: la còpia es va fer amb una altra clau, vegeu [Restaurar-la](backups-and-loss.html#restoring-it).
- **`Invalid key length` al registre**: la clau conté una lletra accentuada, vegeu [Fer-ne un de bo](encryption-secret.html#making-a-good-one).
