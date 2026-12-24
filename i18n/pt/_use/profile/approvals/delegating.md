---
layout: default
title: "Delegar as suas aprovações"
parent: "Aprovações"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Delegar as suas aprovações
{: .no_toc }

Deixar outra pessoa aprovar por si na sua ausência
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os que aprovam tarefas: o que um delegado pode fazer, e como nomear um.

---

## O que faz uma delegação

A partir da 7.12.0 uma delegação passa as suas aprovações a outra pessoa durante algum tempo, por umas férias por exemplo. Vai para um de três:

- **Um utilizador**: esse utilizador vota por si.
- **Um grupo**: qualquer membro do grupo vota por si.
- **Uma função**: qualquer pessoa com a função vota por si.

Do primeiro ao último dia, ambos incluídos, no fuso horário da app (**Definições > Aparência > Predefinições**), o seu delegado aprova ou rejeita por si em cada etapa de aprovação que o nomeia: por uma das suas funções, um dos seus grupos ou o seu utilizador. Ver [Delegação](../../forms/approval.html#delegation) na página da aprovação.

- Um grupo ou uma função é verificado no momento do voto: quem lá estiver então pode votar por si.
- Conta uma vez no quórum da etapa, seja quem for que vote por si.
- Os votos do job dizem quem votou e por quem: `approved by john, for ldap/maria`.
- Através de um grupo ou função dizem também qual: `approved by john (ldap/DBAs), for ldap/maria`.
- O seu delegado nunca aprova por si uma tarefa que lançou, salvo se a aprovação definir `allowSelf`, mas pode rejeitá-la.
- O seu delegado não pode passar a outro o que lhe delegou, e uma delegação não tem efeito enquanto um dos dois estiver bloqueado.
- O sino e **Tarefas > À espera de aprovação** mostram ao seu delegado as tarefas que aguardam por si. Uma mensagem continua a ir só para os endereços e canais que o formulário indica, por isso avise o seu delegado, ou use um canal partilhado.
- O seu delegado também pode votar a partir do Slack: aí o voto conta por si tal como na aplicação.
- Os grupos são os do último início de sessão: um utilizador externo (LDAP ou SSO) que nunca iniciou sessão ainda não tem nenhum.

---

## A vista Aprovações

A partir da 7.12.0 **Perfil > Aprovações** tem dois separadores, cada um uma tabela com a sua contagem junto ao nome:

- **As minhas delegações** (`/profile/approvals`): as delegações que deu, com **Delegado em**, o primeiro e o último dia e um comentário.
- **Delegadas em mim** (`/profile/approvals/to-me`): as delegações que lhe chegam, com **Delegado por**, só de leitura.

**Delegadas em mim** lista as que lhe deram pelo seu nome, e as que lhe chegam por um dos seus grupos ou funções. A sua coluna **Delegado em** mostra qual. Cada separador tem a pesquisa habitual, **Colunas** e **Exportar CSV** na linha do título.

---

## Uma nova delegação

**Nova delegação**, na linha do título de **As minhas delegações**, abre uma caixa de diálogo. O primeiro campo, **Delegar em**, escolhe o tipo: **Utilizador**, **Grupo** ou **Função**. O campo de baixo segue a escolha:

- **Utilizador**: `ldap/maria`. Quem aprova por si, como tipo/nome; um nome só é local.
- **Grupo**: `ldap/DBAs`. Qualquer membro do grupo pode aprovar por si.
- **Função**: `dba`. Qualquer pessoa com a função pode aprovar por si.

Uma função escolhe-se de uma lista com todas as funções da aplicação. Um utilizador ou um grupo escreve-se: são sugeridos os seus próprios grupos, e todos os utilizadores e grupos quando os pode ver nas Definições. Um nome desconhecido é aceite na mesma, como um utilizador externo (LDAP ou SSO) que ainda não iniciou sessão.

Depois **Início** e **Fim**, o primeiro e o último dia, e um **Comentário** opcional, por exemplo o motivo.

- É recusada uma delegação a si próprio, uma que termina antes de começar ou uma que se sobrepõe a outra sua.
- **Remover delegação**, no menu de uma linha, termina uma.
- Uma delegação guardada num repositório ou no config seed mostra antes um cadeado, e é alterada lá.
- Uma delegação que já terminou deixa de ser listada.
- Com a [opção de função](../../repositories/role-options.html) `allowApprovalDelegation` desligada não pode delegar, e as delegações que já fez deixam de contar.
