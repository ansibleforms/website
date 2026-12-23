---
layout: default
title: "ロールの保存場所"
parent: "ロール"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# ロールの保存場所
{: .no_toc }

git リポジトリ、またはローカルフォルダー
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

ロールをファイルに保持する管理者向けです。ファイルの置き場所と、検査の方法を説明します。

---

## リポジトリ内のロール

ロールは `controller_roles:` の下のリストで、用途の種類 **ロール** を持つリポジトリ (多くても 1 つ) から読み取られます。

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

用途の種類 **ロール** は、リポジトリの **用途** ステップの **アクセス** の下にあります ( [用途の種類](../config-as-code.html#the-usage-types) を参照)。リポジトリ内で最上位に `controller_roles:` を持つ YAML ファイルは、名前やフォルダーに関係なくロールを保持します。1 つのファイルにすべてを入れることも、複数のファイルに分けることもでき、ファイルの順に使われます。ロールは名前で識別されるので、一度だけ、1 つのファイルに記述します。

---

## ファイルの検査方法

各ロールは個別に検証されます。有効でないロールはそれだけが拒否され、その間は最後に読み取られたバージョンが使われ、ほかのロールも使われます。存在しないローカルのグループやユーザー、ランナー、シークレットストアを指定したロールはそのまま使われ、その名前がリポジトリのページとプルの出力に表示されるので、入力ミスを見逃しません。 `admin` ロールと `default` ロールは常に存在します。プルで得られなくなったものは最後のバージョンを保ち、それもなければ `admin` は `local/admins` を持ち、 `default` はアプリの既定値だけを持ちます。

---

## リポジトリがない場合

ロールのリポジトリがない場合、ロールは 7.11.0 からローカルフォルダー [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) のファイルです。形式も検査も同じで、 **ロール** ページで編集します。7.12.0 からは、新規インストールの開始時に `admin` ロールと `default` ロールを持つ `roles.yaml` がそこに置かれます。非推奨の `config.yaml` のロールは、起動時にそのフォルダーの `roles.yaml` へ移動されます ( [ロール、カテゴリ、定数の保存場所](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept) を参照)。リポジトリで **ロール** をオンにすると、ロールがリポジトリに書き込まれ、その **プッシュ** を待ちます ( [用途のオンとオフ](../config-as-code.html#turning-a-usage-on-or-off) を参照)。
