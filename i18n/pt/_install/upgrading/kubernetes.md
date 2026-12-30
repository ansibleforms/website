---
layout: default
title: "Kubernetes"
parent: "Atualizar"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Atualize uma instalação feita com o chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cada versão do chart implementa uma versão do AnsibleForms. Uma atualização instala uma versão mais recente do chart com os seus valores existentes; os dados nos volumes persistentes são preservados. Uma atualização que não altera nada deixa os pods intactos.

---

## Antes de atualizar

Prepare a atualização para poder voltar atrás se algo correr mal:

* **Faça uma cópia de segurança** em **Definições → Cópias de segurança**. A nova versão atualiza o esquema da base de dados no primeiro arranque.
* **Guarde a base de dados** também fora do cluster, como [abaixo](#save-the-database): uma [reversão](#roll-back) carrega-a.
* **O seu ficheiro de valores é uma cópia completa** do do chart? Mantém as imagens antigas: consulte primeiro [O seu ficheiro de valores](#your-values-file).
* **Leia o [registo de alterações](../changelog)** das versões entre a sua e a nova.
* **Vai passar para uma nova versão principal?** Siga primeiro [Atualizar para a v7](../upgrade-7.html).
* **Leia o [registo de alterações](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) do chart** para ver as alterações aos valores.
* **Com credenciais geradas** (`secrets.generate`), faça uma cópia de segurança do Secret `<release>-secrets`: o `ENCRYPTION_SECRET` não pode ser recuperado.
* **Vem da 6.5?** O chart recebe um runner e outras definições: consulte primeiro [Da 6.5 para a 7](#from-65-to-7).
* **Vem da 7.2?** O runner no pod do servidor muda de modo: consulte [Da 7.2 para a 7.3](#from-72-to-73).
* **Vem da 7.6 ou anterior?** O MySQL do chart passa da 8.4 para a 9.7: consulte primeiro [Da 7.6 para a 7.7](#from-76-to-77).
* **Vem da 7.8 ou anterior?** O runner executa cada tarefa num pod próprio: consulte [Da 7.8 para a 7.9](#from-78-to-79).
* **Vem da 7.13 ou anterior?** O root do MySQL continua aberto a qualquer host até o fechar: consulte [Da 7.13 para a 7.14](#from-713-to-714).
* **O `config.yaml` está num ConfigMap** (`forms.configMap`)? Está obsoleto a partir da 7.11.0 e deixa de ser lido na 8.0: guarde as funções, as categorias e as constantes num repositório usado para elas.

### Guarde a base de dados

Isto escreve a base de dados MySQL do próprio chart num ficheiro. A sua última linha é `-- Dump completed` quando está completo:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### O seu ficheiro de valores

As versões das imagens fazem parte dos valores do chart. Um ficheiro de valores que os contenha todos, como `helm show values` o escreve, fixa as imagens do dia em que o criou: a atualização indica a nova versão, mas a versão antiga continua em execução. Mantenha só os valores que alterou. Isto lista-os, como as linhas que começam por `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copie essas linhas, sob as suas chaves superiores, para um ficheiro novo, e use esse a partir de agora. Uma imagem que tenha escolhido também pertence lá.

---

## Da 6.5 para a 7

O chart 7 acrescenta um runner ao lado da aplicação, e executa ambos com o uid 1000. O seu registo de alterações tem a lista completa em [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); a partir da 7.9.0 juntam-se estes pontos:

* Parta de um ficheiro de valores com [só as suas alterações](#your-values-file): um completo da 6.5 mantém a imagem da 6.5, e sondas que não verificam a base de dados
* Faça os passos de [Da 7.6 para a 7.7](#from-76-to-77) para o MySQL 9.7
* Deixe `ANSIBLE_PATH` em `applications.server.env`: o runner obtém os playbooks a partir da aplicação
* O que os playbooks leem fora da sua pasta, como roles, coleções ou um `ansible.cfg`, vai para `containers.rte.podPerJob.mounts`: cada tarefa corre num pod próprio
* O servidor corre uma só vez: remova um `replicas` superior a 1
* Com Argo CD, Flux ou `helm template`, defina `applications.server.env.ACCESS_TOKEN_SECRET` e `applications.rte.token`, que o chart não pode criar aí

---

## Da 7.2 para a 7.3

O chart 7.3.0 tira o runner ao lado da aplicação, o runner Node até ao chart 7.9.0, do modo base de dados, obsoleto na 7.3.0 e removido na 8.0.0. A aplicação liga-se a ele em `127.0.0.1` e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)):

* O contentor `rte` deixa de receber `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ou `RTE_URL`, e obtém os ficheiros da tarefa a partir do volume partilhado (`RTE_FILES=local`)
* O config seed do chart declara uma credencial AnsibleForms com o token e o endereço, e o runner, `rte_mode: inbound`, que inicia sessão com ela. Com o seed do chart, não há nada a fazer
* Com `containers.rte.seedRunner: false`, ou um config seed seu (`CONFIG_SEED_PATH`), o runner deixa de se adicionar a si próprio. Declare-o por si, no seu seed ou em **Ligações → Runners**: uma credencial AnsibleForms com `http://127.0.0.1:<port>` e o token, e um runner do tipo AnsibleForms com `rte_mode: inbound` que a indique. As notas que o Helm imprime depois da atualização mostram como

Desde a 7.3.0 o chart também instala um runner sozinho, com `runner.enabled` (consulte [Um runner em Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Da 7.6 para a 7.7

O chart 7.7.0 executa o MySQL 9.7, a versão LTS a seguir à 8.4. A base de dados atualiza-se no próprio lugar quando o seu pod reinicia, depois de fazer estes passos enquanto ainda executa a 8.4. Com uma base de dados sua (`mysql.enabled: false`), não há nada a fazer:

1. Faça uma cópia de segurança da base de dados, como antes de qualquer atualização
2. Liste os utilizadores que ainda iniciam sessão com `mysql_native_password`, que o MySQL 9 já não tem, e passe cada um deles para `caching_sha2_password` com a sua própria palavra-passe (`kubectl -n ansibleforms get deploy` indica o nome do deployment do MySQL):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Retire `mysql_native_password=ON` de `mysql.config` nos seus valores, se o adicionou: o MySQL 9 recusa-se a arrancar com ele
4. Atualize a release. Para ficar por agora na 8.4, defina `containers.mysql.image: mysql:8.4` nos seus valores

---

## Da 7.8 para a 7.9

O chart 7.9.0 executa o [runner AnsibleForms](../rte/runner/) em vez do runner Node, cada tarefa num pod próprio (consulte [Escolha a imagem EE](../installation/kubernetes.html#4-choose-the-ee-image)):

* Ficheiros do playbook no volume partilhado: no seu repositório ou em `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` mantém o runner Node, cada tarefa no seu contentor como antes
* `keepOnUninstall` mantém os volumes e as chaves no `helm uninstall`, consulte [Desinstalar](../installation/kubernetes.html#uninstalling)

### Playbooks que usam roles ou coleções do volume

No Docker cada tarefa recebe os roles e as coleções do volume, em `/etc/ansible/roles` e `/etc/ansible/collections`. No Kubernetes o pod de uma tarefa só monta o que [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) indica, e um playbook que os usa falha.

Monte ambos no pod de cada tarefa, só de leitura, no seu ficheiro de valores:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # no contentor rte
          mountPath: /etc/ansible/roles                     # no pod de cada tarefa
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Um caminho tem de existir antes no volume, ou o Kubernetes cria uma pasta vazia de root: como `ansible.cfg`, todas as tarefas falham.

---

## Da 7.13 para a 7.14

O chart 7.14.0 fecha o root do MySQL só numa instalação nova, e o ingress-nginx já não precisa de anotações suas:

* **O root do MySQL**: numa instalação feita por um chart até ao 7.13.0, o root inicia sessão a partir de qualquer host com a palavra-passe da base de dados da aplicação. O MySQL só lê estas definições com uma pasta de dados vazia, por isso a atualização não muda nada ali e a aplicação continua a funcionar. Feche-o à mão, depois de uma cópia de segurança, com os passos de [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) no README do chart
* **A palavra-passe de root**: defina `applications.mysql.rootPassword` ou `containers.mysql.existingRootSecret` só como o último desses passos. Não mudam a palavra-passe no MySQL, e os comandos desta página iniciam sessão com a que eles indicam
* **ingress-nginx**: o chart define agora `proxy-body-size: 10g` e já não define `rewrite-target`. Um `proxy-body-size` seu em `ingress.extraAnnotations` continua a prevalecer, por isso remova um que seja menor (consulte [Abra o AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Com uma base de dados sua (`mysql.enabled: false`), só se aplica o último ponto.

---

## 1. Encontre a nova versão do chart

Atualize o repositório de charts e liste as versões do chart disponíveis:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Atualize a release

Execute o mesmo comando `helm upgrade` que na instalação, com o seu ficheiro de valores e a nova versão do chart:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Com o registo OCI, use `oci://ghcr.io/ansibleforms/charts/ansibleforms` como chart.

---

## 3. Verifique a atualização

Espere pelos novos pods e depois liste as imagens que executam. Cada imagem do AnsibleForms tem de ter a nova versão; uma antiga ainda está fixada no [seu ficheiro de valores](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

O teste do chart verifica se a página web e a porta do MySQL respondem. Não verifica a versão, o início de sessão nem o runner. Até ao chart 7.13.0 falha quando `BASE_URL` está definido:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

O MySQL atualiza os seus ficheiros quando a sua versão muda. Num disco lento ou com uma base de dados grande, aumente primeiro `containers.mysql.startup.failureThreshold`, para que o Kubernetes não o reinicie a meio.

No AnsibleForms, **Ajuda → Acerca de** mostra a versão em execução, e **Observabilidade → Visão geral → Estado** mostra a saúde da base de dados, do esquema e dos outros sistemas de que o AnsibleForms depende.

---

## Reverter

Voltar à **7.11.0 ou mais recente** só precisa do chart antigo. Execute-o como uma atualização, em vez de com `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` também traz de volta a imagem antiga do MySQL. Da 7.7.0 ou mais recente para a 7.6.x ou anterior é o MySQL 8.4, que recusa os ficheiros da 9.7: o Helm indica sucesso, mas o MySQL não arranca. Se já o executou, o passo 5 abaixo traz o MySQL de volta.

Uma **versão mais antiga** também precisa da sua base de dados e da sua configuração de volta (consulte [Voltar a uma versão mais antiga](index.html#going-back-to-an-older-release)):

1. Encontre a cópia de segurança que o AnsibleForms fez antes da atualização, com a descrição *Before the upgrade to* e a nova versão:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Reponha o seu `config.yaml` e os seus formulários, e remova a pasta `roles` que a 7.11.0 acrescentou (abaixo da 7.9.0, também `categories` e `constants`), com as alterações feitas nelas desde então:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Pare a aplicação:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Esvazie a base de dados e carregue o ficheiro que [guardou](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Instale o chart antigo, com o MySQL mantido na 9.7, o que também volta a iniciar a aplicação:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Mantenha `containers.mysql.image: mysql:9.7` nos seus valores enquanto executar um chart anterior à 7.7.0.
