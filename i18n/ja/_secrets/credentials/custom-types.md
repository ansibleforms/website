---
layout: default
title: "カスタム認証情報タイプ"
parent: "認証情報"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# カスタム認証情報タイプ
{: .no_toc }

独自の認証情報が何を尋ね、ジョブが何を受け取るかを定義します
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者とフォームの設計者向け: 7.15.0 以降、 [組み込みの種類](types.html) にないサービス用の認証情報タイプを作成できます。

---

{% raw %}
## 仕組み

認証情報タイプは、その認証情報がどのフィールドを尋ね、ジョブが値をどう受け取るかを決めます。タイプはデザイナーで作成し、git に保存します。形式は AWX のカスタム認証情報タイプと同じです。

1. [リポジトリ](../repositories/config-as-code.html#the-usage-types) の用途のタブで **認証情報タイプ** にチェックを入れます。複数のリポジトリで使えます。
2. **デザイナー &gt; 認証情報タイプ** を開き、 **新しい認証情報タイプ** を選んで、フィールドとジョブが受け取るものを追加し、保存してプッシュします。プレビューで両方を確認できます。
3. [認証情報のページ](list.html) の追加ダイアログに、そのタイプが名前で表示されます。フィールドに入力します。
4. ほかの認証情報と同じように、フォームの `credentials` で指定します:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## タイプを定義する

これはデザイナーが書き出します。YAML のインポートでは、AWX からエクスポートしたタイプも読み込めます。ファイル名は自由で、リポジトリのどのフォルダーにも置けます:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| キー | 意味 |
|---|---|
| `name`, `description` | 追加ダイアログに表示される名前と、任意の説明 |
| `inputs.fields` | 認証情報が尋ねる内容。 `type` は `string` (既定) または `boolean` です。 `secret`、 `multiline`、 `choices`、 `default`、 `help_text` は任意です |
| `inputs.required` | 空のままにできないフィールド |
| `injectors` | 値のほかにジョブが受け取るもの。 [ジョブが受け取るもの](#what-a-job-gets) を参照 |

---

## ジョブが受け取るもの

playbook は常に、フォームが認証情報に付けた名前で値を受け取ります。例では `{{ snow.host }}` です。タイプはさらに 3 つのものを追加できます:

| 部分 | 渡すもの | ランナー |
|---|---|---|
| `extra_vars` | playbook の変数 | すべて |
| `env` | playbook の環境変数 | AnsibleForms のみ |
| `file` | ジョブ専用のファイル。ジョブの終了時に削除されます | AnsibleForms のみ |

テキストの中で `{{ host }}` はフィールドの値、 `{{ tower.filename }}` はファイルのパスです。 `template.ca` のパスは `{{ tower.filename.ca }}` です。ファイルの中で別のファイルのパスを使うこともできます。AWX、Semaphore、Rundeck、Jenkins のランナーでは、ジョブは環境変数とファイルなしで実行され、出力にその旨が表示されます。

---

## 知っておきたいこと

次の規則により、ジョブが誤ったログイン情報で実行されるのを防ぎます:

- **シークレット**: シークレットのフィールドは暗号化して保存され、再表示されません。名前に関係なく、ジョブの出力では伏せられます。
- **使用中のタイプ** は名前の変更も削除もできず、そのリポジトリは削除も無効化もできません。
- **ジョブが停止する場合**: タイプがなくなった、必須フィールドに値がない、または 2 つの認証情報が同じ変数に異なる値を設定するとき、理由を示して停止します。
- **拒否される変数**: `PATH`、 `LD_*`、 `PYTHON*`、 `ANSIBLE_*` やアプリ自身の変数など、playbook やアプリの動作を変えるものは設定できません。
- **AWX のタイプ**: フィルターと `{% if %}` には対応していません。これらを含むタイプは、メッセージとともに拒否されます。
- **シークレットストア**: カスタム認証情報は自身の値を保持し、 [シークレットストア](../secret-stores/) からは読み取りません。
- **古いランナー** (7.15.0 より前) は、環境変数やファイルが必要なジョブだけを拒否します。
- **ランナーが失われた場合**: その playbook を再開すると、ファイルは新しいパスに作り直されます。 `set_fact` で保存したパスのコピーではなく、毎回タイプの変数を使ってください。
{% endraw %}
