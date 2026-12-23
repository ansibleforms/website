---
layout: default
title: "ジョブの種類"
parent: "ジョブ"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# ジョブの種類
{: .no_toc }

ジョブの種類と、それぞれが実行するもの
{: .fs-6 .fw-300 }

---

ジョブの種類は、ジョブを開始したフォームの `type` に従います。一覧では次のように、ジョブのページでは **Playbook** や **AWX** などのバッジとして表示されます。

| 表示される種類 | 実行されるもの |
|---|---|
| `playbook` | AnsibleForms ランナーで実行される Ansible プレイブック。7.10.0 より前は `ansible` と表示され、REST API では今もこの名前です |
| `awx` | AWX のジョブテンプレートまたはワークフローテンプレート |
| `aap` | AAP のジョブテンプレートまたはワークフローテンプレート |
| `ascender` | Ascender のジョブテンプレートまたはワークフローテンプレート |
| `semaphore` | Semaphore UI のテンプレート |
| `rundeck` | Rundeck のジョブ |
| `jenkins` | Jenkins のジョブ |
| `workflow` | [ワークフロー](../workflows/)。プレイブックノードはその下で個別のジョブとして実行されます |
| `multistep` | 非推奨です。 `workflow` を使ってください。一連のステップで、各ステップはメインジョブの下に個別のジョブとして記録されます |
| `build` | [実行環境](../rte/designer.html) のビルド。フォームではなくデザイナーから開始されます |

テンプレートのジョブは `awx` ジョブとして (REST API でも) 保存され、フォームでの呼び方にかかわらず、実行されたランナーの種類で表示されます。たとえば、AAP ランナーで実行される `awx` タイプのフォームは `aap` と表示されます。

フォーム側については、 [Ansible フォーム](../forms/ansible.html)、 [AWX フォーム](../forms/awx.html)、 [ワークフローフォーム](../forms/workflow.html)、[マルチステップフォーム](../forms/multistep.html) を参照してください。
