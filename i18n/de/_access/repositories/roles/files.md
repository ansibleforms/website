---
layout: default
title: "Wo Rollen aufbewahrt werden"
parent: "Rollen"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Wo Rollen aufbewahrt werden
{: .no_toc }

In einem Git-Repository oder in einem lokalen Ordner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins, die die Rollen in Dateien aufbewahren: wohin sie gehören und wie sie geprüft werden.

---

## Die Rollen in einem Repository

Die Rollen sind eine Liste unter `controller_roles:`, gelesen aus dem Repository mit dem Verwendungstyp **Rollen**, höchstens einem.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Der Verwendungstyp **Rollen** steht unter **Zugriff** im Schritt **Verwendung** eines Repositorys (siehe [Die Verwendungstypen](../config-as-code.html#the-usage-types)). Jede YAML-Datei des Repositorys, mit beliebigem Namen in beliebigem Ordner, die `controller_roles:` auf oberster Ebene liefert, enthält Rollen: Eine Datei kann alle enthalten, oder sie können über mehrere verteilt sein und werden in der Reihenfolge ihrer Dateien bereitgestellt. Eine Rolle wird an ihrem Namen erkannt, daher kommt sie einmal vor, in einer Datei.

---

## Wie die Datei geprüft wird

Jede Rolle wird für sich geprüft: Eine ungültige wird allein abgelehnt, bis dahin gilt ihre zuletzt gelesene Version, und die anderen werden bereitgestellt. Eine Rolle, die eine lokale Gruppe oder einen lokalen Benutzer, einen Runner oder einen Secret Store nennt, den es nicht gibt, wird so bereitgestellt, wie sie ist, und der Name wird auf der Seite des Repositorys und in seiner Pull-Ausgabe genannt, sodass ein Tippfehler nicht unbemerkt bleibt. Die Rollen `admin` und `default` gibt es immer: Eine, die ein Pull nicht mehr liefert, behält ihre letzte Version, sonst enthält `admin` `local/admins` und `default` nichts außer den Standardwerten der App.

---

## Ohne Repository

Ohne Repository für sie sind die Rollen ab 7.11.0 Dateien des lokalen Ordners [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH), im selben Format und auf dieselbe Weise geprüft, bearbeitet auf der Seite **Rollen**. Ab 7.12.0 beginnt eine neue Installation dort mit einer `roles.yaml`, die die Rollen `admin` und `default` enthält. Die Rollen von `config.yaml`, veraltet, ziehen beim Start in die `roles.yaml` dieses Ordners um (siehe [Wo Rollen, Kategorien und Konstanten gehalten werden](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). **Rollen** für ein Repository einzuschalten schreibt sie hinein, wo sie auf seinen **Push** warten (siehe [Eine Verwendung ein- oder ausschalten](../config-as-code.html#turning-a-usage-on-or-off)).
