---
layout: default
title: "故障排查"
parent: "来自环境的密钥"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# 故障排查
{: .no_toc }

变量缺失、被拒绝或与您预期的不同
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：种子的消息在服务器日志中，仓库的消息在其拉取输出中。

---

## 消息

消息会指出变量或字段的名称：

| 消息 | 要做的事 |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | 在种子中：在应用运行的地方设置该变量，然后重新启动应用。空值也算已设置 |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | 同样的问题，但针对仓库的条目：设置变量，重启，然后重新拉取 |
| `password must be an ${ENV} reference: a secret is never written plain in git` | 用变量代替明文密钥，并更换该密钥，因为 git 会保留其历史记录 |
| `it references DB_PASSWORD, the server's own` | 使用另一个名称的变量：仓库永远不会读取服务器自身的变量 |

---

## 变量在那里吗？

以下命令可以说明变量是否已到达服务器，而不显示其值：

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## 值已设置，但登录失败

实际到达的值很可能不是您输入的值：

| 设置的位置 | 要检查的内容 |
|---|---|
| Compose 的 `env_file` | 值中的 `$` 会被替换：请将值放在单引号中 |
| 用于 `docker run --env-file` 的文件 | 引号会成为值的一部分：请不要加引号 |
| 由文件或用 `base64` 创建的 Kubernetes `Secret` | 末尾的换行符是值的一部分：请使用 `--from-literal`，或用 `printf '%s'` 代替 `echo` |
| 任何位置，更改之后 | 服务器仍使用旧值：请[重启它](changing-a-secret.html#restarting-the-server) |
