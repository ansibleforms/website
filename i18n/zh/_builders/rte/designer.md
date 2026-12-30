---
layout: default
title: "在设计器中"
parent: "执行环境"
nav_order: 2
translated_from: 0ca880ea6918df0b1248499bd5d03b7ec7e66c7a
---

# 设计器中的执行环境
{: .no_toc }

在设计器中定义执行环境，保存在 git 中，然后构建它
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向表单作者和管理员：从 7.9.0 起，描述您的 playbook 需要的镜像，并让构建器来构建它。

---

## 在设计器中构建

从 7.9.0 起，您可以在设计器中描述执行环境；[构建器](builder.html) 构建其镜像，推送并签名。

1. 为一个仓库设置用途 **执行环境**（**设置 > 连接 > 仓库**）；它保存这些定义。
2. 打开设计器的 **执行环境**，点击 **新建执行环境**，为其命名，然后在 **可视化** 或 **YAML** 中填写。
3. **保存**，然后 **推送** 将其提交到仓库，再 **构建**：构建是 **作业** 页面上的一个作业，可实时查看其日志。

每个执行环境都基于应用所属版本的 `ansibleforms-rte-base` 构建，因此标签为 `app` 且镜像是为旧版本构建的执行环境，会列在编辑器上方的提示中，并带有 **重新构建**。**构建** 需要一个在线的构建器；定义自上次成功构建后有变化时，它会变为橙色。

表单通过指定 `executionEnvironment: rte-netapp`，让其作业在有成功构建的执行环境中运行，前提是运行器让每个作业在各自的容器中运行（参见[其执行环境](../forms/ansible.html#its-execution-environment)）。它通过最近一次成功构建的作业找到镜像，从 7.14.0 起，只要该环境存在，该作业就会[保留](../jobs/cleanup.html#job-retention)。

---

## 定义

每个执行环境是仓库中以其名称命名的独立文件夹，只保存其定义：

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

它的 `execution_environment.yaml` 在 `runner_execution_environments:` 下列出镜像中包含的内容：

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

除名称外的每个键都可以省略，但构建需要 `registry`；**YAML** 选项卡的工具栏可在对话框中设置每个部分。

7.10.0 之前的键是 `runner_rte:`，现在仍可读取：设计器保存文件中的条目时会将其重命名。7.11.0 之前文件名为 `rte.yaml`，现在同样会被读取。

| 键 | 含义 |
|---|---|
| `name` | 执行环境的名称，也是其文件夹和镜像的名称：小写字母、数字、点、短横线和下划线 |
| `arch` | `all` 表示与已发布镜像一样，为 amd64 和 arm64 生成一个镜像，或仅 `amd64` 或 `arm64`；省略时为 `all`。与构建器主机不同的架构需要 [该主机上的 QEMU](builder/architectures.html) |
| `python` | 镜像运行的 python，3.11 到 3.15；省略时为 3.15 |
| `ansible_core` | 可在该 python 上运行的 ansible-core 发行版（`2.22`）或版本（`2.22.0`）；省略时为可运行的最新版本 |
| `ansible_collections` | 集合，每个都有其 `name`（namespace.name）、可选的 `version`（省略时为最新版本）和可选的 `source`，即集合所来自的 Galaxy 服务器。每个集合自身需要的内容，即其 `requirements.txt` 和 `bindep.txt`（或其 `meta/execution-environment.yml`），会与它一起安装，与 ansible-builder 的做法相同 |
| `python_packages` | Python 包，写成 `requirements.txt` 的行；以 `-` 开头的行，即 `-r` 或 `--index-url` 之类的选项，会被拒绝 |
| `os_packages` | Debian 13（trixie）的软件包 |
| `registry` | `name`：[连接 > 镜像仓库](../registries.html)中的一个镜像仓库，保存其地址、TLS 检查和登录信息；`path`：镜像在其中的路径，省略时为其名称；`tag`：`app` 表示应用的版本（`7.9.0`），让重新构建跟随每次升级，或使用您自己的标签 |
| `sbom` | 随镜像一起推送软件物料清单；省略时开启，`false` 表示不推送 |
| `sign` | `credential`：一个 **签名密钥** 凭据，构建器用它通过 cosign 3 为镜像签名；用 cosign 3 的 `cosign verify --key <public key>` 验证（cosign 2 无法读取其签名） |

Dockerfile、`ansible.cfg` 和 requirements 文件在每次构建时根据定义和应用的版本重新生成，因此它们在仓库中永远不会过时。**文件** 选项卡按构建器收到的样子显示它们。

---

## 执行环境部分

该部分与其他部分一样，有设计器的文件浏览器和编辑器。浏览器列出每个定义，其标题栏中有 **新建执行环境**。**可视化** 选项卡显示执行环境所基于的 **基础镜像**，**YAML** 选项卡带有文本编辑器的按钮，**验证** 检查当前打开的 YAML。工具栏的 **导入** 会添加某个 YAML 文件中的定义。执行环境的历史就是其文件的 git 历史，每个版本都显示其条目（参见[设计器](../designer/)）。

两个 [角色选项](../repositories/role-options.html) 决定谁可以修改和构建它们：`allowRteDesign`（默认开启）用于编辑定义，`allowRteBuild`（默认仅管理员拥有）用于构建。没有前者时，该部分为只读。
