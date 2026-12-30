---
layout: default
title: "Sessions del navegador"
parent: "Sessions i tokens"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sessions del navegador
{: .no_toc }

Com es manté viva una sessió, quant dura i quan li arriba un rol nou
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què passa entre l'inici i el tancament d'una sessió.

---

## Com funciona una sessió

Un inici de sessió, amb contrasenya o amb inici de sessió únic, dona al navegador dos tokens:

| Token | Per a què serveix | Dura |
|---|---|---|
| Access token | S'envia amb cada petició | `30m` per defecte |
| Refresh token | Obté un parell de tokens nou quan l'access token ha caducat | `24h` per defecte, i funciona una sola vegada |

1. El navegador envia el seu access token amb cada petició.
2. Quan aquest token ha caducat, el navegador demana un parell nou amb el seu refresh token, i torna a enviar la petició. L'usuari no nota res.
3. El refresh token nou torna a durar tot el seu temps, així que una sessió en ús no s'acaba.
4. Un navegador que està inactiu més temps del que dura el refresh token torna a la pàgina d'inici de sessió.

Els tokens es desen a l'emmagatzematge local del navegador: totes les pestanyes comparteixen la sessió, i tancar el navegador no l'acaba. **Tanca la sessió** sí.

---

## Quant dura

Ho decideixen dues opcions. Un canvi desat a **Configuració > Sistema > Seguretat**, a la pestanya **Tokens** (**General**, a la pestanya **Autenticació**, fins a la 7.13), s'aplica sense reiniciar, als tokens que es donen a partir de llavors:

| Opció | Predeterminat | Què decideix |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Quant de temps es podria fer servir un access token interceptat, i quan triga a arribar un rol nou a l'usuari |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Quant de temps manté la sessió un navegador inactiu |

Escriu la unitat amb el número: `15m`, `8h` o `7d`. Un número sol es llegeix com a mil·lisegons.

Per exemple, això tanca la sessió d'un navegador després de vuit hores sense ús, de manera que els usuaris inicien sessió un cop cada dia laborable:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

En qualsevol cas, un refresh token s'oblida al cap de 30 dies, amb el [procés del sistema](../jobs/system-tasks.html) **Eliminar els tokens caducats**. Per tant, un `ACCESS_TOKEN_REFRESH_EXPIRATION` més llarg manté la sessió d'un navegador inactiu 30 dies com a màxim.

---

## Quan li arriba un canvi de rols

Els rols i les opcions de rol d'una sessió es tornen a calcular cada vegada que el navegador obté un parell de tokens nou:

| Què ha canviat | Quan arriba a un usuari amb la sessió iniciada |
|---|---|
| Un rol, a l'aplicació o a git | Amb el proper parell nou, és a dir, dins de l'`ACCESS_TOKEN_EXPIRATION` |
| Els grups d'un usuari local | El mateix |
| Els grups d'un usuari LDAP o SSO, al seu directori o proveïdor | Al seu proper inici de sessió, perquè és llavors quan es llegeixen els grups |

Un usuari que no pot esperar tanca la sessió i la torna a iniciar. Per treure l'accés a l'instant, [tanca'n les sessions](ending.html).
