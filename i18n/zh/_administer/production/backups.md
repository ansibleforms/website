---
layout: default
title: "备份"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# 备份
{: .no_toc }

每晚备份、备份的内容、恢复，以及还需要保存什么
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 需要备份的内容

每晚备份涵盖数据库和设计器的本地文件。其余内容需要您自行复制：

| 内容 | 是否在每晚备份中 | 要做的事 |
|---|---|---|
| 数据库 | 是 | 无需操作 |
| 本地的表单、角色、类别、常量、工作流、变量文件和清单 | 是 | 无需操作 |
| 设置页面的环境文件 `.env` | 是，但不含其主密钥 | 保管好这些密钥，见下文 |
| `ENCRYPTION_SECRET` 和 `ACCESS_TOKEN_SECRET` | 从不，这是有意设计的 | 将它们保存在您的密钥管理器中：没有加密密钥，就无法读取备份中的凭据 |
| 备份本身 | 否：它们与实例位于同一个卷上 | 将 [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) 复制到另一台主机，或[下载](#download-and-import)备份 |
| 本地 playbook、上传的文件、证书和日志 | 否 | 备份[持久化文件夹](../how-it-works.html#in-the-persistent-folder)，或将 playbook 保存在仓库中 |
| SSH 密钥和已知主机 | 否 | 备份 [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) 的 `.ssh` 文件夹 |
| git 仓库的克隆 | 否：它们可以重新克隆 | **推送** 等待推送的内容，因为未推送的更改只存在于克隆中 |

使用 Docker Compose 项目时，复制整个 `data/` 文件夹即可包含所有文件，包括 SSH 密钥、自定义函数以及 Ansible 角色和集合。

---

## 每晚备份

AnsibleForms 每晚午夜自动备份，时区为 [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) 所设（默认为 UTC）。自 7.8.0 起，这是系统任务**备份数据库**，管理员可在**作业 > 系统**下修改其时间（[`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)）；参见[系统任务](../jobs/system-tasks.html)。以下设置控制备份：

| 变量 | 默认值 | 含义 |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | 备份写入的位置，每个备份一个带时间戳的文件夹 |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | 保留多少个自动备份（每晚备份和升级前的备份），`0` 表示全部保留；在 7.5 及更早版本中默认为 `7` |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | 导出数据库的命令 |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | 恢复时重放导出文件的命令 |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | 导出和恢复可以运行的时长 |

拥有 `allowBackupOps` 角色选项的用户也可以随时在 **备份** 页面上用 **创建备份** 创建备份。保留策略只删除这些自动备份，并且只有包含可用导出文件的备份才计入其中，因此连续几晚失败也绝不会把最后一个正常的备份挤掉。

在升级修改数据库之前，worker 会先创建一个常规备份，每个版本一次，名为 *Before the upgrade to &lt;version&gt;*。它会显示在 **备份** 页面上。从 7.15.0 起，保留策略将它与每晚备份一起计数和删除；此前它永远不会被删除。如果它失败（没有导出工具、 `BACKUP_PATH` 不可写），升级会停止并说明原因，因此应用永远不会在升级了一半的数据库上启动。 [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` 表示升级时不做备份。

这些命令可以是包装命令，例如 `docker exec <container> mysqldump`，只要其第一个词在本地存在。从 7.3.0 起，它们不经过shell 运行：引号和命令环境中的 `$NAME` 可以使用，但 `;`、`|`、`&&`、`>` 和 `<` 会被拒绝。

---

## 数据库权限

导出以 [`DB_USER`](../customization/server.html#env_DB_USER) 身份运行，所需权限不超过应用本身所需的权限：

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

导出使用 `--no-tablespaces`，因此不需要服务器级别的 `PROCESS` 权限，并且会跳过描述正在运行进程的表（`nodes`、`cache_epochs`、`designer_lock`、`runner_leases`、`runner_checks`）。恢复时以同一用户身份重放。当该用户对所有数据库都有权限（如 `root`）时，**状态** 页面会在其 **数据库用户** 检查项上显示警告。

---

## 备份的内容

每个备份是 `BACKUP_PATH` 下的一个文件夹，以其 UTC 时间戳（`YYYYMMDDHHmmss`）命名，包含：

| 文件 | 内容 |
|------|---------|
| `ansibleforms.sql` | `AnsibleForms` 数据库的导出：用户、组、凭据、作业、设置、审计记录 |
| `config.yaml` | [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) 处的文件，自 7.11.0 起已弃用，仅在其存在时 |
| `forms/` | [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) 处的文件夹 |
| `roles/`、`categories/`、`constants/` | [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH)、[`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) 和 [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) 处的文件夹，从 7.11.0 起 |
| `workflows/`、`vars/`、`inventories/` | [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH)、[`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) 和 [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) 处的文件夹，从 7.11.0 起 |
| `staging/` | [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) 处的文件夹，从 7.11.0 起 |
| `managed.env` | 设置页面写入的环境文件，不包括 `ENCRYPTION_SECRET`、`ENCRYPTION_SECRET_PREVIOUS` 和 `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | 备份的描述 |

每个文件夹都带有其符号链接，列在 `<folder>-links.json` 中；未设置或不存在的文件夹会被略过。备份页面为其中的每个文件夹显示一个字段。

[`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) 处的 playbook **不**在备份中：它们属于运行器，而且可能很大。请将它们放在仓库中，或自行备份该文件夹或持久卷。

导出失败的备份会被再次删除，并记录为错误。当没有备份或最新备份已超过两天时，**状态** 页面会发出警告；当最新备份没有可用的导出文件时，它会显示问题；它还会检查导出工具是否存在。

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) 则用于保留设计器的还原点（默认 60 天）。

---

## 下载和导入

备份以单个 `.tar.gz` 文件的形式，通过 **备份** 页面离开主机，并回到该主机或转到另一台主机：

| 操作 | 作用 |
|---|---|
| **下载** | 位于备份的行菜单及其页面上，从 7.4.0 起。将备份文件夹保存为 `ansibleforms-backup-<folder>.tar.gz`。 |
| **导入备份** | 位于列表上方，从 7.11.0 起。接受一个已下载的文件和一个可选的描述（会替换归档自带的描述），并将其作为新备份添加到列表中。此时尚未恢复任何内容。 |

导入的文件最大为 10 GiB，解压后最大为 20 GiB。不是由 AnsibleForms 创建的备份，或不含数据库导出文件的归档会被拒绝。这两个操作都会写入 [审计记录](../observability/audit-log.html)。下载的文件包含整个数据库以及环境文件及其中的其他凭据（例如 `DB_PASSWORD`），因此请像保护实例本身一样妥善保管。

---

## 恢复备份

在 [**备份** 页面](../gui/administration.html#restore) 进行恢复，并勾选 **恢复前先创建新备份**。恢复会：

* 重放 `ansibleforms.sql`，替换整个数据库；从 7.3.0 起，旧版本的备份随后会像新版本启动时一样再次升级，失败的补丁会被报告。从 7.14.0 起，备份中没有的、由更新版本添加的表会在该升级之前删除，否则 AWX 连接的令牌和邮件服务器的登录信息可能会丢失
* 备份中有 `config.yaml` 时将其复制回来，并用备份中的副本替换备份包含的每个文件夹：不在备份中的文件会被删除而不是保留，文件夹的链接和权限模式保持不变，复制失败时文件夹会回滚。备份不包含的文件夹保持原样，例如 7.11.0 之前只包含表单的备份
* **不会** 恢复 `managed.env`，因为它描述的是备份来源的主机。**恢复环境** 按钮可按需将其放回，并将当前文件保存为 `.env.bak`，之后需要重启。

要回到旧版本，请在运行 **该旧版本** 时恢复备份，或手动恢复，切勿使用新版本恢复，因为它会立即再次升级数据库：参见 [回到旧版本](../upgrading/index.html#going-back-to-an-older-release)。

没有可用导出文件的备份会被拒绝；从 7.14.0 起，导出文件被截断的备份也会在触及任何内容之前被拒绝。中途失败的恢复会使数据库只恢复了一部分：请在 AnsibleForms 重启之前修复原因并重新恢复。

创建备份时正在运行的作业恢复后会成为 `abandoned`，因为已经没有任何进程跟踪它们。

在新主机上，请在恢复之前设置相同的 `ENCRYPTION_SECRET`，否则保存的凭据无法解密。如果使用另一个密钥，参见 [恢复备份](../security/secrets/backups-and-loss.html#restoring-it)。
