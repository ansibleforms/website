---
layout: default
title: "Kubernetes"
parent: "AnsibleForms ビルダー"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

Helm チャートでビルダーをクラスターで実行する
{: .fs-6 .fw-300 }

---

AnsibleForms を Kubernetes で実行する管理者向けです。

Helm チャートのビルダーモードは、リリースごとにビルダーを一つ実行します。 [Kubernetes 上のビルダー](../../installation/kubernetes.html#a-builder-on-kubernetes) を参照してください。ユーザー名前空間のため、その Pod には Pod Security レベルが **privileged** の Namespace が必要です。それが許されない場合は、BuildKit を独立したサービス（BuildKit プロジェクトの Helm チャートまたはマニフェスト）として実行し、 `BUILDKIT_HOST=tcp://buildkitd:1234` （ `builder.buildkitHost` ）でビルダーをそこに向けます。するとビルダーに特別なオプションは不要になり、その Pod は **restricted** レベルの要求どおりに動きます。
