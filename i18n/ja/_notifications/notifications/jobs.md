---
layout: default
title: "ジョブ通知"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# ジョブ通知
{: .no_toc }

ジョブの終了時や何かが起きたときのメールやチャットメッセージ
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

フォームは、そのジョブの進み具合を人に知らせることができます。例えば夜間パッチのフォームは、すべて順調なときは何も送らず、実行が失敗したらすぐに運用チームの Teams チャネルに投稿し、メールも送れます。すべてはフォームの `notifications` で設定するので、誰がいつ知るかは各フォームが自分で決めます。

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## 誰が知るか

`recipients` はメールアドレスで、それぞれにメールが届きます。 `channels` は、管理者が **接続 > 通知** で追加した [通知チャネル](../notification-channels.html) の名前です。Slack、Microsoft Teams、Telegram、Webhook のいずれかで、それぞれにフォーム、ジョブ、起きたことを伝える短いメッセージが、ジョブへのリンク付きで届きます。フォームには 2 つのうちどちらか、または両方が必要です。

メールチャネルを `channels` で指定することもできます。その場合、 `recipients` へのメールは既定のサーバーではなくそのサーバーを通ります。特定のリレーからメールを出す必要があるフォームに向いています。 `recipients` がなければ、メールチャネルは何も送りません。

終了したジョブのメールにはジョブの出力が含まれます。チャットのチャネルと Webhook に届くのは短いメッセージだけです。

---

## 送信のタイミング

いつ送るかは 2 つのリストで決めます。 `onStatus` はジョブの終わり方、 `onEvent` は途中で起きることです。 `onStatus` がなければ、 `any` と同じく、すべての終了が送られます。フォームが `onEvent` を設定していても同じです。空のリスト `onStatus: []` では、終了は送られません。

`onStatus` は、ジョブが終わったときに働きます。

- `success`、 `failed`、 `aborted`：ジョブの結果。
- `warning`：終わったものの [対応が必要](../jobs/statuses.html#a-job-that-needs-attention) なジョブ。
- `changed`（7.12.0 から）：success、warning、failed で終わり、ホスト上で何かを変更したジョブ。メッセージには変更したホストが示されます。
- `abandoned`（7.14.0 から）：ランナー、またはジョブを追跡していたノードがなくなり、AnsibleForms が見失ったジョブ。
- `any`：これらの終了すべて。

却下されたジョブは、ここでは終了ではなく、下のイベント `reject` です。承認がタイムアウトした場合は `timeout` です。 7.13 までは、 `abandoned` のジョブでは何も送られません。

7.14.0 からは、 `any` または `onStatus` なしの場合に [放棄されたジョブ](../jobs/cleanup.html#abandoned-jobs) も対象になりますが、 `failed` は対象にしません。メッセージは、ジョブが放棄されてから 10 分以上たった後に 1 回だけ、まだ放棄されたままの場合に限って送られます。その間に再び追跡されて終了したジョブでは、代わりに実際の終了が送られます。

`onEvent` は、途中でジョブに何かが起きたときに働きます。

- `launch` と `relaunch`：開始したとき、または再び開始したとき。
- `approve` と `reject`：承認が決まったとき。 `timeout`：承認のタイムアウト、または 7.14.0 からはインスタンスの制限時間（ `APPROVAL_MAX_HOURS` ）で決まったとき。
- `delete`：ジョブが削除されたとき。
- `any`：これらすべて。

複数の [ステージ](../forms/approval.html#approvers-and-stages) を持つ承認は、最後のステージが承認されたときに `approve` を一度だけ送ります。マルチステップフォームのステップには、独自の `notifications` を設定できます。それが送るのはステップの `launch` と終わり方で、ステップの承認のイベントはフォームの `notifications` に従います。

承認のすべての決定と失敗を知りたいフォームは、両方を組み合わせます。

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## メッセージを送れないとき

存在しないチャネル名、またはオフのチャットや Webhook のチャネルはスキップされ、サーバーのログにその旨が書かれます。オフのメールチャネルはスキップされず、代わりに既定のメールチャネルでメールが送られ、そのこともログに書かれます。 **公開ルート URL**（**システム > 全般** の **サーバー** タブ）が空の間、メールは送信されません。送れなかったメッセージはログに書かれ、ジョブを失敗させることはありません。

メールは HTML テンプレートから作られ、独自のものに置き換えられます。[メールテンプレート](#mail-templates) を参照してください。

---

## メールテンプレート

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## 属性

`notifications` オブジェクトの属性:

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
        {% if var.choices.size > 0 %}
        <div>
          <strong>選択肢:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }} (既定)</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>既定値:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## 例

通知の YAML での例です。

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
