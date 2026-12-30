---
layout: default
title: "Resum"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Resum
{: .no_toc }

Què requereix atenció, les tasques d'un període i el sistema d'un cop d'ull
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què requereix atenció

Aquestes línies es mostren a dalt de la pàgina, només mentre hi ha alguna cosa per mirar. Un clic en una línia obre la seva pàgina, i la × les tanca fins que tornis a obrir la pàgina:

| Línia | Es mostra quan |
|---|---|
| **Tasques acabades avui que requereixen atenció** | Una tasca del període ha acabat amb un avís |
| **Runners esperant aprovació** | Un runner o un builder ha demanat unir-s'hi |
| **No connectats** | Un runner o un builder activat no està connectat |
| **Repositori amb un pull fallit** | L'últim pull d'un repositori ha fallat |
| **Repositori amb un push fallit** | L'últim push d'un repositori ha fallat |
| **Disc gairebé ple** | El disc de la carpeta de dades és ple al 85% o més |
| **Comprovacions amb avís** | Una comprovació de la pàgina [Estat](status.html) és en ambre; una en vermell té una línia pròpia |

---

## Les tasques

Des de la 7.14.0 la pàgina mostra el [període](./#the-period) triat al costat del títol, avui quan s'obre. Les seves targetes compten les tasques programades, en execució, en pausa i pendents d'aprovació ara, i les que han acabat bé i les que han fallat en el període. Un clic en una targeta obre la seva pestanya a la pàgina [Tasques](jobs.html). A la 7.13 era la mateixa pàgina la que llistava les tasques d'avui.

Sota les targetes hi ha les execucions del període, en un gràfic segons com han acabat, amb el seu nombre, la taxa d'èxit i les fallides. Un clic en un dia del gràfic mostra només aquell dia, també a les targetes i als últims errors. El títol porta a [Execucions de formularis](insights.html#form-runs), per al mateix període.

---

## El sistema

Quatre targetes mostren com va la instància ara, sigui quin sigui el període. Cadascuna obre la seva pàgina:

| Targeta | Què mostra |
|---|---|
| **Runners** | Quants n'hi ha de connectats dels que estan activats, amb les tasques que executen i les que n'esperen un |
| **Còmput** | La CPU en ús |
| **Memòria** | La memòria en ús |
| **Emmagatzematge** | Com de ple és el disc de la carpeta de dades |

---

## Els últims errors

Les últimes cinc tasques que han fallat en el període, cadascuna amb el host on ha fallat i el motiu. Un clic en una obre la tasca, i el títol porta a [Errors als hosts](insights.html#host-failures).

---

## Com s'actualitza

La pàgina llegeix les tasques cada 30 segons, i de seguida quan canvia una tasca, un runner o un repositori. El gràfic s'actualitza cada minut com a màxim. Les comprovacions de la pàgina **Estat** consulten altres sistemes, així que s'executen menys sovint: quan s'obre la pàgina, cada 5 minuts a partir de llavors, i amb **Actualitza**.
