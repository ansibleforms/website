---
layout: default
title: "スケジュール"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# スケジュール
{: .no_toc }

フォームを後で、または cron や rrule で実行し、すべてのスケジュールを管理する
{: .fs-6 .fw-300 }

---

その場にいなくてもフォームを実行したいすべてのユーザー向けです。スケジュールとは何か、誰が作成できるかを説明します。

---

## スケジュールとは

スケジュールは、作成時の値を使ってフォームを自動的に実行します。決まった時刻に 1 回、または繰り返し実行できます。それぞれの実行は、独自のステータスと出力を持つ通常の [ジョブ](./) です。

スケジュールは、フォームで **送信** の横の矢印から作成するか、 **ジョブ > スケジュール済み** で作成します。できることは [ロールオプション](../repositories/role-options.html) によって決まります。

| ロールオプション | 許可すること |
|---|---|
| `allowPlannedJobs` | **後で実行**: 自分用に、フォームの実行を 1 回予定します |
| `allowScheduledJobs` | 1 回限りと定期実行のすべてのスケジュールを作成、表示、変更します。管理者レベルのオプションです ( [警告](schedules/creating.html#the-form-actions) を参照) |

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [フォームをスケジュールする](schedules/creating.html) | フォーム自体から、後で実行する、または繰り返し実行する |
| [スケジュールのページ](schedules/list.html) | すべてのスケジュールの一覧と、それぞれのページ |
| [タイミングと終了](schedules/timing.html) | cron、繰り返しルール、または 1 回限りの実行と、停止するタイミング |
| [スケジュールの実行の仕組み](schedules/running.html) | キュー、実行に使われるユーザー、作成されるジョブ |
| [予定された実行](schedules/planned-runs.html) | 「後で実行」の動作: 予定したユーザーとして、フォームを 1 回実行します |
| [git と API](schedules/as-code.html) | git リポジトリに保存するスケジュールと、API でのフィールド |
