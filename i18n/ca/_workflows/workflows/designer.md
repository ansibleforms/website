---
layout: default
title: "Edició al dissenyador"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Edició al dissenyador
{: .no_toc }

Dibuixa un workflow i prova'l sense executar res
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La secció Fluxos de treball

**Dissenyador > Fluxos de treball** mostra els fitxers de workflow en un explorador de fitxers, amb les pestanyes YAML, Visual i Previsualització de totes les seccions del [dissenyador](../designer/).

- **Nou workflow** a la barra d'eines crea un fitxer de workflow, amb un workflow buit per començar.
- **YAML** mostra el fitxer tal com està escrit. Les altres pestanyes també conserven els comentaris i l'ordre de les claus.
- **Visual** dibuixa cada workflow del fitxer com un graf, amb el seu nom i la seva descripció a sota. Un fitxer amb dos workflows mostra tots dos, l'un sota l'altre, cadascun amb **Treure workflow**.
- **Previsualització** és una simulació del workflow: vegeu [Provar-lo](#trying-it-out).

Els problemes es mostren a sobre del graf, cadascun amb un enllaç que obre el YAML a la seva línia: un enllaç a un node que no existeix, un bucle, o un playbook, inventari, credencial, runner o repositori que el dissenyador no coneix.

---

## El graf

El graf es llegeix d'esquerra a dreta, des de **START** fins als últims nodes. Cada node mostra el seu identificador i, a sota, què executa; els enllaços tenen colors segons què els activa, tal com indica la llegenda dins del graf: en cas d'èxit, en cas d'error, sempre i, des de la 7.12.0, segons condició. En passar el ratolí per sobre d'un enllaç condicional es mostra la seva condició.

- **Fes clic a START** per afegir un primer node: un node sense pare, que s'executa tan bon punt comença el workflow.
- **Fes clic en un node** per editar-lo.
- **Fes clic en un enllaç** per canviar què l'activa, amb la condició si és condicional, o per treure'l.

---

## Afegir un node

Un node nou s'afegeix amb un assistent. Fes clic a START per a un de primer, o en un node i, a la seva pestanya **Executa després**, en un botó sota **Enllaçar a un node nou:**: **Si té èxit**, **Si falla**, **Sempre** o **Segons condició**.

1. **Què executa**: l'identificador del node, **Executa** (quin tipus de node és i, per a un node de playbook, on s'executa) i què executa: un playbook o una plantilla o job, un workflow, una aprovació, o un repositori. Una aprovació té el seu **Temps límit (segons)**, **Aprovacions necessàries** i **En caducar**; els altres, la condició (**S'executa si**) i **Valors de** (vegeu [Claus pròpies d'AnsibleForms](file.html#ansibleforms-own-keys) i [On s'executa un node](#where-a-node-runs)).
2. **Com s'executa**, per a un node que executa un playbook, una plantilla o un job: les opcions d'execució (vegeu [el fitxer de workflow](file.html#run-settings)). Són, per a un node de playbook, el **Repositori** des del qual s'executa el seu playbook (amb diversos repositoris de playbooks; **Repositori d'aquest workflow (name)** és aquell on és el fitxer del workflow), l'inventari, les credencials, el límit, les etiquetes, la verbositat, el mode check i el mode diff.
3. **On va**: el node després del qual s'executa, en quin cas, amb la condició d'un enllaç **Segons condició**, i **Tots els pares han de convergir**.

**Crear** afegeix el node al YAML.

---

## On s'executa un node

**Executa** indica què executa un node i on, en una sola llista: **Playbook en un runner d'AnsibleForms**, **Plantilla a AWX**, **Plantilla a Semaphore**, **Job a Rundeck**, **Job a Jenkins**, i després **Workflow**, **Aprovació** i **Pull de repositori**.

| Executa | El camp de sota | Runner |
|---|---|---|
| **Playbook en un runner d'AnsibleForms** | **Playbook**: un playbook del dissenyador | **El runner per defecte**, o un runner d'AnsibleForms pel nom |
| **Plantilla a AWX** (AAP i Ascender inclosos) | **Plantilla**: el nom de la plantilla, escrit a mà | els runners d'AWX, cadascun amb la seva variant |
| **Plantilla a Semaphore** | **Plantilla**: el nom de la plantilla, escrit a mà | els runners de Semaphore |
| **Job a Rundeck** | **Job**: el nom del job, escrit a mà | els runners Rundeck |
| **Job a Jenkins** | **Job**: el nom del job, escrit a mà | els runners Jenkins |

- **Playbook en un runner d'AnsibleForms** s'ofereix sempre; els altres, només quan la instància té un [runner](../runners.html) d'aquest tipus.
- **Runner** només mostra els runners d'aquest tipus, amb el per defecte marcat i preseleccionat (o el primer per nom).
- Triar un altre lloc esborra el que executa el node, de manera que s'ha de tornar a triar.
- Un node el runner del qual el dissenyador no coneix mostra **Plantilla o job a** aquest runner.

El fitxer de workflow no canvia: un node així és un node `job_template` amb un `runner:` (vegeu [Claus pròpies d'AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Editar un node

En fer clic en un node s'obre el seu diàleg, amb quatre pestanyes, tres per a un node que no executa cap playbook, plantilla ni job:

| Pestanya | Què conté |
|---|---|
| **Què executa** | L'identificador, **Executa**, què executa, el runner d'un playbook, una plantilla o un job, **S'executa si** i **Valors de**; per a una aprovació, el seu temps límit i les seves aprovacions necessàries |
| **Com s'executa** | Les opcions d'execució, amb el **Repositori** d'un node de playbook; les credencials es trien d'una llista, i cadascuna s'afegeix en triar-la |
| **S'executa després de** | Els enllaços que arriben al node, i **Tots els pares han de convergir** |
| **Executa després** | Els enllaços que en surten, amb **Enllaçar a un node existent:** i **Enllaçar a un node nou:** |

**Mostra en YAML** obre el YAML al node, i **Treure node** el treu amb els seus enllaços. Cada canvi s'escriu al YAML immediatament; **Desa** desa el fitxer.

---

## Provar-lo

La pestanya **Previsualització** recorre el workflow sense llançar res, segons les regles d'AWX. Tots els nodes comencen amb èxit. Fes clic en un node perquè falli, i torna-hi a fer clic perquè tingui èxit; llavors el graf mostra quins nodes s'executarien, quins no s'executarien i si el workflow fallaria. Un enllaç condicional comença sense coincidir; fes-hi clic per passar-lo a **coincideix** i a l'inrevés. **Restablir** torna a fer que tots els nodes tinguin èxit.
