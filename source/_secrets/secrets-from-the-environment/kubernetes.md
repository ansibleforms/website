---
layout: default
title: Kubernetes
parent: Secrets from the environment
nav_order: 2
---

# Kubernetes
{: .no_toc }

A Secret, the External Secrets Operator, Sealed Secrets, SOPS or the Vault injector
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: on Kubernetes the variables come from a `Secret`, which the pod reads with `envFrom`. The ways below differ only in who writes that `Secret`.

---

## Give the Secret to the server

With the [Helm chart](../installation/kubernetes.html), list the `Secret` in your values. Each of its keys becomes a variable of the server:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` is another setting: it names the `Secret` with the server's own secrets, such as `DB_PASSWORD` and `ENCRYPTION_SECRET`. With a manifest of your own, use `envFrom` on the container, as in the [Deployment of the config seed](../seed/kubernetes.html).

---

## A Secret made by hand

The shortest way, for a test or a small installation:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

The [External Secrets Operator](https://external-secrets.io) reads your secret manager and keeps the `Secret` up to date. The `ExternalSecret` holds no secret, so it can live in git and be applied with `kubectl`, Helm, Argo CD or Flux:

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
    name: vault                    # your connection to the secret manager
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets or SOPS

With [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) or [SOPS](https://getsops.io) the `Secret` itself is kept in git, encrypted, and decrypted when it is applied. The server reads the resulting `Secret` in the same way.

---

## Vault Agent Injector

The injector of HashiCorp Vault writes a file into the pod instead of a `Secret`, and AnsibleForms reads variables, not files. Have the agent write `export` lines, and load them before the server starts:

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

A password with a single quote in it breaks that line. The External Secrets Operator and a [secret store](../secret-stores/) have no such limit.
