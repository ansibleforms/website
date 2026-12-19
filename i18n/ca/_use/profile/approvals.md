---
layout: default
title: Aprovacions
parent: El teu perfil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Aprovacions
{: .no_toc }

Les teves aprovacions a un usuari, grup o rol mentre no hi ets
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què fa una delegació

Des de la 7.12.0 una delegació passa les teves aprovacions a una altra persona durant un temps, per unes vacances per exemple. Va a un de tres:

- **Un usuari**: aquest usuari vota per tu.
- **Un grup**: qualsevol membre del grup vota per tu.
- **Un rol**: qualsevol amb el rol vota per tu.

Del primer a l'últim dia, tots dos inclosos, en la zona horària de l'app (**Configuració > Aparença > Valors predeterminats**), el teu delegat aprova o rebutja per tu a cada etapa d'aprovació que t'anomena: per un dels teus rols, un dels teus grups o el teu usuari. Vegeu [Delegació](../forms/approval.html#delegation) a la pàgina de l'aprovació.

- Un grup o un rol es comprova en votar: qui hi sigui llavors pot votar per tu.
- Comptes una vegada en el quòrum de l'etapa, voti qui voti per tu.
- Els vots del job diuen qui ha votat i per qui: `approved by john, for ldap/maria`.
- A través d'un grup o un rol diuen també quin: `approved by john (ldap/DBAs), for ldap/maria`.
- El teu delegat mai vota per tu en una tasca que vas llançar tu, tret que l'aprovació defineixi `allowSelf`.
- El teu delegat no pot passar a un altre el que li vas delegar, i una delegació no té efecte mentre qualsevol dels dos estigui bloquejat.
- Els teus grups són els del teu últim inici de sessió: un usuari de directori que mai ha iniciat sessió encara no en té cap.

---

## La vista

Des de la 7.12.0 **Perfil > Aprovacions** té dues pestanyes, cadascuna una taula amb el seu recompte al costat del nom:

- **Les meves delegacions** (`/profile/approvals`): les delegacions que has donat, amb **Delegat a**, el primer i l'últim dia i un comentari.
- **Delegades a mi** (`/profile/approvals/to-me`): les delegacions que t'arriben, amb **Delegat per**, només de lectura.

**Delegades a mi** llista les que t'han donat pel teu nom, i les que t'arriben per un dels teus grups o rols. La seva columna **Delegat a** mostra quin. Cada pestanya té la cerca habitual, **Columnes** i **Exporta a CSV** a la línia del títol.

---

## Una nova delegació

**Nova delegació**, a la línia del títol de **Les meves delegacions**, obre un diàleg. El seu primer camp, **Delegar a**, tria el tipus: **Usuari**, **Grup** o **Rol**. El camp de sota segueix la tria:

- **Usuari**: `ldap/maria`. Qui aprova per tu, com a tipus/usuari; un nom sol és local.
- **Grup**: `ldap/DBAs`. Qualsevol membre del grup pot aprovar per tu.
- **Rol**: `dba`. Qualsevol amb el rol pot aprovar per tu.

Mentre escrius suggereix els teus propis grups i rols, i tots els usuaris, grups i rols quan els pots veure a la configuració. Un nom desconegut s'accepta igualment, com un usuari de directori que encara no ha iniciat sessió.

Després **Inici** i **Fi**, el primer i l'últim dia, i un **Comentari** opcional, per exemple el motiu.

- Es rebutja una delegació a un mateix, una que acaba abans de començar o una que se solapa amb una altra de teva.
- **Eliminar delegació**, al menú d'una fila, n'acaba una.
- Una delegació desada en un repositori mostra un cadenat al seu lloc i es canvia als seus fitxers.

---

## Qui pot delegar

Tot usuari pot, tret que un dels seus rols desactivi l'opció de rol `allowApprovalDelegation` (vegeu [Opcions de rol](../repositories/roles.html#role-options)). Llavors la vista ho diu i no ofereix **Nova delegació**.

---

## Totes les delegacions, a la configuració

**Configuració > Accés > Delegacions** llista les delegacions de tots els usuaris, per a un admin, amb la icona d'un usuari, un grup o un rol davant de cada delegat. **Nou** i **Edita** obren el mateix diàleg, també amb **Usuari**. Una delegació també pot venir d'un repositori amb el tipus d'ús **Delegacions**, en una llista `controller_approval_delegations:` (vegeu [Configuració a git](../repositories/config-as-code.html#approval-delegations)), o de la secció `approval_delegations:` del seed:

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

`delegate_type` és `user`, `group` o `role`, `user` si s'omet, i diu què anomena `delegate_to`.

Cada entrada s'identifica pel seu usuari i el seu primer dia.
