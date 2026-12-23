---
layout: default
title: "Tokens d'API"
parent: "Sessions i tokens"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Tokens d'API
{: .no_toc }

Qui en pot crear un, quant viu i de qui té els rols
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: decideix quins usuaris poden crear tokens d'API, i vigila'ls. Com un usuari en crea un s'explica a [Token d'API](../profile/api-token.html).

---

## Qui en pot crear un

Ho decideixen dues [opcions de rol](../repositories/role-options.html). Des de la 7.7.0 els administradors tenen `allowApiTokens` tret que un dels seus rols la desactivi; tots els altres necessiten un rol que la doni:

| Opció de rol | Què permet |
|---|---|
| `allowApiTokens` | Tokens d'API que viuen un nombre de dies |
| `extendedTokenExpiration` | Amb ella, també tokens que no caduquen mai |

Dona-les només als rols que necessiten l'API des de scripts, com ara un rol per a l'automatització:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Un admin no pot crear un token per a algú altre: un token el crea sempre el seu propi usuari. Per a un pipeline, crea un usuari local propi, només amb els rols que necessita, i inicia sessió amb aquest usuari per crear el token.

---

## Quant viu

L'usuari tria els dies, fins a [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` per defecte); una petició més llarga es retalla a aquest valor.

Un token que no caduca mai viu 50 anys, i es pot acabar com qualsevol altre. Abaixar `API_TOKEN_MAX_DAYS` no escurça els tokens ja creats: revoca els que viuen massa.

---

## Què en protegeix la creació

Un token d'API viu més que la sessió des de la qual es crea, així que crear-ne un demana més que tenir la sessió iniciada:

| Regla | Per què |
|---|---|
| Un usuari local o LDAP torna a escriure la seva contrasenya; un usuari SSO torna a iniciar sessió al proveïdor, com a màxim 10 minuts abans | Un navegador deixat obert no es pot convertir en un token de mesos |
| Un token d'API no en pot crear un altre | Un token no es pot allargar la vida |
| El token es mostra una sola vegada | AnsibleForms no el pot tornar a mostrar: un token perdut es revoca, i se'n crea un de nou |

---

## De qui té els rols

Un token d'API actua com el seu usuari, amb els rols que l'usuari té ara, no els del dia que es va crear. Un canvi li arriba en 30 segons com a màxim:

- **Un rol** canviat a l'aplicació o a git.
- **Els grups d'un usuari local**, tal com els defineix un admin.
- **Els grups d'un usuari LDAP o SSO**, tal com els va registrar el seu últim inici de sessió. Un grup canviat al directori arriba al token quan l'usuari torna a iniciar sessió.

El que un script hi fa s'audita amb el nom de l'usuari. No se li demana que accepti l'[avís legal](../disclaimer.html).

---

## Veure qui en té un

La pestanya **Tokens d'API** de la pàgina d'un usuari, a **Configuració > Accés > Usuaris**, llista els seus tokens amb quan es va crear cadascun, quan caduca i quan es va fer servir per última vegada. Un token que fa temps que no es fa servir és un bon candidat per revocar, amb **Revoca** al menú de la seva fila.
