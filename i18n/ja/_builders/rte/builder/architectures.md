---
layout: default
title: "amd64 と arm64"
parent: "AnsibleForms ビルダー"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 と arm64
{: .no_toc }

一つのホストから両方のアーキテクチャのイメージをビルドする
{: .fs-6 .fw-300 }

---

ジョブを amd64、arm64、またはその両方で実行する管理者向けです。

実行環境の `arch` は、ビルドの対象を示します。 `all` （既定）は amd64 と arm64 の両方に対応するイメージを一つ作ります。ビルダーはホスト自身のアーキテクチャをネイティブにビルドし、もう一方は QEMU でエミュレートします。ホストに一度登録しておく必要があります。

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

ホストの再起動後に再度実行するか、ホストとともに起動するようにしてください。そのアーキテクチャ用の wheel がないパッケージを pip がコンパイルする場合、エミュレートしたビルドは数倍遅くなることがよくあります。QEMU がない場合、それを必要とするビルドはその旨を伝えて停止します。実行環境の `arch` をホスト自身のものにするか、QEMU を登録してください。Kubernetes では、ビルダーが動くノードに登録します。 [ネイティブのビルダー](../../installation/installer.html#a-native-builder) にはどれも不要です。その BuildKit が専用の QEMU エミュレーターを備えています。
