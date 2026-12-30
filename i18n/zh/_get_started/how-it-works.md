---
layout: default
title: "工作原理"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# 工作原理
{: .no_toc }

安装由哪些部分组成、启动时发生了什么，以及数据保存在哪里
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 架构

控制器是一个 Node.js 服务器，提供 Web 应用和 REST API，后端为 MySQL 数据库。它从 YAML 文件读取表单，自身不运行任何东西：它把每个作业交给一个 [运行器](runners.html)。playbook 会交给一个 [AnsibleForms 运行器](rte/runner/)，它为每个作业在各自的容器中，从某个[执行环境](runtime-environments.html)的镜像运行 `ansible-playbook`；模板或作业则交给 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins：

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms 架构</title>
<desc id="afd-desc">浏览器和可选的 MCP 客户端与控制器通信。控制器把数据存储在 MySQL 和持久化文件夹中，并连接数据源、密钥库、git 仓库、登录提供商、通知通道、syslog 服务器、追踪收集器以及可选的模型提供商。它把每个作业交给一个运行器：playbook 交给一个或多个 AnsibleForms 运行器之一，每个运行器各通过一条 WebSocket 连接，运行器在每个作业一个的容器中运行 ansible-playbook 并把输出发回，容器来自某个执行环境的镜像；模板或作业则交给 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins。可选的 AnsibleForms 构建器从控制器接收构建任务，并构建执行环境的镜像。</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">浏览器</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">表单、设计器、作业、聊天</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP 客户端</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">可选</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">控制器</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web 应用和 REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">表单引擎、表达式</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">工作流、调度</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP 服务器（可选）</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">数据源</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">数据库、REST API、文件</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">密钥库</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git 仓库</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">表单、playbook、配置</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">登录提供商</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">通知通道</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">邮件、Slack、Teams、Webhook</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog、追踪收集器</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">日志、审计记录、追踪</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">模型提供商</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">可选，聊天助手</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">持久化文件夹</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">表单、playbook、角色</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">作业、设置、审计日志</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">运行器</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">AnsibleForms 运行器</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">一个或多个</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">作业容器</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">来自 EE 镜像</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">每个作业一个容器</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">作业、输出</text>
<text class="afd-s" x="448" y="364">通过 WebSocket 发送 playbook</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">AnsibleForms 构建器</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">可选，构建 EE 镜像</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

图中的每个组件都有各自的作用：

| 组件 | 作用 |
|---|---|
| **浏览器** | Vue Web 应用：表单、[设计器](gui/designer-and-git.html)、作业历史和设置 |
| **控制器** | 对表单求值、记录作业、运行工作流和调度、把每个作业交给其运行器并跟踪它，并提供 [REST API](api/) |
| **运行器** | 作业运行的地方，在 **连接 > 运行器** 下添加：表单用 `runner: <name>` 指定一个，或使用其类型的默认运行器（参见 [运行器](runners.html)） |
| **AnsibleForms 运行器** | 一个或多个 [AnsibleForms 运行器](rte/runner/)：每个运行器在每个作业一个的容器中运行 [ansible 表单](forms/ansible.html)，容器使用某个[执行环境](runtime-environments.html)的镜像及其 python 库和集合，并通过一条 WebSocket 把输出和最终状态发回控制器，不持有数据库凭据（参见[作业如何运行](run/)） |
| **AnsibleForms 构建器** | 可选：一个或多个 [构建器](rte/builder.html)，各自构建设计器中定义的 [执行环境](runtime-environments.html)，并将其镜像推送到 [镜像仓库](registries.html)，运行器再从那里拉取镜像 |
| **AWX** | 可选，一种运行器：[AWX 表单](forms/awx.html) 在其上启动作业模板或工作流模板，控制器跟踪其输出 |
| **AAP** | 可选，一种运行器：与 AWX 相同，用于 Red Hat Ansible Automation Platform |
| **Ascender** | 可选，一种运行器：与 AWX 相同，用于 Ascender |
| **Semaphore** | 可选，一种运行器：[Semaphore 表单](forms/semaphore.html) 在其上启动模板，控制器跟踪其输出 |
| **Rundeck** | 可选，一种运行器：[Rundeck 表单](forms/rundeck.html) 在其上启动作业，控制器跟踪其输出 |
| **Jenkins** | 可选，一种运行器：[Jenkins 表单](forms/jenkins.html) 在其上构建作业，控制器跟踪其输出 |
| **MySQL / MariaDB** | 保存作业及其输出、审计日志，以及控制器运行所用的用户、凭据和设置；只有控制器读写它 |
| **持久化文件夹** | 保存不在任何仓库中的文件，例如表单、playbook 和角色，以及仓库的克隆、日志和备份 |
| **数据源** | 填充字段：[数据库查询](formfields/enum.html)、[REST API](expressions/rest-apis.html)、文件和 [其他函数](expressions/remote.html) |
| **密钥库** | 在使用时提供凭据的用户名和密码，参见 [密钥库](secret-stores/) |
| **Git 仓库** | 以 YAML 文件的形式在版本控制下保存表单、playbook 和工作流，自 7.8.0 起还包括用户、凭据、运行器和设置（参见 [git 中的配置](repositories/config-as-code.html)） |
| **登录提供商** | 让用户登录：[LDAP、Entra ID 和 OIDC](authentication/)，以及本地用户 |
| **通知通道** | 传递 [通知](notifications/jobs.html) 和审批请求：[邮件、Slack、Microsoft Teams、Telegram 或 Webhook](notification-channels.html) |
| **Syslog 服务器** | 在日志和审计记录写入时接收它们，参见 [Syslog](production/logs.html#syslog) |
| **追踪收集器** | 可选，自 7.13.0 起：接收每个作业的 OpenTelemetry 追踪，参见 [追踪](production/tracing.html) |
| **MCP 客户端、聊天** | 可选，默认都关闭：[MCP 服务器](mcp/) 和 [聊天助手](chat/)，后者需要模型提供商 |

默认情况下，一个容器运行控制器，连同 Web 应用和后台任务，旁边是一个 AnsibleForms 运行器。如需在负载均衡器后面运行多个应用节点并由一个 worker 运行后台任务，请参见[扩展](production/scaling.html)；如需更多运行器，请参见[多个运行器](rte/several.html)。

### 构建技术

每个部分都基于以下组件构建：

| 部分 | 技术 |
|---|---|
| **控制器** | Node.js 和 Express |
| **数据库** | MySQL 或 MariaDB |
| **Web 界面** | Vue 3，搭配 Bootstrap 5 和 Font Awesome |
| **AnsibleForms 运行器** | Go，用 Docker、Podman 或 Kubernetes 运行每个作业 |
| **AnsibleForms 构建器** | Go，使用 BuildKit 构建镜像 |

---

## 启动表单时发生了什么

无论来自浏览器还是来自 [REST API](api/jobs.html)，一次启动都会经过相同的步骤：

1. **加载**：控制器从文件中读取表单，只发送用户的 [角色](repositories/roles.html) 所允许的表单，并对服务器端表达式求值
2. **提交**：浏览器把字段值转换为 extravars，并发送到 `POST /api/v2/job`
3. **检查**：控制器按用户的角色重新加载表单，在开启 [运行验证](launch-validation/) 时检查这些值
4. **记录**：作业以 `running` 状态存储，AnsibleForms 告诉 playbook 的作业信息（其 ID、表单、用户、版本）以 `__ansibleforms__` 添加到 extravars 中
5. **审批**：带有 [`approval`](forms/approval.html) 点的表单会等待审批人接受该作业
6. **凭据**：对于 playbook，由控制器（而不是运行器）从数据库或 [密钥库](secret-stores/) 读取表单的凭据
7. **运行**：作业交给其运行器，即表单用 `runner:` 指定的运行器或其类型的默认运行器。对于 playbook，控制器通过运行器的 WebSocket 把作业发送给其 AnsibleForms 运行器，凭据以只有该运行器能打开的方式密封，由运行器在一个新容器中运行 `ansible-playbook`（参见[作业如何运行](run/)）；模板或作业则由 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins 运行。[工作流](workflows/) 会运行其节点，每个节点都作为一个独立的作业在其自己的运行器上运行
8. **跟踪**：控制器在输出到达时把它保存到数据库中，对于 playbook 由运行器通过其套接字发送，对于其他运行器则从它们那里读取。自 7.12.0 起，开启 [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET)（默认关闭）后，AWX、AAP 和 Ascender 会通过其 websocket 推送每次变化，而无需轮询。表单页面每两秒重新读取一次作业，作业页面则在控制器通知每次变化时实时跟踪
9. **结束**：作业获得最终状态，如果表单有要求，其 [`notifications`](notifications/jobs.html) 会通过邮件以及 [通知通道](notification-channels.html) 发出

---

## 数据存储在哪里

有些内容只保存在文件中，有些只保存在 MySQL 数据库中。用户、连接、调度和大多数设置在数据库中，也可以保存在 git 中：

| 内容 | 在文件中 | 在 MySQL 数据库中 |
|---|---|---|
| 表单、playbook、工作流、清单、变量文件、角色、类别和常量 | 始终：在 [git 仓库](repositories/) 或持久化文件夹中 | 否 |
| 在设计器中定义的 [执行环境](rte/designer.html) | 始终：在 git 仓库中 | 否 |
| 用户、组、凭据、密钥库、数据库、运行器、调度、通知通道、登录方式和外观 | 当 git 仓库 [用于它们](repositories/config-as-code.html) 时，自 7.8.0 起 | 始终：控制器运行所用的副本 |
| **常规**、**作业**、**安全** 和 **MCP** 设置、SSH 密钥以及已知主机 | 始终：在服务器的 `.env` 和 SSH 文件夹中，以及在用于它们的 git 仓库中 | 仅 **公共根 URL** |
| 作业、输出、审批、保存的作业、API 令牌和审计日志 | 否 | 始终 |

### 在 git 中
{: .no_toc }

仓库以 YAML 文件保存每种对象，双向读取和写入：拉取会把文件中的更改带入数据库，在应用中保存则会把更改写回文件，更改在文件中等待，直到 **推送** 将其发送到 git。此时由文件决定对象的内容，数据库则保存实际运行的副本，以及永远不会进入 git 的内容。例如，调度的表单和时间安排在文件中，而其上次运行和状态只在数据库中。如果没有用于这些对象的仓库，它们就只存在于数据库中。

git 从不保存密钥：文件指定一个变量，例如 `${LDAP_BIND_PASSWORD}`，其值由服务器自己保存，在数据库中加密（参见 [来自环境的密钥](secrets-from-the-environment.html)）。[配置种子](seed/) 是在文件中声明这些对象的另一种方式，每次启动时都会应用。

### 在数据库中
{: .no_toc }

它是 MySQL 数据库 `AnsibleForms`，在首次启动时创建，除非 `ALLOW_SCHEMA_CREATION` 为 `0`。最后一列说明 git 仓库还可以保存哪些内容：

| 内容 | 内容 | 也在 git 中 |
|---|---|---|
| **作业** | 每个 [作业](jobs/)，包括其状态、extravars 和输出 | 否 |
| **审批** | 谁 [批准或拒绝](forms/approval.html) 了作业，以及 [委托](profile/approvals/delegating.html) | 是，委托 |
| **保存的作业** | 用户 [保存](jobs/stored-jobs.html) 以便再次加载的表单值 | 否 |
| **调度** | [调度](jobs/schedules.html)，及其上次运行和状态 | 是，不含上次运行和状态 |
| **用户和组** | 本地 [用户和组](users-and-groups.html)（密码已哈希），以及上次所见的 LDAP 和 SSO 用户 | 是，不含其密码；对于 LDAP 或 SSO 用户，仅包含描述和被阻止的登录 |
| **凭据** | [凭据](credentials.html)，其密钥使用 [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) 加密 | 是，不含其密钥 |
| **连接** | 运行器、密钥库、数据库、镜像仓库、仓库、通知通道、syslog 服务器和追踪收集器 | 是，不含其密钥 |
| **登录方式** | [LDAP 和 SSO](authentication/) 设置 | 是，不含其密钥 |
| **外观** | [外观](appearance.html) 设置、标签和公告 | 是 |
| **免责声明** | [免责声明](disclaimer.html) 的各个版本，以及谁接受了它们 | 是，各个版本 |
| **API 令牌** | 用户创建了哪些 [API 令牌](profile/api-token.html)（不含令牌本身），以及提前结束的会话 | 否 |
| **审计日志** | 谁在何时更改了什么（参见 [审计日志](observability/audit-log.html)） | 否 |

### 在持久化文件夹中
{: .no_toc }

它保存不在任何仓库中的内容，以及服务器为自己写入的内容。它在镜像中为 `/app/dist/persistent`，从源码运行时为 `server/persistent`；每个路径都有自己的 [变量](customization/paths.html)：

| 默认路径 | 变量 | 内容 |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | 没有仓库保存的角色（参见 [角色](repositories/roles.html)） |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | 没有仓库保存的类别（参见 [类别](repositories/categories.html)） |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | 没有仓库保存的常量（参见 [常量](repositories/constants.html)） |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | 表单文件，`.yaml` 或 `.yml`，可以放在子文件夹中 |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | 表单加载的变量文件 |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | [工作流](workflows/)文件 |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | 清单 |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | `ansible` 表单的 playbook 及其工作目录 |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | git 仓库的克隆，及其包含的文件 |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | 在设计器中保存但尚未推送到其仓库的表单 |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | 设计器在保存前创建的副本 |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | 数据库备份 |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | 通过 `file` 字段上传的文件 |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | 每天一个日志和一个错误日志，`ansibleforms.<date>.log` 和 `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | `HTTPS` 为 `1` 时使用的证书和密钥 |
| `.env` | | 从设置页面保存的环境变量（除非 `ALLOW_ENV_EDIT` 为 `0`） |

生成的 SSH 密钥位于 [`HOME_PATH`](customization/paths.html#env_HOME_PATH) 中，默认在持久化文件夹之外。要备份所有这些内容，参见 [备份](production/backups.html)。
