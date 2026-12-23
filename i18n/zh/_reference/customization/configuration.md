---
layout: default
title: "配置"
parent: "环境变量"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# 配置
{: .no_toc }

配置种子、配置的保存位置、git 和 ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

修改这些变量，以决定配置的来源：配置种子、数据库、git 或 ytt 模板。

---

## 示例

应用一个挂载的配置种子，并每五分钟检查一次。在 `docker-compose.yml` 中：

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

## 角色、类别和常量的存放位置

角色、类别和常量各自从自己的文件中读取，顺序如下：

1. 具有 **角色**、**类别** 或 **常量** 用途类型的仓库：其中给出 `controller_roles:`, `controller_categories:` 或 `controller_constants:` 的文件，否则为其根目录下以前的合并文件（已弃用）。
2. 否则，其本地文件夹中给出该键的文件：[`ROLES_PATH`](paths.html#env_ROLES_PATH)、[`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) 或 [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH)。
3. 否则，`config.yaml` 中剩余的内容（已弃用，见下文）。

参见 [git 中的配置](../repositories/config-as-code.html#roles-categories-and-constants)、[角色](../repositories/roles.html)、[类别](../repositories/categories.html) 和 [常量](../repositories/constants.html)。

### config.yaml 已弃用
{: .no_toc }

自 7.11.0 起 `config.yaml` 已弃用，8.0 不再读取它。启动时，在创建还原点之后，应用会把其中的 `roles:`、`categories:` 和 `constants:` 连同注释移到 `ROLES_PATH` 的 `roles.yaml`、`CATEGORIES_PATH` 的 `categories.yaml` 和 `CONSTANTS_PATH` 的 `constants.yaml` 中。对 [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE) 保存在数据库中的副本也是如此。只有在没有仓库保存某个键、且其文件夹中还没有给出该键的文件时，才会移动该键。

无法移动的内容留在 `config.yaml` 中，并在 8.0 之前继续从中读取，服务器日志会说明这一点：ytt 模板，或应用无法写入的文件，例如从 ConfigMap 挂载的文件。请手动把这些键移到它们自己的文件中，或移到为它们使用的仓库中。

只要设置了 `CONFIG_PATH` 和 `ENABLE_CONFIG_IN_DATABASE`，启动时就会记录一条警告，每次调用 `PUT /api/v2/settings/importConfig` 和 `PUT /api/v2/settings/exportConfig` 也会如此。**设置 > 系统 > 常规** 不再有 **配置** 选项卡：**配置种子文件** 显示在其 **服务器** 选项卡上，页面打开时即显示该选项卡。

---

## 变量

本组的所有变量，包括其类型、默认值和描述：

{% include env_vars_table.html group="configuration" %}
