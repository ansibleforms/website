---
layout: default
title: "Kubernetes"
parent: "升级"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

升级使用 Helm chart 完成的安装
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

每个 chart 版本部署一个 AnsibleForms 版本。升级会用您现有的 values 安装更新的 chart 版本；持久卷上的数据会被保留。没有任何变化的升级不会触碰 pod。

---

## 升级之前

做好升级准备，以便出现问题时可以回退：

* 在 **设置 → 备份** 下 **进行备份**。新版本会在首次启动时升级数据库 schema。
* 同时在集群之外 **保存数据库**，方法见 [下文](#save-the-database)：[回滚](#roll-back) 时会加载它。
* **您的 values 文件是 chart 的 values 的完整副本吗？** 它会保留旧镜像：请先参见 [您的 values 文件](#your-values-file)。
* **阅读 [更新日志](../changelog)** 中从您的版本到新版本之间的各个版本。
* **要迁移到新的主版本？** 请先遵循 [升级到 v7](../upgrade-7.html)。
* **阅读 chart 的 [更新日志](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md)**，了解 values 的变化。
* **使用生成的凭据时**（`secrets.generate`），请备份 `<release>-secrets` Secret：`ENCRYPTION_SECRET` 无法找回。
* **从 6.5 升级？** chart 会增加一个运行器和其他设置：请先参见 [从 6.5 到 7](#from-65-to-7)。
* **从 7.2 升级？** 服务器 pod 中的运行器会改变模式：参见 [从 7.2 到 7.3](#from-72-to-73)。
* **从 7.6 或更早版本升级？** chart 的 MySQL 从 8.4 升级到 9.7：请先参见 [从 7.6 到 7.7](#from-76-to-77)。
* **从 7.8 或更早版本升级？** 运行器在各自独立的 pod 中运行每个作业：参见 [从 7.8 到 7.9](#from-78-to-79)。
* **从 7.13 或更早版本升级？** 在您关闭之前，MySQL 的 root 对任何主机保持开放：参见 [从 7.13 到 7.14](#from-713-to-714)。
* **`config.yaml` 在 ConfigMap 中**（`forms.configMap`）？它自 7.11.0 起已弃用，在 8.0 中不再读取：请将角色、类别和常量保存在用于它们的仓库中。

### 保存数据库

以下命令把 chart 自带的 MySQL 数据库写入一个文件。文件完整时，其最后一行为 `-- Dump completed`：

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### 您的 values 文件

镜像的版本包含在 chart 的 values 中。包含全部 values 的文件（如 `helm show values` 所写出的）会固定您创建它当天的镜像：升级会报告新版本，但运行的仍是旧版本。请只保留您修改过的 values。以下命令会列出它们，即以 `>` 开头的行：

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

把这些行连同其上级键复制到一个新文件中，并从此使用该文件。您自己选择的镜像也应写入其中。

---

## 从 6.5 到 7

chart 7 在应用旁边增加一个运行器，并让两者都以 uid 1000 运行。完整列表见其更新日志中的 [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md)；从 7.9.0 起，还需注意以下几点：

* 从 [只包含您的更改](#your-values-file) 的 values 文件开始：6.5 的完整文件会保留 6.5 的镜像，以及不检查数据库的探针
* 针对 MySQL 9.7，完成 [从 7.6 到 7.7](#from-76-to-77) 的步骤
* 把 `ANSIBLE_PATH` 保留在 `applications.server.env` 下：运行器从应用获取 playbook
* playbook 在其文件夹之外读取的内容，例如角色、集合或 `ansible.cfg`，须列在 `containers.rte.podPerJob.mounts` 中：每个作业在独立的 pod 中运行
* 服务器只运行一个：请删除大于 1 的 `replicas`
* 使用 Argo CD、Flux 或 `helm template` 时，请设置 `applications.server.env.ACCESS_TOKEN_SECRET` 和 `applications.rte.token`，chart 在这些情况下无法生成它们

---

## 从 7.2 到 7.3

chart 7.3.0 让应用旁边的运行器（在 chart 7.9.0 之前是 Node 运行器）脱离数据库模式，该模式在 7.3.0 中弃用，并在 8.0.0 中移除。应用通过 `127.0.0.1` 连接它并保持一条 WebSocket 连接（`RTE_MODE=inbound`，参见 [模式](../rte/modes.html)）：

* `rte` 容器不再获得 `DB_HOST`、`DB_USER`、`DB_PASSWORD`、`ENCRYPTION_SECRET` 或 `RTE_URL`，并从共享卷获取作业的文件（`RTE_FILES=local`）
* chart 的配置种子声明一个包含令牌和地址的 AnsibleForms 凭据，以及使用该凭据登录的运行器（`rte_mode: inbound`）。使用 chart 的种子时，无需做任何事
* 设置了 `containers.rte.seedRunner: false`，或使用您自己的配置种子（`CONFIG_SEED_PATH`）时，运行器不再添加它自己。请自行声明它，在您的种子中或在 **连接 → 运行器** 下：一个包含 `http://127.0.0.1:<port>` 和令牌的 AnsibleForms 凭据，以及一个引用它、带有 `rte_mode: inbound` 的 AnsibleForms 类型运行器。Helm 在升级后打印的说明会告诉您如何操作

从 7.3.0 起，chart 还可以通过 `runner.enabled` 单独安装一个运行器（参见 [Kubernetes 上的运行器](../installation/kubernetes.html#a-runner-on-kubernetes)）。

---

## 从 7.6 到 7.7

chart 7.7.0 运行 MySQL 9.7，即 8.4 之后的 LTS 版本。请在数据库仍运行 8.4 时完成以下步骤，之后它会在其 pod 重启时就地升级。使用您自己的数据库（`mysql.enabled: false`）时，无需任何操作：

1. 备份数据库，与任何升级之前一样
2. 列出仍使用 `mysql_native_password`（MySQL 9 已不再包含）登录的用户，并把每个用户连同其自己的密码迁移到 `caching_sha2_password`（`kubectl -n ansibleforms get deploy` 会显示 MySQL 的 Deployment 名称）：

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. 如果您在 values 的 `mysql.config` 中添加过 `mysql_native_password=ON`，请将其删除：有这一项时 MySQL 9 会拒绝启动
4. 升级 release。如果暂时要留在 8.4，请在 values 中设置 `containers.mysql.image: mysql:8.4`

---

## 从 7.8 到 7.9

chart 7.9.0 用 [AnsibleForms 运行器](../rte/runner/) 取代 Node 运行器，每个作业在独立的 pod 中运行（参见 [选择 EE 镜像](../installation/kubernetes.html#4-choose-the-ee-image)）：

* playbook 从共享卷读取的文件须放入其仓库，或列在 `containers.rte.podPerJob.mounts` 中
* `containers.rte.podPerJob.enabled: false` 保留 Node 运行器，每个作业像以前一样在其容器中运行
* `keepOnUninstall` 在 `helm uninstall` 时保留卷和密钥，参见 [卸载](../installation/kubernetes.html#uninstalling)

### 使用卷中角色或集合的 playbook

在 Docker 上，每个作业都会在 `/etc/ansible/roles` 和 `/etc/ansible/collections` 获得卷中共享的角色和集合。在 Kubernetes 上，作业的 pod 只挂载 [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) 列出的路径，因此使用它们的 playbook 会失败。

在 values 文件中把两者以只读方式挂载到每个作业的 pod：

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # 在 rte 容器中
          mountPath: /etc/ansible/roles                     # 在每个作业的 pod 中
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

路径须先在卷上存在，否则 Kubernetes 会建一个属于 root 的空文件夹：若是 `ansible.cfg`，每个作业都会失败。

---

## 从 7.13 到 7.14

chart 7.14.0 只在全新安装时关闭 MySQL 的 root，并且 ingress-nginx 不再需要您自己的注解：

* **MySQL 的 root**：在由 7.13.0 及之前的 chart 创建的安装上，root 可以使用应用的数据库密码从任何主机登录。MySQL 只在数据目录为空时读取这些设置，因此升级不会改变任何内容，应用会继续工作。请在备份之后，按照 chart 的 README 中 [在现有安装上关闭 root](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) 的步骤手动关闭它
* **root 密码**：只在这些步骤的最后一步设置 `applications.mysql.rootPassword` 或 `containers.mysql.existingRootSecret`。它们不会更改 MySQL 中的密码，而本页的命令使用它们提供的密码登录
* **ingress-nginx**：chart 现在设置 `proxy-body-size: 10g`，不再设置 `rewrite-target`。您在 `ingress.extraAnnotations` 中自己设置的 `proxy-body-size` 仍然优先，因此如果其值更低，请将其移除（参见 [打开 AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms)）

使用您自己的数据库（`mysql.enabled: false`）时，只有最后一点适用。

---

## 1. 查找新的 chart 版本

刷新 chart 仓库并列出可用的 chart 版本：

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. 升级 release

使用您的 values 文件和新的 chart 版本，运行与安装时相同的 `helm upgrade` 命令：

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

使用 OCI registry 时，chart 请写为 `oci://ghcr.io/ansibleforms/charts/ansibleforms`。

---

## 3. 检查升级

等待新的 pod 启动，然后列出它们运行的镜像。每个 AnsibleForms 镜像都必须是新版本；如果有旧版本，说明它仍固定在 [您的 values 文件](#your-values-file) 中：

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

chart 的测试检查网页和 MySQL 的端口是否有响应。它不检查版本、登录或运行器。在 chart 7.13.0 及之前，设置了 `BASE_URL` 时它会失败：

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL 会在其版本变化时升级自己的文件。如果磁盘较慢或数据库较大，请先调高 `containers.mysql.startup.failureThreshold`，以免 Kubernetes 中途重启它。

在 AnsibleForms 中，**帮助 → 关于** 显示正在运行的版本，**可观测性 → 概览 → 状态** 显示数据库、schema 以及 AnsibleForms 所依赖的其他系统的健康状况。

---

## 回滚

回到 **7.11.0 或更高版本** 只需要旧的 chart。请以升级的方式执行，而不要使用 `helm rollback`：

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` 还会恢复旧的 MySQL 镜像。从 7.7.0 或更高版本回到 7.6.x 或更早版本时，该镜像是 MySQL 8.4，它会拒绝 9.7 的文件：Helm 报告成功，但 MySQL 无法启动。如果您已经执行过它，下面的步骤 5 会让 MySQL 恢复运行。

回到 **更旧的版本** 还需要恢复其数据库和配置（参见 [回到旧版本](index.html#going-back-to-an-older-release)）：

1. 找到 AnsibleForms 在升级之前创建的备份，其描述为 *Before the upgrade to* 加上新版本号：

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. 恢复其中的 `config.yaml` 和表单，并删除 7.11.0 新增的 `roles` 文件夹（回到 7.9.0 之前的版本时，还要删除 `categories` 和 `constants`），此后在其中所做的更改也会一并删除：

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. 停止应用：

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. 清空数据库，并加载您 [保存](#save-the-database) 的文件：

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. 安装旧的 chart，并让 MySQL 保持在 9.7，这也会再次启动应用：

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

只要您运行的 chart 早于 7.7.0，就请在 values 中保留 `containers.mysql.image: mysql:9.7`。
