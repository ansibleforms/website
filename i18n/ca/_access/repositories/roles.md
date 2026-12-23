---
layout: default
title: "Rols"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Rols
{: .no_toc }

Quins formularis veuen els usuaris, i què poden fer a l'aplicació
{: .fs-6 .fw-300 }

---

Per a administradors: els rols diuen qui pot iniciar sessió, quins formularis veu i executa cada usuari, i què més pot fer a l'aplicació.

---

## Com funcionen els rols

Un rol nomena usuaris i grups, i tothom que nomena rep el que dona. Un formulari llista a `roles` els rols que el poden executar.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # qui rep el rol
    options:
      allowJobRelaunch: true     # què els permet fer
```

| Pregunta | On és la resposta |
|---|---|
| Quins formularis veu un usuari? | Els que llisten un dels seus rols, vegeu [Formularis](../forms/) |
| Què més pot fer a l'aplicació? | Les `options` del rol: [Opcions de rol](role-options.html) |
| I si un usuari té diversos rols? | Veu els formularis de tots; una opció que un d'ells desactiva es queda desactivada: [Com es combinen diversos rols](role-options.html#how-several-roles-combine) |
| I si cap rol no nomena un usuari? | Continua tenint el [rol `default`](roles/admin-and-default.html#the-default-role), com tot usuari amb la sessió iniciada |

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Qui rep un rol](roles/members.html) | Nomenar usuaris i grups, locals o externs, en un rol |
| [Els rols admin i default](roles/admin-and-default.html) | Els dos rols que hi són sempre |
| [Camps d'un rol](roles/fields.html) | Tot el que pot contenir un rol |
| [Opcions de rol](role-options.html) | Què permet un rol als seus membres, i com es combinen diversos rols |
| [Editar els rols a l'aplicació](roles/editing.html) | La pàgina de rols, el seu assistent i qui els pot canviar |
| [On es desen els rols](roles/files.html) | En un repositori git o en una carpeta local |
