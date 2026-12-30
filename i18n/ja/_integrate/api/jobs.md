---
layout: default
title: "ジョブ"
parent: "REST API"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# ジョブ
{: .no_toc }

フォームの起動、ジョブの追跡、中止、再起動、承認
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

ジョブはフォームの 1 回の実行です。フォームの名前と値を指定して起動し、その ID で追跡します。

---

## フォームを起動する

フォーム名とその値を `POST /api/v2/job` に送ります。

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

リクエストには次のプロパティを指定します。

| プロパティ | 意味 |
|---|---|
| `formName` | 起動するフォームの名前。必須です。 |
| `extravars` | ジョブの追加変数。別名として `payload` も受け付けます。 |
| `rawFormData` | ブラウザーが保持しているとおりの、フォームのフィールドの値。 [起動時の検証](../launch-validation/) はこれをチェックし、そこから extravars を組み立てます。 |
| `credentials` | ジョブに渡す認証情報。名前で指定します。 |
| `storedJobId` | 7.7.0 から。値の取得元である [保存済みジョブ](../jobs/stored-jobs.html) の ID です。その保存済みジョブの使用として数えられます。値自体は引き続きリクエストに含めます。 |
| `files` | フォームのファイルフィールドのアップロード（ [ファイルのアップロード](../launch-validation/file-uploads.html) を参照）。 |

レスポンスには新しいジョブの ID が含まれます。

```json
{ "id": 42 }
```

ジョブを詳細モードで実行するには、extravars に `"__verbose__": true` を追加します。これにはロールオプション `allowVerboseMode` が必要で、ない場合は起動が `403` を返します。

7.13.0 以降、extravars の `"__check__": true` はジョブを [チェックモード](../jobs/actions.html#check-mode) (ドライラン) で実行し、ジョブは `check_mode: 1` を持ちます。これにはロールのオプション `allowCheckMode` が必要で、ない場合は起動が `403` を返します。Rundeck と Jenkins のフォームは `400` を返し、チェックモードのない AWX や Semaphore のテンプレートでは、ジョブは実際に実行されずに失敗します。 `__check__` フィールドのあるフォームでは、そのフィールドが決めます。

`GET /api/v2/job/check-mode?form=<name>` は、フォームにチェックモードがあるかどうかを事前に返します。ある場合は `{ "available": true }`、ない場合は `{ "available": false, "reason": "runner", "name": "Jenkins" }` のように理由を返します。

7.14.0 以降、 `GET /api/v2/job/form-history?form=<name>` は、フォームのこれまでの実行の結果を返します: `{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }` 。 `usual` は通常の所要時間 (秒) で、まだ分からない間は `null` です。 `runs` と `succeeded` は直近 `days` 日間の実行を数え、 `days` が `0` の場合はすべての実行を数えます。 `last` には、表示できる直近の 5 件の実行が入ります。

---

## ファイルをアップロードする

ファイルフィールドを持つフォームでは、先にファイルをアップロードする必要があります。マルチパートのパート `file` として `POST /api/v2/job/upload` に送ります。

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

応答には保存されたアップロードの内容が記述されています。

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

これを変更せずに、起動の `files` にファイルフィールドの名前で渡します。 `"files": { "firmware": { ... } }` のようにします。サーバーはそれを自分のディスクと照合してチェックします（ [ファイルのアップロード](../launch-validation/file-uploads.html) を参照）。

---

## ジョブを追跡する

ID でジョブを読み取ります。

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

ジョブには `status` 、 `extravars` （同じオブジェクトが `payload` としても入ります）、 `subjobs` 、 `output` が含まれます。出力はジョブページの色付きの HTML です。スクリプトやログに向いたプレーンテキストにするには `?text=true` を追加します。

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

7.10.0 からは、 `?output=false` を付けると出力が省かれます。ステータスを待つだけのスクリプトに向いています。

`status` は、実行中は `running` 、承認待ちの間は `approve` 、 [一時停止](#pause-and-resume) 中は `paused` です。

ジョブは次のいずれかで終了します。

| ステータス | 意味 |
|---|---|
| `success` | ジョブがエラーなしで終了しました |
| `failed` | ジョブが失敗しました |
| `warning` | プレイブックは終了しましたが、 [対応が必要です](../jobs/statuses.html#a-job-that-needs-attention) （7.8.0 から。理由は `status_message` にあります）。または、マルチステップのジョブは終了しましたが、途中で `continue` が設定されたステップが失敗しました |
| `aborted` | ジョブが中止されました |
| `rejected` | 承認が拒否されたため、それを待っていたものは実行されませんでした |
| `abandoned` | ジョブを追跡していたプロセスが停止し（再起動、コンテナーの置き換え）、ジョブが放棄されました |

放棄されたときにランナー上で実行中だったジョブは、そのランナーが最後まで実行すれば、実際の結果で終了することがあります。

7.10.0 以降、ジョブにはその一時停止の情報も含まれ、ジョブのページがそれを読み取ります。

| フィールド | 意味 |
|---|---|
| `pause_requested` | 一時停止が要求され、まだそこに達していない間は `1` 、それ以外は `0` |
| `paused_by` | 一時停止を要求したユーザー。ジョブが再開するまで保持されます |
| `paused_at` | ジョブが一時停止に達した時刻。再開すると `null` |
| `paused_seconds` | それまでの一時停止の秒数。ジョブの所要時間からは除かれます |
| `ran_before_pause` | 一時停止までに実行した秒数。 `paused_at` が `null` の間は `null` |
| `resume_refused` | `paused` のジョブのみ: 続行できない理由 (中止だけが残ります)。続行できる場合は `null` |

ジョブ一覧のレコードにも `paused_at` 、 `paused_seconds` 、 `ran_before_pause` が含まれます。

---

## ジョブを探す

`GET /api/v2/job` は、新しいジョブから順に `{ "count": ..., "records": [ ... ] }` として一覧を返します。次のクエリパラメーターで絞り込めます。

| パラメーター | 意味 |
|---|---|
| `records` | 返すジョブの最大数。既定は `1000` 、最大は `5000` です。7.13 までは `JOBS_LIST_SIZE` が既定値を決め、それがより大きい場合は最大値にもなりました。 |
| `user`, `user_type` | このユーザーのジョブだけ。 `user_type` は省略すると `local` です（それ以外は `ldap` 、 `azuread` 、 `oidc` ）。 |
| `runner` | このランナーで実行されたジョブだけ |
| `stored_job` | この ID の保存済みジョブから起動されたジョブだけ（7.7.0 から） |
| `schedule` | この ID のスケジュールが開始したジョブだけ（7.8.0 から） |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

ユーザーに見えるのは、自分のジョブと、自分が承認できる承認待ちのジョブです。管理者、または `showAllJobLogs` か `manageAllJobs` のオプションを持つロールには、すべてのジョブが見えます。レコードにはジョブの概要（ `id` 、 `form` 、 `status` 、 `start` 、 `end` 、 `user` 、 `runner` など）が含まれます。extravars と出力を見るには、ジョブ自体を読み取ってください。

7.14.0 からは、 `GET /api/v2/job/list` が、ジョブページと同じように、保持されているすべてのジョブを 1 ページずつ読み込みます。 `limit` （既定は 20、最大 500）と `offset` でページを選び、 `status` で一つのステータスに絞り、 `sort` と `dir` で並べ替えます。応答には、 `total` 、そのページの `records` 、マルチステップジョブの `steps` が含まれます。 `GET /api/v2/job/counts` は、ステータスごとのジョブを数えます。

`GET /api/v2/job/approvals` は数値を返します。ユーザーが承認でき、まだ投票していない、承認待ちのジョブの数です。7.12.0 からは、 `GET /api/v2/job/paused` も数値を返します。ユーザーが **ジョブ > 一時停止中** で見る、一時停止中のジョブの数です。

---

## ジョブの詳細

次のエンドポイントで、1 つのジョブについてさらに詳しく読み取れます。

| 呼び出し | 返すもの |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | ジョブを起動したときのフィールドの値。フォームが保持していたとおりのものです。再起動と同じ権限が必要です。自分のジョブ（管理者や `manageAllJobs` を持つロールならすべてのジョブ）であること、再起動を許可するフォームであること、ロールオプション `allowJobRelaunch` があることです。 |
| `GET /api/v2/job/{id}/events` | プレイブックのジョブの構造化されたイベント（7.3.0 以降、7.3.0 以降の AnsibleForms ランナー上のプレイブックの場合）。各プレイ、タスク、ホストの結果、まとめを、 `order` 、 `type` 、 `play` 、 `task` 、 `host` 、 `duration` 、 `time` とともに返します |
| `GET /api/v2/job/{id}/events/{order}` | それらのイベントの 1 つを、 **タスクの結果** ダイアログと同じく `result` 全体とともに返します。 `order` が整数でない場合は `400` 、そのイベントがジョブにない場合は `404` です |
| `GET /api/v2/job/{id}/node/{nodeId}` | ワークフローのジョブの 1 つのノード。 `{ "node", "job", "extravars", "artifacts" }` を返します。 `job` はノード自身のジョブの ID で、ノードが実行されなかった場合は `null` です。 |
| `GET /api/v2/job/{id}/votes` | 7.12.0 から。ジョブの承認に対する投票で、古い順です。 `user` 、 `user_type` 、 `vote` （ `approve` または `reject` ）、 `comment` 、 `created_at` 、承認の `title` と `round` （1 つの承認の投票が共有する ID）。 [委任先](../profile/approvals/delegating.html) の投票には、誰の投票として数えるかを示す `on_behalf_of` と、委任が届いたグループまたはロールである `on_behalf_via` もあります |
| `GET /api/v2/job/{id}/relaunch-options` | 7.7.0 以降、完全な再起動以外に可能な再起動: `{ "failedHosts", "fromFailedNode" }` (下記参照)。ジョブを再起動できないユーザーには `403` |

---

## その他の操作

次のエンドポイントは既存のジョブに対して操作します。

| 呼び出し | 操作 |
|---|---|
| `POST /api/v2/job/{id}/abort` | 実行中または一時停止中のジョブ、または承認ノードで待機しているワークフロージョブを中止します。7.14.0 からは、 `abortable: false` のフォームのジョブでは、管理者でない限り `403` を返します |
| `POST /api/v2/job/{id}/pause` | 実行中のプレイブックまたはワークフローのジョブを、現在のステップの後で一時停止します ( [一時停止と再開](#pause-and-resume) を参照) |
| `POST /api/v2/job/{id}/resume` | 一時停止中のジョブを再開します。まだ達していない一時停止を取り消すこともできます |
| `POST /api/v2/job/{id}/relaunch` | ジョブを、実行したとおりに、または変更を加えて再起動します（ [再起動](../launch-validation/relaunching.html) を参照） |
| `POST /api/v2/job/{id}/approve` | 承認待ちのジョブを承認します（ [承認と却下](#approve-and-reject) を参照）。自分のジョブは、その承認で `allowSelf: true` が設定されているか管理者でない限り `403` を返します |
| `POST /api/v2/job/{id}/reject` | 承認待ちのジョブを拒否します |
| `GET /api/v2/job/{id}/download` | ジョブの出力をダウンロードします |
| `DELETE /api/v2/job/{id}` | ジョブを削除します |

中止、承認、拒否、削除はメッセージを返し、再起動はさらに新しいジョブの ID も返します。

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

再起動に `?verbose=true` を追加すると、ロールオプション `allowVerboseMode` がある場合、新しいジョブを詳細モードで実行します。操作に対してジョブの状態が正しくない場合、たとえばすでに終了したジョブを中止しようとした場合は、 `409` が返されます。チェックモードで実行したジョブの再起動は、指定しなくてもドライランになります。

### 承認と却下

7.12.0 からは、どちらの呼び出しにも任意のボディを付けられます。コメントと、複数のユーザーの [委任先](../profile/approvals/delegating.html) の場合は誰のための投票かを指定します。

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

一つの承認では足りないことがあります。ジョブがまだ待機している間、応答には `"waiting": true` が含まれます。

| 承認の状態 | 応答にさらに含まれるもの |
|---|---|
| さらに承認者が必要 | `approvals` （承認した人数）と `required` （必要な人数） |
| 次の段階がある | `stage` （開始する段階の番号）と `stages` （段階の総数） |

同じ承認に対する 2 回目の投票には `409` が、現在の段階の承認者ではないユーザーには `403` が返されます。

### ジョブの一部を再起動する

7.7.0 以降、再起動の本文で、2 つのフラグのどちらか一方 (両方は不可) を使ってジョブの一部だけを要求できます。

| 本文 | 新しいジョブ |
|---|---|
| `{ "failedHostsOnly": true }` | **失敗したホストで** と同じく、ジョブが失敗したホストだけで実行します ( [失敗したホストで再起動する](../jobs/actions.html#relaunch-on-the-failed-hosts) を参照) |
| `{ "fromFailedNode": true }` | 失敗したワークフロージョブを、失敗したノードから再起動します ( [失敗したノードから再起動する](../workflows/running.html#relaunch-from-the-failed-node) を参照) |

どちらのフラグも `values` の有無にかかわらず使えます。失敗したホストでの再実行は、ホストも返します。

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

再実行する失敗したホストのないジョブや、失敗したノードから再起動できないジョブは、理由とともに `400` を返します。2 つのフラグを同時に指定した場合も `400` を返します。

ジョブがどのフラグを受け付けるかを事前に知るには、 `GET /api/v2/job/{id}/relaunch-options` が、ジョブのページが読むのと同じ形で答えます。

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

ジョブが失敗したホストでの再実行を提供しない場合 (すべてのホストで失敗した場合も含む)、 `failedHosts` は `null` です。 `fromFailedNode` は、失敗したノードからもう一度実行できる失敗したワークフロージョブで `true` になります。 `GET /api/v2/job/{id}` は、終了したジョブについて同じ答えを `relaunchOptions` として含み、ジョブを再起動できないユーザーには `null` です。

### 一時停止と再開

7.10.0 以降、本文のない 2 つの呼び出しで、ジョブを 2 つのステップの間で止め、続行させます ( [ジョブの一時停止](../jobs/pausing.html) を参照)。

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

一時停止は要求した時点で応答します。ジョブは現在のタスク (プレイブック) または実行中のノード (ワークフロー) を終えてから、 `status` が `paused` になります。それより前に送った再開は一時停止を取り消し、その応答は `withdrawn` でそれを示します。

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

どちらも、ジョブの所有者、管理者、または `manageAllJobs` を持つロールが使えます。 `showAllJobLogs` だけでは足りません。フォームの `abortable: false` が拒否するのはジョブの中止だけで、一時停止や再開は拒否しません。

拒否されると次の応答を返します。

| 応答 | 条件 |
|---|---|
| `403` | ジョブがほかのユーザーのもので、管理者でも `manageAllJobs` も持っていない |
| `404` | この ID のジョブがない |
| 一時停止での `409` | ジョブが一時停止できない、実行中でない、または一時停止か中止がすでに要求されている |
| 再開での `409` | ジョブが一時停止中でない、または続行できない。メッセージに理由が示され、中止だけが残ります |

一時停止できるのは、AnsibleForms のランナー上のプレイブックと、ほかに含まれない単独のワークフロージョブだけです。AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins のジョブ、マルチステップ、ほかのワークフローに入れ子になったワークフローは `409` を返します。代わりに中止してください。
