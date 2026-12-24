---
layout: default
title: "免責事項"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# 免責事項
{: .no_toc }

すべてのユーザーがアプリを使う前に一度同意する規約。誰がどの版にいつ同意したかが記録されます
{: .fs-6 .fw-300 }

---

管理者向けです。 **設定 > アクセス > 免責事項** で、ロールオプション `showSettings` 、または 7.13.0 からは `showAccessSettings` を使い、すべてのユーザーに利用規約への同意を求めます。

---

## 仕組み

免責事項は、タイトル、本文、チェックボックスからなり、番号付きの版として保持されます。

1. 本文を用意して [版を追加](disclaimer/versions.html#adding-a-version) します。まだ誰にも表示されません。
2. その版を [有効にします](disclaimer/versions.html#enabling-a-version) 。有効にできる版は最大一つで、それがユーザーの同意する版です。
3. すべてのユーザーは、サインインした後に [一度だけ同意します](disclaimer/what-users-see.html) 。それまでアプリではほかに何もできません。
4. 各 [同意](disclaimer/acceptances.html) は、誰が、どの版に、いつ、どこから同意したかとともに記録されます。

有効な版がなければ、誰にも何も求められません。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [ユーザーに表示されるもの](disclaimer/what-users-see.html) | ダイアログ、再び表示される条件、同意するまでの API の応答 |
| [版](disclaimer/versions.html) | 版の追加、有効化、変更、削除 |
| [同意記録](disclaimer/acceptances.html) | 誰が同意したか、および一部のユーザーへの再同意の要求 |
| [git での管理](disclaimer/in-git.html) | 版をリポジトリまたはシードに保持する |

7.3.0 からは、ページにすべての版が表示され、各版に専用のページがあります。7.2 までは、代わりに三つのタブ（ **全般** 、 **版** 、 **同意記録** ）がありました。アップグレードしてもすべての版は残ります。
