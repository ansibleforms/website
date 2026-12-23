---
layout: default
title: "Últim ús i execucions"
parent: "Tasques desades"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Últim ús i execucions
{: .no_toc }

Quan es va fer servir una tasca desada per última vegada, i les tasques llançades des d'ella
{: .fs-6 .fw-300 }

---

Per a qui manté la llista endreçada: quines tasques desades encara es fan servir.

Des de la 7.7.0 una tasca desada registra el seu últim ús i les tasques llançades des d'ella, per veure quines es fan servir.

Aquests llançaments compten com un ús d'una tasca desada:

| Llançament | Quan compta |
|---|---|
| El formulari obert des d'ella (**Obre al formulari**), o emplenat amb **Carrega des de les desades** | Quan es llança la tasca |
| **Executa més tard** des d'aquest formulari | Quan s'executa la tasca planificada, no quan es planifica |
| Un **rellançament** d'una tasca llançada des d'ella | Quan comença el rellançament, amb els mateixos valors o amb uns altres |
| `launch_job` o `plan_job` de l'MCP amb ella | Com a dalt |

Les execucions d'una programació no compten mai, ni tan sols les d'una creada a partir d'una tasca desada: una programació guarda la seva pròpia còpia dels valors. Un llançament només compta si l'usuari pot veure la tasca desada; si s'ha suprimit o amagat des de llavors, s'omet i la tasca s'executa igualment.

La pàgina de la tasca indica la tasca desada des de la qual es va llançar, amb un enllaç, quan la pots veure. La pestanya **Execucions** de la pàgina de la tasca desada mostra les tasques llançades des d'ella que pots veure, amb el seu estat, inici, final i durada.
