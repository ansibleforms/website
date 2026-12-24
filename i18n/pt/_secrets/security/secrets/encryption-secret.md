---
layout: default
title: "O segredo de cifragem"
parent: "Chaves de cifragem"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# O segredo de cifragem
{: .no_toc }

O que cifra, como criar um bom, e que servidores precisam dele
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) é a chave de todos os segredos guardados na base de dados.

---

## O que cifra

Cada segredo guardado é cifrado com AES-256, com um valor inicial aleatório próprio, por isso duas palavras-passe iguais não se parecem na base de dados:

| Segredo guardado | Onde o introduz |
|---|---|
| Palavras-passe, tokens, chaves de cliente e frases-passe de chaves | [Credenciais](../../credentials.html) |
| Endereços de webhook do Slack e do Teams | [Canais de notificação](../../notification-channels.html) |
| A chave de API do modelo, quando foi dada sem uma credencial | O [assistente de chat](../../chat/) no config seed ou num repositório; a aplicação pede uma credencial |
| Os factos e as variáveis de um playbook em pausa, até a sua tarefa terminar | Em lado nenhum: são os [pontos de controlo](../../jobs/pausing.html) que os guardam |
| Os campos de palavra-passe de uma tarefa lançada, a partir da 7.13.0 | O formulário |

Os campos de palavra-passe das tarefas não são cifrados de novo quando [a chave muda](changing.html). Um relançamento de uma tarefa criada com a chave antiga é então recusado, a não ser que [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) ainda contenha essa chave: lance de novo o formulário e introduza a palavra-passe.

Estes não dependem dele:

- **As palavras-passe dos utilizadores locais** são guardadas como um hash de sentido único, por isso ninguém as pode voltar a ler, com ou sem a chave.
- **As sessões e os tokens de API** são assinados com [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Os segredos num [cofre de segredos](../../secret-stores/)** ficam lá; só o acesso do próprio cofre está na base de dados.

---

## Criar um bom segredo

Este comando cria 32 caracteres aleatórios, tudo o que a chave pode conter:

```bash
openssl rand -base64 24
```

| Regra | Porquê |
|---|---|
| 32 caracteres | Só contam os primeiros 32. Uma mais curta é completada com um texto que é público no código-fonte, por isso é mais fraca do que parece |
| Letras simples, algarismos e sinais, sem acentos | Com uma letra acentuada, nada pode ser cifrado |
| Não ser o mesmo que `ACCESS_TOKEN_SECRET` | A fuga de um não revela o outro |

---

## Defini-la

Defina-o no ambiente do servidor, antes de guardar a primeira credencial:

| Onde corre o servidor | Onde defini-lo |
|---|---|
| Kubernetes | Os values do chart, um `Secret` gerado ou um seu: consulte [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker e Podman | O ficheiro de ambiente da aplicação: consulte [Docker](../../installation/docker.html) |
| Instalação nativa | `app.env`: consulte [Nativa](../../installation/native.html) |

As páginas de definições recusam-se a editá-lo, e a API nunca o devolve.

---

## Que servidores precisam dele

Todos os servidores que leem a base de dados precisam do mesmo valor:

| Servidor | Precisa dele |
|---|---|
| Cada nó do controlador e o worker | Sim, o mesmo em todos: consulte [Escalabilidade](../../production/scaling.html) |
| Um runner num modo socket, `outbound` ou `inbound` | Não |
| Um [runner Node](../../rte/run.html) no modo base de dados obsoleto que se regista a si próprio | Sim, consulte [Modos](../../rte/modes.html) |

Não o dê a mais nada: com a chave e uma cópia da base de dados, qualquer pessoa pode ler todos os segredos guardados.
