---
layout: default
title: "Alterar um segredo"
parent: "Segredos do ambiente"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Alterar um segredo
{: .no_toc }

Dar um valor novo ao servidor, e fazer com que o use
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o servidor só lê o seu ambiente quando arranca, por isso um valor novo exige um reinício.

---

## Os passos

Um repositório git exige também um pull depois do reinício:

1. Altere o valor onde está guardado: o gestor de segredos, o `Secret` ou o ficheiro.
2. [Reinicie o servidor](#restarting-the-server).
3. O config seed é aplicado no arranque. Para um repositório git, use **Pull** no repositório, ou espere pelo seu próximo pull.

---

## Reiniciar o servidor

A forma de reiniciar depende de onde corre o servidor:

| Onde | Comando |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker ou Podman | Remova o contentor e execute-o de novo: um simples reinício mantém as variáveis antigas |
| Instalação nativa | `sudo systemctl restart ansibleforms` |

Um `Secret` que muda não reinicia os pods que o leem como variáveis, seja quem for que o alterou. Com vários nós da aplicação, reinicie-os todos.
