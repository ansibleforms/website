---
layout: default
title: "Kubernetes"
parent: "Geheimen uit de omgeving"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Een Secret, de External Secrets Operator, Sealed Secrets, SOPS of de Vault-injector
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: op Kubernetes komen de variabelen uit een `Secret`, dat de pod met `envFrom` leest. De manieren hieronder verschillen alleen in wie dat `Secret` schrijft.

---

## Geef het Secret aan de server

Met de [Helm-chart](../installation/kubernetes.html) zet je het `Secret` in de lijst in je values. Elk van zijn sleutels wordt een variabele van de server:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` is een andere instelling: die noemt het `Secret` met de eigen geheimen van de server, zoals `DB_PASSWORD` en `ENCRYPTION_SECRET`. Met een eigen manifest gebruik je `envFrom` op de container, zoals in de [Deployment van de config seed](../seed/kubernetes.html).

---

## Een handgemaakt Secret

De kortste weg, voor een test of een kleine installatie:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

De [External Secrets Operator](https://external-secrets.io) leest je geheimenbeheerder en houdt het `Secret` actueel. De `ExternalSecret` bevat geen geheim, dus die kan in git staan en worden toegepast met `kubectl`, Helm, Argo CD of Flux:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: ansibleforms-seed-secrets
  namespace: ansibleforms
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: vault                    # je verbinding met de geheimenbeheerder
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets of SOPS

Met [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) of [SOPS](https://getsops.io) wordt het `Secret` zelf versleuteld in git bewaard, en ontsleuteld wanneer het wordt toegepast. De server leest het `Secret` dat daaruit ontstaat op dezelfde manier.

---

## Vault Agent Injector

De injector van HashiCorp Vault schrijft een bestand in de pod in plaats van een `Secret`, en AnsibleForms leest variabelen, geen bestanden. Laat de agent `export`-regels schrijven, en laad die voordat de server start:

{% raw %}
```yaml
containers:
  server:
    podAnnotations:
      vault.hashicorp.com/agent-inject: "true"
      vault.hashicorp.com/role: ansibleforms
      vault.hashicorp.com/agent-inject-secret-env: secret/data/ansibleforms/ldap
      vault.hashicorp.com/agent-inject-template-env: |
        {{- with secret "secret/data/ansibleforms/ldap" -}}
        export LDAP_BIND_PASSWORD='{{ .Data.data.password }}'
        {{- end }}
    customCommand:
      command: ["/bin/sh", "-c"]
      args:
        - ". /vault/secrets/env && exec /usr/bin/tini -- node ./index.js"
```
{% endraw %}

Een wachtwoord met een enkel aanhalingsteken erin breekt die regel. De External Secrets Operator en een [secret store](../secret-stores/) hebben die beperking niet.
