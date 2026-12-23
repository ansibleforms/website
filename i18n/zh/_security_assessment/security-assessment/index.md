---
layout: default
title: "概述"
nav_order: 1
permalink: /security-assessment/
redirect_from:
  - /security/
translated_from: 774a3b94cf9aa1d36e8ca2515ecbf85aafbc2699
---

# 安全评估
{: .no_toc }

面向安全审查：安全措施、开发流程和安全公告
{: .fs-6 .fw-300 }

---

## 简而言之

AnsibleForms 运行 playbook 并保管其凭据，因此它是您信任链的一部分：

* 它是**自托管**的：运行在您的基础设施上，数据保存在您的数据库中，不向开发者发送任何内容。
* 它是**开源**的（GPL-3.0）：代码、其流水线以及每条公告都是公开的。
* 每个存储的机密都经过**加密**，每项变更都经过**审计**，每个请求都会检查**角色**。
* 漏洞**私下报告**，在每个受支持的版本中修复，并**公开发布**。

---

## 本节内容

这些页面回答安全审查中的问题，从设计到 CVE 列表：

| 页面 | 涵盖内容 |
|---|---|
| [加固](../security/hardening.html) | 加强实例的安全：管理员账户、登录限制、表达式、作业数据和角色选项 |
| [安全措施](measures.html) | 登录、权限、存储的机密、审计记录、浏览器、服务器、连接和容器 |
| [安全开发](development.html) | 变更如何审查和测试、代码和依赖分析、镜像如何构建、受支持的版本 |
| [报告漏洞](reporting.html) | 如何私下报告问题，以及之后会发生什么 |
| [安全公告](advisories.html) | 每个已公布的漏洞，及其 CVE、严重程度和修复版本 |
| [评估常见问题](faq.html) | 对安全问卷中最常见问题的简短回答 |

如果要保护实例而不是评估它，请从[加固](../security/hardening.html)开始，然后阅读 [HTTPS](../security/https.html) 和[加密密钥](../security/secrets.html)。
