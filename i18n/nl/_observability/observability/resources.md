---
layout: default
title: "Resources"
nav_order: 4
translated_from: ad74fca748b99897dac1115aa617bda76a16b406
---

# Resources
{: .no_toc }

De CPU, het geheugen en de schijf die de server gebruikt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De kaarten

De server meet zichzelf elke 5 seconden, en de pagina volgt:

| Kaart | Wat ze toont |
|---|---|
| **CPU** | Hoeveel van zijn cores de server gebruikt, nu en in de laatste 10 minuten |
| **Geheugen** | Het geheugen in gebruik, nu en in de laatste 10 minuten; de bestandscache van het systeem telt niet mee |
| **Schijf** | Hoe vol de schijf van de datamap is, de schijf waarop [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) staat, en wat er vrij is |

Een kaart krijgt vanaf 85% de markering **Hoog** en vanaf 95% **Zeer hoog**.

---

## Wat er wordt gemeten

In een container met een eigen CPU- of geheugenlimiet wordt het gebruik tegen die limiet gemeten, en zonder limiet tegen de hele machine. Met meerdere controllernodes toont de pagina de node die antwoordt.
