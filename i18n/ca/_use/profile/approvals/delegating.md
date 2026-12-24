---
layout: default
title: "Delegar les teves aprovacions"
parent: "Aprovacions"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Delegar les teves aprovacions
{: .no_toc }

Deixa que algú altre aprovi per tu mentre ets fora
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tothom que aprova tasques: què pot fer un delegat, i com nomenar-ne un.

---

## Què fa una delegació

Des de la 7.12.0 una delegació passa les teves aprovacions a una altra persona durant un temps, per unes vacances per exemple. Va a un de tres:

- **Un usuari**: aquest usuari vota per tu.
- **Un grup**: qualsevol membre del grup vota per tu.
- **Un rol**: qualsevol amb el rol vota per tu.

Del primer a l'últim dia, tots dos inclosos, en la zona horària de l'app (**Configuració > Aparença > Valors predeterminats**), el teu delegat aprova o rebutja per tu a cada etapa d'aprovació que t'anomena: per un dels teus rols, un dels teus grups o el teu usuari. Vegeu [Delegació](../../forms/approval.html#delegation) a la pàgina de l'aprovació.

- Un grup o un rol es comprova en votar: qui hi sigui llavors pot votar per tu.
- Comptes una vegada en el quòrum de l'etapa, voti qui voti per tu.
- Els vots de la tasca diuen qui ha votat i per qui: `approved by john, for ldap/maria`.
- A través d'un grup o un rol diuen també quin: `approved by john (ldap/DBAs), for ldap/maria`.
- El teu delegat mai aprova per tu una tasca que vas llançar tu, tret que l'aprovació defineixi `allowSelf`, però la pot rebutjar.
- El teu delegat no pot passar a un altre el que li vas delegar, i una delegació no té efecte mentre qualsevol dels dos estigui bloquejat.
- La campana i **Tasques > Esperant aprovació** mostren al teu delegat les tasques que t'esperen. Un missatge continua anant només a les adreces i els canals que indica el formulari, així que avisa el teu delegat, o fes servir un canal compartit.
- El teu delegat també pot votar des de Slack: allà el vot compta en nom teu igual que a l'aplicació.
- Els grups són els de l'últim inici de sessió: un usuari extern (LDAP o SSO) que mai ha iniciat sessió encara no en té cap.

---

## La vista Aprovacions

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

Un rol es tria d'una llista amb tots els rols de l'aplicació. Un usuari o un grup s'escriu: suggereix els teus propis grups, i tots els usuaris i grups quan els pots veure a Configuració. Un nom desconegut s'accepta igualment, com ara un usuari extern (LDAP o SSO) que encara no ha iniciat sessió.

Després **Inici** i **Fi**, el primer i l'últim dia, i un **Comentari** opcional, per exemple el motiu.

- Es rebutja una delegació a un mateix, una que acaba abans de començar o una que se solapa amb una altra de teva.
- **Eliminar delegació**, al menú d'una fila, n'acaba una.
- Una delegació guardada en un repositori o al config seed mostra un cadenat al seu lloc, i es canvia allà.
- Una delegació que ha acabat ja no es llista.
- Amb l'[opció de rol](../../repositories/role-options.html) `allowApprovalDelegation` desactivada no pots delegar, i les delegacions que ja havies fet deixen de comptar.
