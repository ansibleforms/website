---
layout: default
title: "フォームの種類"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# フォームの種類
{: .no_toc }

フォームが起動するものと、各種類のプロパティ
{: .fs-6 .fw-300 }

---

フォーム作成者向けです。フォームの `type` は、何を起動し、ジョブがどの [ランナー](runners.html) に送られるかを決めます。 [共通プロパティ](forms/common.html) はすべての種類に適用されます。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [Ansible フォーム](forms/ansible.html) | `type: ansible` に固有のプロパティ |
| [AWX フォーム](forms/awx.html) | `type: awx` に固有のプロパティ |
| [Semaphore フォーム](forms/semaphore.html) | Semaphore のテンプレートを実行する `type: semaphore` に固有のプロパティ |
| [Rundeck フォーム](forms/rundeck.html) | Rundeck のジョブを実行する `type: rundeck` に固有のプロパティ |
| [Jenkins フォーム](forms/jenkins.html) | Jenkins のジョブをビルドする `type: jenkins` に固有のプロパティ |
| [ワークフローフォーム](forms/workflow.html) | [ワークフロー](workflows/) を実行する `type: workflow` に固有のプロパティ |
| [マルチステップフォーム](forms/multistep.html) | `type: multistep` に固有のプロパティ。非推奨で、 `workflow` に置き換えられています |

ジョブがどのランナーで実行されるかは、 [フォームの実行場所](forms/#where-a-form-runs) で説明しています。
