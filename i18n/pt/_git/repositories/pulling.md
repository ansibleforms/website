---
layout: default
title: "Fazer pull das alterações"
parent: "Repositórios git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Fazer pull das alterações
{: .no_toc }

Pulls agendados, manuais e pela API, e alterações locais
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fazer pull das alterações

Faz-se pull de um repositório segundo o seu agendamento, no arranque, a partir da página ou através da API; não há nenhum endpoint de webhook. A partir da 7.9.0 um repositório desligado não é puxado por nenhum deles (consulte [Desativar um repositório](adding.html#turning-a-repository-off)).

| Gatilho | Como |
|---|---|
| Agendamento | **Ativar o pull agendado** e um **Agendamento do pull**, por exemplo `0 * * * *` para cada hora |
| Arranque | **Fazer pull ao iniciar a aplicação** clona o repositório, ou faz pull quando já está clonado |
| Página de definições | **Pull** no menu da linha, ou **Pull de todos** por cima da lista (ao lado, a partir da 7.7.0, **Push de todos** faz push de cada repositório com alterações ainda não enviadas) |
| Designer | **Carregar (repositório)**, o botão Recarregar dos Formulários, das Categorias e das Constantes, que faz pull dos repositórios de formulários e recarrega o designer; obter o bloqueio do designer também faz primeiro pull de todos os repositórios de formulários |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` ou `showConnectionsSettings`) ou `POST /api/v2/forms-repos/pull/<name>` (ver abaixo) |

A partir da 7.11.0 um repositório cujo último pull falhou conta no [sino](../notifications/in-the-app.html#the-bell) do cabeçalho até um pull ser bem-sucedido.

### Pull a partir de um pipeline ou de um webhook

O AnsibleForms não tem nenhum recetor de webhooks dedicado, mas uma tarefa de CI ou um webhook do servidor git pode chamar o endpoint de pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Crie o token como descrito em [Tokens de API](../profile/api-token.html), para um utilizador cuja função tenha `showSettings` ou `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` precisa antes de `showDesigner` e `allowFormDesign`, com o designer ligado ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` devolve a `head`, o `pull_status` e o `pull_output`, para que um pipeline possa verificar que commit a instância está a usar depois de um pull.

### Alterações locais

Um pull nunca substitui trabalho ainda não enviado: cada pull verifica primeiro a cópia de trabalho, à procura de alterações sem commit e de commits não enviados.

| Pull | Com alterações ainda não enviadas |
|---|---|
| Segundo o seu agendamento | Saltado, tal como enquanto alguém detém o bloqueio do designer |
| **Pull de todos** | Saltado, com o repositório indicado numa mensagem; faz-se pull dos outros |
| **Pull**, ou a API | Recusado (`409` na API), com a mensagem abaixo |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Envie as alterações, ou descarte-as com **Repor** no menu da linha, que elimina a cópia de trabalho e a clona de novo.
