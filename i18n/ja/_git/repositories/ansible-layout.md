---
layout: default
title: "Ansible 標準のレイアウト"
parent: "Git リポジトリ"
nav_order: 5
translated_from: 50c9a959f9356478d838849137d607fbe1e24a98
---

# Ansible 標準のレイアウトのリポジトリ
{: .no_toc }

AWX と同じく、フォームのプレイブックをリポジトリのルートから実行する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ansible が文書化しているレイアウトのリポジトリにプレイブックを置いている管理者とフォーム作成者向けです (7.8.0 以降)。

---

## レイアウト

Ansible 標準のレイアウトでは、設定、インベントリ、プレイブック、ロールをリポジトリのルートに並べて置きます。

```
infra/
├── ansible.cfg              # roles_path = ./roles
├── inventories/
│   ├── development/
│   │   ├── hosts.yaml
│   │   └── group_vars/
│   └── production/
│       ├── hosts.yaml
│       └── group_vars/
├── playbooks/
│   └── site.yml
└── roles/
    └── webserver/
```

プレイブックは `playbooks/`、ロールは `roles/` にあるため、Ansible はルートの `ansible.cfg` を通じてロールを見つけます。 `ansible-playbook` がそのフォルダーで起動した場合にだけ、Ansible はこのファイルを読み込みます。

```ini
[defaults]
roles_path = ./roles
```

`ansible.cfg` 内の相対パスは、そのファイルがあるフォルダーから解決されるため、 `collections_path = ./collections` も同じように機能します。AWX はプロジェクトのプレイブックをプロジェクトのルートから実行し、7.8.0 以降はフォームも同じことができます。

---

## フォームでリポジトリを指定する

`ansible` フォームは、 `playbookRepository` でプレイブックを実行するリポジトリを指定します。

```yaml
name: Deploy the web servers
type: ansible
playbookRepository: infra
playbook: playbooks/site.yml
inventory: inventories/production/hosts.yaml
roles:
  - admin
fields: []
```

ジョブは、プレイブックがどのフォルダーにあっても、 `infra` のルートから実行されます。

| 対象 | 読み取り元 |
|---|---|
| `ansible.cfg` | リポジトリのルート。 `roles_path`、 `collections_path`、その他すべての設定が適用されます |
| `playbook` | ルート: `site.yml` ではなく `playbooks/site.yml` |
| 相対パスの `inventory` または `__inventory__` | ルート: `inventories/production/hosts.yaml` |
| `playbookSubPath` | 引き続き実行フォルダーを移動します。基準はルートになります |

名前で指定したインベントリ (`inventory: production`) は、これまでどおりデザイナーの [インベントリ](../designer/) の 1 つです。リポジトリには **Playbook** の用途タイプが必要です。プレイブックに使用するリポジトリでない名前を指定すると、ジョブは `playbookRepository '<name>' is not a repository used for playbooks` で失敗します。

[マルチステップフォーム](../forms/multistep.html) の `ansible` ステップは自分の `playbookRepository` を指定し、[ワークフロー](../workflows/file.html#ansibleforms-own-keys) のプレイブックノードは `playbook_repository` として指定します。

---

## フォームがあるリポジトリ

7.8.0 以降、プレイブックと同じリポジトリに置かれたフォームは、そのリポジトリの名前を繰り返さずに `__self__` で指定します。

```yaml
name: Deploy the web servers
type: ansible
playbookRepository: __self__
playbook: playbooks/site.yml
inventory: inventories/production/hosts.yaml
roles:
  - admin
fields: []
```

`__self__` はフォームの読み込み元のリポジトリで、フォームが指定するほかのリポジトリと同じく **Playbook** の用途タイプが必要です。ワークフローのプレイブックノードでは、 `playbook_repository: __self__` はワークフローファイルがあるリポジトリです。

ローカルのフォームフォルダーにあるフォームはどのリポジトリにもないため、その `__self__` はどのリポジトリも指しません。フォームにはそのフォームを名指しする読み込みエラー `Form '<name>': playbookRepository __self__ names the repository the form is in, and the form is in none` が出て、起動は理由を示して拒否されます。ローカルのワークフローフォルダーのファイルにあるノードの `__self__` は、そのノードのジョブを失敗させます。

---

## 複数のプレイブックリポジトリ

7.8.0 以降、複数のリポジトリに **Playbook** の用途タイプを設定できます。以前は最初のリポジトリだけが使われ、警告が出ていました。

| フォーム | プレイブックの実行元 |
|---|---|
| `playbookRepository` なし | 追加された順で最初のプレイブックリポジトリ: その `playbooks` フォルダー、なければルート。7.8.0 より前とまったく同じです |
| `playbookRepository: <name>` あり | そのリポジトリのルート (最初のリポジトリも含む) |

したがって、最初のリポジトリを指定したフォームはそのルートから実行され、 `playbook` もルートから指定します (`playbooks/site.yml`)。リポジトリを指定しないフォームは、これまでどおり実行されます。

---

## デザイナーでは

デザイナーは、フォームとワークフローのノードで、リポジトリとそれに対応するプレイブックを提示します。

| 場所 | 表示内容 |
|---|---|
| フォームの **ビジュアル** タブ | **Playbook** の上の **リポジトリ**。プレイブックリポジトリが複数ある場合、またはフォームがリポジトリを指定している場合に表示されます。最初の選択肢 **最初の playbook リポジトリ** はキーを削除します。2 番目の **このフォームのリポジトリ (name)** は `__self__` を書き込みます |
| **Playbook** | 選んだリポジトリのプレイブック (ルートからの名前)。 **最初の playbook リポジトリ** の場合は、最初のリポジトリのプレイブックを実行時と同じ名前で |
| ワークフローのプレイブックノード | **実行のしかた** タブに同じ **リポジトリ** フィールド ( `__self__` には **このワークフローのリポジトリ (name)** )、 **実行するもの** にそのリポジトリのプレイブック |
| **Playbook** セクション | 最初のリポジトリのプレイブック (その `playbooks` フォルダー、なければルートから)、続いてほかの各リポジトリ全体を、その名前のフォルダーに |

[**すべての playbook を編集**](../designer/#limited-designers) ロールオプションは、プレイブックをリポジトリとパスで数えます。 `infra` の `playbooks/site.yml` を実行するフォームはそのファイルを使い、最初のリポジトリの `site.yml` ではありません。

---

## AnsibleForms ランナーでは

[AnsibleForms ランナー](../rte/runner/) は、どちらの [ファイルモード](../rte/modes.html) でも、ジョブが指定したリポジトリを受け取ります。

- `RTE_FILES=transfer` (既定) では、アプリは最初のリポジトリの `playbooks` フォルダーではなく、フォームが指定したリポジトリ全体をパックして送ります。
- `RTE_FILES=local` では、ランナーは `REPO_PATH` の下にある、そのリポジトリの自身のクローンから受け取ります。

リポジトリを指定したフォームを実行するには、ランナーが 7.8.0 以降である必要があります。AWX、Semaphore、Rundeck、Jenkins のランナーは自身のテンプレートとジョブを実行します。 `playbookRepository` はそれらのフォームのキーではなく、そのようなランナー上のワークフローノードにもありません。

リポジトリにないコレクション、ロール、 `ansible.cfg` は、プレイブックが実行される場所から取得されます。

| ランナー | 取得元 |
|---|---|
| [AnsibleForms ランナー](../rte/runner/) | ジョブのイメージ（ [実行環境](../runtime-environments.html) ）と、 [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs) が各ジョブに渡すファイル |
| [Node ランナー](../rte/run.html) | ランナー自身のコンテナー。そのイメージと、 `/etc/ansible/collections` 、 `/etc/ansible/roles` 、 `/etc/ansible/ansible.cfg` にマウントされたもの |

[Docker Compose](../installation/docker-compose.html) プロジェクトは、 `RTE_JOB_MOUNTS` を通じて、アプリの `ansible.cfg` 、ロール、コレクションを `/etc/ansible` で各ジョブに渡します。Ansible が読み込む `ansible.cfg` は最初に見つけた一つだけなので、リポジトリのルートにある `ansible.cfg` が `/etc/ansible` のものより優先されます。

---

## 例: すべての環境に 1 つのフォーム

次のフォームは、ユーザーが選んだ環境のインベントリに対して `infra` の `playbooks/site.yml` を実行します。

```yaml
name: Deploy the web servers
type: ansible
playbookRepository: infra
playbook: playbooks/site.yml
roles:
  - admin
categories:
  - Deploy
fields:
  - name: env
    label: Environment
    type: enum
    values:
      - development
      - production
    default: development
  - name: __inventory__
    type: expression
    expression: "'inventories/$(env)/hosts.yaml'"
    runLocal: true
    hide: true
```

`__inventory__` フィールドは、 **production** の場合にインベントリ `inventories/production/hosts.yaml` を返し、これは `infra` のルートから、横にある `group_vars` とともに読み込まれます。 `site.yml` のロールは、 `ansible.cfg` の `roles_path` を通じて `roles/` から読み込まれます。

---

## 7.8.0 より前の同じ例

7.8.0 より前は、フォームは唯一のプレイブックリポジトリの `playbooks` フォルダーから `playbookSubPath: ../` で出ることしかできませんでした。

```yaml
name: Deploy the web servers
type: ansible
playbookSubPath: ../
playbook: playbooks/site.yml
roles:
  - admin
fields:
  - name: env
    label: Environment
    type: enum
    values:
      - development
      - production
    default: development
  - name: __inventory__
    type: expression
    expression: "'inventories/$(env)/hosts.yaml'"
    runLocal: true
    hide: true
```

これもルートから実行されますが、次の制限があり、 `playbookRepository` はそれらを取り除きます。

- 届くのはプレイブックに使用する最初のリポジトリだけなので、Ansible のレイアウトはそのリポジトリでなければなりませんでした。
- デザイナーのプレイブック一覧は `playbooks` フォルダーからの `site.yml` を表示するため、 `playbooks/site.yml` は手で入力していました。
- `RTE_FILES=transfer` (既定) では、ランナーは `playbooks` フォルダーだけを受け取っていたため、 `../` は `ansible.cfg`、ロール、インベントリに届きませんでした。 `RTE_FILES=local` でしか機能しませんでした。

そのようなフォームを 7.8.0 に移行するには、 `playbookSubPath: ../` を `playbookRepository: <name>` に置き換えます。 `playbook` と `__inventory__` はそのままです。
