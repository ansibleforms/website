---
layout: default
title: "Utilizadores e grupos externos"
parent: "Utilizadores e grupos"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Utilizadores e grupos externos
{: .no_toc }

Os utilizadores e grupos de LDAP, Entra ID e OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: os utilizadores e grupos externos vêm de LDAP, Entra ID ou OIDC. Esta página diz o que a aplicação guarda deles.

---

## A página de um utilizador externo

Um utilizador de LDAP, Entra ID ou OIDC tem a sua página em `/settings/users/<source>/<name>`, com `ldap`, `azuread` ou `oidc` como origem, como `/settings/users/ldap/jdoe`. Mostra o que foi registado no último início de sessão do utilizador, só de leitura, já que é o diretório ou o fornecedor de identidade que define quem o utilizador é e os seus grupos. Aqui só se podem alterar o interruptor **Permitir início de sessão** e as funções.

Os seus separadores são os de um utilizador local. **Detalhes** tem o interruptor **Permitir início de sessão**, o nome de utilizador, a origem, o nome, o email, quando o utilizador foi visto pela primeira vez e o seu último início de sessão. O interruptor é gravado com **Guardar**. **Grupos** lista os grupos do último início de sessão. **Funções** lista as funções do utilizador, com **Adicionar função** e **Remover da função** para as que nomeiam o próprio utilizador. **Tokens de API** lista os tokens de API do utilizador, e **Revogar** termina um de imediato.

---

## Terminar sessões e esquecer um utilizador

No canto superior direito, **Terminar sessões** termina a sessão do utilizador em todo o lado, agora. **Esquecer** remove o registo, que volta no seu início de sessão seguinte; as suas tarefas, tarefas guardadas e agendamentos ficam. Um utilizador bloqueado não pode ser esquecido, já que isso o deixaria entrar de novo: o servidor responde `409`, por isso permita primeiro o seu início de sessão. Um utilizador listado só porque uma função o nomeia ainda não tem registo, por isso não há nada para esquecer.

Os grupos deste registo são também os grupos com que a sessão do utilizador trabalha, lidos em direto. Esquecer um utilizador com sessão iniciada deixa-o sem grupos, e sem as funções que esses grupos dão, até voltar a iniciar sessão.

---

## A página de um grupo externo

Um grupo externo tem a sua página em `/settings/groups/<source>/<name>`, com os separadores **Detalhes**, **Utilizadores** (os utilizadores vistos nele no seu último início de sessão), **Funções** e **Formulários**. É só de leitura, exceto nas suas funções: **Adicionar função** e **Remover da função** no separador **Funções** alteram que funções nomeiam o grupo.
