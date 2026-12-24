---
layout: default
title: "在 git 中"
parent: "免责声明"
nav_order: 4
translated_from: 4e2fe204af1656830a6e4334185ea5497beedb22
---

# 在 git 中
{: .no_toc }

在仓库或种子中保存免责声明的各个版本
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：从 7.8.0 起，免责声明的正文可以保存在 git 中，像其他文件一样接受审查。谁接受了它们则只保存在应用中。

---

## 写在哪里

两个位置使用相同的条目：

| 位置 | 键 | 更多信息 |
|---|---|---|
| 设置了 `use_for_disclaimer` 的仓库 | `controller_disclaimer:` | [配置即代码](../repositories/config-as-code.html) 及其 [免责声明](../repositories/config-types.html#disclaimer) 类型 |
| 配置种子 | `disclaimer:`，其版本写在 `items:` 下 | [示例](../seed/example.html) |

例如，在仓库中：

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## 字段

版本按其编号查找，因此切勿更改已在使用的版本的编号：

| 字段 | 含义 |
|---|---|
| `version` | 版本的编号，从 1 开始。必填 |
| `title`, `text`, `checkbox_label` | 对话框显示的内容：标题和标签最多 200 个字符，文本最多 20000 个字符 |
| `enabled` | 用户是否需要接受此版本；最多一个版本 |
| `ask_again` | 标题、正文或复选框文字有改动时，`true` 会请所有已接受的人再次接受 |

---

## 在 git 中修改正文

写什么取决于需要请谁再次接受：

| 您的目的 | 要修改的内容 |
|---|---|
| 修正错别字，不请任何人再次接受 | 该版本的正文 |
| 修改正文，并请所有人再次接受 | 正文，并加上 `ask_again: true` |
| 采用新条款，并保留旧条款的记录 | 添加一个条目，使用下一个 `version` 和 `enabled: true`，并将旧条目设为 `enabled: false` |
