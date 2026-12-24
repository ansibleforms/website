---
layout: default
title: "設定"
parent: "AnsibleForms ランナー"
nav_order: 2
translated_from: 26245991cbe25bcec25ba7523e124366bb229f57
---

# ランナーの設定
{: .no_toc }

ランナーが読み込むすべての環境変数とその既定値
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## コントローラー

ランナーとコントローラーの接続方法を決める設定です。常に必須なのは `RTE_TOKEN` だけです。

| 変数 | 設定する内容 |
|---|---|
| `RTE_MODE` | `outbound` （既定）：コントローラーに接続します。 `inbound` ：コントローラーが接続してきます |
| `CONTROLLER_URL` | 利用者が開くコントローラーのアドレス。接続先（アウトバウンド）、または登録先（インバウンド） |
| `CONTROLLER_TLS_VERIFY` | `1` （既定）はコントローラーの証明書を確認します。 `0` は自己署名証明書を受け入れます。信頼できる一つのネットワークの中でだけ使います |
| `RTE_TOKEN` | 16 文字以上の専用トークン。参加すると、コントローラーがそれを Runner のために保存します |
| `RTE_JOIN_TOKEN` | 初回にすぐ承認する [参加トークン](../../runners/list.html#join-tokens) （ `afj_...` ）。ない場合は管理者が承認します |
| `RTE_NAME` | コントローラーのランナーでの名前（既定は `rte-<hostname>-<port>` ） |
| `RTE_URL` | インバウンド：自分のアドレス。コントローラーの接続先です |
| `HTTPS_PROXY`, `NO_PROXY` | コントローラーへの接続に使うプロキシと、直接接続するホスト（カンマ区切り、ドメインは `.example.com` ） |
| `NODE_EXTRA_CA_CERTS` | コントローラーの証明書の検証で信頼する、プライベート CA の証明書のファイル |

アウトバウンドのランナーには `CONTROLLER_URL` が必要です。インバウンドのランナーは、 `CONTROLLER_URL` があれば参加を求め、 `RTE_URL` も必要です。 `CONTROLLER_URL` がなければ、コントローラーが接続してくるのを待ちます。7.8.0 より前の名前である `APP_URL` と `APP_TLS_VERIFY` も、新しい名前が設定されていなければ引き続き読み込まれます。

---

## ジョブ

ジョブをどこでどのように実行するかを決める設定です。

| 変数 | 設定する内容 |
|---|---|
| `RTE_MAX_JOBS` | 同時に実行するジョブの数。既定は `10` （ `0` ：無制限） |
| `RTE_FILES` | `transfer` （既定）：コントローラーが各ジョブのファイルを送ります。 `local` ：ランナーにマウントされています |
| `ANSIBLE_PATH`, `INVENTORY_PATH`, `REPO_PATH` | `RTE_FILES=local` の場合：プレイブック、インベントリ、リポジトリのフォルダー（既定は `/app/dist/persistent` の下の `playbooks` 、 `inventories` 、 `repositories` ） |
| `RTE_CACHE_MB` | ジョブのファイルのキャッシュがディスク上で使う最大容量（MB）。既定は `1024` （ `0` ：キャッシュなし） |
| `RTE_DRAIN_SECONDS` | 既定は `25` 。ランナーのページで設定するので受け付けますが、使いません。ジョブのコンテナーは再起動をまたいで動き続けます |
| `RTE_IMAGE` | 各ジョブのコンテナーが動かすイメージ。python と ansible-core を含みます（既定は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` ） |
| `RTE_ENGINE` | `docker` 、 `podman` または `kubernetes` ：ジョブのコンテナーを動かすもの（既定は Pod の中なら `kubernetes` 、それ以外は `docker` ） |
| `RTE_ENGINE_SOCKET` | エンジンの unix ソケット（既定は、 `unix://` のアドレスである場合の `DOCKER_HOST` または `CONTAINER_HOST` で、それ以外のアドレスは無視されます。なければ `/var/run/docker.sock` または `/run/podman/podman.sock` ） |
| `RTE_IMAGES_ALLOWED` | ジョブが指定できるイメージ。カンマ区切りのパターンで、 `*` は任意の文字列（空：コントローラーが送るすべて。 [ジョブごとのイメージ](../job-image.html) を参照） |
| `RTE_JOB_MOUNTS` | 各ジョブのコンテナーが得るフォルダーやファイル。カンマ区切りの `source:container[:ro\|rw]` で、 `rw` でない限り読み取り専用。source はランナー自身のパスです。 [ジョブ内のホストのフォルダー](docker.html#host-folders-in-the-jobs) と、Kubernetes では [ジョブ内のランナーのボリューム](kubernetes.html#the-runners-volumes-in-the-jobs) を参照 |
| `PROCESS_MAX_BUFFER` | ジョブの出力をストリームごとに送る上限（バイト）。既定は `52428800` （50 MB） |
| `MASK_EXTRAVARS_REGEX` | ジョブのイベントで値をマスクするキー。正規表現で、既定は `password\|secret\|token` |
| `PYTHONPATH` | ランナーに設定すると各ジョブにも届きます。 `RTE_JOB_MOUNTS` でマウントした python ライブラリのためです |
| `TZ` | タイムゾーン。各ジョブにも届きます |

`RTE_MAX_JOBS` 、 `RTE_FILES` 、 `RTE_CACHE_MB` 、 `RTE_DRAIN_SECONDS` は、Node ランナーと同じくランナーのページの設定タブでも設定できます。そこでの値が変数より優先されます（ [設定タブ](../../runners/runner-page.html#the-settings-tab) を参照）。 [その制限](../../runners/runner-page.html#the-settings-tab) を外れた変数や整数でない変数は使われず、ログに警告を出して既定値が使われます。

---

## Kubernetes

これらは `kubernetes` エンジンでのみ読み込まれます。

| 変数 | 設定する内容 |
|---|---|
| `RTE_NAMESPACE` | ジョブの Pod の Namespace（既定：ランナー自身の Namespace） |
| `RTE_RUNNER_IMAGE` | ランナー自身のイメージ。そのバイナリを各ジョブの Pod にコピーします（既定：同じバージョンのイメージ） |
| `RTE_IMAGE_PULL_SECRETS` | ジョブの Pod のイメージプルシークレット。カンマ区切り |
| `POD_NAME` | ランナー自身の Pod。 `RTE_JOB_MOUNTS` がそのボリュームを読みます。downward API で設定します（既定：ホスト名） |
| `RTE_JOB_NODE_SELECTOR` | ジョブの Pod の `nodeSelector` 。文字列の JSON オブジェクト（ [ジョブの Pod の配置](kubernetes.html#placing-the-jobs-pods) を参照） |
| `RTE_JOB_TOLERATIONS` | ジョブの Pod の `tolerations` 。オブジェクトの JSON 配列 |
| `RTE_JOB_AFFINITY` | ジョブの Pod の `affinity` 。JSON オブジェクト。 `RTE_JOB_MOUNTS` の ReadWriteOnce のクレームがあれば、それでもランナーのノードに固定されます |
| `RTE_JOB_PRIORITY_CLASS_NAME` | ジョブの Pod の PriorityClass |
| `RTE_JOB_RESOURCES` | ジョブのコンテナーとその init コンテナー `agent` の `resources` 。 `requests` と `limits` の JSON オブジェクト（既定：なし。LimitRange が既定値を与えます） |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | API が 5xx を返すあいだ、ジョブの Pod への attach を再試行する時間。追加されたばかりのノードで起こります（[追加されたばかりのノード上のジョブ](kubernetes.html#a-job-on-a-node-just-added) を参照）。0 から 3600 の整数の秒数で、0 なら再試行なし（既定：120） |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | その attach の 2 回の試行のあいだの最長の待ち時間。1 から 60 の整数の秒数（既定：2） |

---

## ランナー自身

フォルダー、ポート、ログを決める設定です。

| 変数 | 設定する内容 |
|---|---|
| `RTE_SPOOL_PATH` | 各ジョブの行がコントローラーに保存されるまで待機する場所（既定は `/app/dist/persistent/rte-spool` ） |
| `RTE_CACHE_PATH` | コントローラーが送ったファイルを保持する場所（既定は `/app/dist/persistent/rte-files` ） |
| `PORT` | `/live` と `/ready` 、およびインバウンドモードでのコントローラーのソケット（既定は `8000` ） |
| `LISTEN_HOST` | 待ち受けるアドレス。既定はすべてのインターフェース |
| `HTTPS` | `1` にすると、ポートを TLS で提供します。インバウンドのランナー用（既定：平文の `http` ） |
| `HTTPS_CERT`, `HTTPS_KEY` | その場合に使う証明書とキー（既定は `/app/dist/persistent/certificates` の `cert.pem` と `key.pem` ） |
| `LOG_LEVEL` | `debug` 、 `info` 、 `notice` （既定）、 `warning` または `error` |

ランナーの [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) には、これらの設定のほとんどが例の値とともに載っています。
