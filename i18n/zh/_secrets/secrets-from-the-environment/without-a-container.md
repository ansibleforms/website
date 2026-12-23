---
layout: default
title: "不使用容器"
parent: "来自环境的密钥"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# 不使用容器
{: .no_toc }

原生安装、您自己的服务，或 shell
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：作为独立进程运行的服务器，从其服务或启动它的 shell 获得变量。

---

## 原生安装

[原生安装](../installation/native.html) 将应用作为 systemd 服务运行，使用 `app.env` 中的设置。请在其中添加变量，然后重启服务：

```bash
sudo systemctl restart ansibleforms
```

---

## 您自己的服务

在您自己编写的 unit 中，请将密钥保存在只有 root 可以读取的文件中：

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## 从 shell 启动

当您[从源码安装](../installation/from-source.html)启动服务器时，请先导出变量：

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
