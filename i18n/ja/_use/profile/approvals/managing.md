---
layout: default
title: "委任の管理"
parent: "承認"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# 委任の管理
{: .no_toc }

委任できる人と、すべてのユーザーの委任
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。ロールオプション、設定での一覧、ファイルで管理する委任について説明します。

---

## 委任できる人

すべてのユーザーが委任できます。ただし、ロールのいずれかで `allowApprovalDelegation` ロールオプションがオフになっている場合を除きます（[ロールオプション](../../repositories/role-options.html) を参照）。その場合はビューにその旨が表示され、 **新しい委任** は表示されません。

---

## 設定ですべての委任

**設定 > アクセス > 委任** には、ロールオプション `showSettings` 、または 7.13.0 からは `showAccessSettings` を持つユーザー向けに、すべてのユーザーの委任が、委任先の前にユーザー、グループ、ロールのアイコン付きで表示されます。 **委任を追加** と **編集** で同じダイアログが開き、 **ユーザー** も入力できます。委任は、用途の種類 **委任** を持つリポジトリの `controller_approval_delegations:` リスト（[コードとしての設定](../../repositories/config-types.html#approval-delegations) を参照）や、構成シードの `approval_delegations:` セクションからも作成できます。

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` は `user`、 `group`、 `role` のいずれかで、省略時は `user` です。 `delegate_to` が何を指すかを示します。
