---
layout: default
title: "Kubernetes"
parent: "来自环境的密钥"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Secret、External Secrets Operator、Sealed Secrets、SOPS 或 Vault 注入器
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：在 Kubernetes 上，变量来自一个 `Secret`，pod 通过 `envFrom` 读取它。下面几种方式的区别只在于由谁写入该 `Secret`。

---

## 将 Secret 提供给服务器

使用 [Helm chart](../installation/kubernetes.html) 时，在您的 values 中列出该 `Secret`。它的每个键都会成为服务器的一个变量：

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` 是另一项设置：它指定包含服务器自身密钥的 `Secret`，例如 `DB_PASSWORD` 和 `ENCRYPTION_SECRET`。使用您自己的 manifest 时，请在容器上使用 `envFrom`，如 [配置种子的 Deployment](../seed/kubernetes.html) 所示。

---

## 手动创建的 Secret

最简短的方式，适用于测试或小型安装：

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

[External Secrets Operator](https://external-secrets.io) 读取您的密钥管理器，并使 `Secret` 保持最新。`ExternalSecret` 不包含任何密钥，因此可以保存在 git 中，并用 `kubectl`、Helm、Argo CD 或 Flux 应用：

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
    name: vault                    # 您与密钥管理器的连接
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets 或 SOPS

使用 [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) 或 [SOPS](https://getsops.io) 时，`Secret` 本身以加密形式保存在 git 中，应用时才解密。服务器以同样的方式读取得到的 `Secret`。

---

## Vault Agent Injector

HashiCorp Vault 的注入器会把一个文件写入 pod，而不是写入 `Secret`，而 AnsibleForms 读取的是变量，不是文件。请让 agent 写入 `export` 行，并在服务器启动前加载它们：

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

包含单引号的密码会破坏该行。External Secrets Operator 和 [密钥库](../secret-stores/) 没有这样的限制。
