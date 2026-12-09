---
layout: default
title: 配置
parent: 环境变量
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# 配置
{: .no_toc }

配置种子、设计器内容的保存位置、git 和 ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

修改这些变量，以在配置种子中声明配置，并使用 git 或 ytt 模板。

---

## 示例

应用一个挂载的配置种子，每五分钟检查一次。在 `docker-compose.yml` 中：

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

无效的种子会导致服务器无法启动。文件格式参见 [配置种子](../seed/)。

---

## 设计器内容的保存位置

从 7.11.0 起，设计器的内容保存在数据库中：表单、角色、类别、常量、工作流、变量文件、清单和执行环境。Playbook 仍是文件，位于 [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) 或仓库的工作树中。

| 内容 | 来源 |
|---|---|
| 仓库的文件 | 其工作树，每次 clone、pull 和 push 之后读入数据库。在设计器中保存时也会把文件写入工作树，因此 **推送** 会提交它 |
| 本地文件 | 仅在数据库中。每个文件保留最近十个版本，设计器的 **恢复** 可从备份中把它们恢复 |

本地清单和变量文件在每次更改时也会写入 [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) 和 [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH)，供与应用共享文件的运行器以及按路径读取它们的 playbook 使用。

### 升级到 7.11.0
{: .no_toc }

7.11.0 首次启动时，会在升级备份之后一次性导入以前的内容：

1. 基础配置：已保存在数据库中时用其数据库副本，否则用表单仓库的 `config.yaml`，再否则用 `CONFIG_PATH` 处的文件。其中的角色、类别和常量成为本地文件 `roles.yaml`、`categories.yaml` 和 `constants.yaml`，除非已有仓库提供该键。
2. 本地文件夹：`FORMS_FOLDER_PATH`（没有仓库用于表单时）、`VARS_FILES_PATH`、`INVENTORY_PATH`、`WORKFLOWS_PATH`、`CATEGORIES_PATH` 和 `CONSTANTS_PATH`。
3. 在 `FORMS_STAGING_PATH` 中等待的表单，移入第一个表单仓库。

磁盘上的内容不会被删除，导入也不会再次运行。`CONFIG_PATH`、`ENABLE_CONFIG_IN_DATABASE`、`FORMS_FOLDER_PATH`、`FORMS_STAGING_PATH`、`WORKFLOWS_PATH`、`CATEGORIES_PATH`、`CONSTANTS_PATH` 和 `OLD_BACKUP_DAYS` 已弃用：只要设置了其中之一，服务器启动时就会记录警告，它们将在 8.0 中移除。设置 > 常规不再有 **配置** 选项卡；**配置种子文件** 在其 **服务器** 选项卡中。

`GET /api/v2/settings/config` 仍以 `config_yaml` 返回角色，供设置 > 角色使用；`PUT /api/v2/settings/importConfig`、`PUT /api/v2/settings/exportConfig` 和 `GET /api/v2/config/mode` 返回 `410 Gone`。

---

## 变量

本组的所有变量，包括其类型、默认值和描述：

{% include env_vars_table.html group="configuration" %}
