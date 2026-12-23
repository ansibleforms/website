---
layout: default
title: "Der Signaturschlüssel"
parent: "Sitzungen und Tokens"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# Der Signaturschlüssel
{: .no_toc }

Der Schlüssel hinter jedem Token, auf einem Knoten oder mehreren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: `ACCESS_TOKEN_SECRET` signiert jede Sitzung und jedes API-Token, daher kann jeder, der es hat, eigene erstellen.

---

## Den Schlüssel setzen

Setzen Sie [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) auf einen langen zufälligen Text, bevor die Instanz verwendet wird:

```bash
openssl rand -hex 32
```

Es wird nur in der Umgebung gesetzt: Die Einstellungsseiten zeigen und ändern es nie, und Backups lassen es aus. Bewahren Sie eine Kopie in Ihrem Secret-Manager auf, neben dem [Verschlüsselungsschlüssel](../security/secrets.html).

---

## Wenn er nicht gesetzt ist

AnsibleForms erzeugt dann bei jedem Start einen zufälligen Schlüssel und protokolliert eine Warnung `[SECURITY]`:

- Jeder Neustart meldet alle ab.
- Jedes API-Token funktioniert nach dem Neustart nicht mehr, auch die, die nie ablaufen.
- Ein Knoten mit `AF_ROLE=controller` verweigert den Start.

---

## Mehrere Knoten

Jeder Controller-Knoten braucht dasselbe `ACCESS_TOKEN_SECRET`, damit ein von einem ausgegebenes Token von den anderen akzeptiert wird. Die Liste der beendeten Token liegt in der Datenbank: Eine Abmeldung oder ein Widerruf auf einem Knoten gilt auf allen. Siehe [Skalierung](../production/scaling.html).

---

## Den Schlüssel ändern

1. Setzen Sie den neuen Wert auf jedem App-Knoten.
2. Starten Sie sie neu.
3. Die Benutzer melden sich erneut an, und die Besitzer von API-Token erstellen neue.

Die in der Datenbank gespeicherten Passwörter und Anmeldedaten bleiben davon unberührt: `ENCRYPTION_SECRET` schützt diese.
