---
layout: default
title: "Anàlisi"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Anàlisi
{: .no_toc }

Com han anat els últims dies: les execucions, els canvis, els errors i les aprovacions
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Des de la 7.14.0 les pàgines d'Anàlisi sumen les tasques d'un període. El [període, el gràfic i la taula](./#the-period) funcionen igual a totes.

---

## Execucions de formularis

Quantes vegades s'executa cada formulari, quantes execucions acaben bé i quant triguen. Una execució és una tasca que ha acabat; els passos d'un formulari multipas o d'un workflow no compten per separat:

| Targeta | Què mostra |
|---|---|
| **Execucions** | Les tasques que han acabat, sigui com sigui |
| **Taxa d'èxit** | La part que ha acabat bé, de les que han acabat bé o han fallat. Una tasca que ha acabat amb un avís compta com a correcta |
| **Execucions fallides** | Les tasques que han fallat |
| **Durada mitjana** | Quant han trigat les execucions correctes, sense el temps que han estat en pausa |
| **Espera mitjana** | Quant han esperat un runner les tasques |

El gràfic mostra les execucions segons com han acabat: correctes, fallides, avortades, rebutjades o abandonades. La taula té una fila per a cada formulari, amb les mateixes xifres, la seva execució més llarga, quants usuaris l'han executat, qui l'ha executat més i la seva última execució.

La pàgina inclou totes les tasques que encara es conserven, també les d'abans de la 7.14.0. Només l'espera es registra des de la 7.14.0.

---

## Canvis als hosts

Què han canviat les tasques a cada host. Les targetes compten els canvis, i els hosts, les tasques i els formularis d'on venen. Un canvi és un pas que Ansible marca com a canviat, i una tasca en [mode check](../jobs/actions.html#check-mode) no en té cap.

La taula té una fila per a cada tasca i host: els passos que han canviat alguna cosa, el formulari, qui l'ha llançat i qui l'ha aprovat. La fletxa d'una fila en llista els passos un per un, i el número de la tasca obre la tasca. La pàgina inclou totes les tasques que encara es conserven.

---

## Errors als hosts

Què ha fallat a cada host, i per què. Les targetes compten els errors, i els hosts, les tasques i els formularis d'on venen. El gràfic distingeix els passos fallits dels hosts que eren **Inaccessible**.

La taula és la de **Canvis als hosts**, amb l'error de cada pas en lloc dels aprovadors. El que un playbook ignora o rescata no és cap error, i una tasca que ha fallat abans d'arribar a un host no és aquí: busca-la a la pàgina [Tasques](jobs.html). La pàgina inclou totes les tasques que encara es conserven.

---

## Aprovacions

Com ha acabat cada [aprovació](../forms/approval.html). Una aprovació amb diverses etapes compta una vegada per a cada etapa:

| Targeta | Què mostra |
|---|---|
| **Aprovades** | Les aprovacions que algú ha aprovat |
| **Rebutjades** | Les que algú ha rebutjat |
| **Caducades** | Les que ningú no ha decidit a temps, tant si la tasca ha continuat després com si s'ha rebutjat |
| **Espera mitjana** | Quant han esperat la decisió les tasques |

La taula té una fila per a cadascuna: el formulari, l'aprovació, qui l'ha decidida i en nom de qui, quant ha esperat la tasca, el resultat i el comentari. El número de la tasca obre la tasca.

L'historial comença amb la 7.14.0 i es conserva 90 dies. L'actualització l'omple amb els vots dels 90 dies anteriors, sense quant van esperar les tasques ni les aprovacions que van caducar.
