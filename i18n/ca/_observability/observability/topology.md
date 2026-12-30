---
layout: default
title: "Topologia"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologia
{: .no_toc }

Els nodes controladors, els runners i els builders, i com està connectat cadascun
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El graf

Els nodes controladors són a l'esquerra, els builders a la dreta i els runners a sota. La línia cap a cadascun és contínua mentre està connectat i discontínua quan no ho està. El graf es pot arrossegar, ampliar i obrir a pantalla completa. S'actualitza cada 10 segons, i **Actualitza** torna a preguntar a cada runner. El quadre de cerca conserva els runners i els builders la targeta dels quals conté el text, com ara un nom o un estat.

---

## Els detalls d'una targeta

Un clic en una targeta mostra què se'n sap:

* El seu estat, i el motiu quan no està connectat
* La seva versió, marcada quan és més antiga que la del controlador
* Les tasques que executa ara
* **Activat**, per a un runner o un builder, que l'activa o el desactiva a l'instant; un de declarat al [config seed](../seed/) es canvia allà
* **Prova la connexió** i un botó cap a la seva pàgina, per a un usuari que pugui obrir aquesta pàgina

Un runner o un builder que espera aprovació s'hi aprova o s'hi rebutja, per un usuari que pugui fer-ho.

---

## Afegir un runner o un builder

Un admin pot afegir un runner des d'aquesta pàgina, i un usuari amb l'opció de rol `manageBuilders` un builder. Des de la 7.14.0 aquest últim també necessita accés a la configuració de connexions (`showConnectionsSettings`). Els diàlegs són els de **Configuració > Connexions**.
