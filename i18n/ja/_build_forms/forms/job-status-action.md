---
layout: default
title: "ジョブステータスアクション"
parent: "フォームファイル"
nav_order: 7
translated_from: 8a032ff20263f169bdc630ca0cf17e7f435389c5
---

# ジョブステータスアクション
{: .no_toc }

ジョブが送信、成功、失敗、終了したときにフォームに対して処理を行う
{: .fs-6 .fw-300 }

---

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign jobstatus_object = form_object.help | where: "name", "Job Status Action" | first %}

{{ jobstatus_object.description | markdownify }}

次のフックを使用できます。

- `onSubmit`: フォームが送信されたときに実行されます
- `onSuccess`: ジョブが正常に完了したときに実行されます
- `onFailure`: ジョブが失敗したときに実行されます
- `onFinish`: ステータスにかかわらず、ジョブが終了したときに実行されます
- `onAbort`: ジョブが中止されたときに実行されます

ステータス `warning` または `rejected` で終了したジョブは、 `onFinish` だけをトリガーします。

---

## 属性

ジョブステータスアクションの属性:

<table>
  <thead>
    <tr>
      <th>属性</th>
      <th>説明</th>
    </tr>
  </thead>
  <tbody>
    {% for var in jobstatus_object.items %}
    <tr>
      <td>
        <span id="jobstatus_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## 例

ジョブステータスアクションの YAML での例です。

{% for example in jobstatus_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
