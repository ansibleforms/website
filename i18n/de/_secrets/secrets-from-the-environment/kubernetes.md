---
layout: default
title: "Kubernetes"
parent: "Secrets aus der Umgebung"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Ein Secret, der External Secrets Operator, Sealed Secrets, SOPS oder der Vault-Injector
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Auf Kubernetes kommen die Variablen aus einem `Secret`, das der Pod mit `envFrom` liest. Die folgenden Wege unterscheiden sich nur darin, wer dieses `Secret` schreibt.

---

## Dem Server das Secret geben

Mit dem [Helm-Chart](../installation/kubernetes.html) führen Sie das `Secret` in Ihren Values auf. Jeder seiner Schlüssel wird zu einer Variable des Servers:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` ist eine andere Einstellung: Sie nennt das `Secret` mit den eigenen Secrets des Servers, etwa `DB_PASSWORD` und `ENCRYPTION_SECRET`. Mit einem eigenen Manifest verwenden Sie `envFrom` am Container, wie im [Deployment des Config-Seeds](../seed/kubernetes.html).

---

## Ein von Hand angelegtes Secret

Der kürzeste Weg, für einen Test oder eine kleine Installation:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

Der [External Secrets Operator](https://external-secrets.io) liest Ihren Secret-Manager und hält das `Secret` aktuell. Das `ExternalSecret` enthält kein Secret, daher kann es in Git liegen und mit `kubectl`, Helm, Argo CD oder Flux angewendet werden:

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
    name: vault                    # Ihre Verbindung zum Secret-Manager
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets oder SOPS

Mit [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) oder [SOPS](https://getsops.io) wird das `Secret` selbst verschlüsselt in Git aufbewahrt und beim Anwenden entschlüsselt. Der Server liest das resultierende `Secret` auf dieselbe Weise.

---

## Vault Agent Injector

Der Injector von HashiCorp Vault schreibt statt eines `Secret` eine Datei in den Pod, und AnsibleForms liest Variablen, keine Dateien. Lassen Sie den Agent `export`-Zeilen schreiben und laden Sie diese, bevor der Server startet:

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

Ein Passwort, das ein einfaches Anführungszeichen enthält, zerstört diese Zeile. Der External Secrets Operator und ein [Secret Store](../secret-stores/) haben diese Einschränkung nicht.
