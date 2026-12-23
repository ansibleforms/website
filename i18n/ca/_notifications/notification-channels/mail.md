---
layout: default
title: "Correu"
parent: "Canals"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Correu
{: .no_toc }

Correu per un servidor SMTP, i el servidor de correu predeterminat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveix

Un canal de correu és un servidor de correu pel qual envia AnsibleForms: les sol·licituds d'aprovació que demana un formulari, les seves notificacions de tasques i els correus de la mateixa aplicació. Pot ser un servidor SMTP, o Microsoft 365 des de la 7.6.0, descrit a [Microsoft 365](microsoft-365.html). En pots tenir diversos, per exemple un per departament, i un formulari en tria un anomenant-lo a `channels:`. Un formulari que no anomena cap canal de correu envia els seus correus pel **predeterminat**.

---

## Què necessites abans

L'adreça i el port del servidor de correu, si fa servir TLS, i el compte amb què inicia la sessió, si n'hi ha. A AnsibleForms això va en una credencial: a [Connexions > Credencials](../credentials.html), crea una credencial **smtp** amb el **Servidor de correu**, el **Port de correu**, **Utilitza TLS** i l'inici de sessió. Un relay que accepta correu sense inici de sessió rep una credencial smtp amb **Sense inici de sessió**: només el servidor, el port i TLS, sense usuari ni contrasenya.

---

## Afegir-lo

A **Connexions > Notificacions**, **Afegeix un canal de notificació**, posa-li un nom com ara `mail-ops` i tria el tipus **Correu**. Segueixen dos passos:

- **Credencials**: la **Credencial** que has creat, la smtp, o una de Microsoft Entra ID per enviar per Microsoft 365. Amb Entra ID, també apareix **Envia a través de**; vegeu [Microsoft 365](microsoft-365.html).
- **Remitent**: el **Remitent**, l'adreça de la qual els destinataris veuen que arriba el correu, com ara `ansibleforms@example.com`.

El primer canal de correu passa a ser el predeterminat.

---

## El canal de correu predeterminat

Només un canal de correu alhora és el predeterminat, marcat amb una etiqueta **Predeterminat** a la llista. **Fes-lo predeterminat** al menú d'una fila el passa a un altre canal, igual que l'interruptor **Predeterminat** de la pestanya **Detalls** de la pàgina d'un canal.

Des de la 7.6.0, l'aplicació no envia cap correu mentre cap canal de correu no sigui el predeterminat, o mentre el predeterminat estigui desactivat; només un formulari que anomena un canal de correu propi continua enviant a través d'aquest. Abans de la 7.6.0, els ajustos de correu eren a la pàgina de configuració; l'actualització els va convertir en un canal de correu predeterminat anomenat `default`, amb una credencial smtp nova `mail-login` per al seu inici de sessió.

---

## Canals antics amb el seu propi servidor

Un canal creat abans que les credencials tinguessin servidor conserva el seu propi **Servidor de correu**, **Port de correu** i **Utilitza TLS** a la seva pàgina, i inicia la sessió amb l'accés de la seva credencial. Un canal sense cap credencial és un relay: envia sense inici de sessió pel servidor de la seva pàgina. Quan un canal anomena una credencial que té servidor, s'oblida el servidor escrit al canal.

---

## Què envia

Una sol·licitud d'aprovació és un correu amb el títol i el missatge del formulari i, des de la 7.12.0, tres botons: **Aprova**, **Rebutja** i **Obre la tasca**. Aprova i Rebutja obren la revisió de la tasca a AnsibleForms amb aquesta opció preparada; l'aprovador encara ho confirma allà. Una notificació de tasca és un correu amb el seu títol, el seu text i un botó cap a la tasca; quan una tasca acaba, el text és la sortida de la tasca. Mentre l'**URL arrel pública** (**Sistema > General**, pestanya **Servidor**) és buida, no s'envia ni l'un ni l'altre i el registre ho diu, encara que **Envia una prova** funcioni.

---

## Com a codi

En un repositori o al config seed, un canal de correu anomena la seva credencial:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # el canal de correu predeterminat
```

Al [config seed](../seed/), la mateixa entrada va a `notifications:` (`notification_channels:` abans de la 7.8.0, encara llegit però obsolet); les antigues claus `mail_*` de `settings:` continuen funcionant, però també estan obsoletes. Vegeu [Com a codi](../notifications/as-code.html).

---

## Provar

**Envia una prova** demana una adreça i hi envia un correu de prova pel canal tal com està desat. Funciona en un canal desactivat, i si falla, el diàleg diu per què.
