---
layout: default
title: "Ein Formular starten"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Ein Formular starten
{: .no_toc }

Ein Formular finden, ausfüllen und seinen Job jetzt oder später starten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für alle, die Formulare verwenden: von der Formularseite bis zum laufenden Job.

---

## Das Formular finden

**Formulare** in der Kopfzeile zeigt jedes Formular, das Sie ausführen dürfen. Was Sie sehen, hängt von Ihren [Rollen](profile/permissions.html) ab, daher sieht ein Kollege vielleicht andere Formulare.

![Die Formularseite](assets/screenshots/dashboard.jpg)

- **Kategorien**: Das Menü links gruppiert die Formulare; **Alle Formulare** zeigt sie alle.
- **Suchen**: Das Feld über den Formularen filtert sie nach Namen.
- **Favoriten**: Ab 7.11.0 fügt der Stern an einem Formular oder **Favorit** auf seiner Seite es Ihren Favoriten hinzu, und **Favoriten** zeigt dann nur diese. Sie begleiten Sie in jeden Browser.
- **Kacheln** oder **Liste**: wechselt die Darstellung der Formulare.

Wenn Sie ein erwartetes Formular nicht sehen, liegt es meist an den Rollen: siehe [Ein Formular fehlt im Dashboard](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Das Formular ausfüllen

Öffnen Sie das Formular und füllen Sie seine Felder aus. Ein Feld kann von einem anderen abhängen: Eine Liste kann sich selbst füllen, nachdem Sie darüber einen Wert gewählt haben, und ein Feld kann unterwegs erscheinen oder verschwinden.

![Ein Formular](assets/screenshots/form.jpg)

- **Pflichtfelder** müssen einen Wert haben, und ein Wert, der eine Regel verletzt, wird mit dem Grund markiert.
- **Seiten**: Ein [Wizard](forms/wizard.html) fragt seine Felder Schritt für Schritt ab.
- **Suchen** über den Feldern hebt die Felder hervor, deren Name den eingegebenen Text enthält; **Enter** springt zum nächsten.
- **Aus Speicher laden** über den Feldern, wenn Ihre Rolle es hat, füllt das Formular mit Werten, die Sie zuvor [gespeichert](jobs/stored-jobs.html) haben.
- **Verlauf** zeigt, wie lange das Formular meist dauert, wie oft es gelingt und seine letzten Ausführungen, ab 7.14.0 (siehe [Verlauf des Formulars](jobs/actions.html#form-history)).
- **Extra-Variablen**, wenn Ihre Rolle es hat, zeigt vorab, was der Job erhalten wird.
- **Ein Link mit Werten**: `/form/<name>?field=value` öffnet das Formular mit diesem Feld ausgefüllt, anstelle seines Standardwerts. Verbinden Sie mehrere mit `&`, und wiederholen Sie ein Feld, das mehrere Werte annimmt: `?env=dev&env=test`.
- **Der Warnungsbereich**: Ein oranges Dreieck über den Feldern zeigt, dass das Formular ein Problem hat, etwa eine fehlschlagende Abfrage oder einen Verweis auf ein unbekanntes Feld; klicken Sie darauf, um die Warnungen zu lesen.
- **Die Debug-Buttons**, mit der [Rollenoption](repositories/role-options.html) `showDebugButtons`: Die Lupe über den Feldern zeigt die ausgeblendeten Felder, die neben einem Feld seinen Ausdruck und das Auge seinen Rohwert.

---

## Das Formular starten

**Senden** startet den Job. Der Pfeil daneben enthält die anderen Möglichkeiten, jede nur, wenn Ihre Rolle sie erlaubt:

| Auswahl | Was passiert |
|---|---|
| **Senden** | Der Job startet jetzt |
| **Später ausführen (einmalig)** | Der Job läuft einmal, zu dem Datum und der Uhrzeit, die Sie wählen |
| **Planen (wiederkehrend)** | Das Formular läuft immer wieder, nach einem Zeitplan |
| **Speichern** | Nichts läuft: Die Werte werden aufbewahrt, um sie später wieder zu laden |

Die zweite und dritte sind unter [Zeitpläne](jobs/schedules.html) beschrieben, die letzte unter [Gespeicherte Jobs](jobs/stored-jobs.html).

---

## Nach dem Start

Die Ausgabe des Jobs erscheint unter dem Formular und folgt dem Job, bis er endet. Sie können die Seite verlassen: Der Job läuft weiter, und Sie finden ihn unter **Jobs** wieder.

- **Er wartet auf eine Genehmigung**: Jemand muss erst zustimmen, siehe [Genehmigungen](profile/approvals.html).
- **Er läuft**: Verfolgen Sie seine Ausgabe oder stoppen Sie ihn mit **Abbrechen**, siehe [Einen Job verfolgen](jobs/following.html).
- **Er ist beendet**: **Ausgabe schließen** kehrt zum Formular mit seinen Werten zurück. Ab 7.10.0 hat der Pfeil neben dem Status ein Menü, um diese Werte zu planen, später auszuführen oder zu speichern.
- **Er ist fehlgeschlagen**: Lesen Sie die Ausgabe und [starten Sie ihn dann neu](jobs/actions.html#relaunch-a-job), wenn Ihre Rolle es erlaubt.

Was der Server bei einem Start prüft und auf welchen anderen Wegen sich ein Job starten lässt, ist unter [Einen Job starten](jobs/actions.html#launch-a-job) beschrieben.
