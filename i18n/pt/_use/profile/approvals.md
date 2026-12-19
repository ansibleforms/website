---
layout: default
title: Aprovações
parent: O seu perfil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Aprovações
{: .no_toc }

As suas aprovações a um utilizador, grupo ou função na sua ausência
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que faz uma delegação

A partir da 7.12.0 uma delegação passa as suas aprovações a outra pessoa durante algum tempo, por umas férias por exemplo. Vai para um de três:

- **Um utilizador**: esse utilizador vota por si.
- **Um grupo**: qualquer membro do grupo vota por si.
- **Uma função**: qualquer pessoa com a função vota por si.

Do primeiro ao último dia, ambos incluídos, no fuso horário da app (**Definições > Aparência > Predefinições**), o seu delegado aprova ou rejeita por si em cada etapa de aprovação que o nomeia: por uma das suas funções, um dos seus grupos ou o seu utilizador. Ver [Delegação](../forms/approval.html#delegation) na página da aprovação.

- Um grupo ou uma função é verificado no momento do voto: quem lá estiver então pode votar por si.
- Conta uma vez no quórum da etapa, seja quem for que vote por si.
- Os votos do job dizem quem votou e por quem: `approved by john, for ldap/maria`.
- Através de um grupo ou função dizem também qual: `approved by john (ldap/DBAs), for ldap/maria`.
- O seu delegado nunca vota por si numa tarefa que lançou, salvo se a aprovação definir `allowSelf`.
- O seu delegado não pode passar a outro o que lhe delegou, e uma delegação não tem efeito enquanto um dos dois estiver bloqueado.
- Os seus grupos são os do seu último início de sessão: um utilizador de diretório que nunca iniciou sessão ainda não tem nenhum.

---

## A vista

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

Enquanto escreve sugere os seus próprios grupos e funções, e todos os utilizadores, grupos e funções quando os pode ver nas definições. Um nome desconhecido é aceite na mesma, como um utilizador de diretório que ainda não iniciou sessão.

Depois **Início** e **Fim**, o primeiro e o último dia, e um **Comentário** opcional, por exemplo o motivo.

- É recusada uma delegação a si próprio, uma que termina antes de começar ou uma que se sobrepõe a outra sua.
- **Remover delegação**, no menu de uma linha, termina uma.
- Uma delegação guardada num repositório mostra um cadeado e é alterada nos seus ficheiros.

---

## Quem pode delegar

Qualquer utilizador pode, salvo se uma das suas funções desligar a opção de função `allowApprovalDelegation` (ver [Opções de função](../repositories/roles.html#role-options)). Nesse caso a vista di-lo e não oferece **Nova delegação**.

---

## Todas as delegações, nas definições

**Definições > Acesso > Delegações** lista as delegações de todos os utilizadores, para um admin, com o ícone de um utilizador, um grupo ou uma função antes de cada delegado. **Novo** e **Editar** abrem a mesma caixa de diálogo, também com **Utilizador**. Uma delegação pode também vir de um repositório com o tipo de utilização **Delegações**, numa lista `controller_approval_delegations:` (ver [Configuração em git](../repositories/config-as-code.html#approval-delegations)), ou da secção `approval_delegations:` do seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` é `user`, `group` ou `role`, `user` se omitido, e diz o que `delegate_to` nomeia.

Cada entrada é identificada pelo seu utilizador e pelo seu primeiro dia.
