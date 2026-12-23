---
layout: default
title: "Kubernetes"
parent: "Secrets des de l'entorn"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Un Secret, l'External Secrets Operator, Sealed Secrets, SOPS o l'injector de Vault
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: a Kubernetes les variables venen d'un `Secret`, que el pod llegeix amb `envFrom`. Les maneres de sota només difereixen en qui escriu aquest `Secret`.

---

## Dona el Secret al servidor

Amb el [chart de Helm](../installation/kubernetes.html), indica el `Secret` als teus values. Cadascuna de les seves claus passa a ser una variable del servidor:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` és un altre ajust: indica el `Secret` amb els secrets del servidor mateix, com ara `DB_PASSWORD` i `ENCRYPTION_SECRET`. Amb un manifest propi, fes servir `envFrom` al contenidor, com al [Deployment del config seed](../seed/kubernetes.html).

---

## Un Secret fet a mà

La manera més curta, per a una prova o una instal·lació petita:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

L'[External Secrets Operator](https://external-secrets.io) llegeix el teu gestor de secrets i manté el `Secret` al dia. L'`ExternalSecret` no conté cap secret, així que pot viure a git i aplicar-se amb `kubectl`, Helm, Argo CD o Flux:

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
    name: vault                    # la teva connexió amb el gestor de secrets
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets o SOPS

Amb [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) o [SOPS](https://getsops.io) el `Secret` mateix es guarda a git, xifrat, i es desxifra quan s'aplica. El servidor llegeix el `Secret` resultant de la mateixa manera.

---

## Vault Agent Injector

L'injector de HashiCorp Vault escriu un fitxer al pod en lloc d'un `Secret`, i AnsibleForms llegeix variables, no fitxers. Fes que l'agent escrigui línies `export`, i carrega-les abans que arrenqui el servidor:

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

Una contrasenya que conté una cometa simple trenca aquesta línia. L'External Secrets Operator i un [magatzem de secrets](../secret-stores/) no tenen aquesta limitació.
