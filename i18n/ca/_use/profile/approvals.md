---
layout: default
title: Aprovacions
parent: El teu perfil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Aprovacions
{: .no_toc }

Cedeix les teves aprovacions a un altre usuari mentre no hi ets
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què fa una delegació

Des de la 7.12.0 una delegació cedeix les teves aprovacions a un altre usuari durant un temps, per exemple durant les vacances.

Del primer a l'últim dia, tots dos inclosos, en la zona horària de l'app (**Configuració > Aparença > Valors predeterminats**), el teu delegat aprova o rebutja per tu a cada etapa d'aprovació que t'anomena: per un dels teus rols, un dels teus grups o el teu usuari. Els vots de la tasca diuen qui va votar i per qui, `approved by john, for ldap/maria`, i comptes una vegada al quòrum de l'etapa, voti qui voti. Vegeu [Delegació](../forms/approval.html#delegation) a la pàgina de l'aprovació.

- El teu delegat mai vota per tu en una tasca que vas llançar tu, tret que l'aprovació defineixi `allowSelf`.
- El teu delegat no pot passar a un altre el que li vas delegar, i una delegació no té efecte mentre qualsevol dels dos estigui bloquejat.
- Els teus grups són els del teu últim inici de sessió: un usuari de directori que mai ha iniciat sessió encara no en té cap.

---

## Les teves delegacions

**Perfil > Aprovacions** llista les teves delegacions, amb l'usuari, el primer i l'últim dia i un comentari. **Nova delegació**, a la línia del títol, obre un diàleg:

| Camp | Què admet |
|---|---|
| **Delegar a** | L'usuari, com a `<type>/<username>`: `ldap/john`, `entraid/anna`, o un nom sol per a un usuari local |
| **Inici**, **Fi** | El primer i l'últim dia |
| **Comentari** | Opcional, per exemple el motiu |

Es rebutja una delegació a un mateix, una que acaba abans de començar o una que se solapa amb una altra de teva. **Eliminar delegació**, al menú d'una fila, n'acaba una. Una delegació desada en un repositori mostra un cadenat al seu lloc i es canvia als seus fitxers.

A sota, **Delegades a mi** llista les delegacions que altres t'han donat, només de lectura.

---

## Qui pot delegar

Tot usuari pot, tret que un dels seus rols desactivi l'opció de rol `allowApprovalDelegation` (vegeu [Opcions de rol](../repositories/roles.html#role-options)). Llavors la vista ho diu i no ofereix **Nova delegació**.

---

## Totes les delegacions, a la configuració

**Configuració > Accés > Delegacions** llista les delegacions de tots els usuaris, per a un admin. **Nou** i **Edita** obren el mateix diàleg, també amb **Usuari**. Una delegació també pot venir d'un repositori amb el tipus d'ús **Delegacions**, en una llista `controller_approval_delegations:` (vegeu [Configuració a git](../repositories/config-as-code.html#approval-delegations)), o de la secció `approval_delegations:` del seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Cada entrada s'identifica pel seu usuari i el seu primer dia.
