---
layout: default
title: "来自环境的密钥"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# 来自环境的密钥
{: .no_toc }

将密码或令牌提供给配置种子或 git 仓库，而不必把它写在里面
{: .fs-6 .fw-300 }

---

面向将 AnsibleForms 的配置保存在文件中的管理员：文件中的 `${VARIABLE}` 在各个平台上如何获得其值。

---

## 工作原理

[配置种子](seed/)和 [git 仓库](repositories/config-as-code.html)的文件只写密钥的名称，而不包含密钥本身。其值来自服务器的环境变量：

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

仓库的文件就是这样开头的；在配置种子中，相同的条目放在 `credentials:` 及其 `items:` 之下，参见 [示例](seed/example.html)。

因此，提供一个密钥需要两步：

1. 在文件中写 `${LDAP_BIND_PASSWORD}`，代替密码。
2. 在服务器的环境中设置 `LDAP_BIND_PASSWORD`，方法见下面的页面。

变量在 **应用** 运行的地方设置，有多个应用节点时，每个节点上都要设置。运行器不需要它们。

---

## 本节内容

请从您所用平台的页面开始：

| 页面 | 涵盖内容 |
|---|---|
| [文件中的变量](secrets-from-the-environment/variables-in-files.html) | 如何书写变量，以及种子与仓库有何不同 |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | `Secret`、External Secrets、Sealed Secrets、SOPS 和 Vault 注入器 |
| [Docker 和 Podman](secrets-from-the-environment/docker-and-podman.html) | Compose、`docker run`、Podman 和 Swarm 的 secret，或脚本 |
| [不使用容器](secrets-from-the-environment/without-a-container.html) | 原生安装、您自己的服务，或 shell |
| [更改密钥的值](secrets-from-the-environment/changing-a-secret.html) | 在各个平台上设置新值 |
| [故障排查](secrets-from-the-environment/troubleshooting.html) | 各种消息，以及检查变量是否已到达 |

---

## 不使用环境变量

使用[密钥库](secret-stores/)就不需要这些变量：AnsibleForms 在需要时从 HashiCorp Vault 或 CyberArk 读取密钥。

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

此时文件写明的是密钥所在的位置，而不是变量。更改后的密钥在存储的缓存时间（默认 60 秒）过后即可使用，无需重启。只有存储本身的登录信息仍需要变量，或在应用中输入。
