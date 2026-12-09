---
layout: default
title: Configuração
parent: Variáveis de ambiente
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configuração
{: .no_toc }

O config seed, onde é guardado o conteúdo do Designer, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Altere estas para declarar a configuração num config seed, e para usar git ou templates ytt.

---

## Exemplo

Aplicar um config seed montado e verificá-lo a cada cinco minutos. No `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Um seed inválido impede o servidor de arrancar. Consulte [Config seed](../seed/) para o formato do ficheiro.

---

## Onde é guardado o conteúdo do Designer

Desde a 7.11.0 o conteúdo do Designer é guardado na base de dados: os formulários, as funções, as categorias, as constantes, os workflows, os ficheiros de variáveis, os inventários e os ambientes de execução. Os playbooks continuam a ser ficheiros, em [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) ou na cópia de trabalho de um repositório.

| Conteúdo | De onde vem |
|---|---|
| Os ficheiros de um repositório | A sua cópia de trabalho, lida para a base de dados depois de cada clone, pull e push. Uma gravação no Designer escreve também o ficheiro na cópia de trabalho, para que o **Push** o envie |
| Os ficheiros locais | Só a base de dados. Cada um mantém as suas últimas dez versões, e o **Restaurar** do Designer repõe-os a partir de uma cópia de segurança |

Os inventários e os ficheiros de variáveis locais são também escritos em [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) e [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) a cada alteração, para um runner que partilha os ficheiros da aplicação e um playbook que lê um pelo seu caminho.

### Atualizar para a 7.11.0
{: .no_toc }

O primeiro arranque da 7.11.0 importa uma vez o conteúdo de antes, depois da cópia de segurança da atualização:

1. A configuração base, a sua cópia na base de dados quando estava guardada aí, senão o `config.yaml` de um repositório de formulários, senão o ficheiro em `CONFIG_PATH`: as suas funções, categorias e constantes passam a ficheiros locais `roles.yaml`, `categories.yaml` e `constants.yaml`, a não ser que um repositório já dê essa chave.
2. As pastas locais: `FORMS_FOLDER_PATH` (quando nenhum repositório é usado para formulários), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` e `CONSTANTS_PATH`.
3. Os formulários à espera em `FORMS_STAGING_PATH`, movidos para o primeiro repositório de formulários.

Nada em disco é apagado, e a importação não volta a correr. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` e `OLD_BACKUP_DAYS` são obsoletas: o servidor regista um aviso no arranque enquanto uma estiver definida, e saem na 8.0. As Definições > Geral já não têm um separador **Configuração**; o **Config seed file** está no seu separador **Servidor**.

`GET /api/v2/settings/config` continua a devolver as funções como `config_yaml`, para Definições > Funções; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` e `GET /api/v2/config/mode` respondem `410 Gone`.

---

## Variáveis

Todas as variáveis deste grupo, com o seu tipo, predefinição e descrição:

{% include env_vars_table.html group="configuration" %}
