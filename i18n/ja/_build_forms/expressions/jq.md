---
layout: default
title: "jq クエリ"
parent: "式"
nav_order: 7
translated_from: 593475949e2149e9437ec5e2778a69a6693835d0
---

# jq クエリ
{: .no_toc }

組み込み関数を含め、jq でデータを整形する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## オブジェクトに JSON クエリ (jq) を実行する

オブジェクト (たとえばほかのフィールドの値) を jq 式で整形します。

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

7.3.0 以降、jq フィルターは最大 [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (既定は 30) 秒実行されると停止され、出力は 64 MB までに制限されます。これは `fn.fnJq` と、REST、ファイル、認証情報、データベースクエリの各関数のjq 式に適用されます。

フィルターは値を 1 つだけ返す必要があります。 `.[].name` は複数の値を返し、それらは 1 つのテキストとして返されます。 `[.[].name]` のように配列で囲んでください。

7.13.0 から、イメージは jq 1.8.2 を実行し、いくつかの関数が変わります。

- **新しい関数**: `trim`、 `ltrim`、 `rtrim` はテキストの前後の空白を取り除き、 `trimstr("x")` は両端からテキストを取り除き、 `toboolean` は `"true"` または `"false"` をブール値に変えます。
- **より厳格に**: `tonumber` は数値の前後に空白があるテキストを拒否するので、 `trim | tonumber` と書いてください。 `ltrimstr` と `rtrimstr` は、テキストではない値では失敗します。

---

## 組み込みの jq 関数

REST、ファイル、認証情報、データベースクエリ、SSH の関数は JSON クエリ (jq) を受け付け、オブジェクトや配列の形を変えられます。
データを操作するときには、バイトを KB、MB、GB に変換したり、数値を丸めたりする必要がある場合があります。
そのために、AnsibleForms にはいくつかのカスタム jq 関数が用意されています。

- **fn2KB**: バイトを KB に変換
- **fn2MB**: バイトを MB に変換
- **fn2GB**: バイトを GB に変換
- **fnRound0**: 小数点以下 0 桁に丸める
- **fnRound1**: 小数点以下 1 桁に丸める
- **fnRound2**: 小数点以下 2 桁に丸める
- **fnRound**: 小数点以下 2 桁に丸める

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

独自の jq 関数を追加することもできます。 [独自の関数](remote.html#your-own-functions) を参照してください。フィールドのプロパティ `jq` が形を変えるのは `query` の結果だけです。 `expression` を持つフィールドでは、代わりに jq を関数に渡します。
