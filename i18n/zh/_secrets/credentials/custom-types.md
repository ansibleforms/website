---
layout: default
title: "自定义凭据类型"
parent: "凭据"
nav_order: 4
translated_from: 829d0978737613bec8d6dd625ffaaa1d61ab4214
---

{% raw %}
# 自定义凭据类型
{: .no_toc }

定义您自己的凭据需要填写什么，以及作业从中得到什么
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员和表单设计者：从 7.15.0 起，可以为[内置类型](types.html)未涵盖的服务创建凭据类型。

---

## 工作原理

凭据类型规定其凭据需要填写哪些字段，以及作业如何得到这些值。类型在设计器中创建并保存在 git 中，格式与 AWX 的自定义凭据类型相同。

1. 在[仓库](../repositories/config-as-code.html#the-usage-types)的用途选项卡中勾选 **凭据类型**。可以有多个仓库勾选它。
2. 打开 **设计器 &gt; 凭据类型**，选择 **新建凭据类型**，添加字段和作业得到的内容，然后保存并推送。预览会同时显示这两部分。
3. 在[凭据页面](list.html)上，添加对话框现在会按名称列出该类型。填写其字段。
4. 像其他凭据一样，在表单的 `credentials` 中引用它：

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## 定义类型

设计器会为您写好这些内容，YAML 导入也接受从 AWX 导出的类型。文件可以使用任意名称，放在仓库的任意文件夹中：

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| 键 | 含义 |
|---|---|
| `name`, `description` | 添加对话框中显示的名称，以及可选的说明 |
| `inputs.fields` | 凭据需要填写的内容。`type` 为 `string`（默认）或 `boolean`；`secret`、`multiline`、`choices`、`default` 和 `help_text` 均为可选 |
| `inputs.required` | 不能留空的字段 |
| `injectors` | 除这些值之外作业得到的内容，参见[作业得到什么](#what-a-job-gets) |

---

## 作业得到什么

playbook 始终以表单给凭据起的名称得到这些值：在示例中为 `{{ snow.host }}`。类型还可以添加三种内容：

| 部分 | 提供的内容 | 运行器 |
|---|---|---|
| `extra_vars` | playbook 的变量 | 全部 |
| `env` | playbook 的环境变量 | 仅 AnsibleForms |
| `file` | 文件，仅供该作业使用，作业结束时删除 | 仅 AnsibleForms |

在这些文本中，`{{ host }}` 是字段的值，`{{ tower.filename }}` 是文件的路径，`template.ca` 的路径则为 `{{ tower.filename.ca }}`。一个文件可以引用另一个文件的路径。在 AWX、Semaphore、Rundeck 或 Jenkins 运行器上，作业运行时没有环境变量和文件，其输出会说明这一点。

---

## 注意事项

以下规则可避免作业使用错误的登录信息运行：

- **机密**：机密字段加密存储，不再显示，并在作业输出中被遮盖，无论其名称是什么。
- **使用中的类型** 不能重命名或移除，其仓库不能删除或停用。
- **作业会停止** 并说明原因：类型已不存在、必填字段没有值，或其两个凭据为同一变量设置了不同的值。
- **被拒绝的变量**：类型不能设置会改变 playbook 或应用运行方式的变量，例如 `PATH`、`LD_*`、`PYTHON*`、`ANSIBLE_*` 或应用自身的变量。
- **来自 AWX 的类型**：不支持过滤器和 `{% if %}`；包含它们的类型会被拒绝并给出消息。
- **密钥库**：自定义凭据保存自己的值，不从[密钥库](../secret-stores/)读取。
- **较旧的运行器**（7.15.0 之前）只拒绝需要环境变量或文件的作业。
- **运行器丢失**：恢复运行器已丢失的 playbook 时，其文件会在新路径重新创建。请每次都使用类型的变量，而不要使用通过 `set_fact` 保存的路径副本。
{% endraw %}
