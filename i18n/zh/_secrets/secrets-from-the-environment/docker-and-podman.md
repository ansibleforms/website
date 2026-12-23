---
layout: default
title: "Docker 和 Podman"
parent: "来自环境的密钥"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker 和 Podman
{: .no_toc }

文件、命令行，或引擎的 secret
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：容器在创建时获得其变量，因此新变量需要新容器。

---

## Docker Compose

项目的 `.env` 文件通过 `env_file` 传给应用，因此只需在其中加一行。如果要把密钥分开存放，请为它们添加单独的文件：

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

不要将这两个文件放入 git，并且只允许其所有者读取（`chmod 600`）。Compose 会替换值中的 `$`：包含它的值请放在单引号中。

---

## docker run 和 podman run

将变量添加到启动容器所用的环境文件中，与 [Docker 安装](../installation/docker.html) 中相同：

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

这里的值会完全按所写内容使用，因此不要在其两边加引号。不带值的 `-e LDAP_BIND_PASSWORD` 会传递您的 shell 中的变量，这样密码就不会出现在 shell 的历史记录中。

---

## Podman secret

Podman 可以自己保存 secret，并将其作为变量提供：

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Docker Swarm secret

Swarm 将 secret 作为文件挂载到 `/run/secrets` 下。AnsibleForms 没有 `*_FILE` 变量，因此需要用您自己的 entrypoint 把文件读入变量：

```yaml
services:
  app:
    image: ghcr.io/ansibleforms/ansibleforms:7
    secrets:
      - ldap_bind_password
    entrypoint:
      - /bin/sh
      - -c
      - |
        export LDAP_BIND_PASSWORD="$$(cat /run/secrets/ldap_bind_password)"
        exec /usr/bin/tini -- node ./index.js
secrets:
  ldap_bind_password:
    external: true
```

双写的 `$$` 是 Compose 中表示一个 `$` 的写法。最后一行是镜像自己的 entrypoint，它能让服务器正常停止。

---

## 用脚本从密钥管理器获取

脚本可以读取密钥并启动容器，这样不会有任何内容写入磁盘：

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

引擎会保存容器的变量：任何可以运行 `docker inspect` 的人都能读取它们。
