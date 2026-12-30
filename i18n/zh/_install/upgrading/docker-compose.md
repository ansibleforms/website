---
layout: default
title: "Docker Compose"
parent: "升级"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

升级使用 docker-compose 项目完成的安装
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

docker-compose 项目运行三个容器：MySQL（`mysqldb`）、AnsibleForms（`app`）以及运行 playbook 的 [运行器](../rte/runner/)（`rte`），它让每个作业在各自的容器中启动。AnsibleForms、运行器和作业的镜像（`RTE_IMAGE`）使用镜像标签 `7`，它始终指向最新的 7.x 版本。升级会重新拉取镜像，并重新创建镜像发生变化的容器。所有需要持久保存的内容都存储在 `data` 文件夹中，并会被保留。

---

## 升级之前

做好升级准备，以便出现问题时可以回退：

* 在 **设置 → 备份** 下 **进行备份**。新版本会在首次启动时升级数据库 schema。
* 在项目文件夹之外 **保留 `docker-compose.yml`、`.env` 和 `data/seed.yaml` 的副本**：[回滚](#roll-back) 时需要它们。
* **阅读 [更新日志](../changelog)** 中从您的版本到新版本之间的各个版本。
* **要迁移到新的主版本？** 请先遵循 [升级到 v7](../upgrade-7.html)。
* **从 6.5 升级？** 项目会增加一个运行器和新的设置，其文件也改由另一个用户拥有：请先参见 [从 6.5 到 7](#from-65-to-7)。
* **从 7.6 或更早版本（包括 6.5）升级？** 该项目的 MySQL 从 8.4 升级到 9.7：在采用新的 `docker-compose.yml` 之前，请参见 [从 7.6 到 7.7](#from-76-to-77)。
* **从 7.2 升级？** 请同时更新 `docker-compose.yml` 和 `data/seed.yaml`：先参见 [从 7.2 到 7.3](#from-72-to-73)。
* **从 7.8 或更早版本升级？** 运行器在各自独立的容器中运行每个作业：参见 [从 7.8 到 7.9](#from-78-to-79)。
* **从 7.9、7.10 或 7.11 升级？** 请采用新的 `docker-compose.yml`：从 7.12.0 起，作业可以写入 `data/ansible/roles` 和 `data/ansible/collections`，从 Galaxy 安装的示例 playbook 需要这一点。

---

## 从 6.5 到 7

6.x 项目（位于其 `release/6.x` 分支）没有运行器，以 root 运行，并以 root 连接 MySQL。在启动 7 之前，请在项目文件夹中执行一次以下步骤：

1. 在 MySQL 仍运行 8.4 时，完成 [从 7.6 到 7.7](#from-76-to-77) 的步骤 1 到 3
2. 从仓库的 `main` 分支获取 `docker-compose.yml` 和 `data/seed.yaml`，并保留您的 `.env` 和 `data` 文件夹。种子声明了运行器；没有它，应用会拒绝启动
3. 在 `.env` 中，把 `HOME_DIR=/root` 改为 `HOME_DIR=/home/node`。容器会把 `data/ssh` 和 `data/git` 挂载到那里；如果保留旧值，AnsibleForms 会生成新的 SSH 密钥，而您的服务器和仓库会拒绝它
4. 在 `.env` 中添加 7 需要的设置：MySQL 的 root 密码（当 `MYSQLDB_USER` 为 `root` 时，即 `MYSQLDB_PASSWORD` 的值）、至少 16 个字符的令牌，以及运行器的引擎：

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. 7 的镜像以 uid 1000 而不是 root 运行。请创建 7 新增的文件夹，然后把 `data` 中除 MySQL 文件之外的全部内容交给该用户：

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

然后按下文拉取并启动。首次启动会把 AWX 连接迁移到 **连接 → 运行器**，把邮件设置迁移到一个邮件通道，并把 `config.yaml` 中的角色、类别和常量迁移到各自的文件夹。仍在使用默认密码的管理员需要在下次登录时设置新密码。

---

## 从 7.2 到 7.3

在 7.2.0 及之前，`rte` 服务（当时是 Node 运行器）会获得数据库的设置，而它在 `data/seed.yaml` 中声明的运行器以数据库模式运行，该模式在 7.3.0 中弃用，并在 8.0.0 中移除。从 7.3.0 起，应用通过 `http://rte:8000` 连接运行器并保持一条 WebSocket 连接（`RTE_MODE=inbound`，参见 [模式](../rte/modes.html)），运行器不再持有任何数据库设置。请从仓库的 `main` 分支获取这两个文件，并保留您的 `.env`：

| 文件 | 变化 |
|---|---|
| `docker-compose.yml` | `rte` 服务不再读取 `.env`：它获得 `RTE_MODE=inbound`、`RTE_TOKEN` 和 `RTE_FILES=local`，不再有 `DB_*` |
| `data/seed.yaml` | 一个 AnsibleForms 凭据 `rte`，带有 `url: http://rte:8000` 和 `password: ${RTE_TOKEN}`，以及带有 `rte_mode: inbound` 和 `credential: rte` 的运行器 `rte` |

两个文件都要修改。如果只换了新的 compose 文件，种子会让运行器 `rte` 保持数据库模式：应用会把运行器当作 7.2 的运行器来调用，而新的运行器不会响应，于是没有任何 playbook 能运行。您自己修改过的种子也需要加上同样的凭据和 `rte_mode`。

由种子创建的运行器始终处于受管理状态，在 **连接 → 运行器** 下为只读，即使您删除了 `CONFIG_SEED_PATH` 也是如此：只有被应用的种子才会释放它不再声明的运行器。因此请保留种子并在其中设置 `rte_mode`，而不是删除 `CONFIG_SEED_PATH` 后再手动修改运行器。

[安装程序](../installation/installer.html#upgrade) 会自行完成这些：它的升级会替换 `docker-compose.yml`；如果 `data/seed.yaml` 是仓库附带且未修改的种子，也会替换它。手动修改过的会保留，新的种子保存在它旁边。

---

## 从 7.6 到 7.7

从 7.7.0 起，该项目的 `docker-compose.yml` 运行 MySQL 9.7，即 8.4 之后的 LTS 版本。请在它仍运行 8.4 时完成以下步骤，之后 MySQL 会在首次启动时就地升级其文件：

1. 备份数据库，与任何升级之前一样
2. 列出仍使用 `mysql_native_password`（MySQL 9 已不再包含）登录的用户，并把每个用户连同其自己的密码迁移到 `caching_sha2_password`：

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. 从 `data/mysql/my.cnf` 中删除 `mysql_native_password=ON` 这一行：有这一行时 MySQL 9 会拒绝启动
4. 采用新的 `docker-compose.yml`，然后按下文拉取并启动

[安装程序](../installation/installer.html#upgrade) 会自动为 root 和应用的用户完成这些步骤。

---

## 从 7.8 到 7.9

从 7.9.0 起，`rte` 服务是 [AnsibleForms 运行器](../rte/runner/)，取代了 Node 运行器：它通过引擎的套接字，从 `RTE_IMAGE` 在独立的容器中启动每个作业。保留您的 `.env`，从仓库的 `main` 分支获取 `docker-compose.yml`：

* 像仓库的 `.env` 那样，在你的 `.env` 中添加 `RTE_ENGINE`、`ENGINE_SOCKET`、`ENGINE_SOCKET_GID` 和 `RTE_USER`
* 把 `ENGINE_SOCKET_GID` 设为您主机上引擎套接字的所属组，而不是仓库中的 `0`。组不正确时，每个作业都会失败，并在 `/run/engine.sock` 上报告 `permission denied`。7.14.0 或更高版本的运行器此时会显示为不健康，其日志会写明要设置的组；更早的版本看起来正常：

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* 在第一个作业运行之前创建作业要挂载的文件夹。Docker 会以 root 创建缺失的文件夹，之后上传、变量文件和 `pip install` 都会因 `permission denied` 而失败：

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* 作业能看到它的 playbook 以及 `data` 中的 `ansible`、`ssh`、`git/.gitconfig`、`python`、`vars` 和 `uploads`
* playbook 读取的 `data` 中的其他文件须放入其仓库，或列在 [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs) 中

[安装程序](../installation/installer.html#upgrade) 会自行写入新的 compose 文件，并把这些设置加入 `.env`。作业可以读取 `vars` 和 `uploads`，但不能修改它们。playbook 在这些文件夹之外读取的 `data` 中的文件，仍然需要其仓库或 `RTE_JOB_MOUNTS`。

---

## 1. 拉取新镜像

下载 `docker-compose.yml` 中各标签对应的最新镜像：

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. 重新创建容器

再次启动项目；镜像发生变化的容器会被重新创建：

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

MySQL 会在其版本变化时升级自己的文件，在较慢的磁盘上可能需要几分钟。如果命令在此期间以 `container af_db is unhealthy` 结束，请跟踪 `sudo docker compose logs -f mysqldb`，直到出现 `ready for connections`，然后再次运行该命令。

---

## 3. 检查升级

在 AnsibleForms 启动时跟踪其日志。新版本首次启动时会升级数据库 schema，应用启动后会连接运行器：

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

在 AnsibleForms 中，**帮助 → 关于** 显示正在运行的版本，**可观测性 → 概览 → 状态** 显示数据库、schema 以及 AnsibleForms 所依赖的其他系统的健康状况。

---

## 回滚

回到 **7.11.0 或更高版本** 只需要旧的标签：在 `docker-compose.yml` 中，把 AnsibleForms 镜像、运行器镜像和 `RTE_IMAGE` 的标签从 `7` 改为您之前运行的版本（即 **帮助 → 关于** 当时显示的版本），然后再次执行步骤 2。把标签改回 `7` 即可再次获得更新。

回到 **更旧的版本** 还需要恢复其文件和备份（参见 [回到旧版本](index.html#going-back-to-an-older-release)）：

1. 找到升级之前创建的备份。AnsibleForms 自行创建的备份，其描述为 *Before the upgrade to* 加上新版本号：

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. 停止应用和运行器，让 MySQL 继续运行：

   ```bash
   sudo docker compose stop app rte
   ```

3. 清空数据库并加载备份，其中 `<folder>` 是该备份的文件夹：

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. 恢复备份中的配置和表单，并删除 7.11.0 新增的 `roles` 文件夹（回到 7.9.0 之前的版本时，还要删除 `categories` 和 `constants`）：

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. 恢复您保留的 `docker-compose.yml`、`.env` 和 `data/seed.yaml`（从 7.3.0 起，仓库中也有它们的 `v<version>` 标签），并用旧版本替换主版本标签。如果升级已把 MySQL 迁移到 9.7，请把旧文件中的 MySQL 镜像改为 `mysql:9.7`：8.4 无法在升级后的文件上启动
6. 启动项目。如果旧文件中没有运行器（例如 6.5），`--remove-orphans` 会删除运行器的容器：

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

回到 7.8.0 到 7.10.x 时，您可以保留升级之后保存的内容：跳过步骤 3。此时角色、类别和常量为备份中的内容。运行器镜像没有 7.8.0 之前的版本：较旧的 `docker-compose.yml` 使用 `ansibleforms-rte-full` 运行其 `rte` 服务。

**视频**：[如何升级 AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
