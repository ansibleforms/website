---
layout: default
title: "Configuração"
parent: "Variáveis de ambiente"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configuração
{: .no_toc }

O config seed, onde a configuração é guardada, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Altere estas para decidir de onde vem a configuração: um config seed, a base de dados, git ou templates ytt.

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

## Onde são guardadas as funções, as categorias e as constantes

As funções, as categorias e as constantes são lidas cada uma dos seus próprios ficheiros, por esta ordem:

1. O repositório com o tipo de utilização **Funções**, **Categorias** ou **Constantes**: os seus ficheiros que dão `controller_roles:`, `controller_categories:` ou `controller_constants:`, senão o ficheiro combinado de antes na sua raiz (obsoleto).
2. Caso contrário, os ficheiros da sua pasta local que dão essa chave: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) ou [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Caso contrário, o que resta em `config.yaml` (obsoleto, ver abaixo).

Ver [Configuração em git](../repositories/config-as-code.html#roles-categories-and-constants), [Funções](../repositories/roles.html), [Categorias](../repositories/categories.html) e [Constantes](../repositories/constants.html).

### config.yaml está obsoleto
{: .no_toc }

Desde a 7.11.0 `config.yaml` está obsoleto, e na 8.0 deixa de ser lido. No arranque, após um ponto de restauro, a aplicação move os seus `roles:`, `categories:` e `constants:` para `roles.yaml` de `ROLES_PATH`, `categories.yaml` de `CATEGORIES_PATH` e `constants.yaml` de `CONSTANTS_PATH`, com os seus comentários. Faz o mesmo com a cópia guardada na base de dados por [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Uma chave só é movida enquanto nenhum repositório a contém e a sua pasta ainda não tem um ficheiro que a dê.

O que não pode ser movido fica em `config.yaml` e é lido dele até à 8.0, como indica o registo do servidor: um modelo ytt, ou um ficheiro que a aplicação não consegue escrever, como um montado a partir de um ConfigMap. Mova essas chaves à mão para ficheiros próprios, ou para um repositório usado para elas.

`CONFIG_PATH` e `ENABLE_CONFIG_IN_DATABASE` registam um aviso no arranque enquanto estão definidas, tal como cada chamada a `PUT /api/v2/settings/importConfig` e `PUT /api/v2/settings/exportConfig`. **Definições > Sistema > Geral** já não tem o separador **Configuração**: **Config seed file** está no separador **Servidor**, aquele com que a página abre.

---

## Variáveis

Todas as variáveis deste grupo, com o seu tipo, predefinição e descrição:

{% include env_vars_table.html group="configuration" %}
