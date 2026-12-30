---
layout: default
title: "トレース"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# トレース
{: .no_toc }

Jaeger、Grafana Tempo などの OpenTelemetry ツールで各ジョブを追跡する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## トレースでわかること

7.13.0 から、AnsibleForms は起動した各ジョブの [OpenTelemetry](https://opentelemetry.io) トレースを 1 つ以上のコレクターに送信できます。ジョブの時間が何に使われたかがわかります。

| 部分 | 内容 |
|---|---|
| リクエスト | ジョブを起動した API リクエスト。スケジュールされたジョブのトレースはジョブから始まります |
| `approval` | ジョブが承認を待った時間 |
| `wait for runner` | ランナーが引き受けるまでの時間 |
| `run` | 実行そのもの。プレイブックのタスクを含みます |
| `paused` | ジョブが一時停止していた時間 |

マルチステップフォームのステップとワークフローのノードは、親ジョブの中に入ります。AWX、Jenkins、Semaphore、Rundeck のジョブは、そのシステムの待ち行列も含めて 1 つの実行として表示されます。

トレースはジョブの終了から数秒後に送信されます。放棄されたジョブでは 10 分後です。ジョブのページにはトレース ID が表示され、API ( `trace_id` ) と、起動時の [JSON ログ行](logs.html) ( `traceId` ) にも含まれます。

---

## コレクターを追加する

コレクターは **設定 > 接続 > トレース** で追加します。変更は再起動なしですべてのノードに適用され、ジョブのトレースは同じ ID ですべてのコレクターに送られます。

| フィールド | 意味 |
|---|---|
| コレクターの URL | OTLP/HTTP のアドレス。通常はポート `4318` で、たとえば `http://tempo:4318` です。 `/v1/traces` が追加されます |
| サービス名 | トレースが一覧に表示される名前。空の場合は `ansibleforms` |
| トレースするジョブ (%) | トレースを受け取るジョブの割合。1 から 100 |
| 認証情報 | 種類が [トレースコレクター](../credentials/types.html) の認証情報。トークンを求めるコレクターにのみ必要です |

**接続テスト** はテスト用のトレースを送信します。応答しないコレクターがジョブを遅らせることはありません。そのトレースは失われ、ログに記録されます。

---

## トークン

認証情報のトークンは `Authorization` ヘッダーで送信されます。形式は認証情報の内容で決まります。

| 認証情報 | 送信される内容 |
|---|---|
| トークン | `Authorization: Bearer <token>` |
| ユーザーとトークン | `Authorization: Basic ...` |
| `Api-Token <token>` のように独自の方式を含むトークン | `Authorization: Api-Token <token>` |
| **トークンのヘッダー** とトークン | そのヘッダーでトークンのみ |

---

## 環境変数によるコレクター

代わりに [`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) で環境にコレクターを 1 つ設定できます。ほかの `OTEL_*` 変数はそのコレクターだけに適用されます。

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

すべてのコントローラーノード、ワーカー、データベースモードのランナーに設定してください。再起動後に適用され、コレクターは **設定 > 接続 > トレース** に読み取り専用で表示されます。

---

## コードとして管理する

[config seed](../seed/) では `tracing` セクションに、 `use_for_tracing` を設定した [git リポジトリ](../repositories/config-as-code.html) では `controller_tracing:` リストに、同じフィールドでコレクターを宣言します。

```yaml
credentials:
  items:
    - name: tempo-token
      credential_type: tracing
      password: ${TEMPO_TOKEN}

tracing:
  items:
    - name: tempo
      url: https://tempo.example.com:4318
      credential: tempo-token
      service_name: ansibleforms-prod
      sample_percent: 100
```

---

## 送信される情報

トレースには、ジョブの ID、フォーム、種類、ステータス、ランナー、スケジュール、チェックモードで実行されたかどうか、ジョブを起動したリクエストのメソッド、ルート、ステータス、およびタスク名が含まれます。ユーザー、フィールドの値、認証情報、ホスト、出力が含まれることはありません。タスク名に含まれるジョブのホストと 3 文字以上の値は `***` に置き換えられます。名前が 500 文字以上の場合、または隠すべき値とホストがジョブに 5,000 個を超えてある場合は、名前全体が `***` になります。

長いプレイブックでは、最初のタスクだけが表示されます。プレイ、タスク、失敗を合わせて最初の 1,000 イベントまでです。

`traceparent` ヘッダーを付けて起動をリクエストすると、ジョブは呼び出し元のトレースの一部になります。フォームを起動するパイプラインは、自身のトレースの中にジョブを表示できます。
