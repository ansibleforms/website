---
layout: default
title: "Cópias de segurança"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Cópias de segurança
{: .no_toc }

Cópias de segurança noturnas, o que contêm, restauros, e o que mais guardar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De que fazer cópia de segurança

A cópia de segurança noturna cobre a base de dados e os ficheiros locais do Designer. O resto cabe-lhe a si copiar:

| O quê | Na cópia de segurança noturna | O que fazer |
|---|---|---|
| A base de dados | Sim | Nada |
| Os formulários, funções, categorias, constantes, workflows, ficheiros de variáveis e inventários locais | Sim | Nada |
| O ficheiro de ambiente das páginas de definições, `.env` | Sim, sem os seus segredos mestres | Guarde os segredos, como abaixo |
| `ENCRYPTION_SECRET` e `ACCESS_TOKEN_SECRET` | Nunca, por desenho | Guarde-os no seu gestor de segredos: sem o segredo de cifragem, as credenciais de uma cópia de segurança não podem ser lidas |
| As próprias cópias de segurança | Não: estão no mesmo volume que a instância | Copie [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) para outro host, ou [transfira-as](#download-and-import) |
| Os playbooks locais, os ficheiros carregados, os certificados e os registos | Não | Faça cópia de segurança da [pasta persistente](../how-it-works.html#in-the-persistent-folder), ou guarde os playbooks num repositório |
| A chave SSH e os hosts conhecidos | Não | Faça cópia de segurança da pasta `.ssh` de [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Os clones dos repositórios git | Não: podem ser clonados de novo | Faça **Push** do que está à espera dele, pois uma alteração não enviada só está no clone |

Com o projeto Docker Compose, uma cópia de toda a pasta `data/` contém todos os ficheiros, incluindo a chave SSH, as funções personalizadas e as roles e coleções de Ansible.

---

## Cópias de segurança noturnas

O AnsibleForms faz uma cópia de segurança de si próprio todas as noites à meia-noite, no fuso horário de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC por predefinição). Desde a 7.8.0 é o processo do sistema **Fazer cópia da base de dados**, cuja hora um administrador altera em **Tarefas > Sistema** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); consulte [Processos do sistema](../jobs/system-tasks.html). Estas definições controlam-na:

| Variável | Predefinição | Significado |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Onde são escritas as cópias de segurança, cada uma numa pasta com data e hora |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Quantas cópias de segurança automáticas se mantêm, as noturnas e as de antes de uma atualização, `0` mantém-nas todas; a predefinição era `7` até à 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | O comando que faz o dump da base de dados |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | O comando que reproduz um dump no restauro |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Quanto tempo podem correr o dump e o restauro |

Os utilizadores com a opção de função `allowBackupOps` também podem fazer uma cópia de segurança a qualquer momento com **Criar cópia de segurança** na página **Cópias de segurança**. Só estas cópias de segurança automáticas são removidas pela retenção, e só as cópias com um dump utilizável contam para ela, por isso uma série de noites falhadas nunca empurra para fora a última cópia boa.

Antes de uma atualização alterar a base de dados, o worker faz primeiro uma cópia de segurança normal, uma vez por versão, chamada *Before the upgrade to &lt;version&gt;*. Aparece na página **Cópias de segurança**. A partir da 7.15.0 a retenção conta-a e remove-a juntamente com as noturnas; antes nunca era removida. Se falhar (sem ferramenta de dump, `BACKUP_PATH` sem permissão de escrita), a atualização para e diz porquê, para que a aplicação nunca arranque sobre uma base de dados meio atualizada. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` atualiza sem cópia de segurança.

Os comandos podem ser wrappers como `docker exec <container> mysqldump`, se a sua primeira palavra existir localmente. A partir da 7.3.0 correm sem shell: as aspas e `$NAME` do ambiente do comando funcionam, mas `;`, `|`, `&&`, `>` e `<` são recusados.

---

## Permissões na base de dados

O dump corre como [`DB_USER`](../customization/server.html#env_DB_USER), e não precisa de mais permissões do que as que a própria aplicação precisa:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

O dump é feito com `--no-tablespaces`, por isso não é necessária a permissão `PROCESS` ao nível do servidor, e salta as tabelas que descrevem os processos em execução (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). O restauro reprodu-lo com o mesmo utilizador. A página **Estado** mostra um aviso na sua verificação **Utilizador da base de dados** quando o utilizador tem permissões em todas as bases de dados, como tem o `root`.

---

## O que contém uma cópia de segurança

Cada cópia de segurança é uma pasta em `BACKUP_PATH`, com o nome da sua data e hora UTC (`YYYYMMDDHHmmss`), que contém:

| Ficheiro | Conteúdo |
|------|---------|
| `ansibleforms.sql` | O dump da base de dados `AnsibleForms`: utilizadores, grupos, credenciais, tarefas, definições, o registo de auditoria |
| `config.yaml` | O ficheiro em [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), obsoleto desde a 7.11.0, enquanto existir |
| `forms/` | A pasta em [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | As pastas em [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) e [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), a partir da 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | As pastas em [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) e [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), a partir da 7.11.0 |
| `staging/` | A pasta em [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), a partir da 7.11.0 |
| `managed.env` | O ficheiro de ambiente que as páginas de definições escrevem, sem `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` e `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | A descrição da cópia de segurança |

Cada pasta vem com as suas ligações simbólicas, listadas em `<folder>-links.json`; uma pasta não definida ou inexistente é omitida. A página de cópias de segurança mostra um campo por pasta incluída.

Os playbooks em [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) **não** estão numa cópia de segurança: pertencem ao runner e podem ser grandes. Mantenha-os num repositório, ou faça a sua própria cópia dessa pasta ou do volume persistente.

Uma cópia de segurança cujo dump falha é removida de novo e registada como erro. A página **Estado** avisa quando não há nenhuma cópia de segurança ou a mais recente tem mais de dois dias, mostra um problema quando a mais recente não tem um dump utilizável, e verifica que a ferramenta de dump existe.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) mantém por sua vez os pontos de restauro do designer (60 dias por predefinição).

---

## Transferir e importar

Uma cópia de segurança sai do host, e volta ou vai para outro host, num só ficheiro `.tar.gz` a partir da página **Cópias de segurança**:

| Ação | O que faz |
|---|---|
| **Transferir** | No menu da linha de uma cópia de segurança e na sua página, a partir da 7.4.0. Guarda a pasta da cópia de segurança como `ansibleforms-backup-<folder>.tar.gz`. |
| **Importar cópia de segurança** | Acima da lista, a partir da 7.11.0. Recebe um ficheiro transferido e uma descrição opcional, que substitui a do próprio arquivo, e adiciona-o à lista como uma nova cópia de segurança. Nada é ainda restaurado. |

Uma importação aceita no máximo 10 GiB, e 20 GiB descomprimida. Um arquivo que não seja uma cópia de segurança feita pelo AnsibleForms, ou que não tenha um dump da base de dados, é recusado. As duas ações ficam escritas no [registo de auditoria](../observability/audit-log.html). Um ficheiro transferido contém toda a base de dados e o ficheiro de ambiente com as suas outras credenciais, como `DB_PASSWORD`, por isso guarde-o com tanta segurança como a própria instância.

---

## Restaurar uma cópia de segurança

Restaure a partir da [página **Cópias de segurança**](../gui/administration.html#restore), com **Criar uma nova cópia de segurança antes de restaurar** marcado. Um restauro:

* reproduz `ansibleforms.sql`, que substitui toda a base de dados; a partir da 7.3.0, uma cópia de segurança de uma versão anterior é depois atualizada de novo, como no arranque de uma versão nova, e um patch que falhe é reportado. A partir da 7.14.0 as tabelas que a cópia de segurança não contém, acrescentadas por uma versão mais recente, são eliminadas antes dessa atualização, pois de outro modo podiam perder-se o token de uma ligação AWX e o início de sessão do servidor de email
* copia `config.yaml` de volta quando a cópia tem um, e substitui cada pasta que contém pela sua cópia: os ficheiros que não estão na cópia são removidos em vez de mantidos, as ligações e o modo da pasta mantêm-se, e uma cópia falhada repõe a pasta. Uma pasta que a cópia não contém, como numa cópia de antes da 7.11.0 que contém só os formulários, fica como está
* **não** restaura o `managed.env`, porque descreve o host de onde veio a cópia de segurança. O botão **Restaurar ambiente** repõe-no a pedido, guarda o ficheiro atual como `.env.bak`, e precisa de um reinício.

Para voltar a uma versão mais antiga, restaure a cópia de segurança com **essa** versão em execução, ou à mão, nunca com a mais recente, que volta a atualizar logo a base de dados: consulte [Voltar a uma versão mais antiga](../upgrading/index.html#going-back-to-an-older-release).

Uma cópia de segurança sem um dump utilizável é recusada; a partir da 7.14.0 também o é uma cujo dump está cortado, antes de se tocar em alguma coisa. Um restauro que falha a meio deixa a base de dados restaurada em parte: corrija a causa e execute de novo o restauro, antes de o AnsibleForms reiniciar.

As tarefas que estavam em execução quando a cópia de segurança foi feita voltam como `abandoned`, pois já nada as segue.

Num host novo, defina o mesmo `ENCRYPTION_SECRET` antes de restaurar, ou as credenciais guardadas não poderão ser decifradas. Com outra chave, consulte [Restaurá-la](../security/secrets/backups-and-loss.html#restoring-it).
