---
layout: default
title: "Gestionar les delegacions"
parent: "Aprovacions"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Gestionar les delegacions
{: .no_toc }

Qui pot delegar, i les delegacions de tots els usuaris
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: l'opció de rol, la llista a Configuració, i les delegacions guardades en fitxers.

---

## Qui pot delegar

Tot usuari pot, tret que un dels seus rols desactivi l'opció de rol `allowApprovalDelegation` (vegeu [Opcions de rol](../../repositories/role-options.html)). Llavors la vista ho diu i no ofereix **Nova delegació**.

---

## Totes les delegacions, a la configuració

**Configuració > Accés > Delegacions** llista les delegacions de tots els usuaris, per a qui té l'opció de rol `showSettings` o, des de la 7.13.0, `showAccessSettings`, amb la icona d'un usuari, un grup o un rol davant de cada delegat. **Afegeix una delegació** i **Edita** obren el mateix diàleg, també amb **Usuari**. Una delegació també pot venir d'un repositori amb el tipus d'ús **Delegacions**, en una llista `controller_approval_delegations:` (vegeu [Configuració com a codi](../../repositories/config-types.html#approval-delegations)), o de la secció `approval_delegations:` del config seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` és `user`, `group` o `role`, `user` si s'omet, i diu què anomena `delegate_to`. Cada entrada es reconeix pel seu usuari i el seu primer dia.
