---
layout: default
title: "サーバーログ"
nav_order: 7
translated_from: 476f998ba40b882d52e030a48d17f11b0140f871
---

# サーバーログ
{: .no_toc }

ログファイル、syslog、ジョブと監査エントリの保持期間
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ログファイル

AnsibleForms は、日ごとにローテーションする二つのログを [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) （ `%PERSISTENT_FOLDER%/logs` ）に書き込み、古い日のものを圧縮して [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) の間保持します（既定は 7.6.0 から 90 、それ以前は 30 。 `0` ですべてのファイルを保持します。設定ページでの変更はすぐに反映されます）。

* `ansibleforms.<date>.log` ： [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) 以上のすべて
* `ansibleforms.errors.<date>.log` ：エラーのみ

`docker logs` や `kubectl logs` で読むコンソールには、独自のレベル [`LOG_CONSOLE_LEVEL`](../customization/logging.html#env_LOG_CONSOLE_LEVEL) があります。どちらも既定は `notice` で、本番環境にはこれが適切です。 `info` や `debug` はトラブルシューティング中にだけ使い、 [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) はオフのままにしてください。レベルは設定ページで再起動なしで変更できます。

**サーバーログ** ページ（ **可観測性 > ログ** の下）では、ロールオプション `showLogs` を持つユーザーにログが表示されます。7.7.0 からは、そこで日を選び、その日のログ全体を **ダウンロード** できます。ページ自体には最後の [`LOG_VIEW_LINES`](../customization/logging.html#env_LOG_VIEW_LINES) 行（既定は 1000）が表示されます。

---

## JSON 行

Loki、ELK、Splunk などのログコレクター向けには、 [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) を `json` に設定します。すると、コンソールでもファイルでも、各行が `<time> <level>: <message>` ではなく一つの JSON オブジェクトになります。

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| フィールド | 内容 |
|-------|---------|
| `time` | 時刻。ISO 8601 の UTC |
| `level` | ログレベル |
| `message` | メッセージ |
| `requestId` | リクエストの処理中に書かれた行の場合、その行が属するリクエスト |
| `traceId` | その行が属するジョブの [トレース](tracing.html) 。トレースされるジョブの起動時の行に付きます（7.13.0 から） |
| `role` | プロセスのロール [`AF_ROLE`](scaling.html) 。設定されていない場合は `all` |
| `host` | プロセスが動作するマシンまたはコンテナーのホスト名 |

各リクエストには ID が付きます。リバースプロキシが送った `X-Request-Id` ヘッダー、または新しい ID です。これはレスポンスの `X-Request-Id` ヘッダーで返され、リクエストの処理中に書かれたすべての行に含まれます（テキストの行では `[req <id>]` として）。そのため、リクエストをログの中で追跡し、プロキシのログと突き合わせることができます。設定ページでの変更はすぐに反映されます。

---

## Syslog

Syslog サーバーは **設定 > 接続 > Syslog** で管理し、syslog サーバーや SIEM がログを書き込まれたとおりに受け取れるようにします。複数のサーバーを追加でき、それぞれに独自の設定があります。

| 設定 | 動作 |
|---------|--------------|
| 有効 | 有効なサーバーだけが何かを受け取るので、削除せずにサーバーを一時停止できます。行メニューの **有効にする** と **無効にする** でも切り替えられます |
| プロトコル | `udp4` （既定）、 `udp6` 、 `tcp4` 、 `tcp6` 、 `tls4` 、 `tls6` 、 `unix` 、 `unix-connect` |
| ホストとポート | 送信先のサーバー。ポートは既定で `514` 。 `unix` のプロトコルでは代わりにソケットのパスを指定します |
| 受信内容 | サーバーログ、監査エントリ、またはその両方（新しいサーバーの既定） |
| レベル | 受け取るサーバーログの最低レベル。既定は `info` 。監査エントリは常に送信されます |
| 形式 | `BSD` （RFC 3164、既定）または `RFC 5424` |
| アプリ名 | 各行に付く名前。既定は `AnsibleForms` |
| 送信元ホスト | 各行に付くホスト名。既定は `localhost` |

変更は再起動なしですべてのノードに反映され、サーバーのページにはテストメッセージを送る **テストメッセージを送信** ボタンがあります。到達できないサーバーがあってもアプリケーションが止まることはありません。エラーはコンソールに書き込まれます。

7.3.0 からは、syslog サーバーには設定の完全な権限、つまりロールオプション [`showSettings`](../repositories/role-options.html) が必要です。syslog サーバーはサーバーログと監査エントリを受け取るため、接続の設定へのアクセスだけでは足りません。

以前のバージョンの `LOG_SYSLOG_*` 変数は、バージョン 7 から非推奨です。 [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) が設定されていることを検出した最初の起動で、それらは一度だけサーバー `syslog` としてインポートされ、以前と同じくサーバーログを受け取ります。以降は無視されます。その最初の起動の後で環境から削除し、サーバーは設定ページで管理してください。

---

## 保持期間

設定を持つ二つの毎日のタスクが、データベースが際限なく大きくなるのを防ぎます。

| 変数 | 既定値 | 実行時刻 | 削除するもの |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | これより古い監査エントリ |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | これより古い終了済みのジョブとその出力 |

どちらも `0` ですべてを保持します。整理を行う毎日の処理がさらに二つあります。3:00 には 30 日より古い保存済みのリフレッシュトークン、期限切れのトークン失効情報、期限切れの API トークンが削除されます。4:00 には、有効期限を過ぎた [保存済みジョブ](../jobs/stored-jobs.html) と、 [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) の日数（7.7.0 から。既定は `0` で、削除しません）の間誰も使わなかったものが削除されます。時刻は [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) のタイムゾーンで、ワーカーがこれらを実行します。

これらは既定の時刻です。7.8.0 からは、これらの処理はそれぞれ **ジョブ > システム** の [システム処理](../jobs/system-tasks.html) で、管理者が実行タイミングを変更し、オフにし（7.9.0 から）、各実行とその結果を確認できます。

通常、最も速く大きくなるテーブルはジョブの出力です。 **ステータス** ページはそのサイズを報告し、保持期間が設定されないまま 1 GB を超えると警告します。実行中のジョブと承認待ちのジョブは削除されません。監査の要件に合ったジョブの保持期間を決め、監査証跡は少なくともそれと同じ期間保持してください。
