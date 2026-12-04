---
layout: default
title: 作业如何运行
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# 作业如何运行
{: .no_toc }

从启动的表单到运行时环境镜像的容器
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：AnsibleForms 的作业在哪里运行，以及本节中把作业送到那里的三个部分。

---

## 从表单到容器

启动的表单成为一个作业，作业从控制器到它运行的 playbook 要经过三步：

1. **控制器**：它检查表单、保存作业，并把作业交给一个运行器，即表单指定的运行器或其类型的默认运行器
2. **运行器**：用于 playbook 和工作流的 AnsibleForms 自带运行器，或 AWX、AAP、Ascender、Jenkins、Rundeck 或 Semaphore
3. **容器**：AnsibleForms 的运行器为作业启动一个使用某个运行时环境镜像的容器，作业结束时删除

控制器本身不运行任何 playbook。已弃用的 Node 运行器则在它自己的容器中运行每个 playbook，其镜像此时就是
运行时环境；其他产品的运行器则按该产品的方式运行其模板和作业。

---

## 本节内容

本节的每一组介绍其中一个部分：

| 组 | 内容 |
|---|---|
| [运行器](../runners.html) | 运行器的类型、添加运行器和批准请求加入的运行器，以及运行器的设置 |
| [AnsibleForms 运行器](../rte/runner/) | AnsibleForms 自带的运行器：其模式和设置，在 Docker、Podman 或 Kubernetes 上，以及多个运行器 |
| [运行时环境](../runtime-environments.html) | 作业的镜像包含什么、在设计器中定义运行时环境、构建器、镜像仓库 |
