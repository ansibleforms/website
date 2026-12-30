---
layout: default
title: "Connexions"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Connexions
{: .no_toc }

Si els repositoris, els runners, els builders i les notificacions funcionen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Des de la 7.14.0 les pàgines de Connexions mostren com han anat els sistemes configurats a **Configuració > Connexions**. El [període, el gràfic i la taula](./#the-period) funcionen igual a totes.

---

## Repositoris

Cada pull i push dels [repositoris](../repositories/). Un clonatge i un restabliment compten com a pulls:

| Targeta | Què mostra |
|---|---|
| **Pulls** | Els pulls, inclosos els que han fallat |
| **Pushes** | Els pushes, inclosos els que han fallat |
| **Fallides** | Els pulls i els pushes que han fallat |
| **Temps mitjà** | Quant han trigat els que han acabat bé |

La taula té una fila per a cadascun: el repositori, qui o què l'ha iniciat, quant ha trigat, si ha acabat bé i, quan ha fallat, l'error de git. El que n'inicia un és un usuari, una programació, un workflow, l'inici del servidor o un canvi de la configuració. Un el node del qual s'ha aturat a mig camí es mostra com a **Interromput**.

Les targetes i el gràfic compten tots els pulls i pushes, i la taula llista els últims 1000. L'historial comença amb la 7.14.0 i es conserva 90 dies.

---

## Runners

Si els runners donen l'abast, o necessiten més places:

| Targeta | Què mostra |
|---|---|
| **En curs** | Les tasques que s'executen de les places de tots els runners, les que esperen una plaça, i quants runners estan connectats. Es marca com a **Desconnectat** quan un no ho està, i com a **Ple** quan no queda cap plaça |
| **Màxim alhora** | El màxim de tasques que s'han executat al mateix temps en el període, i la mitjana |
| **Tasques acabades** | Les tasques que han acabat, i quantes han fallat |
| **Temps amb espera** | Quant de temps ha esperat una plaça almenys una tasca |

El gràfic mostra les tasques acabades segons com han acabat. La taula té una fila per a cada hora i runner, amb les mateixes xifres i el temps que el runner ha estat desconnectat.

Quan les tasques esperen sovint, dona més places als runners o afegeix un runner. AWX, Jenkins i els altres productes externs tenen una cua pròpia que AnsibleForms no veu: totes les seves tasques compten com a en execució.

L'historial comença amb la 7.14.0 i es conserva 90 dies. Les tasques acabades es llegeixen de les tasques, així que els dies d'abans també les mostren.

---

## Builders

La mateixa pàgina per als [builders](../rte/builder.html), sobre les imatges que construeixen: les targetes, el gràfic, la taula i l'historial són els de **Runners**.

---

## Notificacions

Les notificacions que AnsibleForms ha enviat pels [canals](../notification-channels.html), i les que no:

| Targeta | Què mostra |
|---|---|
| **Notificacions** | Totes, una per a cada canal |
| **Taxa d'èxit** | La part que s'ha enviat, de les enviades o fallides |
| **Fallida** | Les que no s'han pogut enviar |
| **Omesa** | Les que no s'han intentat, com quan el canal està desactivat o no hi ha servidor de correu |

La taula té una fila per a cadascuna: el canal i el seu tipus, de què anava, el formulari, els destinataris d'un correu, el resultat i el motiu. El número de la tasca obre la tasca. El missatge mateix no es conserva.

L'historial comença amb la 7.14.0 i es conserva 90 dies.
