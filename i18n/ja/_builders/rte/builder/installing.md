---
layout: default
title: "インストールと参加"
parent: "AnsibleForms ビルダー"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# インストールと参加
{: .no_toc }

ビルダーをインストールする三つの方法と、受け入れる三つの方法
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。ビルダーをホストに置き、コントローラーに接続します。

---

## インストール

ビルダーはコントローラーとプッシュ先のレジストリに接続し、外部からビルダーに到達するものはありません。次の三つの方法でインストールします。

| 方法 | 説明のある場所 |
|---|---|
| インストーラー | [ビルダー](../../installation/installer.html#a-builder) ： `--role builder` 。Docker、Podman、Kubernetes 上、またはサーバー上に直接。BuildKit は root のサービスです |
| Helm チャート | [Kubernetes 上のビルダー](../../installation/kubernetes.html#a-builder-on-kubernetes) ：チャートのビルダーモード、 `builder.enabled` |
| 手動 | [Docker](docker.html#docker) 、 [Docker Compose](docker.html#docker-compose) 、または [Podman](docker.html#podman) |

インストーラーとチャートはビルダーに専用のトークンを与え、参加を申請させるか、参加トークンで参加させます。 [コントローラーへの参加](#joining-the-controller) を参照してください。

---

## コントローラーへの参加

コントローラーは、 [ランナー](../../runners/list.html#asking-to-join) と同じく、次の三つの方法のいずれかでビルダーを受け入れます。

| 方法 | 手順 |
|---|---|
| 先に追加する | **設定 > 接続 > ビルダー** を開いて **ビルダーを追加** をクリックし、名前と AnsibleForms の認証情報を指定します（一覧の下の **認証情報を追加** で、16 文字以上のトークンを持つものを作成できます）。その名前を `RTE_NAME` に、認証情報のトークンを `RTE_TOKEN` にしてビルダーを起動すると、すぐに接続します |
| 管理者が承認する | 名前と専用のトークンで起動したビルダーは、参加を申請して待ちます。管理者は、表示されたフィンガープリントがインストーラーの出力と同じであることを確認してから、 **ビルダー** の一覧の上の通知で承認します |
| 参加トークンを使う | `POST /api/v2/runner/jointoken` で作成した [参加トークン](../../runners/list.html#join-tokens) （ビルダー一つなら `maxUses: 1` ）を `RTE_JOIN_TOKEN` に指定すると、初回にビルダーが承認されます。その後は自分の `RTE_TOKEN` でサインインします |

7.12.0 からは、承認待ちのビルダーも、それを表示できるユーザーのヘッダーの [ベル](../../notifications/in-the-app.html#the-bell) で数えられます。ビルダーの追加、承認、削除を行えるのは管理者だけです。

承認されたビルダーは自分の `RTE_TOKEN` でサインインし、コントローラーはそれを認証情報に保存します。このトークンはビルダーの側で保管してください。
