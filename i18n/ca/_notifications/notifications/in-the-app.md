---
layout: default
title: "A l'aplicació"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# A l'aplicació
{: .no_toc }

La campana de la capçalera i les notificacions del teu escriptori
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campana

La campana de la capçalera aplega el que t'espera, perquè vegis d'un cop d'ull si alguna cosa et necessita. Des de la 7.11.0 mostra un comptador vermell de tot el que espera, i un clic obre un menú que només llista els tipus de coses que esperen, cadascun amb el seu comptador taronja. Un clic en una fila obre la pàgina on te n'ocupes.

Les files, en l'ordre en què les mostra el menú:

- **Feines en pausa**: tasques en pausa que esperen continuar. Obre **Tasques > En pausa**.
- **Feines pendents d'aprovació**: tasques que esperen una aprovació que pots donar. Obre **Tasques > Esperant aprovació**.
- **Runners pendents d'aprovació**: [runners](../runners/list.html#approving-a-runner) que han demanat unir-se. Obre **Connexions > Runners**.
- **Builders pendents d'aprovació**: [builders](../rte/builder/installing.html#joining-the-controller) que han demanat unir-se. Obre **Connexions > Builders**.
- **Repositoris amb un pull fallit**: [repositoris](../repositories/adding.html#the-repositories-page) l'últim pull dels quals ha fallat. Obre **Connexions > Repositoris**.
- **Repositoris amb un push fallit**: repositoris l'últim push dels quals ha fallat. Obre **Connexions > Repositoris**.

Per a les tasques en pausa, un admin compta les de tots els usuaris, igual que un rol amb `showAllJobLogs` o `manageAllJobs`; qualsevol altre compta les seves. Per a les aprovacions, un admin compta totes les tasques pendents, i qualsevol altre les que pot aprovar, també en nom d'un usuari a qui substitueix; una tasca on ja has votat deixa de comptar. Una tasca multipas compta un cop, no cadascun dels seus passos. Les files de tasques es mostren als usuaris que veuen la pàgina Tasques; les de runners, builders i repositoris, als rols amb `showSettings` o `showConnectionsSettings`. L'etiqueta segueix el seu comptador, **Feina en pausa** per a una i **Feines en pausa** per a més.

Una fila surt del menú tota sola quan se n'atén la causa: la tasca represa o avortada, el runner aprovat, el pull següent correcte. Els comptadors s'actualitzen en directe, sense recarregar. Si no hi ha res en espera, la campana no mostra cap comptador i el seu menú diu **Res pendent**.

Fins a la 7.10, la campana només comptava les tasques i els runners pendents d'aprovació.

---

## Notificacions d'escriptori

Les notificacions d'escriptori apareixen al teu ordinador, fora del navegador, perquè t'assabentis de les teves tasques mentre treballes en una altra cosa: quan una acaba o falla, quan una programació n'inicia una, o quan una espera la teva aprovació.

Cada usuari les activa per al seu propi navegador a **Perfil > Notificacions**: vegeu [Notificacions](../profile/notifications.html) a El teu perfil.
