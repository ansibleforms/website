---
layout: default
title: "Variablen in einer Datei"
parent: "Secrets aus der Umgebung"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variablen in einer Datei
{: .no_toc }

Eine Variable anstelle eines Secrets schreiben, im Config-Seed oder in Git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was `${VARIABLE}` in einer Datei bewirkt und wo sich die Regeln des Seeds und eines Repositorys unterscheiden.

---

## Eine Variable schreiben

Eine Variable wird als `${NAME}` geschrieben, mit Buchstaben, Ziffern und `_` im Namen:

| Sie schreiben | Was passiert |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | Der Wert der Variable ist das Passwort |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Keine Variable: Es gibt keine Standardwerte |
| `password: $LDAP_BIND_PASSWORD` | Keine Variable: Die geschweiften Klammern sind nötig |

Wählen Sie Namen, die sagen, wofür das Secret ist, und die keine [Einstellung des Servers](../customization/) sind.

---

## Der Seed und ein Repository

Der [Config-Seed](../seed/) und die Dateien eines [Git-Repositorys](../repositories/config-as-code.html) lesen die Variablen nach leicht unterschiedlichen Regeln:

|  | Config-Seed | Git-Repository |
|---|---|---|
| Wo `${VARIABLE}` ersetzt wird | In jedem Textwert | Nur in den Feldern für Secrets, etwa `password`, `client_key` oder `api_key`; anderswo bleibt es, wie es geschrieben ist |
| Ein im Klartext geschriebenes Geheimnis | Akzeptiert, achten Sie also darauf, eine Variable zu verwenden | Abgelehnt und in der Ausgabe des Pulls genannt |
| Eine Variable, die nicht gesetzt ist | Der Server verweigert den Start und nennt sie | Der Eintrag wird abgelehnt und in der Ausgabe des Pulls genannt |
| Die eigenen Variablen des Servers (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Lassen sich lesen | Abgelehnt, sodass eine Datei in Git sie nie lesen kann |

Ein Repository ist strenger, weil mehr Personen darin pushen dürfen, als den Server ändern dürfen.

---

## Das Secret in der App ändern

Gibt ein Eintrag in Git ein Secret als Variable an, lehnt die App einen neuen Wert ab, der auf der Seite dieses Objekts eingegeben wird, da der nächste Pull ihn rückgängig machen würde. [Ändern Sie die Variable](changing-a-secret.html) oder den Eintrag in Git.

Ein Secret, das in einem Eintrag in Git weggelassen ist, behält den in der App eingegebenen Wert.
