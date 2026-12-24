---
layout: default
title: "No git"
parent: "Aviso legal"
nav_order: 4
translated_from: 4e2fe204af1656830a6e4334185ea5497beedb22
---

# No git
{: .no_toc }

Guardar as versões do aviso legal num repositório ou no seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: a partir da 7.8.0, os textos podem estar no git, revistos como qualquer outro ficheiro. Quem os aceitou fica só na aplicação.

---

## Onde os escrever

Os dois sítios aceitam os mesmos elementos:

| Sítio | Chave | Mais informação |
|---|---|---|
| Um repositório com `use_for_disclaimer` | `controller_disclaimer:` | [Configuração como código](../repositories/config-as-code.html) e o seu tipo [Aviso legal](../repositories/config-types.html#disclaimer) |
| O config seed | `disclaimer:`, com as suas versões em `items:` | [Exemplo](../seed/example.html) |

Por exemplo, num repositório:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## Os campos

Uma versão é encontrada pelo seu número, por isso nunca altere o número de uma que já esteja em uso:

| Campo | Significado |
|---|---|
| `version` | O seu número, a partir de 1. Obrigatório |
| `title`, `text`, `checkbox_label` | O que a caixa de diálogo mostra: um título e uma etiqueta de 200 caracteres no máximo, um texto de 20000 no máximo |
| `enabled` | Se é esta que os utilizadores aceitam; uma versão no máximo |
| `ask_again` | Com o título, o texto ou a etiqueta alterados, `true` volta a pedir a todos os que a aceitaram |

---

## Alterar um texto no git

O que escrever depende de a quem se deve pedir de novo:

| O que quer | O que alterar |
|---|---|
| Corrigir uma gralha, sem pedir de novo a ninguém | O texto da versão |
| Alterar o texto, e pedir de novo a todos | O texto, com `ask_again: true` |
| Novas condições, mantendo o registo das antigas | Adicione uma entrada com a `version` seguinte e `enabled: true`, e ponha a antiga em `enabled: false` |
