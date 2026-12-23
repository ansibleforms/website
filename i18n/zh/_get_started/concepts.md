---
layout: default
title: "概念"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# 概念
{: .no_toc }

本文档中使用的术语，每个都链接到其页面
{: .fs-6 .fw-300 }

---

## 术语表

按字母顺序排列的术语：

| 术语 | 含义 |
|---|---|
| **[AnsibleForms 运行器](rte/runner/)** | 运行 playbook 和工作流的运行器，在应用中类型为 **AnsibleForms**；它让每个作业在各自的容器或 pod 中运行 |
| **[审批点](forms/approval.html)** | 作业中的一次暂停，直到有足够的审批人批准，或其中一人拒绝 |
| **[构建器](rte/builder.html)** | 构建设计器中定义的执行环境并将其镜像推送到镜像仓库的服务；它不运行作业 |
| **[类别](repositories/categories.html)** | 表单页面上表单树中的一个分组，保存在 `controller_categories:` 下 |
| **[配置种子](seed/)** | 一个 YAML 文件（`CONFIG_SEED_PATH`），用于声明运行器和凭据等管理对象 |
| **[git 中的配置](repositories/config-as-code.html)** | 配置即代码：保存在 git 仓库中的设置、访问和连接，双向读取和写入 |
| **[常量](repositories/constants.html)** | 每个表单都可以在占位符 `$(NAME)` 中引用的值，保存在 `controller_constants:` 下 |
| **[控制器](how-it-works.html#architecture)** | AnsibleForms 服务器：Web 界面、API 及其背后的数据库；它把每个作业交给运行器，自身不运行任何 playbook |
| **[凭据](credentials.html)** | 一份已存储的登录信息，用 `ENCRYPTION_SECRET` 加密：用户名和密码（以及主机、端口、数据库），或者从 7.3.0 起，某个服务的地址和密钥，例如 LDAP 目录、SSO 提供商、运行器或 HashiCorp Vault |
| **[设计器](designer/)** | 用于编辑类别、常量、表单、playbook、清单、变量文件、工作流和执行环境的浏览器编辑器，同一时间只能一人使用 |
| **[执行环境](runtime-environments.html)** | 简称 EE：作业运行所在的镜像，包含 python、ansible-core 和集合（`ansibleforms-rte-full` 或您自己的镜像） |
| **[表达式](expressions/)** | 计算字段值的 JavaScript，在浏览器中（`runLocal: true`）或在服务器上运行 |
| **[Extravars](formfields/)** | 发送给 playbook 或模板的变量，由字段值构建 |
| **[表单](forms/)** | 一个 YAML 定义，用于收集输入并运行 playbook、模板或工作流 |
| **[表单字段](formfields/)** | 表单的一个输入项，例如 `text`、`enum` 或 `checkbox`；其值会成为一个 extravar |
| **[作业](jobs/)** | 表单的一次运行，带有其状态、extravars 和输出，保存在作业历史中 |
| **[加入令牌](runners/list.html#join-tokens)** | 一个令牌（`afj_...`），可立即批准新的运行器或构建器，无需等待管理员 |
| **[运行验证](launch-validation/)** | 服务器自身对每次运行及其规则和 extravars 的检查，无论由谁发送 |
| **[Node 运行器](rte/run.html)** | 第一个 AnsibleForms 运行器，即以 `AF_ROLE=rte` 启动的服务器，在它自己的容器内运行每个 playbook；已弃用，将在 8.0 中移除 |
| **[通知通道](notification-channels.html)** | 通知和审批请求的发送目标：邮件服务器、Slack 或 Teams 频道、Telegram 聊天或 Webhook |
| **[持久化文件夹](customization/paths.html)** | 存放 AnsibleForms 在重启和升级后必须保留的文件的文件夹 |
| **[占位符](expressions/placeholders.html)** | 写作 `$(name)` 的引用，会被替换为另一个字段、常量或当前用户的值 |
| **[镜像仓库](registries.html)** | 执行环境的镜像推送到和拉取自的容器镜像仓库 |
| **[仓库](repositories/)** | AnsibleForms 克隆并保持最新的 git 远程仓库，用于其用途类型所指定的表单、playbook 或设置 |
| **[角色](repositories/roles.html)** | 一组用户和组；表单列出可以查看和运行它的角色，`default` 表示所有人 |
| **[角色选项](repositories/role-options.html)** | 角色的一个开关，允许其成员使用某项功能，例如 `showDesigner` 或 `allowJobRelaunch` |
| **[运行器](runners.html)** | 作业运行的地方，在 **连接 > 运行器** 下添加：AnsibleForms 运行器用于 playbook，AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins 用于模板和作业。表单用 `runner:` 选择一个运行器，否则在其类型的默认运行器上运行 |
| **[调度](jobs/schedules.html)** | 设定为稍后运行的表单，在选定的时间运行一次，或反复运行 |
| **[密钥库](secret-stores/)** | 与 HashiCorp Vault 或 CyberArk 的连接，为凭据提供用户名和密码 |
| **[子表单](forms/subform.html)** | 一组可复用的字段，描述 `list` 字段的行或 `yaml` 字段的对象 |
| **[Worker](production/scaling.html#roles)** | 控制器的后台工作，例如调度、备份和仓库同步；有多个控制器节点时，它是一个独立的进程 |
| **[工作流](workflows/)** | 由 playbook、审批和其他工作流组成的图，按成功、失败或始终相连，采用 AWX 的语法 |
{: .terms }
