---
layout: default
title: "Bloquear um início de sessão"
parent: "Utilizadores e grupos"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Bloquear um início de sessão
{: .no_toc }

Impedir a entrada de um utilizador sem eliminar nada
{: .fs-6 .fw-300 }

---

Para administradores: termine as sessões de um utilizador e recuse o seu início de sessão seguinte.

O interruptor **Permitir início de sessão** na página de um utilizador bloqueia o utilizador, local ou de um diretório, sem eliminar nada.

Desligado e guardado com **Guardar**, depois de uma confirmação, as sessões e os tokens de API do utilizador terminam de imediato e todos os inícios de sessão são recusados até o voltar a ligar. A lista de utilizadores tem **Bloquear início de sessão** e **Permitir início de sessão** no menu de cada linha para o mesmo efeito, sem ser preciso guardar. Um token de um fornecedor de [Autenticação JWT](../authentication/jwt.html) é recusado em 30 segundos.

Não pode bloquear o utilizador `admin`, nem o seu próprio início de sessão.
