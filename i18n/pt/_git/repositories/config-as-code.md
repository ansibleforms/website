---
layout: default
title: "Configuração em git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configuração em git
{: .no_toc }

Todas as definições guardadas num repositório git, lidas e escritas nos dois sentidos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que querem as definições, os utilizadores e as ligações do AnsibleForms revistos e versionados em git, desde a 7.8.0.

---

## Os tipos de utilização

O passo **Utilização** de um repositório, no seu assistente e no separador **Utilização** da sua página, diz o que a aplicação tira dele. Os tipos estão agrupados sob seis títulos, cada um com o número de tipos que contém, por exemplo **Designer (8)**. Cada tipo tem a sua própria caixa de verificação e uma linha curta que diz o que o repositório contém para ele; a caixa de um título marca ou desmarca todos os tipos desse título que podem ser marcados.

| Título | Tipos de utilização (opção) |
|---|---|
| **Designer** | **Categorias** (`use_for_categories`), **Constantes** (`use_for_constants`), **Formulários** (`use_for_forms`), **Inventários** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Ambientes de execução** (`use_for_rte`, a partir da 7.9.0), **Tipos de credencial** (`use_for_credential_types`, a partir da 7.15.0) |
| **Tarefas** | **Agendamentos** (`use_for_schedules`) |
| **Sistema** | **Geral** (`use_for_general`, que inclui também as definições das páginas **Tarefas** e **Segurança**) e, em **Ligações** até à 7.13, **SSH** (`use_for_ssh`), **Assistente de chat** (`use_for_chat_assistant`) e **MCP** (`use_for_mcp`) |
| **Aparência** | **Predefinições** (`use_for_defaults`), **Logótipo** (`use_for_logo`), **Ícone** (`use_for_icon`), **Nome** (`use_for_name`), **Ligações** (`use_for_links`), **Etiquetas** (`use_for_labels`), **Anúncios** (`use_for_announcements`) |
| **Acesso** | **Aviso legal** (`use_for_disclaimer`), **Utilizadores** (`use_for_users`), **Grupos** (`use_for_groups`), **Funções** (`use_for_roles`), **Delegações** (`use_for_delegations`, a partir da 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Ligações** | **Repositórios** (`use_for_repositories`), **Credenciais** (`use_for_credentials`), **Cofres de segredos** (`use_for_secret_stores`), **Registos** (`use_for_registries`, a partir da 7.9.0), **Bases de dados** (`use_for_databases`), **Runners** (`use_for_runners`), **Notificações** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Rastreio** (`use_for_tracing`, a partir da 7.13.0) |

**Formulários**, **Tipos de credencial**, **Inventários**, **Playbooks**, **Workflows** e **Ambientes de execução** podem ser marcados em vários repositórios. Um formulário executa os playbooks do primeiro repositório de **Playbooks**, a menos que indique o seu com `playbookRepository`. Cada um dos outros tipos pertence a um repositório no máximo, e um segundo é recusado pela API e pelo config seed. Um tipo que outro repositório já tem aparece marcado a cinzento e desativado, com uma dica que indica esse repositório: `Already managed by the "platform" repository`.

Ativar ou desativar um tipo de utilização é uma alteração só de um administrador, tal como o **Uri** e o **Ramo** (consulte [Quem pode alterar um repositório](adding.html#who-may-change-a-repository)).

---

## Onde um repositório os guarda

Um repositório guarda um tipo em qualquer ficheiro YAML, com qualquer nome, em qualquer pasta: a chave de topo do ficheiro diz que tipo contém. Essa chave é `controller_` seguido da chave do tipo: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Só os ambientes de execução têm outra, `runner_execution_environments:`. São examinados todos os ficheiros `.yaml` ou `.yml` do repositório, a qualquer profundidade, exceto ficheiros e pastas ocultos. Um ficheiro pode conter vários tipos, e um tipo pode estar repartido por muitos ficheiros.

| Chave | Contém |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | um mapa, para aquilo de que a aplicação tem um só; dá-o um ficheiro no máximo |
| `controller_users:` | uma lista de utilizadores, cada um identificado pelo seu `type` (local quando omitido) e pelo seu `username` |
| `controller_disclaimer:` | uma lista de versões, cada uma identificada pela sua `version` |
| `controller_approval_delegations:` | uma lista de delegações, cada uma identificada pelo seu `user` e pelo seu `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | as funções e as categorias como listas, as constantes como um mapa: consulte [Funções](roles.html), [Categorias](categories.html), [Constantes](constants.html) |
| `runner_execution_environments:` | uma lista de [ambientes de execução](../rte/designer.html), cada um encontrado pelo seu `name`, único em todos os repositórios (`runner_rte:` antes da 7.10.0, ainda lido) |
| `controller_credential_types:` | uma lista de [tipos de credencial personalizados](../credentials/custom-types.html), cada um encontrado pelo seu `name`, único entre os repositórios; a partir da 7.15.0 |
| qualquer outra chave `controller_` | uma lista de entradas, cada uma identificada pelo seu `name` |

Um objeto é identificado pelo seu nome dentro do seu tipo, nunca pelo seu ficheiro: uma entrada movida para outro ficheiro mantém o seu objeto. Uma chave simples (`credentials:`, o `roles:` de um ficheiro de requisitos do Galaxy, o `labels:` de um ficheiro de variáveis) não é de nenhum tipo, e a aplicação nunca a lê nem a escreve. Um formulário nunca é o ficheiro de um tipo, e a chave de um tipo para o qual o repositório não é usado fica intocada, com uma indicação na saída do pull.

### Funções, categorias e constantes

Cada uma das três é um tipo de utilização próprio, contido no máximo num repositório, e tem uma página própria: [Funções](roles.html), [Categorias](categories.html) e [Constantes](constants.html).

Cada uma é lida dos ficheiros do seu repositório que dão a sua chave no nível de topo, com qualquer nome e em qualquer pasta; um ficheiro pode dar as três. Cada uma pode estar repartida por vários ficheiros, cada função, categoria ou constante dada uma só vez: o Designer mostra os ficheiros das categorias e das constantes ao lado dos seus editores, onde se adiciona uma pasta ou um ficheiro e se elimina um. Uma chave que nenhum repositório contém fica local, em ficheiros da sua pasta local: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) ou [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). As que `config.yaml` ainda contém, obsoleto desde a 7.11.0, são movidas para lá no arranque.

{: .note }
> O ficheiro combinado de antes de um repositório, com as chaves simples `roles:`, `categories:` e `constants:`, continua a ser lido na 7.x para uma chave que nenhum ficheiro dê: obsoleto desde a 7.8.0 e já não lido na 8.0, como indicam o registo do servidor, a saída do pull e a página do repositório. Mova cada chave para um ficheiro próprio, por exemplo `roles.yaml` com `controller_roles:`. A partir da 7.9.0, a configuração base passa as suas categorias e constantes para as suas pastas locais no arranque, e mantém as funções que nenhum repositório contém.

O interruptor **Usar para a configuração** de antes desapareceu: uma instância atualizada dá **Funções**, **Categorias** e **Constantes** ao repositório que o tinha. O config seed, as entradas `controller_repositories:` de um repositório e a API continuam a aceitar `use_for_config` como alias obsoleto dos três, com um aviso.

---

## Nos dois sentidos: o git e a aplicação

Um repositório usado para um tipo é mantido em sintonia com a aplicação nos dois sentidos, e a base de dados da aplicação continua a ser o que corre.

| Sentido | O que acontece |
|---|---|
| Do git para a aplicação | Depois de cada pull, clone ou reposição do repositório, e quando o servidor arranca, os seus ficheiros são lidos: um nome novo cria um objeto, uma entrada alterada altera-o, uma entrada removida remove-o. Depois de uma reposição, um objeto sem entrada é antes mantido na aplicação, desligado do repositório |
| Da aplicação para o git | Guardar na aplicação escreve de volta no ficheiro da entrada: só os campos alterados, mantendo os comentários do ficheiro, as outras chaves e as outras entradas. Um objeto novo vai para o fim do primeiro ficheiro que dá a chave do tipo, senão para um ficheiro na raiz com o nome do tipo (`credentials.yaml`, `delegations.yaml`), criado para isso; eliminar remove a sua entrada. Fica à espera do **Push** do repositório |

O que uma entrada omite, ou remove de propósito, segue duas regras, à parte as funções, as categorias e os ambientes de execução:

- **Uma chave removida** de uma entrada de uma lista volta ao valor que um objeto novo recebe; só um segredo é mantido. Num tipo que é um único mapa, como `controller_defaults:`, o que o ficheiro omite fica como a aplicação o tem.
- **`state: absent`** numa entrada de uma lista remove o seu objeto, tal como remover a entrada, também depois de uma reposição. O config seed não o aceita.

Algumas entradas não são aplicadas tal como estão, e a saída do pull di-lo:

| Entrada | O que acontece |
|---|---|
| Não válida | Só ela é recusada, com o seu lugar e o motivo; o objeto com o seu nome fica como estava, e as outras entradas são aplicadas |
| Duas com o mesmo nome | Ambas recusadas, com a indicação dos dois lugares |
| Nomeia um objeto que ainda não existe, como um runner a sua credencial | Fica à espera, e volta a ser lida no próximo pull desse tipo |
| Removida, enquanto algo ainda usa o seu objeto | Recusada: o objeto é mantido até nada o usar |
| Renomeada no git | Seguida quando um nome sai de um ficheiro e um nome novo aparece nele, com o resto inalterado: o objeto mantém os seus segredos e o que o usa |
| Declarada também pelo [config seed](../seed/) | Não aplicada: o objeto do seed, ou o campo da página que ele declara, continua a ser do seed |

### Ativar ou desativar uma utilização

Guardar um repositório com um tipo ativado ou desativado pergunta primeiro o que fazer, e mostra o que a alteração vai fazer.

| Alteração | Pergunta | O que faz |
|---|---|---|
| Ativar | **Ativar Credenciais**: `Usar platform para Credenciais?` | É feito pull do repositório e as suas entradas são lidas; o git ganha num nome que ambos têm; os outros objetos da aplicação são escritos no repositório, à espera do **Push**, sem os seus segredos |
| Desativar | **Desativar Credenciais**: `Deixar de usar platform para Credenciais?` | É feito mais um pull do repositório, e depois os seus objetos são desligados: ficam na aplicação tal como estão, e os ficheiros no git ficam intocados |
| Várias | **Alterar a utilização**: `Alterar para que serve platform?` | Uma só pergunta, com uma secção por tipo, confirmada com **Guardar a utilização** |

A pergunta também lista o que fica na aplicação: os objetos do config seed, os runners que se [registaram por si](../runners/list.html#registration-in-database-mode) em modo base de dados e os que aguardam aprovação. Uma mensagem diz depois o que cada tipo recebeu, por exemplo `Credenciais: 2 lidos dos seus ficheiros, 3 escritos no repositório (à espera do Push), 1 substituídos pelo git, 0 mantidos nesta aplicação.`

### O que diz a saída do pull

**Mostrar saída do último pull** do repositório contém uma linha por tipo depois da própria saída do git.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Um objeto guardado num repositório mostra **Repositório: platform** na sua página (o nome do seu repositório), com o ficheiro da sua entrada na dica. Guardá-lo escreve esse ficheiro, e o **Push** do repositório envia-o para o git.

---

## Segredos

O git nunca contém um segredo em claro: o campo secreto de uma entrada é só uma referência `${ENV}`, resolvida a partir do ambiente. Palavras-passe, tokens, segredos de cliente e chaves escrevem-se como `${SEED_RTE_TOKEN}`, tal como no [config seed](../seed/). Uma entrada com um segredo em claro, ou que indica uma variável não definida, é recusada e indicada na saída do pull; o mesmo acontece com uma variável do próprio servidor (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Um segredo omitido numa entrada mantém o que está na base de dados da aplicação, e a aplicação escreve os seus próprios objetos no git sem os seus segredos.

Um segredo escrito na aplicação para um objeto cuja entrada o dá como referência `${ENV}` é recusado: altere a variável, ou a entrada no git. Como definir as variáveis em cada plataforma está em [Segredos do ambiente](../secrets-from-the-environment.html).

---

## O designer e estes ficheiros

O designer mantém-se afastado dos ficheiros que pertencem aos tipos de utilização, por isso editar um formulário nunca altera uma definição. Nunca lista, lê, escreve nem elimina um ficheiro que dá a chave de um tipo que o seu repositório contém, nem as imagens que esse ficheiro indica. Também recusa escrever um ficheiro cujo conteúdo daria a chave de um tipo, e o carregamento dos formulários nunca lê esse ficheiro como formulário.

---

## Cada tipo, com um exemplo

As entradas de cada tipo estão no formato do config seed, por isso um item do seed e uma entrada de um repositório são intercambiáveis. [Todos os tipos, com um exemplo](config-types.html) mostra o YAML de cada um:

- [Categorias, constantes e funções](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Ambientes de execução](config-types.html#execution-environments){: #execution-environments}
- [Agendamentos](config-types.html#schedules){: #schedules}
- [Geral](config-types.html#general){: #general}
- [Predefinições, logótipo, ícone, nome e ligações](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Etiquetas e anúncios](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Aviso legal](config-types.html#disclaimer){: #disclaimer}
- [Utilizadores e grupos](config-types.html#users-and-groups){: #users-and-groups}
- [Delegações de aprovação](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP e SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositórios](config-types.html#repositories){: #repositories}
- [Credenciais, cofres de segredos e bases de dados](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registos](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Desligados](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notificações e syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Assistente de chat e MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
