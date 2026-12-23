---
layout: default
title: "Fehlerbehebung"
parent: "Secrets aus der Umgebung"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Fehlerbehebung
{: .no_toc }

Eine Variable, die fehlt, abgelehnt wird oder nicht das ist, was Sie erwarten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Die Meldungen des Seeds stehen im Serverprotokoll, die eines Repositorys in der Ausgabe seines Pulls.

---

## Die Meldungen

Die Meldung nennt die Variable oder das Feld:

| Meldung | Was zu tun ist |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | Im Seed: Setzen Sie die Variable dort, wo die App läuft, und starten Sie die App erneut. Ein leerer Wert gilt als gesetzt |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | Dasselbe für einen Eintrag eines Repositorys: setzen, neu starten und erneut pullen |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Ersetzen Sie das Geheimnis im Klartext durch eine Variable, und ändern Sie dieses Geheimnis, da Git seinen Verlauf behält |
| `it references DB_PASSWORD, the server's own` | Verwenden Sie eine Variable mit einem anderen Namen: Ein Repository liest nie die eigenen des Servers |

---

## Ist die Variable da?

Diese Befehle sagen, ob eine Variable den Server erreicht hat, ohne ihren Wert zu zeigen:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## Der Wert ist gesetzt, aber die Anmeldung schlägt fehl

Der angekommene Wert ist wahrscheinlich nicht der, den Sie eingegeben haben:

| Wo er gesetzt ist | Was Sie prüfen |
|---|---|
| Eine `env_file` von Compose | Ein `$` im Wert wird ersetzt: Setzen Sie den Wert in einfache Anführungszeichen |
| Eine Datei für `docker run --env-file` | Anführungszeichen werden Teil des Werts: Lassen Sie sie weg |
| Ein Kubernetes-`Secret`, aus einer Datei oder mit `base64` erstellt | Ein Zeilenumbruch am Ende ist Teil des Werts: Verwenden Sie `--from-literal` oder `printf '%s'` statt `echo` |
| Überall, nach einer Änderung | Der Server hat noch den alten Wert: [Starten Sie ihn neu](changing-a-secret.html#restarting-the-server) |
