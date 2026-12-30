---
layout: default
title: "Tasques"
nav_order: 3
translated_from: 0fb57a26d7ef6369f15e9ec3c8cefdf15a26e3cf
---

# Tasques
{: .no_toc }

Les tasques programades, en execució i en espera ara, i les que han acabat en un període
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les targetes

Des de la 7.14.0 aquesta pàgina mostra les tasques del [període](./#the-period) triat al costat del títol, avui quan s'obre. A la 7.13 eren a la pàgina [Resum](summary.html). Cada targeta té un recompte i obre la seva pestanya:

| Targeta | Què compta |
|---|---|
| **Tasques per avui** | Les execucions programades que encara han de venir avui, una per a cada execució; només per als usuaris que poden veure les programacions |
| **Tasques en execució** | Les tasques que s'executen ara |
| **Tasques en pausa** | Les tasques que estan en pausa ara |
| **Tasques per aprovar** | Les tasques que esperen una aprovació ara |
| **Tasques correctes avui** | Les tasques que han acabat bé; **Tasques correctes** per a un període més llarg |
| **Tasques fallides avui** | Les tasques que han fallat; **Tasques fallides** per a un període més llarg |

Les quatre primeres són sobre ara, així que surten en gris per a **La setmana passada** i **El mes passat**. Una tasca que ha acabat amb un avís no és a cap de les dues últimes: el [Resum](summary.html) la compta entre el que requereix atenció.

---

## Les taules

La pàgina s'obre a la primera pestanya que té alguna cosa. Un clic en una fila obre la tasca, o la programació d'una execució programada. La cerca mira a totes les pestanyes alhora, i cada pestanya compta llavors les files que hi troba.

Una taula mostra tantes files com caben a la finestra, les tasques més noves primer. Totes les tasques, amb els seus filtres i les seves accions, són a [**Tasques**](../jobs/) a la capçalera. La pàgina s'actualitza cada 30 segons, i de seguida quan canvia una tasca; un període que ja ha acabat es llegeix una sola vegada.
