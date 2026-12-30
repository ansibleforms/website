---
layout: default
title: "監視"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# 監視
{: .no_toc }

ロードバランサーや Kubernetes 向けのヘルスプローブと Prometheus メトリクス
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ヘルスプローブ

二つのエンドポイントが、ロードバランサー、コンテナーのヘルスチェック、Kubernetes に、プロセスがトラフィックを受け付けられるかどうかを伝えます。どちらもログインは不要で、構成に関する情報は何も返しません。

| エンドポイント | 応答 | 用途 |
|----------|---------|------------|
| `/api/v2/live` | プロセスが動作している限り `{"status":"live"}` とともに `200` | Liveness プローブ。応答しなくなったらプロセスを再起動します |
| `/api/v2/ready` | `{"status":"ready"}` とともに `200` 、または `{"status":"not ready","reason":"..."}` とともに `503` | Readiness プローブ。準備ができたプロセスにだけトラフィックを送ります |

次のすべてが成り立つとき、プロセスは準備ができています。

* シャットダウン中でない（ `stopping` ）
* データベースが応答する（ `database unreachable` ）
* スキーマが存在し（ `schema not provisioned` ）、このバージョンのすべてのテーブル、列、インデックスがそろっている（ `schema not upgraded` ）。この最後のチェックは 30 秒間キャッシュされるので、数秒ごとのプローブでも負荷はわずかです

[`BASE_URL`](../customization/server.html#env_BASE_URL) の下では、パスはその値で始まります。たとえば `/ansibleforms/api/v2/ready` です。 [AnsibleForms ランナー](../rte/runner/) は、Node ランナーも含め、同じプローブに `/live` と `/ready` で応答しますが、スキーマがそろっているかのチェックはありません。シャットダウン時にジョブを処理し終えるまでの間は準備ができていない状態になるので、新しいジョブは送られません。アウトバウンドのランナーも、コントローラーへのソケットが開くまでは準備ができていません（ `not connected to the controller` ）。 `AF_ROLE=worker` で起動したプロセスには Web インターフェースがなく、コンテナーのヘルスチェック用に `/api/v2/version` と `/health` にだけ応答します。ロールについては [スケーリング](scaling.html) を参照してください。

---

## Prometheus メトリクス

Prometheus メトリクスを提供するには、 [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) に長いランダムな文字列を設定します。Web アプリケーションを提供するプロセスは `/api/v2/metrics` で、 [Node ランナー](../rte/run.html) は `/metrics` で応答します。AnsibleForms ランナーはメトリクスを提供しません。

```yaml
scrape_configs:
  - job_name: ansibleforms
    metrics_path: /api/v2/metrics
    authorization:
      type: Bearer
      credentials: <METRICS_TOKEN>
    static_configs:
      - targets: ['forms01.example.com:8000']
```

`METRICS_TOKEN` がない場合、エンドポイントは存在しないかのように `404` を返し、正しい `Authorization: Bearer <token>` ヘッダーのないリクエストには `401` が返ります。各プロセスは自分の値を報告するので、それぞれをスクレイプしてください。

| メトリクス | 測定するもの |
|--------|------------------|
| `af_process_*` 、 `af_nodejs_*` | プロセス。CPU、メモリ、イベントループの遅延、ガベージコレクション |
| `af_http_requests_total{route,method,status}` | 処理したリクエスト |
| `af_http_request_duration_seconds{route}` | それらにかかった時間 |
| `af_jobs{status}` | 現在実行中（ `running` ）または承認待ち（ `approve` ）のジョブ |
| `af_jobs_ended_24h{status}` | 過去 24 時間に終了したジョブ。ステータス別 |
| `af_nodes{role,alive}` | データベースに登録されたプロセス。ロール別、稼働中かどうか |
| `af_login_failures_total` 、 `af_login_lockouts_total` | 失敗したサインインとアカウントのロックアウト |
| `af_rte_running_jobs` 、 `af_rte_max_jobs` | Node ランナーの場合：現在実行中のプレイブックと、同時に実行できる数 |
| `af_rte_socket_connected` | ソケットモードの Node ランナーの場合：ソケットが開いている間は `1` 、開いていないときは `0` |

ジョブとノードの値は、スクレイプのたびにデータベースから読み込まれます。データベースが応答しない場合はそれらが省かれ、ほかのメトリクスでスクレイプは成功します。
