---
layout: default
title: "ジョブのステータス"
parent: "ジョブ"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# ジョブのステータス
{: .no_toc }

ジョブが取りうるすべてのステータスと、それぞれのジョブに対してできること
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ステータスの一覧
{: #job-statuses }

AnsibleForms はジョブに次のステータスを設定します。一覧では、各ステータスが色付きのラベルで表示されます。

| ステータス | 意味 | できること |
|---|---|---|
| `running` | ジョブが実行中、または承認されたジョブや一時停止したジョブが再開した | 出力を追跡する、中止する、プレイブックやワークフローを一時停止する |
| `approve` | ジョブが、実行前、マルチステップのステップの前、またはワークフローの承認ノードで、 [承認ポイント](../forms/approval.html) に従って待機している | 承認者の 1 人であれば、承認または却下します。7.14.0 からは、ジョブを中止できるユーザーであれば、承認ノードで待機しているワークフローを中止できます |
| `paused` | ジョブが 2 つのステップの間で待機している。誰かが [一時停止](pausing.html) したか、プレイブックの実行中にランナーが再起動した | 再開する、中止する。 [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (既定では 24 時間) を超えて一時停止したままだと中止される |
| `success` | プレイブック、テンプレート、またはすべてのステップがエラーなく終了した | 出力を表示する、再起動する、削除する |
| `failed` | ジョブがエラーで終了した、または起動自体に失敗した | 出力を表示して原因を確認する、再起動する、削除する |
| `warning` | プレイブックは終了したが [対応が必要](#a-job-that-needs-attention) で、誰かがフォローアップする必要がある。または、マルチステップは終了したが、 `continue` が設定されたステップが失敗した | ジョブのページで理由を読む、フォローアップする、再起動する、削除する |
| `aborted` | ジョブが AnsibleForms から中止された、一時停止の時間が長すぎた、または AWX など実行先のランナーでキャンセルされた | 出力を表示する、再起動する、削除する |
| `rejected` | 承認者がジョブを却下した、または 7.12.0 からは承認が時間切れになった。承認を待っていたものは実行されていない | 出力を表示する、再起動する、削除する |
| `abandoned` | AnsibleForms がジョブの追跡を停止した ( [放棄されたジョブ](cleanup.html#abandoned-jobs) を参照) | 管理対象ホストを確認する、再起動する、削除する |

`running` は青、 `success` は緑で **成功** と表示され、 `failed` は赤です。 `approve` は **承認待ち** と表示され、 `paused` と同じオレンジです。そのため、人の対応を待っているジョブは停止したジョブと区別できます。 `warning` は **要対応** と表示され、 `aborted`、 `rejected` と同じく琥珀色です。 `abandoned` はグレーです。誰かが停止したのではなく、実行していたものがなくなったことを示します。

---

## 対応が必要なジョブ

7.8.0 から、設計どおりに終了したもののオペレーターに作業を残すプレイブック (別の場所での承認、手動の手順、部分的な適用など) は、壊れた自動化に見える `failed` や、残りの作業を隠してしまう `success` の代わりに、メッセージ付きの **要対応** (`warning`) としてジョブを終了できます。プレイブックは次の 2 つのいずれかの方法でそれを伝えます。

* AnsibleForms ランナーでは、プレイブックの隣に置く **ステータスファイル** `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (または `.yaml`)。ランナーはプレイブックの終了時にこれを読み取り、その後削除します
* AnsibleForms ランナーと AWX、AAP、Ascender では、キー `af_job_status` を指定した **`set_stats`**

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms は extravars でジョブ ID (`__ansibleforms__.job.id`) を渡すため、プレイブックはファイルのパスを組み立てられます。プレイブックが両方を行った場合はファイルが優先されます。

* **成功した** プレイブックだけが要対応で終了できます。失敗したジョブは `failed` のまま、中止したジョブは `aborted` のままで、ファイルの内容は関係ありません
* 有効でないファイル (メッセージがない、別のステータス、壊れた YAML) は無視されます。ジョブは成功のままで、その出力の `[WARNING]` 行に理由が示されます
* メッセージは、ジョブのページの琥珀色のボックス (詳細はその下に YAML として折りたたまれます)、一覧のステータスのツールチップ、ジョブの出力の最終行に表示されます。ジョブメニューの **過去** の下の **要対応** に、これらのジョブが一覧表示されます
* `onStatus: [warning]` を指定した [通知](../notifications/jobs.html) がこれらのジョブについて送信されます。メールとチャネルにはメッセージが含まれ、webhook では [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html) として渡されます
* マルチステップでは、対応が必要なステップは合格として扱われ、次のステップが実行されます。その後、マルチステップ自体も要対応になります。[ワークフロー](../workflows/) では、そのジョブは次のノードにとって成功として扱われます

Semaphore、Rundeck、Jenkins のジョブは要対応で終了できません。
