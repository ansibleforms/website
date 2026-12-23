---
layout: default
title: "Onde se guardam as funções"
parent: "Funções"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Onde se guardam as funções
{: .no_toc }

Num repositório git, ou numa pasta local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que guardam as funções em ficheiros: onde ficam, e como são verificadas.

---

## As funções num repositório

As funções são uma lista sob `controller_roles:`, lida do repositório com o tipo de utilização **Funções**, um repositório no máximo.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

O tipo de utilização **Funções** está em **Acesso** no passo **Utilização** de um repositório (consulte [Os tipos de utilização](../config-as-code.html#the-usage-types)). Qualquer ficheiro YAML do repositório, com qualquer nome e em qualquer pasta, que dê `controller_roles:` no nível de topo contém funções: um ficheiro pode contê-las todas, ou podem estar repartidas por vários, servidas pela ordem dos seus ficheiros. Uma função é encontrada pelo seu nome, por isso é dada uma só vez, num só ficheiro.

---

## Como o ficheiro é verificado

Cada função é verificada por si: uma que não é válida é recusada sozinha, servindo-se entretanto a última versão lida, e as outras são servidas. Uma função que nomeia um grupo ou utilizador local, um runner ou um cofre de segredos que não existe é servida tal como está, e o nome é indicado na página do repositório e na saída do seu pull, para que um erro de escrita não passe despercebido. As funções `admin` e `default` existem sempre: a que um pull deixa de dar mantém a sua última versão, senão `admin` contém `local/admins` e `default` nada mais do que as predefinições da aplicação.

---

## Sem um repositório

Sem um repositório para elas, as funções são ficheiros da pasta local [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) a partir da 7.11.0, no mesmo formato e verificadas da mesma forma, editadas na página **Funções**. A partir da 7.12.0, uma instalação nova começa com um `roles.yaml` nessa pasta, com as funções `admin` e `default`. As funções de `config.yaml`, obsoleto, são movidas para o `roles.yaml` dessa pasta no arranque (consulte [Onde são guardadas as funções, as categorias e as constantes](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Ligar **Funções** num repositório escreve-as nele, à espera do seu **Push** (consulte [Ativar ou desativar uma utilização](../config-as-code.html#turning-a-usage-on-or-off)).
