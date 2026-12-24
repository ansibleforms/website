---
layout: default
title: "Atualizar"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 7d82cef2357b37f49e376f742914b73f9aa4b470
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

## Voltar a uma versão mais antiga

Uma versão mais antiga arranca numa base de dados que uma mais recente atualizou, e pode parecer saudável, mas já não encontra tudo o que a atualização mudou de lugar. O que restaura depende da versão a que volta:

| Voltar à | O que restaurar | Porquê |
|---|---|---|
| 7.11.0 ou mais recente | Nada | Estas versões leem a mesma base de dados e os mesmos ficheiros |
| 7.8.0 a 7.10.x | O `config.yaml` da cópia de segurança, ou a cópia de segurança inteira | As funções passaram do `config.yaml` para uma pasta própria na 7.11.0, e as categorias e as constantes na 7.9.0. Sem elas não há formulários, e nenhuma tarefa é executada |
| 7.7.x ou anterior | A cópia de segurança inteira | A 7.8.0 também mudou a forma como um agendamento único guarda o seu momento, e a 7.6.0 mudou o nome de uma coluna das definições |
| 6.5 | A cópia de segurança inteira | As ligações AWX, as definições de email e as definições de datasources mudaram de lugar ou desapareceram, e a 6.5 mostra a sua página do esquema em vez dos formulários |

Use uma cópia de segurança feita **antes** da atualização: a sua, ou a que o próprio AnsibleForms faz antes de atualizar a base de dados, a partir da 7.3.0, com a descrição *Before the upgrade to* e a nova versão. Uma feita na nova versão contém um `config.yaml` vazio. Tudo o que foi guardado depois da cópia de segurança, tarefas incluídas, perde-se com um restauro completo.

Três coisas valem para todos os métodos:

* **Esvazie primeiro a base de dados**, e depois carregue a cópia de segurança: caso contrário, as tabelas que só a versão mais recente tem ficariam, e confundiriam a próxima atualização
* **Remova a pasta `roles`** assim que o `config.yaml` estiver de volta, quando desce abaixo da 7.11.0, e abaixo da 7.9.0 também `categories` e `constants`, nunca na 7.9 ou na 7.10, que as usam: a versão mais antiga ignora o que remove, mas a próxima atualização usá-las-ia em vez do seu `config.yaml`
* **Mantenha o MySQL na 9.7** se a atualização o passou para lá: o MySQL 8.4 recusa-se a arrancar com os ficheiros da 9.7, enquanto as versões mais antigas do AnsibleForms funcionam com a 9.7

Os passos de cada método estão em **Reverter** na sua página: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [A partir do código-fonte](from-source.html#roll-back) e [Kubernetes](kubernetes.html#roll-back). O [instalador](../installation/installer.html#load-a-backup-by-hand) oferece a sua própria reversão logo depois de uma atualização, que restaura a base de dados.
