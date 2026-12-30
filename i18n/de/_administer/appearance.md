---
layout: default
title: "Erscheinungsbild"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Erscheinungsbild
{: .no_toc }

Die Standardwerte, der Name, das Logo, das Browsersymbol, die Links der Kopfzeile und die Labels neben dem Logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Geben Sie der Instanz Ihr eigenes Aussehen, unter **Einstellungen > Erscheinungsbild**, mit der Rollenoption `showSettings`. Die Rollenoption `showAppearanceSettings` allein öffnet diese Seiten ebenfalls, Ankündigungen eingeschlossen, ohne die übrigen Einstellungen.

Die Seiten dieser Gruppe sind **Standardwerte**, **Branding**, **Links**, **Labels** und **Ankündigungen**; Ankündigungen haben eine eigene Seite, [Ankündigungen](announcements.html). Ab 7.12.0 enthält **Branding** den Namen, das Logo und das Symbol in drei Tabs, **Name**, **Logo** und **Symbol**; vorher war jedes eine eigene Seite. Ein gespeicherter Standardwert, Name, Link oder ein gespeichertes Label erscheint sofort in jedem geöffneten Browser.

Diese Einstellungen lassen sich auch im [Config-Seed](seed/) oder in einem Repository aufbewahren, als [Konfiguration als Code](repositories/config-as-code.html). Ein Feld, das der Seed deklariert, ist auf seiner Seite schreibgeschützt.

---

## Standardwerte

**Standardwerte** legt fest, wie die App für einen Benutzer aussieht, der in seinen [Einstellungen](profile/preferences.html) keine eigene Wahl getroffen hat; die eigene Wahl eines Benutzers hat immer Vorrang:

| Feld | Auswahl | Ohne Auswahl |
|---|---|---|
| **Standarddesign** | Dem Browser folgen, Hell, Dunkel oder Farbe, mit einer von 12 Farben für Farbe | Dem Browser folgen (bis 7.2 Hell) |
| **Standardsprache** | Die Sprachen der App, gespeichert in [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Englisch |
| **Standard-Formularansicht** | Kacheln oder Liste, für die Formularseite | Kacheln |
| **Standard-Menübreite** | 16 bis 32 rem, für die linken Menüs | 21 rem |
| **Standard-Zeitzone** | UTC, der Browser jedes Benutzers oder eine beliebige Zone nach Namen | UTC |
| **Standard-Datumsformat** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` oder `DD.MM.YYYY`, jeweils mit dem heutigen Datum angezeigt | `YYYY-MM-DD` |

Die Sprache ist eine Umgebungsvariable und gilt ohne Neustart. Ist [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) auf `0` gesetzt, zeigt die Seite sie schreibgeschützt an.

Die Menübreite gilt für die linken Menüs von Benutzern, die keine eigene gewählt haben, per Ziehen am Rand oder in ihren [Einstellungen](profile/preferences.html).

Ab 7.11.0 ist die Seite wie die Einstellungen im Profil in Tabs aufgeteilt: zuerst **Design**, dann die anderen alphabetisch nach ihrem Titel in der Sprache des Benutzers, auf Deutsch **Datum und Uhrzeit** (Zeitzone und Datumsformat, mit einer Vorschau der aktuellen Uhrzeit), **Layout** (Formularansicht und Menübreite) und **Sprache**. Ihr Suchfeld listet die Treffer unter dem Namen jedes Tabs auf.

### Dem Browser folgen

Ab 7.3.0 zeigt **Dem Browser folgen** jedem Benutzer das helle oder dunkle Design, das sein Browser verlangt, und wechselt mit ihm.

Es ist der Standard, wenn kein Standarddesign gewählt ist, daher folgt eine neue Installation dem Browser. Fährt man mit dem Mauszeiger über eine der Farben von **Farbe**, zeigt das eine Vorschau der App in dieser Farbe; das bisherige Design kehrt zurück, sobald der Zeiger sie verlässt, und nichts wird vor **Speichern** übernommen.

---

## Name

**Branding > Name** enthält den **Anwendungsnamen**, angezeigt im Browser-Tab und auf der Anmeldeseite. Ist er leer, zeigt der Browser-Tab `AnsibleForms` und die Anmeldeseite keinen Namen.

---

## Logo

**Branding > Logo** ersetzt das AnsibleForms-Logo in der Kopfzeile durch Ihr eigenes Bild, das in jedem Design angezeigt wird:

| Regel | Wert |
|---|---|
| Typen | PNG, JPEG, WEBP, GIF und SVG |
| Größte Datei | 900 KB |
| Größe in der Kopfzeile | Höchstens 200 × 33 px, mit beibehaltenen Proportionen |

Wählen Sie eine Datei aus, sehen Sie sich ihre Vorschau unter **Neues Logo** an und klicken Sie dann auf **Hochladen**. **Aktuelles Logo** zeigt das verwendete Logo und die Größe, in der die Kopfzeile es anzeigt. **Eigenes Logo entfernen** stellt das Standardlogo wieder her, das dem Design folgt.

---

## Symbol

**Branding > Symbol** ersetzt das Symbol von AnsibleForms im Browser-Tab und in Lesezeichen:

| Regel | Wert |
|---|---|
| Typen | PNG, ICO, SVG, WEBP, GIF und JPEG |
| Größte Datei | 256 KB |
| Bestes Ergebnis | Ein quadratisches Bild von mindestens 64 × 64 px oder ein SVG |

Wählen Sie eine Datei aus, sehen Sie sich ihre Vorschau unter **Neues Symbol** an und klicken Sie dann auf **Hochladen**; **Eigenes Symbol entfernen** stellt das Standardsymbol wieder her.

---

## Links

**Links** legt die Links der Kopfzeile für jeden angemeldeten Benutzer fest, in zwei Tabs.

**Integriert** enthält den Schalter **Designer**, gespeichert in [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) und angewendet ohne Neustart. Ausgeschaltet ist der Designer für alle verschwunden: sein Link, seine Seite und seine API.

Ab 7.14.0 enthält der Tab auch den Schalter **Observability**, gespeichert in [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), standardmäßig eingeschaltet und ebenfalls ohne Neustart angewendet. Ausgeschaltet:

- Die [Seiten unter Observability](observability/) sind für alle verschwunden, auch für Admins, und ihre Adressen werden nicht gefunden.
- Das [Audit-Protokoll](observability/audit-log.html) und das [Serverprotokoll](production/logs.html) bleiben für alle, die sie lesen dürfen, und der Link in der Kopfzeile heißt **Protokolle**.
- Zum Verlauf, den diese Seiten führen, kommt nichts hinzu. Was vorher aufbewahrt wurde, wird nach 90 Tagen entfernt.
- Die API antwortet weiterhin allen mit der Rollenoption.

**Eigene** enthält Ihre eigenen Links, etwa ein Wiki, ein Runbook oder ein Supportportal. **Link hinzufügen** fügt eine Zeile mit diesen Feldern hinzu:

| Feld | Bedeutung |
|---|---|
| **Symbol** | Das Symbol vor der Bezeichnung, aus einer Liste gewählt |
| **Bezeichnung** | Der Text des Links, höchstens 30 Zeichen |
| **Adresse** | Eine Website (`https://…`) oder eine Seite der App (`/forms/all`) |
| **Neuer Tab** | Öffnet den Link in einem neuen Browser-Tab |

Die Schaltflächen einer Zeile verschieben sie: **→** legt den Link in den Link darüber, der sich dann in der Kopfzeile als Menü öffnet, **←** nimmt ihn wieder heraus in die Kopfzeile, und die Pfeile nach oben und unten verschieben ihn (ein Menü samt den Links darin). Ein Menü braucht keine eigene Adresse.

Die Kopfzeile enthält nach den integrierten Links höchstens 5 Ihrer Links und höchstens 10 in jedem Menü.

---

## Labels

Labels neben dem Logo zeigen, welche Instanz das ist, etwa PRODUCTION oder EU.

### Die Liste der Labels

Ab 7.3.0 enthält **Einstellungen > Erscheinungsbild > Labels** mehrere Labels neben dem Logo der Kopfzeile, etwa PRODUCTION und EU:

| Spalte | Bedeutung |
|---|---|
| **Aktiviert** | Ob das Label neben dem Logo und auf der Anmeldeseite erscheint |
| **Label** | Sein Text, so dargestellt wie die farbige Plakette in der Kopfzeile |

Die Zeilen stehen in der Reihenfolge der Kopfzeile. Ein Klick auf eine Zeile oder **Bearbeiten** im Menü der Zeile öffnet die Seite des Labels; das Menü der Zeile enthält außerdem **Aktivieren** oder **Deaktivieren**, je nachdem, was zutrifft, **Nach oben** und **Nach unten**, um die Reihenfolge zu ändern, sowie **Löschen**.

Die Kopfzeile und die Anmeldeseite zeigen die aktivierten Labels in ihrer Reihenfolge. Ab dem vierten fasst ein graues **+N** die übrigen in seinem Tooltip zusammen, und ein Smartphone zeigt das erste Label und das **+N**. Ein gespeichertes Label erscheint sofort in jedem geöffneten Browser.

### Ein Label hinzufügen

**Label hinzufügen** öffnet einen Dialog mit den beiden Feldern des Labels, beide erforderlich:

| Feld | Bedeutung |
|---|---|
| **Label** | Der Text des Labels, etwa PRODUCTION, höchstens 40 Zeichen |
| **Farbe** | Blau, Grün, Bernstein, Orange, Rot oder Grau, als runde Farbfelder; anfangs Rot |

Eine Vorschau zeigt die Kopfzeile mit jedem aktivierten Label und dem neuen, während es eingegeben wird. Ein neues Label ist aktiviert und kommt nach den anderen. Seine Seite hat einen Tab, **Details**, mit denselben Feldern, seiner **Reihenfolge** unter den Labels (niedrigste zuerst), dem Schalter **Aktiviert** und der Vorschau, alle durch **Speichern** geschrieben.

### Das Umgebungslabel von 7.2

Bis 7.2 legte **Einstellungen > Erscheinungsbild > Umgebung** ein einziges Label neben dem Logo fest.

Mit nur einem Label zeigen PRODUCTION EU und PRODUCTION US beide PRODUCTION, wenn mehrere Instanzen nebeneinander geöffnet sind. Ab 7.3.0 macht das Upgrade dieses Label zum ersten der Liste, mit seinem Text, seiner Farbe und dem Wissen, ob es angezeigt wurde, und bis 7.13 öffnet die alte Adresse **Umgebung** die Liste.

### Labels im Config-Seed

Ab 7.3.0 deklariert der [Config-Seed](seed/) Labels in seinem Abschnitt `labels`, jedes mit seinem Text und optional seiner Farbe:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` ist eines von `blue`, `green`, `amber`, `orange`, `red` oder `grey`, und `position` ordnet sie, das niedrigste zuerst. Ein im Seed deklariertes Label ist auf seiner Seite schreibgeschützt, wie jedes [verwaltete Objekt](seed/managed-objects.html).
