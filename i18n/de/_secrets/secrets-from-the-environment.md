---
layout: default
title: "Secrets aus der Umgebung"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Secrets aus der Umgebung
{: .no_toc }

Ein Passwort oder ein Token in den Config-Seed oder ein Git-Repository bringen, ohne es dort hineinzuschreiben
{: .fs-6 .fw-300 }

---

Für Administratoren, die die Konfiguration von AnsibleForms in einer Datei aufbewahren: wie eine `${VARIABLE}` darin auf jeder Plattform ihren Wert erhält.

---

## Funktionsweise

Der [Config-Seed](seed/) und die Dateien eines [Git-Repositorys](repositories/config-as-code.html) nennen ein Secret, statt es zu enthalten. Der Wert kommt aus einer Umgebungsvariable des Servers:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

So beginnt die Datei eines Repositorys; im Config-Seed stehen dieselben Einträge unter `credentials:` und dessen `items:`, siehe [Beispiel](seed/example.html).

Ein Secret braucht also zwei Schritte:

1. Schreiben Sie `${LDAP_BIND_PASSWORD}` in die Datei, anstelle des Passworts.
2. Setzen Sie `LDAP_BIND_PASSWORD` in der Umgebung des Servers, wie die Seiten unten zeigen.

Die Variablen werden dort gesetzt, wo die **App** läuft, bei mehreren App-Knoten auf jedem. Ein Runner braucht sie nicht.

---

## In diesem Abschnitt

Beginnen Sie mit der Seite Ihrer Plattform:

| Seite | Inhalt |
|---|---|
| [Variablen in einer Datei](secrets-from-the-environment/variables-in-files.html) | Wie man eine schreibt und wie sich Seed und Repository unterscheiden |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Ein `Secret`, External Secrets, Sealed Secrets, SOPS und der Vault-Injector |
| [Docker und Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, Secrets von Podman und Swarm oder ein Skript |
| [Ohne Container](secrets-from-the-environment/without-a-container.html) | Die native Installation, ein eigener Dienst oder eine Shell |
| [Ein Secret ändern](secrets-from-the-environment/changing-a-secret.html) | Ein neuer Wert, auf jeder Plattform |
| [Fehlerbehebung](secrets-from-the-environment/troubleshooting.html) | Die Meldungen und wie Sie prüfen, ob eine Variable angekommen ist |

---

## Ohne Umgebungsvariablen

Ein [Secret Store](secret-stores/) erspart die Variablen: AnsibleForms liest das Secret aus HashiCorp Vault oder CyberArk, wenn es gebraucht wird.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

Die Datei nennt dann, wo das Secret liegt, und keine Variable. Ein geändertes Secret wird ohne Neustart verwendet, sobald die Cache-Zeit des Stores abgelaufen ist (60 Sekunden, sofern nicht geändert). Nur die Anmeldung des Stores selbst braucht noch eine Variable oder wird in der App eingegeben.
