---
layout: default
title: "Topologie"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologie
{: .no_toc }

Die Controller-Knoten, die Runner und die Builder, und wie jeder verbunden ist
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Der Graph

Die Controller-Knoten stehen links, die Builder rechts und die Runner darunter. Die Linie zu jedem ist durchgezogen, solange er verbunden ist, und sonst gestrichelt. Der Graph lässt sich ziehen, zoomen und im Vollbild öffnen. Er aktualisiert sich alle 10 Sekunden, und **Aktualisieren** fragt jeden Runner neu ab. Das Suchfeld behält die Runner und die Builder, deren Karte den Text enthält, etwa einen Namen oder einen Zustand.

---

## Die Details einer Karte

Ein Klick auf eine Karte zeigt, was über sie bekannt ist:

* Ihr Zustand und der Grund, wenn sie nicht verbunden ist
* Ihre Version, markiert, wenn sie älter als die des Controllers ist
* Die Jobs, die gerade darauf laufen
* **Aktiviert** bei einem Runner oder einem Builder, der Schalter, der ihn sofort ein- oder ausschaltet; einer, der im [Config-Seed](../seed/) deklariert ist, wird dort geändert
* **Verbindung testen** und eine Schaltfläche zu ihrer Seite, für Benutzer, die diese Seite öffnen dürfen

Ein Runner oder ein Builder, der auf Freigabe wartet, wird dort freigegeben oder abgelehnt, von einem Benutzer, der das darf.

---

## Einen Runner oder Builder hinzufügen

Ein Admin kann von dieser Seite aus einen Runner hinzufügen, ein Benutzer mit der Rollenoption `manageBuilders` einen Builder. Ab 7.14.0 braucht Letzterer auch Zugriff auf die Verbindungs-Einstellungen (`showConnectionsSettings`). Die Dialoge sind die von **Einstellungen > Verbindungen**.
