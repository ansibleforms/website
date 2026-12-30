---
layout: default
title: "Todos os tipos, com um exemplo"
parent: "Configuração em git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Todos os tipos, com um exemplo
{: .no_toc }

O YAML de cada tipo de definição que um repositório pode guardar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que escrever em cada chave da [Configuração em git](config-as-code.html).

As entradas de cada tipo estão no formato do config seed, por isso um item do seed e uma entrada de um repositório são intercambiáveis. Os nomes de ficheiros abaixo são exemplos: qualquer nome e qualquer pasta serviriam.

---

## Categorias, constantes e funções

As categorias e as funções são listas, as constantes um mapa, cada uma sob a sua própria chave.

```yaml
# config/categories.yaml
controller_categories:
  - name: Default
    icon: bars
  - name: Storage
    icon: database
# config/constants.yaml
controller_constants:
  mail_domain: example.com
# config/roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
  - name: default
    groups: []
  - name: operators
    groups:
      - local/operators
    options:
      allowJobRelaunch: true
```

Cada função é verificada por si: uma que não é válida é recusada sozinha, e as outras são servidas. As funções podem estar repartidas por vários ficheiros, servidas pela ordem dos seus ficheiros. Ver [Funções](roles.html), [Categorias](categories.html) e [Constantes](constants.html) para os seus campos.

---

## Ambientes de execução

A partir da 7.9.0, os ambientes de execução são uma lista `runner_execution_environments:`, em tantos repositórios quantos as equipas quiserem.

```yaml
# rte-netapp/execution_environment.yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    ansible_collections:
      - name: netapp.ontap
    python_packages:
      - netapp-lib
    registry:
      name: ghcr
```

O Designer cria cada um numa pasta própria. Um nome é único em todos os repositórios: dois com o mesmo nome são ambos indicados num erro, e nenhum é compilado. Consulte [A definição](../rte/designer.html#the-definition) para todas as chaves.

---

## Agendamentos

Os agendamentos são uma lista `controller_schedules:`, cada entrada indicando o formulário que executa, com o horário dado por exatamente um de `cron`, `rrule` ou `one_time_run`.

```yaml
controller_schedules:
  - name: Nightly cleanup
    form: Cleanup
    rrule: DTSTART;TZID=Europe/Brussels:20261201T020000 RRULE:FREQ=DAILY;INTERVAL=1
    extra_data:
      retention_days: 14
  - name: Workday backup
    form: Backup
    cron: '30 22 * * 1-5'
```

As tarefas "Executar mais tarde" que os utilizadores planeiam ficam na aplicação. Consulte [Horários e fim](../jobs/schedules/timing.html) para os horários e as perguntas.

---

## Geral

As definições **Geral** são um mapa, pelos nomes das suas variáveis de ambiente em minúsculas. As das páginas **Tarefas** e **Segurança** estão entre elas.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Só são aceites as variáveis que estas páginas alteram; uma chave em maiúsculas, ou uma variável definida no ambiente real, é recusada. Também o são as variáveis que decidem o que o servidor executa, lê ou em que confia, que só as páginas alteram: as `*_COMMAND` e `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` e as do início de sessão da Microsoft `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` e `AZURE_GRAPH_URI`. Uma variável cujo nome termina em `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` ou `_TOKEN` é só uma referência `${ENV}`, a uma variável com outro nome: a própria `${METRICS_TOKEN}` é do servidor, e é recusada.

A partir da 7.14.0 uma variável que a aplicação já não lê, como `jobs_list_size`, é ignorada em vez de recusada. O resto do ficheiro é aplicado, e uma linha `Deprecated` da saída do pull indica o seu nome (consulte [as variáveis que já não são lidas](../upgrading/#from-713-to-714)).

---

## Predefinições, logótipo, ícone, nome e ligações

As páginas de Aparência são um mapa cada uma, com o que a página guarda.

```yaml
# branding.yaml, its images in the assets folder beside it
controller_defaults:
  default_theme: dark
  default_theme_color: "#198754"
  default_forms_view: tiles
  default_menu_width: 21
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_language: fr
controller_logo:
  logo: assets/logo.png
controller_icon:
  icon: assets/icon.svg
controller_name:
  app_name: ACME Automation
controller_links:
  show_observability: true    # from 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true
```

O logótipo e o ícone são imagens do repositório, indicadas em relação ao ficheiro que as indica. Um campo que o config seed declara continua a ser do seed.

---

## Etiquetas e anúncios

As etiquetas e os anúncios são listas de entradas, cada uma identificada pelo seu nome.

```yaml
controller_labels:
  - name: Production
    color: red
    enabled: true
    position: 1
controller_announcements:
  - name: Maintenance
    message: The app is down on Sunday from 8 to 10.
    level: warning
    start_at: 2030-01-06T08:00:00Z
    end_at: 2030-01-06T10:00:00Z
```

Um anúncio cujo fim já passou não é importado, o que é dito numa linha `Not imported` da saída do pull.

---

## Aviso legal

O aviso legal é uma lista de versões, cada uma identificada pela sua `version`, com no máximo uma ativada.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Um texto alterado no git corrige essa versão; `ask_again: true` volta a perguntar a todos os que a aceitaram. Quem aceitou o quê nunca está no git.

---

## Utilizadores e grupos

A entrada de um grupo lista os seus membros locais; a entrada de um utilizador não diz nada dos seus grupos.

```yaml
controller_groups:
  - name: operators
    description: Run the daily forms
    users:
      - alice
      - bob
controller_users:
  - username: alice
    email: alice@example.com
  - username: bob
    email: bob@example.com
    password: ${BOB_PASSWORD}
  - username: jdoe
    type: ldap
    blocked: true
    description: Left on 2026-10-31
```

A `password` de um utilizador local é só uma referência `${ENV}`, convertida em hash ao ser lida. Um utilizador externo (`ldap`, `entraid`, `oidc`) dá só a sua `description` e `blocked`. O admin incorporado nunca é lido do git nem escrito nele.

Um utilizador local novo precisa de um grupo: a sua entrada é recusada até a entrada de um grupo o listar em `users`. Remover a entrada de um utilizador externo bloqueado levanta o bloqueio: ele pode voltar a iniciar sessão, por isso mantenha a entrada de quem saiu.

---

## Delegações de aprovação

A partir da 7.12.0 as [delegações de aprovação](../profile/approvals/managing.html) são uma lista `controller_approval_delegations:`: as aprovações de um utilizador passam para outro utilizador, grupo ou função do primeiro ao último dia, ambos incluídos.

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` é `user`, `group` ou `role`, `user` se omitido, e diz o que `delegate_to` nomeia.

---

## LDAP e SSO

Os diretórios LDAP e os fornecedores SSO são listas, cada um indicando a credencial com que inicia sessão.

```yaml
controller_ldap:
  - name: main
    server: ldap.example.com
    credential: ldap-bind
    position: 1
controller_sso:
  - name: corp
    provider: entraid
    credential: corp-client
    enable: true
  - name: portal
    provider: jwt
    issuer: https://keycloak.example.com/realms/example
    audience: ansibleforms-api
    username_claim: preferred_username
    groups_claim: groups
    enable: true
```

A entrada chamada `main` é o diretório principal, que nunca muda de nome nem é eliminado. `position` mantém a ordem de pesquisa, e `domains` os domínios de início de sessão do diretório.

Um `provider` é um de três, e `auto_login: true` numa entrada salta a página de início de sessão para ela:

| `provider` | O que é | Ativados ao mesmo tempo |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | um |
| `oidc` | [OIDC](../authentication/oidc.html) | um |
| `jwt` | [Autenticação JWT](../authentication/jwt.html), só para a API, a partir da 7.10.0; não tem credencial | vários |

---

## Repositórios

Um repositório pode conter os outros repositórios, no formato dos itens `repositories:` do config seed.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

O repositório que os contém nunca está nos seus próprios ficheiros, uma entrada nunca define `use_for_repositories`, e um utilizador ou um token no `uri` é recusado: indique uma credencial em vez disso. Uma entrada removida elimina o seu repositório, a não ser que tenha alterações ainda não enviadas. Quando nenhum ficheiro dá já `controller_repositories:`, os repositórios ficam na aplicação, desligados dele. Uma utilização que outro repositório já tem é recusada, e o resto da entrada é aplicado.

---

## Credenciais, cofres de segredos e bases de dados

As credenciais são lidas primeiro, e depois tudo o que indica uma delas.

```yaml
controller_credentials:
  - name: git-bot
    credential_type: git
    user: bot
    password: ${GIT_BOT_TOKEN}
  - name: cmdb-login
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    user: svc_forms
    password: ${CMDB_PASSWORD}
controller_secret_stores:
  - name: vault
    type: vault
    credential: vault-login
controller_databases:
  - name: cmdb
    description: The CMDB
    credential: cmdb-login
```

Remover a entrada de uma credencial enquanto algo ainda a usa é recusado, o que é dito na saída do pull.

---

## Registos

A partir da 7.9.0 os [registos](../registries.html) são uma lista `controller_registries:`, cada um indicando a sua credencial, do tipo registry.

```yaml
controller_registries:
  - name: ghcr
    description: The team's images
    url: ghcr.io/myorg
    credential: ghcr-login
  - name: lab
    url: registry.lab.example.com:5000
    tls_verify: false
```

O `url` de um registo é o seu host, com a sua porta e o seu caminho, se os houver. A sua `credential` omite-se para um registo público, e `tls_verify` está ligado salvo indicação em contrário. Uma entrada ainda nomeada por um ambiente de execução (`registry: { name: ghcr }`) não pode ser removida.

---

## Runners

Um runner indica a sua credencial, do tipo do runner, e fica à espera enquanto ela falta.

```yaml
controller_runners:
  - name: rte-main
    type: rte
    rte_mode: outbound
    credential: rte-main
    rte_max_jobs: 4
    is_default: true
    enabled: true
```

Um runner que se [registou por si](../runners/list.html#registration-in-database-mode) em modo base de dados, ou um que aguarda aprovação, fica na aplicação.

---

## Desligados

A partir da 7.9.0 uma entrada de um repositório, de uma credencial, de um cofre de segredos, de uma base de dados ou de um registo que está desligada diz `enabled: false`.

A aplicação escreve-o só para uma que está desligada, e uma entrada sem ele está ligada. Consulte [Desativar um repositório](adding.html#turning-a-repository-off) e [Desativar uma credencial](../credentials.html#turning-a-credential-off).

---

## SSH

A chave SSH da aplicação e os hosts em que confia são um mapa, lido logo a seguir aos repositórios, antes de serem clonados.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` é só uma referência `${ENV}`, nunca escrita no git: se for omitida, a aplicação mantém a sua. `known_hosts` contém uma linha de known_hosts por servidor, e uma lista vazia limpa-os.

---

## Notificações e syslog

Os canais de notificação, os servidores syslog e, a partir da 7.13.0, os coletores de rastreios são listas de entradas; uma aplicação do Slack, a partir da 7.12.0, nomeia uma credencial para cada um dos seus dois tokens.

```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
  - name: dba-slack                    # uma aplicação do Slack: responde-se às aprovações no Slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
controller_syslog:
  - name: siem
    host: siem.example.com
    port: 6514
    protocol: tls4
    receives: audit
controller_tracing:                    # os coletores de Ligações > Rastreio
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # uma credencial do tipo tracing
    sample_percent: 50
```

---

## Assistente de chat e MCP

As definições do assistente de chat e de MCP são um mapa cada uma.

```yaml
controller_chat_assistant:
  enable_chat: true
  provider: openai
  model: gpt-5
  api_key: ${CHAT_API_KEY}
  allow_job_status: false
controller_mcp:
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false
```

`enable_chat` e as chaves de MCP são nomes de variáveis de ambiente em minúsculas. Uma variável definida no ambiente real nunca é escrita, e um mapa que a dá é recusado. `api_key` é só uma referência `${ENV}`, ou é omitida. Um ficheiro que altera o fornecedor, o endereço ou a verificação do certificado do chat sem dar a sua chave ou credencial limpa as guardadas, para que a chave nunca vá para outro servidor.
