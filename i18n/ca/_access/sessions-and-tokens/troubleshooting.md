---
layout: default
title: "Resolució de problemes"
parent: "Sessions i tokens"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Resolució de problemes
{: .no_toc }

Usuaris que perden la sessió massa aviat, i scripts que reben un 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: comença pel que veu l'usuari o l'script.

---

## Els usuaris perden la sessió massa aviat

| Quan passa | Per què | Què cal fer |
|---|---|---|
| Després de cada reinici | `ACCESS_TOKEN_SECRET` no està definit, així que cada arrencada crea una clau nova | [Defineix-lo](signing-key.html#setting-it) |
| Després d'una nit o d'un cap de setmana | El navegador ha estat inactiu més temps del que dura el refresh token | Augmenta [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| De tant en tant, amb diversos nodes del controlador | Els nodes no tenen el mateix `ACCESS_TOKEN_SECRET` | Dona'ls a tots el mateix |
| Just després de canviar la contrasenya | Una contrasenya nova acaba totes les sessions, aquesta inclosa | Res: inicia sessió amb la nova |
| Segons o minuts després de cada inici de sessió | Una caducitat sense unitat, llegida com a mil·lisegons | Escriu `30m` o `24h`, no un número sol |

---

## Un script rep un 401

El token no s'accepta. Comprova això per ordre:

1. **Ha caducat, o s'ha acabat.** Llavors ja no és a la pestanya **Tokens d'API** de l'usuari: crea'n un de nou.
2. **L'usuari ha canviat la contrasenya, o ha estat bloquejat.** Totes dues coses acaben tots els seus tokens d'API.
3. **`ACCESS_TOKEN_SECRET` ha canviat**, o no està definit i l'aplicació s'ha reiniciat. La pestanya encara pot llistar el token.
4. **La capçalera és incorrecta.** És `Authorization: Bearer <token>`, en una sola línia.

---

## Es rebutja la creació d'un token

| Missatge | Per què |
|---|---|
| `Your role does not allow API tokens` | Cap dels rols de l'usuari no dona `allowApiTokens`, o un d'ells la posa a `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Un usuari SSO no ho ha confirmat al proveïdor en els últims 10 minuts. No n'hi ha prou de tancar la sessió i tornar-la a iniciar: fes servir **Nou token** al perfil, que torna a demanar l'inici de sessió al proveïdor |
| `An API token cannot make another API token` | La petició s'ha enviat amb un token d'API, o amb el token d'un [proveïdor JWT](../authentication/jwt.html), en lloc d'una sessió |

---

## La resposta és 429

Han fallat massa inicis de sessió, o han arribat massa peticions d'inici de sessió des d'una mateixa adreça: el compte o l'adreça queden retinguts una estona. Els límits es descriuen a [Enduriment](../security/hardening.html).
