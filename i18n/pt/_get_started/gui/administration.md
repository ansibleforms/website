---
layout: default
title: "Administração"
parent: "Visita à interface"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 6ec9ee75ea74b068a3176a6ea90526f731feaf60
---

# Administração
{: .no_toc }

O menu Definições: o sistema, a sua aparência, o acesso e as ligações, e as páginas de observabilidade
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O menu Definições

**Definições** no cabeçalho abre as páginas de administração, agrupadas no menu da esquerda em **Sistema**, **Aparência**, **Acesso** e **Ligações**. Cada entrada só aparece a um utilizador com a opção de função de que a sua página precisa: `allowBackupOps` para **Cópias de segurança** e `showSettings` para todas as outras páginas. A partir da 7.3.0, três opções abrem uma parte delas sem o resto:

| Opção de função | Abre |
|---|---|
| `showAppearanceSettings` | As páginas de **Aparência** |
| `showAccessSettings` | As páginas de **Acesso**, exceto **LDAP**, **SSO** e **Credenciais**, a partir da 7.13.0; só pode ser alterado o que não tem mais direitos do que o próprio utilizador |
| `showConnectionsSettings` | As páginas de **Ligações**, exceto **Syslog** e **Rastreio**, e **Credenciais** (em **Acesso** a partir da 7.15.0), **SSH**, **Assistente de chat** e **MCP** (em **Sistema** a partir da 7.14.0); os repositórios, os cofres de segredos e as credenciais protegidas continuam a ser alterados apenas por um administrador |

Consulte [Funções](../repositories/role-options.html) para as opções de função.

---

## Listas e páginas de registo

A partir da 7.3.0, as listas das definições e as páginas de registo partilham uma única disposição, com os seus controlos numa linha própria por baixo do título:

| Parte | Como funciona |
|---|---|
| Caixa de pesquisa | A primeira dessa linha em todas as páginas de definições e de registo. Uma palavra restringe todos os separadores de uma vez: os campos, as linhas ou as entradas correspondentes aparecem sob o nome do seu separador |
| Tamanho da página | Uma tabela mostra tantas linhas quantas cabem no ecrã até ser escolhido um tamanho de página: 10, 20, 50 ou 100 |
| Colunas | Todas as colunas com nome permitem ordenar, e uma célula vazia mostra `–`. Arraste a linha à direita do cabeçalho de uma coluna para a redimensionar, a partir da 7.1.0; um duplo clique devolve-lhe a sua largura própria |
| Botão **Colunas** | Mostra ou oculta colunas. **Guardar como predefinição** mantém a escolha sob um nome, neste navegador |
| **Exportar CSV** | Guarda as linhas marcadas, ou todas as linhas que a pesquisa mantém quando nenhuma está marcada, com todas as suas colunas |
| Caixas de verificação | As linhas só as têm quando há algo a fazer com as linhas marcadas, e o menu da linha (⋮) oferece a mesma ação |
| Menu da linha | Etiquetas curtas, como **Editar** e **Eliminar**. Uma lista com uma coluna **Ativado** tem-na em primeiro lugar, e oferece **Ativar** ou **Desativar** no menu de cada linha, consoante o caso |

As listas com uma coluna **Ativado** são os fornecedores de SSO, os diretórios LDAP, os runners, os agendamentos, os canais de notificação, os servidores syslog, os anúncios, as etiquetas e as versões do aviso legal, e a partir da 7.9.0 os repositórios, os registos, as credenciais, os cofres de segredos, as bases de dados e os builders, e a partir da 7.13.0 os coletores de rastreios.

---

## Sistema

A própria instância: as suas definições, as suas cópias de segurança e, a partir da 7.14.0, a sua chave SSH, o seu assistente de chat e o seu servidor MCP.

| Página | Para que serve |
|---|---|
| **Geral** | As variáveis de ambiente do servidor, em separadores, a partir da 7.14.0 **Servidor**, **Base de dados**, **Pastas**, **Retenção**, **Cópias de segurança**, **Git**, **YTT** e **Registo**. Ficam de fora as que outra página altera (**Tarefas**, **Segurança**, **MCP**, **Assistente de chat**, as [tarefas do sistema](../jobs/system-tasks.html)) e as que só o ambiente define, como `OTEL_*`. Consulte [Variáveis de ambiente](../customization/). |
| **Tarefas** | A partir da 7.14.0, como as tarefas são executadas e o que um lançamento pode fazer, em separadores: **Lançamento**, **Saída**, **Limites**, **Carregamentos** e **AWX / Ascender**. Até à 7.13 estas definições estavam em **Geral**. Consulte [Funcionalidades](../customization/features.html). |
| **Cópias de segurança** | Fazer, restaurar e eliminar cópias de segurança da base de dados e das pastas locais do Designer. Consulte [Cópias de segurança](../production/backups.html). |
| **SSH** | O par de chaves com que a aplicação se liga ao git, e os hosts conhecidos. Em **Ligações** até à 7.13. Consulte [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Segurança** | A partir da 7.14.0, as regras que protegem a instância, em separadores: **Início de sessão**, **Tokens**, **HTTPS**, **Cabeçalhos** e **Expressões**. Até à 7.13 estas definições estavam em **Geral**. Consulte [Variáveis de segurança](../customization/security.html). |
| **Assistente de chat** | O fornecedor de IA do assistente de chat. Em **Ligações** até à 7.13. Consulte [Assistente de chat](../chat/). |
| **MCP** | O servidor MCP para agentes de IA. Em **Ligações** até à 7.13. Consulte [MCP](../mcp/). |

![Definições > Geral](../assets/screenshots/settings.jpg)

### Cópias de segurança

A lista de cópias de segurança, noturnas e manuais: **Criar cópia de segurança** faz uma agora, e o menu de uma linha tem **Abrir**, **Transferir**, **Restaurar** e **Eliminar**. A partir da 7.11.0, **Importar cópia de segurança** traz uma cópia de segurança transferida, deste host ou de outro.

![Definições > Cópias de segurança](../assets/screenshots/backups.jpg)

### Restaurar

**Restaurar** mostra o que a cópia de segurança contém e depois restaura-a; **Criar uma nova cópia de segurança antes de restaurar (recomendado)** está marcado por predefinição.

![Restaurar uma cópia de segurança](../assets/screenshots/restore.jpg)

---

## Aparência

O aspeto da instância para toda a gente, e as mensagens que mostra.

| Página | Para que serve |
|---|---|
| **Predefinições** | O tema, o idioma, a vista dos formulários, o fuso horário, o formato de data e a largura do menu dos utilizadores que não escolheram nenhum. Consulte [Predefinições](../appearance.html#defaults). |
| **Marca** | A partir da 7.12.0, uma página com três separadores: o [nome](../appearance.html#name) da aplicação, o [logótipo](../appearance.html#logo) no cabeçalho e o [ícone](../appearance.html#icon) no separador do navegador. |
| **Ligações** | A ligação para o Designer e, a partir da 7.14.0, a da Observabilidade, e as suas próprias ligações e menus no cabeçalho. Consulte [Ligações](../appearance.html#links). |
| **Etiquetas** | Etiquetas ao lado do logótipo, como PRODUCTION e EU. Consulte [Etiquetas](../appearance.html#labels). |
| **Anúncios** | Mensagens por baixo do cabeçalho, cada uma do seu início até ao seu fim. Consulte [Anúncios](../announcements.html). |

---

## Acesso

Quem pode iniciar sessão, e o que pode fazer depois de entrar.

| Página | Para que serve |
|---|---|
| **Aviso legal** | Termos que cada utilizador aceita uma vez, e quem aceitou que versão. Consulte [Aviso legal](../disclaimer.html). |
| **Utilizadores** | Os utilizadores locais, e os de LDAP e de início de sessão único. Consulte [Utilizadores e grupos](../users-and-groups.html). |
| **Grupos** | Os grupos locais, e os de LDAP e de início de sessão único. Consulte [Utilizadores e grupos](../users-and-groups/local-group.html). |
| **Funções** | As funções: quem as tem e o que permitem. Consulte [Funções](../repositories/roles.html). |
| **Delegações** | Quem aprova por quem durante uma ausência, a partir da 7.12.0. Consulte [Gerir delegações](../profile/approvals/managing.html). |
| **LDAP** | Início de sessão com um diretório LDAP ou Active Directory. Consulte [LDAP](../authentication/ldap.html). |
| **SSO** | Início de sessão único com fornecedores Entra ID ou OpenID Connect. Consulte [Autenticação](../authentication/). |
| **Credenciais** | As contas e os segredos que os formulários, os playbooks e as ligações usam. Em **Ligações** até à 7.14. Consulte [Credenciais](../credentials.html). |

![Acesso > LDAP, o diretório principal](../assets/screenshots/ldap.jpg)

![Acesso > Credenciais, o separador Acesso de uma credencial](../assets/screenshots/credentials.jpg)

---

## Ligações

Os sistemas a que o AnsibleForms chega, e com o que inicia sessão neles.

| Página | Para que serve |
|---|---|
| **Repositórios** | Os repositórios git de onde vêm os formulários e os playbooks. Consulte [Repositórios git](../repositories/). |
| **Registos** | Os registos de contentores para onde são enviados os ambientes de execução, a partir da 7.9.0. Consulte [Registos](../registries.html). |
| **Cofres de segredos** | HashiCorp Vault e CyberArk, de onde as credenciais podem ser lidas. Consulte [Cofres de segredos](../secret-stores/). |
| **Bases de dados** | As bases de dados que os formulários consultam, cada uma com a sua credencial. Consulte [Bases de dados](../databases.html). |
| **Runners** | Onde as tarefas são executadas: runners AnsibleForms para playbooks, e AWX e afins para templates. Consulte [runners](../runners.html). |
| **Builders** | Os builders que compilam as imagens dos ambientes de execução, a partir da 7.9.0. Consulte [Builder AnsibleForms](../rte/builder.html). O separador **Definições** de cada builder define o seu **Máximo de compilações em simultâneo**. |
| **Notificações** | Servidores SMTP, Slack, Microsoft Teams, Telegram e webhooks. Consulte [Canais de notificação](../notification-channels.html). |
| **Syslog** | Servidores syslog que recebem o registo do servidor, o registo de auditoria, ou ambos. Consulte [Syslog](../production/logs.html#syslog). |
| **Rastreio** | Os coletores para onde é enviado o rastreio OpenTelemetry de cada job, a partir da 7.13.0. Consulte [Rastreio](../production/tracing.html). |

---

## Observabilidade

Como está a instância e o que aconteceu nela, em **Observabilidade** no cabeçalho a partir da 7.13.0. As páginas abaixo são as da 7.14.0; consulte [As páginas de observabilidade](../observability/).

| Página | O que mostra |
|---|---|
| [**Resumo**](../observability/summary.html) | O que precisa de atenção, as tarefas de um período e o sistema num relance |
| [**Tarefas**](../observability/jobs.html) | As tarefas previstas, em execução e à espera agora, e as que terminaram num período |
| [**Topologia**](../observability/topology.html) | Os nós controladores, os runners e os builders, e como cada um está ligado |
| [**Estado**](../observability/status.html) | A saúde da instância e dos sistemas de que depende |
| [**Análises**](../observability/insights.html) | **Execuções de formulários**, **Alterações nos hosts**, **Falhas nos hosts** e **Aprovações**: o balanço dos últimos dias |
| [**Recursos**](../observability/resources.html) | **Computação**, **Memória**, **Rede** e **Armazenamento**: o que o servidor usa |
| [**Ligações**](../observability/connections.html) | **Repositórios**, **Runners**, **Builders** e **Notificações**: se funcionam e dão conta do trabalho |
| [**Registo de auditoria**](../observability/audit-log.html) | Quem alterou o quê, e se foi permitido |
| [**Registo do servidor**](../production/logs.html) | O próprio registo do servidor, para resolução de problemas |

### Registo do servidor

As linhas do registo do período escolhido ao lado do título, hoje quando se abre, a mais recente primeiro e seguidas à medida que são escritas. Cartões e um gráfico contam os erros e os avisos, e um clique num dia do gráfico mostra só esse dia. A caixa de pesquisa encontra um texto nas linhas, e **Exportar CSV** guarda as que encontra. Consulte [A página Registo do servidor](../production/logs.html#the-server-log-page).

![Observabilidade > Registo do servidor](../assets/screenshots/logs.jpg)

---

## Documentação da API

**Documentação da API** no menu de ajuda (o ponto de interrogação no cabeçalho) liga ao Swagger UI da API REST em `/api/v2/docs`. Consulte [API](../api/).

![Interface Swagger](../assets/screenshots/swagger.jpg)
