---
layout: default
title: "保存済みジョブ"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /schedules/stored-jobs.html
translated_from: 1248471eb46b5348a8f63682528fb9870ae9b98c
---

# 保存済みジョブ
{: .no_toc }

フォームのデータを保存して後で再び読み込む
{: .fs-6 .fw-300 }

---

同じフォームに何度も入力するすべてのユーザー向けです。保存済みジョブとは何か、何ではないかを説明します。

---

## 保存済みジョブとは

保存済みジョブとは、後でフォームに入力するために、名前を付けて保存したフォームの値です。ジョブではないので、読み込んでフォームを送信するまで何も実行されません。決まった時刻にフォームを実行するには、代わりに [スケジュール](schedules.html) を作成します。

保存するには、ロールオプション `allowStoredJobs` が必要です ( [ロールオプション](../repositories/role-options.html) を参照)。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [保存と読み込み](stored-jobs/storing.html) | フォームの値を保存し、もう一度フォームに入力する |
| [保存済みジョブのページ](stored-jobs/managing.html) | 保存済みジョブを検索、変更、開く、削除する |
| [最終使用と実行履歴](stored-jobs/runs.html) | 保存済みジョブが最後に使われた日時と、そこから起動されたジョブ |
| [削除されるタイミング](stored-jobs/removal.html) | 指定日、未使用の日数の経過後、または削除しない |
