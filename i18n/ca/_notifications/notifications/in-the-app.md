---
layout: default
title: A l'aplicació
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# A l'aplicació
{: .no_toc }

La campana de la capçalera i les notificacions del teu escriptori
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campana

Des de la 7.12.0 la campana de la capçalera aplega el que t'espera, amb un comptador vermell del total.

Un clic sempre obre el seu menú, que només mostra les files amb alguna cosa en espera, cadascuna amb un comptador taronja, en aquest ordre:

| Fila | Compta | Visible per a | Un clic obre |
|---|---|---|---|
| **Feines en pausa** | Les tasques en pausa que veus a **En pausa**: totes per a un administrador o un rol amb `showAllJobLogs` o `manageAllJobs`, si no les teves. Una tasca multipas compta un cop, no els seus passos | Els usuaris que veuen la pàgina Tasques | **Tasques > En pausa** |
| **Feines pendents d'aprovació** | Les tasques que esperen una aprovació que un dels teus rols pot donar, totes per a un administrador | Els usuaris que veuen la pàgina Tasques | **Tasques > Esperant aprovació** |
| **Runners pendents d'aprovació** | Els [runners que han demanat unir-se](../runners/list.html#approving-a-runner) | Els rols amb `showSettings` o `showConnectionsSettings` | **Connexions > Runners** |
| **Builders pendents d'aprovació** | Els [builders que han demanat unir-se](../rte/builder.html#joining-the-controller) | Els mateixos | **Connexions > Builders** |
| **Repositoris amb un pull fallit** | Els [repositoris](../repositories/adding.html#the-repositories-page) l'últim pull dels quals ha fallat | Els mateixos | **Connexions > Repositoris** |
| **Repositoris amb un push fallit** | Els repositoris l'últim push dels quals ha fallat | Els mateixos | **Connexions > Repositoris** |

L'etiqueta d'una fila segueix el seu comptador: **Feina en pausa** per a una, **Feines en pausa** per a més, i així a cada fila.

Una fila surt del menú tota sola quan se n'atén la causa: la tasca represa o avortada, la tasca, el runner o el builder aprovat o rebutjat, el pull o el push següent correcte. Els comptadors s'actualitzen en directe, sense recarregar.

Si no hi ha res en espera, la campana no mostra cap comptador i el seu menú mostra una sola línia grisa amb una marca, **Res pendent**.

Fins a la 7.11 la campana només comptava les tasques i els runners pendents d'aprovació, i obria la seva llista quan només n'esperava un dels dos.

---

## Notificacions d'escriptori

Les notificacions d'escriptori s'activen a **Perfil > Preferències**.

A partir de la 7.3.0, la pestanya **Notificacions** activa les notificacions d'escriptori en aquest navegador, per als usuaris el rol dels quals defineix `showJobs`.

El navegador demana permís la primera vegada. Quan bloqueja les notificacions per al lloc, l'interruptor es queda desactivat i explica com permetre-les, i un lloc amb `http` sense xifrar no les pot mostrar de cap manera. Un cop activades, arriba una notificació:

| Quan | Què diu | Un clic a sobre |
|---|---|---|
| Acaba una tasca que has llançat tu | El formulari i el seu resultat, com ara *Patch Linux servers: Correctes*, amb el número de la tasca i la durada | Porta la pestanya al davant, sobre aquella tasca |
| Una tasca espera la teva aprovació | El formulari, el número de la tasca i qui l'ha llançada, amb els botons **Aprova** i **Rebutja** | Obre les tasques pendents d'aprovació |

Els botons **Aprova** i **Rebutja** es mostren a Chrome i Edge; Firefox i Safari mostren la notificació sense ells, i el mateix passa amb un lloc amb un certificat autosignat, ja que els botons necessiten un service worker. Les notificacions només arriben mentre hi ha una pestanya d'AnsibleForms oberta, encara que sigui en segon pla: no s'envia res un cop tancades totes les pestanyes. Cadascuna es mostra un sol cop, per moltes pestanyes que hi hagi obertes, i els passos d'una tasca multipas i la tasca que estàs mirant no en generen.
