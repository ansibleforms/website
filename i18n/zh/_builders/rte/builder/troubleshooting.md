---
layout: default
title: "故障排查"
parent: "AnsibleForms 构建器"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# 故障排查
{: .no_toc }

构建器各条消息的含义，以及需要检查的内容
{: .fs-6 .fw-300 }

---

面向其构建器无法启动、无法加入或无法推送的管理员。

构建器的日志会说明它为什么无法启动或加入；构建本身的错误在其作业的日志中。

| 您看到的情况 | 要检查的内容 |
|---|---|
| `buildkitd stopped`、`failed to setup UID/GID map` | 用这两个安全选项运行它，或设置 `BUILDKIT_HOST`。在 rootless Podman 下，添加 `--user 0 --privileged` |
| `violates PodSecurity`，没有 pod 启动 | 它的 namespace 不在 **privileged** 级别：为其添加标签，或设置 `builder.buildkitHost` |
| 连接被拒绝，返回 401 | 它的 `RTE_NAME` 或 `RTE_TOKEN` 不是构建器的名称和其凭据的令牌，或加入令牌已用完、过期或被撤销 |
| 连接被拒绝，返回 409 | 已有一个运行器（而不是构建器）使用了它的名称：请设置另一个 `RTE_NAME` |
| `waiting for an admin to approve it` | 在 **设置 > 连接 > 构建器** 中批准它 |
| **构建** 提示 `No builder is online` | 启动一个构建器，并在 **设置 > 连接 > 构建器** 下批准并开启它 |
| `cannot build linux/arm64` 或 `linux/amd64` | 主机没有另一种架构所需的 QEMU：参见 [amd64 和 arm64](architectures.html) |
| 构建以 `Waiting for a free slot` 等待 | 构建器已运行它允许的构建数：调高其 **设置** 选项卡中的 **最大并发构建数**，或添加构建器 |
| 推送显示 `unauthorized` | 镜像仓库凭据的用户、密码或令牌：镜像仓库上的 **测试连接** 会检查它们 |
| 推送显示 `x509: certificate signed by unknown authority` | 镜像仓库使用自签名证书：关闭其 **TLS 检查** |
| `server gave HTTP response to HTTPS client` | 镜像仓库以纯 http 应答：镜像仓库只能通过 https 访问 |
| **构建** 显示 `The registry '<name>' is disabled` | 镜像仓库已关闭：在 **连接 > 镜像仓库** 下将其打开 |
| `the signing key does not open with its password` | 签名密钥凭据的密码不是该密钥的密码；镜像已推送，但未签名 |
