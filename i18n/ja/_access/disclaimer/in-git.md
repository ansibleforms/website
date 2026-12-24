---
layout: default
title: "git での管理"
parent: "免責事項"
nav_order: 4
translated_from: 4e2fe204af1656830a6e4334185ea5497beedb22
---

# git での管理
{: .no_toc }

免責事項の版をリポジトリまたはシードに保持する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。7.8.0 からは、本文を git に置き、ほかのファイルと同じようにレビューできます。誰が同意したかはアプリにだけ残ります。

---

## 記述する場所

どちらの場所でも同じ項目を使います。

| 場所 | キー | 詳細情報 |
|---|---|---|
| `use_for_disclaimer` を設定したリポジトリ | `controller_disclaimer:` | [コードとしての設定](../repositories/config-as-code.html) と、その [免責事項](../repositories/config-types.html#disclaimer) の種類 |
| 構成シード | `disclaimer:` 。版はその `items:` の下に記述します | [例](../seed/example.html) |

たとえば、リポジトリでは次のようにします。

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

## フィールド

版は番号で識別されるので、すでに使用中の版の番号は決して変更しないでください。

| フィールド | 意味 |
|---|---|
| `version` | 版の番号。1 から始まります。必須 |
| `title`, `text`, `checkbox_label` | ダイアログに表示される内容。タイトルとラベルは最大 200 文字、本文は最大 20000 文字 |
| `enabled` | ユーザーがこの版に同意するかどうか。最大一つの版 |
| `ask_again` | タイトル、本文、ラベルを変更したときに `true` にすると、同意済みの全員に再同意を求めます |

---

## git での本文の変更

何を書くかは、誰に再同意を求めるかによって決まります。

| 目的 | 変更するもの |
|---|---|
| 誤字を修正し、誰にも再同意を求めない | その版の本文 |
| 本文を変更し、全員に再同意を求める | 本文と `ask_again: true` |
| 新しい規約にし、古い規約の記録を残す | 次の番号の `version` と `enabled: true` を持つ項目を追加し、古い項目を `enabled: false` にする |
