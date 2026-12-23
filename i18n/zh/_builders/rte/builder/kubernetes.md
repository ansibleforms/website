---
layout: default
title: "Kubernetes"
parent: "AnsibleForms 构建器"
nav_order: 3
translated_from: 0c58a4187e5ec84c550cb1a1df4847421ef9c337
---

# Kubernetes
{: .no_toc }

使用 Helm chart 在集群中运行构建器
{: .fs-6 .fw-300 }

---

面向在 Kubernetes 上运行 AnsibleForms 的管理员。

Helm chart 的构建器模式为每个 release 运行一个构建器：参见 [Kubernetes 上的构建器](../../installation/kubernetes.html#a-builder-on-kubernetes)。它的 pod 需要一个处于 **privileged** Pod Security 级别的 namespace，以使用用户命名空间。不允许这样做时，请将 BuildKit 作为独立服务运行（BuildKit 项目的 Helm chart 或清单），并用 `BUILDKIT_HOST=tcp://buildkitd:1234`（`builder.buildkitHost`）让构建器指向它：这样构建器不需要任何特殊选项，它的 pod 按 **restricted** 级别的要求运行。
