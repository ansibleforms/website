---
layout: default
title: "Kubernetes"
parent: "環境からのシークレット"
nav_order: 2
translated_from: c331ecb81d105ebf998b3ef53ec4f5017fd038fc
---

# Kubernetes
{: .no_toc }

Secret、External Secrets Operator、Sealed Secrets、SOPS、または Vault のインジェクター
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。Kubernetes では、変数は Pod が `envFrom` で読み込む `Secret` から渡されます。以下の方法の違いは、その `Secret` を誰が書き込むかだけです。

---

## Secret をサーバーに渡す

[Helm チャート](../installation/kubernetes.html) では、values に `Secret` を列挙します。そのキーがそれぞれサーバーの変数になります。

```yaml
containers:
  server:
    extraEnvFrom:
      - secretRef:
          name: ansibleforms-seed-secrets
```

`secrets.existingSecret` は別の設定です。 `DB_PASSWORD` や `ENCRYPTION_SECRET` など、サーバー自身のシークレットを持つ `Secret` を指定します。独自のマニフェストでは、 [構成シードの Deployment](../seed/kubernetes.html) と同じく、コンテナーで `envFrom` を使います。

---

## 手動で作成する Secret

テストや小規模なインストールには、最も手短な方法です。

```bash
kubectl -n ansibleforms create secret generic ansibleforms-seed-secrets \
  --from-literal=LDAP_BIND_PASSWORD='<password>' \
  --from-literal=GIT_BOT_TOKEN='<token>'
```

---

## External Secrets Operator

[External Secrets Operator](https://external-secrets.io) は、シークレット管理ツールを読み取り、 `Secret` を最新に保ちます。 `ExternalSecret` にはシークレットが含まれないので、git に置いて、 `kubectl` 、Helm、Argo CD、Flux で適用できます。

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
    name: vault                    # シークレット管理ツールへの接続
  target:
    name: ansibleforms-seed-secrets
  data:
    - secretKey: LDAP_BIND_PASSWORD
      remoteRef:
        key: ansibleforms/ldap
        property: password
```

---

## Sealed Secrets または SOPS

[Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) や [SOPS](https://getsops.io) では、 `Secret` 自体を暗号化して git に保存し、適用時に復号します。サーバーは、できあがった `Secret` を同じ方法で読み取ります。

---

## Vault Agent Injector

HashiCorp Vault のインジェクターは、 `Secret` ではなく Pod 内のファイルに書き込みますが、AnsibleForms が読み取るのはファイルではなく変数です。エージェントに `export` の行を書き込ませ、サーバーの起動前に読み込みます。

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

パスワードに単一引用符が含まれていると、その行は正しく動作しません。External Secrets Operator と [シークレットストア](../secret-stores/) にはこの制限はありません。
