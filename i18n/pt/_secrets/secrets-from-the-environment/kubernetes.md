---
layout: default
title: "Kubernetes"
parent: "Segredos do ambiente"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Um Secret, o External Secrets Operator, Sealed Secrets, SOPS ou o Vault injector
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: em Kubernetes as variáveis vêm de um `Secret`, que o pod lê com `envFrom`. As formas abaixo só diferem em quem escreve esse `Secret`.

---

## Dar o Secret ao servidor

Com o [Helm chart](../installation/kubernetes.html), liste o `Secret` nos seus values. Cada uma das suas chaves torna-se uma variável do servidor:

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` é outra definição: indica o `Secret` com os segredos do próprio servidor, como `DB_PASSWORD` e `ENCRYPTION_SECRET`. Com um manifesto seu, use `envFrom` no contentor, como no [Deployment do config seed](../seed/kubernetes.html).

---

## Um Secret feito à mão

A forma mais curta, para um teste ou uma instalação pequena:

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

O [External Secrets Operator](https://external-secrets.io) lê o seu gestor de segredos e mantém o `Secret` atualizado. O `ExternalSecret` não contém nenhum segredo, por isso pode viver em git e ser aplicado com `kubectl`, Helm, Argo CD ou Flux:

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
    name: vault                    # a sua ligação ao gestor de segredos
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets ou SOPS

Com [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) ou [SOPS](https://getsops.io), o próprio `Secret` é guardado em git, cifrado, e decifrado quando é aplicado. O servidor lê o `Secret` resultante da mesma forma.

---

## Vault Agent Injector

O injector do HashiCorp Vault escreve um ficheiro no pod em vez de um `Secret`, e o AnsibleForms lê variáveis, não ficheiros. Faça com que o agente escreva linhas `export`, e carregue-as antes de o servidor arrancar:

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

Uma palavra-passe que contenha uma plica parte essa linha. O External Secrets Operator e um [cofre de segredos](../secret-stores/) não têm esse limite.
