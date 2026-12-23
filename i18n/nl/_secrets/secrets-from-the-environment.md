---
layout: default
title: "Geheimen uit de omgeving"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Geheimen uit de omgeving
{: .no_toc }

Geef een wachtwoord of token aan de config seed of een git-repository door zonder het daar op te schrijven
{: .fs-6 .fw-300 }

---

Voor beheerders die de configuratie van AnsibleForms in een bestand bewaren: hoe een `${VARIABLE}` daarin zijn waarde krijgt, op elk platform.

---

## Hoe het werkt

De [config seed](seed/) en de bestanden van een [git-repository](repositories/config-as-code.html) noemen een geheim in plaats van het te bevatten. De waarde komt uit een omgevingsvariabele van de server:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Zo begint het bestand van een repository; in de config seed staan dezelfde items onder `credentials:` en de `items:` daarvan, zie [Voorbeeld](seed/example.html).

Een geheim vraagt dus twee stappen:

1. Schrijf `${LDAP_BIND_PASSWORD}` in het bestand, op de plaats van het wachtwoord.
2. Stel `LDAP_BIND_PASSWORD` in de omgeving van de server in, zoals de pagina's hieronder laten zien.

De variabelen worden ingesteld waar de **app** draait, op elke app-node als er meerdere zijn. Een runner heeft ze niet nodig.

---

## In deze sectie

Begin met de pagina van je platform:

| Pagina | Wat er aan bod komt |
|---|---|
| [Variabelen in een bestand](secrets-from-the-environment/variables-in-files.html) | Hoe je er een schrijft, en hoe de seed en een repository verschillen |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Een `Secret`, External Secrets, Sealed Secrets, SOPS en de Vault-injector |
| [Docker en Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, secrets van Podman en Swarm, of een script |
| [Zonder container](secrets-from-the-environment/without-a-container.html) | De native installatie, een eigen service of een shell |
| [Een geheim wijzigen](secrets-from-the-environment/changing-a-secret.html) | Een nieuwe waarde, op elk platform |
| [Problemen oplossen](secrets-from-the-environment/troubleshooting.html) | De meldingen, en controleren of een variabele is aangekomen |

---

## Zonder omgevingsvariabelen

Met een [secret store](secret-stores/) zijn de variabelen niet nodig: AnsibleForms leest het geheim uit HashiCorp Vault of CyberArk wanneer het dat nodig heeft.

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

Het bestand noemt dan waar het geheim staat, en geen variabele. Een gewijzigd geheim wordt zonder herstart gebruikt, zodra de cachetijd van de kluis voorbij is (60 seconden, tenzij gewijzigd). Alleen de aanmelding bij de kluis zelf heeft nog een variabele nodig, of wordt in de app getypt.
