---
layout: default
title: "从源码安装"
parent: "升级"
nav_order: 5
translated_from: 8472071e9dd92026454870d8159ef3c1039cdad0
---

# 从源码安装
{: .no_toc }

升级从源码构建的安装
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

从源码构建的安装通过检出新版本、重新构建并重启应用来升级。您的设置、表单、playbook、证书和日志存储在 `server/persistent` 中，Git 和构建都不会修改它。

---

## 升级之前

做好升级准备，以便出现问题时可以回退：

* 在 **设置 → 备份** 下 **进行备份**。新版本会在首次启动时升级数据库 schema。
* **阅读 [更新日志](../changelog)** 中从您的版本到新版本之间的各个版本。
* **要迁移到新的主版本？** 请先遵循 [升级到 v7](../upgrade-7.html)。
* **检查 Node.js 版本**，即构建新版本所用的版本：在步骤 1 的 `git fetch` 之后，`git show <version>:.nvmrc` 会显示它。
* **安装 MariaDB 客户端**（`mariadb-client`，在 RHEL 上为 `mariadb`），如果尚未安装：备份需要它，而且 AnsibleForms 在创建备份之前不会升级数据库。
* **从 6.5 升级？** playbook 在单独的运行器上运行：另请参见 [从 6.5 到 7](#from-65-to-7)。

---

## 从 6.5 到 7

6.5 在应用内运行 playbook；7 在运行器（第二个进程）上运行它们。除下面的步骤之外，还需执行一次以下操作：

1. 在停止 6.5 之前，安装 MariaDB 客户端和 `sshpass`，进行备份，并保留整个 `persistent` 文件夹的副本。备份不包含 playbook、证书和 `persistent/.env`：

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. 迁移到新版本的 Node.js 版本，用 `pm2 stop ansibleforms` 停止应用，然后执行下面的步骤 1 和 2
3. 在首次启动之前，在 `persistent/.env` 中添加 `RTE_TOKEN` 和 `CONFIG_SEED_PATH`，并创建配置种子 `persistent/seed.yaml`，两者都按 [安装](../installation/from-source.html#run) 所示进行
4. 代替下面的步骤 3，先启动应用，然后首次启动运行器：

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

仍在使用默认密码的管理员需要在下次登录时设置新密码。`ADMIN_PASSWORD` 不会更改已存在的管理员。

---

## 1. 获取新版本

获取版本标签并检出您想要的版本。版本标签带有版本号，`git tag` 会列出它们；`main` 分支可能包含尚未发布的更改：

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. 重新构建

按照与安装时相同的三个步骤重新构建。首先重新构建 client：

```bash
cd client
npm ci
npm run build
```

然后更新 server 的依赖：

```bash
cd ../server
npm ci --omit=dev
```

最后再次把重新构建的 client 复制到 server 的 `views` 文件夹中：

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

把仓库根目录的 `.env.example` 与您的 `persistent/.env` 进行比较，以加入该版本新增的设置。

---

## 3. 重启

重启应用及其运行器，即 [Node 运行器](../rte/run.html)（以 `AF_ROLE=rte` 启动的同一个 server），以加载新代码。数据库 schema 会在首次启动时升级：

```bash
pm2 restart ansibleforms ansibleforms-rte
```

如果从 7.2 升级，运行器原先以数据库模式运行，带有数据库设置和 `RTE_URL`，该模式在 7.3.0 中弃用，并在 8.0.0 中移除。请以入站模式重新启动它，并在种子中或 **连接 → 运行器** 下用一个 AnsibleForms 凭据声明它，具体参见 [安装](../installation/from-source.html#run)：先执行 `pm2 delete ansibleforms-rte`，再执行其 `pm2 start` 命令。

如果您不使用 PM2 运行应用，请停止 `npm run start` 和运行器的进程，然后再次启动它们。

---

## 4. 检查升级

在应用启动时跟踪其日志：

```bash
pm2 logs ansibleforms
```

仅凭版本号无法判断数据库是否已升级。升级完成后，以下命令会返回 `{"status":"ready"}`，请使用您的安装的地址和端口：

```bash
curl -k https://localhost:8443/api/v2/ready
```

在 AnsibleForms 中，**帮助 → 关于** 显示正在运行的版本，**可观测性 → 概览 → 状态** 显示数据库、schema 以及 AnsibleForms 所依赖的其他系统的健康状况。

---

## 回滚

回到 **7.11.0 或更高版本** 只需要旧的代码：用 `git checkout <version>` 检出您之前运行的版本（即 **帮助 → 关于** 当时显示的版本），然后按步骤 2 和 3 重新构建并重启。

回到 **更旧的版本** 还需要升级之前创建的备份（参见 [回到旧版本](index.html#going-back-to-an-older-release)）：

1. 用 `pm2 stop ansibleforms ansibleforms-rte` 停止两个进程，检出旧版本，并按步骤 2 重新构建
2. 清空数据库并加载备份，其中 `<folder>` 是该备份的文件夹，并使用 `persistent/.env` 中的数据库用户：

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   如果使用自有证书的 MySQL 服务器因 `self-signed certificate in certificate chain` 被拒绝，请添加 `--ssl-verify-server-cert=OFF`
3. 恢复备份中的配置和表单，并删除 7.11.0 新增的 `roles` 文件夹（回到 7.9.0 之前的版本时，还要删除 `categories` 和 `constants`）：

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. 用 `pm2 restart ansibleforms ansibleforms-rte` 再次启动两个进程

**回到 6.5** 时，由于它没有运行器，并且会拒绝 7 的配置种子，还要在启动应用之前删除运行器：先执行 `pm2 delete ansibleforms-rte`，再执行 `pm2 save`。从 `persistent/.env` 中删除 `RTE_TOKEN` 和 `CONFIG_SEED_PATH`；如果 `ENCRYPTION_SECRET` 是您在 7 中添加的，也请将其删除：备份中的密码是在没有它的情况下加密的。
