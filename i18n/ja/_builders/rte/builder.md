---
layout: default
title: "AnsibleForms ビルダー"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# AnsibleForms ビルダー
{: .no_toc }

デザイナーの実行環境をビルドするビルダーを実行します
{: .fs-6 .fw-300 }

---

## ビルダーとは

AnsibleForms ビルダーは独立した小さな製品 [ansibleforms/builder](https://github.com/ansibleforms/builder) で、AnsibleForms の各リリースと同じバージョンでリリースされます。ランナーと同じく **設定 > 接続 > ビルダー** で追加し、自分の名前とトークンでコントローラーに接続します。誰かが実行環境をビルドすると、コントローラーはその Dockerfile を書き、オンラインのビルダーにビルドを渡します。レジストリのログイン情報と署名鍵は、そのビルダー向けに封印されます。ビルダーは BuildKit でイメージをビルドしてプッシュし、求められれば署名して、ビルドのログを **ジョブ** ページのジョブとして送り返します。

プッシュ先は、実行環境が指定するレジストリ（ [接続 > レジストリ](../registries.html) のいずれか）で、そのレジストリのアドレスと認証情報のログインを使います。レジストリの **TLS チェック** がオフの場合は、自己署名証明書のために、証明書を確認せずにプッシュと署名を行います。

ビルダーには、実行環境を持つコントローラー（AnsibleForms 7.9.0 以降）が必要です。コントローラーのデータベースもリポジトリも読まず、プレイブックも実行しません。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[インストールと参加](builder/installing.html) | ビルダーをインストールする三つの方法と、受け入れる三つの方法 |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker と Podman](builder/docker.html) | Docker、Docker Compose、Podman でビルダーを実行する |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Helm チャートでビルダーをクラスターで実行する |
| <span id="amd64-and-arm64"></span>[amd64 と arm64](builder/architectures.html) | 一つのホストから両方のアーキテクチャのイメージをビルドする |
| <span id="settings"></span>[設定](builder/settings.html) | ビルダーの環境変数と並行ビルド |
| <span id="troubleshooting"></span>[トラブルシューティング](builder/troubleshooting.html) | ビルダーのメッセージの意味と確認すること |
