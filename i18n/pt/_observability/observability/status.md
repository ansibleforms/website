---
layout: default
title: "Estado"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Estado
{: .no_toc }

A saúde da instância e dos sistemas de que depende
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Verificações

A página **Estado**, em **Observabilidade > Visão geral**, mostra aos utilizadores com a opção de função `showSettings` ou `showObservability` como está a instância. Só lê, por isso atualizá-la nunca envia emails nem lança uma tarefa. Tem dois separadores, e o número de problemas aparece na etiqueta do separador **Verificações**.

Cada verificação está verde (saudável), âmbar (requer atenção) ou vermelha (um problema), com os seus detalhes ao expandir a linha:

| Verificação | O que analisa |
|-------|------------------|
| Ligação à base de dados | A base de dados responde |
| Utilizador da base de dados | Âmbar quando o utilizador tem permissões em todas as bases de dados, como o `root`, em vez de só em `AnsibleForms.*` |
| Esquema da base de dados | Existem todas as tabelas, colunas e índices desta versão, e qual o patch que falhou quando não é o caso; âmbar quando só falta um índice |
| Agendador | Um worker corre as tarefas de sistema, e nenhuma deixou de ser agendada |
| Nós | Os processos na base de dados, âmbar quando correm versões diferentes |
| Tarefas | Tarefas em execução e tarefas a aguardar aprovação, âmbar quando uma tarefa está a correr há mais de 24 horas |
| Ferramentas de cópia de segurança | O comando de dump de [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) existe, e a sua versão |
| Última cópia de segurança | Âmbar quando não há nenhuma ou a mais recente tem mais de dois dias, vermelho quando não tem um dump utilizável |
| Bloqueio do designer | Quem tem o bloqueio do designer, âmbar quando está mantido há mais de 8 horas |
| Repositórios | Vermelho quando um repositório falhou ou não tem working tree em disco |
| Config seed | O ficheiro do [config seed](../seed/) é legível e válido, e o seu último recarregamento funcionou |
| Cofres de segredos | Todos os cofres de segredos respondem, âmbar quando o token de um HashiCorp Vault expira dentro de 7 dias |
| Runners | Todos os runners respondem e podem executar tarefas, âmbar quando não há nenhum ou não há um runner AnsibleForms predefinido |
| Expressões do servidor | Âmbar quando [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) é `legacy` |
| Segredos | Âmbar quando `ENCRYPTION_SECRET` é a predefinição pública ou `ACCESS_TOKEN_SECRET` não está definida |
| LDAP | Os servidores de cada diretório LDAP ativado estão acessíveis, sem iniciar sessão neles. Âmbar quando um de vários não responde ou um certificado TLS expira dentro de 14 dias, vermelho quando já expirou |
| Armazenamento de tarefas | O tamanho das tabelas de tarefas, âmbar acima de 1 GB quando não há retenção de tarefas definida |
| Pastas com permissão de escrita | Todas as pastas configuradas podem ser escritas |
| Espaço em disco | O disco que contém as cópias de segurança, âmbar a partir de 85% de uso e vermelho a partir de 95% |

Um repositório, um cofre de segredos ou um runner desativado não é verificado, a partir da 7.13.0: os detalhes da sua linha nomeiam-no.

---

## Informação

Factos sobre a instância que não têm veredicto, as primeiras coisas que se pedem num pedido de suporte: a versão do AnsibleForms, o URL base, a versão e o host da base de dados, a origem da configuração, o config seed, as definições de retenção, os métodos de autenticação, o servidor do [canal de email](../notification-channels.html) ativo, o nível e o caminho do registo, o tempo de atividade, o fuso horário, a versão do Node.js e a plataforma.

A página lê `/api/v2/health`, que precisa de um utilizador com sessão iniciada e `showSettings` ou `showObservability`. Para um sistema de monitorização, use em vez disso as sondas e as métricas de [Monitorização](../production/monitoring.html).
