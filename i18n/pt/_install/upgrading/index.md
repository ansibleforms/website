---
layout: default
title: "Atualizar"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Atualizar
{: .no_toc }

Passe o AnsibleForms para uma versão mais recente
{: .fs-6 .fw-300 }

---

Para administradores de uma instância em execução: passe para uma versão mais recente, com o método com que a instalou.

---

## Nesta secção

O procedimento de atualização depende da forma como instalou o AnsibleForms. Cada método é descrito na sua própria página:

| Página | O que abrange |
|---|---|
| [Atualizar para a v7](../upgrade-7.html) | O que alterar enquanto ainda está na 6.5, antes de passar para a 7 |
| [Com o instalador](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, para uma instalação que o instalador fez ou consegue assumir: cópia de segurança, notas de versão e reversão |
| [Docker](docker.html) | Obtenha a nova imagem e recrie o contentor com as mesmas definições |
| [Docker Compose](docker-compose.html) | Obtenha a nova imagem e reinicie o projeto docker-compose |
| [A partir do código-fonte](from-source.html) | Obtenha o novo código, compile-o novamente e reinicie a aplicação |
| [Kubernetes](kubernetes.html) | Atualize o repositório de charts e execute `helm upgrade` com os seus valores |

{: .note }
> **Primeiro a cópia de segurança** Faça uma cópia de segurança antes de atualizar (**Definições → Cópias de segurança**). O esquema da base de dados é atualizado no primeiro arranque da nova versão, por isso a cópia de segurança é o seu ponto de reversão se algo correr mal. A partir da 7.3.0 o worker também faz uma sozinho antes de atualizar a partir de uma versão mais antiga, com o nome da versão, a menos que [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) seja `0`.

A versão que recebe depende da tag de imagem que executa: `latest` segue a versão principal mais recente, enquanto uma tag como `7` se mantém nessa versão principal. Todas as tags estão listadas em [Tags da imagem](../installation/#image-tags).

---

## Da 7.13 para a 7.14

A 7.14.0 agrupa as definições por aquilo para que servem, e algumas desapareceram ou são lidas de outra forma. Verifique estes pontos depois da atualização, seja qual for o método:

* **Definições que mudaram de lugar**: as definições das tarefas têm uma página própria, **Definições > Sistema > Tarefas**, e as do início de sessão, dos tokens, do HTTPS, dos cabeçalhos e das expressões estão em **Definições > Sistema > Segurança**. **SSH**, **Assistente de chat** e **MCP** passaram de **Ligações** para **Sistema**. Os seus valores ficam como estão
* **O nível de registo da consola**: a consola segue [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Se `LOG_CONSOLE_LEVEL` (`notice` quando não definida) era diferente, `docker logs` e `kubectl logs` mostram mais ou menos linhas do que antes
* **O filtro da saída das tarefas**: a sua predefinição é a palavra `low`, e já não o texto `[low]`. Um valor que tenha definido mantém-se (consulte [Acompanhar uma tarefa](../jobs/following.html#follow-a-job))
* **A pesquisa do registo do servidor**: procura o texto que escreve, e já não uma expressão regular

Quatro variáveis já não são lidas. Remova-as do ambiente: uma que ainda esteja definida é indicada no registo no arranque, e uma no `controller_general:` de um repositório é ignorada e indicada na saída do pull:

| Variável | O que vale agora |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` é também o nível da consola |
| `JOBS_LIST_SIZE` | A lista de tarefas mostra todas as tarefas, em páginas |
| `LOG_VIEW_LINES` | O registo do servidor mostra todas as linhas, em páginas |
| `RTE_FILES_MAX_MB` | As pastas enviadas a um runner não têm limite de tamanho |

Os antigos endereços das páginas que mudaram de lugar não são encontrados, e não redirecionam. Altere os marcadores e as ligações que os usam:

| Até à 7.13 | A partir da 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, ou `/settings/jobs` para a validação no lançamento, as extravars a mascarar e os campos do utilizador |
| `/settings/general/jobs` | `/settings/jobs`, ou `/settings/general/folders` para as pastas |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` e `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Voltar a uma versão mais antiga

Uma versão mais antiga arranca numa base de dados que uma mais recente atualizou, e pode parecer saudável, mas já não encontra tudo o que a atualização mudou de lugar. O que restaura depende da versão a que volta:

| Voltar à | O que restaurar | Porquê |
|---|---|---|
| 7.11.0 ou mais recente | Nada | Estas versões leem a mesma base de dados e os mesmos ficheiros |
| 7.8.0 a 7.10.x | O `config.yaml` da cópia de segurança, ou a cópia de segurança inteira | As funções passaram do `config.yaml` para uma pasta própria na 7.11.0, e as categorias e as constantes na 7.9.0. Sem elas não há formulários, e nenhuma tarefa é executada |
| 7.7.x ou anterior | A cópia de segurança inteira | A 7.8.0 também mudou a forma como um agendamento único guarda o seu momento, e a 7.6.0 mudou o nome de uma coluna das definições |
| 6.5 | A cópia de segurança inteira | As ligações AWX, as definições de email e as definições de datasources mudaram de lugar ou desapareceram, e a 6.5 mostra a sua página do esquema em vez dos formulários |

Use uma cópia de segurança feita **antes** da atualização: a sua, ou a que o próprio AnsibleForms faz antes de atualizar a base de dados, a partir da 7.3.0, com a descrição *Before the upgrade to* e a nova versão. A partir da 7.15.0 a retenção acaba por remover esta última, por isso descarregue-a se puder precisar dela mais tarde. Uma feita na nova versão contém um `config.yaml` vazio. Tudo o que foi guardado depois da cópia de segurança, tarefas incluídas, perde-se com um restauro completo.

Três coisas valem para todos os métodos:

* **Esvazie primeiro a base de dados**, e depois carregue a cópia de segurança: caso contrário, as tabelas que só a versão mais recente tem ficariam, e confundiriam a próxima atualização
* **Remova a pasta `roles`** assim que o `config.yaml` estiver de volta, quando desce abaixo da 7.11.0, e abaixo da 7.9.0 também `categories` e `constants`, nunca na 7.9 ou na 7.10, que as usam: a versão mais antiga ignora o que remove, mas a próxima atualização usá-las-ia em vez do seu `config.yaml`
* **Mantenha o MySQL na 9.7** se a atualização o passou para lá: o MySQL 8.4 recusa-se a arrancar com os ficheiros da 9.7, enquanto as versões mais antigas do AnsibleForms funcionam com a 9.7

Os passos de cada método estão em **Reverter** na sua página: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [A partir do código-fonte](from-source.html#roll-back) e [Kubernetes](kubernetes.html#roll-back). O [instalador](../installation/installer.html#load-a-backup-by-hand) oferece a sua própria reversão quando a nova versão não responde, que restaura a base de dados e, a partir do instalador 7.14.0, o `config.yaml` de uma versão anterior à 7.11.0. Uma base de dados externa em Kubernetes cabe-lhe a si restaurar.
