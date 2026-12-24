---
layout: default
title: "可観測性のページ"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# 可観測性のページ
{: .no_toc }

インスタンスの現在の状態と、そこで起きたこと
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ページ

7.13.0 から、ヘッダーの **可観測性** で、インスタンスの状態とそこで起きたことを示すページが開きます。ここでは何も設定しません。設定は引き続き **設定** で行います。各ページには [ロールオプション](../repositories/role-options.html) が必要です。

| ページ | 表示内容 | ロールオプション |
|---|---|---|
| [**概要**](summary.html) | 現在実行中のもの、今日の結果、注意が必要なこと | `showObservability` |
| [**トポロジー**](topology.html) | コントローラーノード、ランナー、ビルダーと、それぞれの接続状態 | `showObservability` |
| [**リソース**](resources.html) | サーバーが使っている CPU、メモリ、ディスク | `showObservability` |
| [**ステータス**](status.html) | インスタンスとそれが依存するシステムの状態 | `showObservability` |
| [**監査ログ**](audit-log.html) | 誰が何を変更し、それが許可されたかどうか | `showAuditLog` |
| [**サーバーログ**](../production/logs.html) | トラブルシューティング用のサーバー自身のログ | `showLogs` |

`showSettings` があれば、 **サーバーログ** 以外のすべてを開けます。 **サーバーログ** には常に `showLogs` が必要です。7.13.0 より前は、 **ステータス** 、 **監査ログ** 、 **サーバーログ** は **設定** の下にありました。

---

## ほかのツール向け

監視システム、トレースツール、SIEM は、これらのページを使わずにデータを受け取ります。

| ページ | 表示内容 |
|---|---|
| [監視](../production/monitoring.html) | ヘルスプローブと Prometheus メトリクス |
| [トレース](../production/tracing.html) | 各ジョブの OpenTelemetry トレース |
| [Syslog](../production/logs.html#syslog) | サーバーログと監査エントリ。書き込まれるたびに送信されます |
