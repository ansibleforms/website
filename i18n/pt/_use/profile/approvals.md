---
layout: default
title: Aprovações
parent: O seu perfil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Aprovações
{: .no_toc }

Entregue as suas aprovações a outro utilizador enquanto está ausente
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que faz uma delegação

A partir da 7.12.0 uma delegação entrega as suas aprovações a outro utilizador durante algum tempo, por exemplo nas férias.

Do primeiro ao último dia, ambos incluídos, no fuso horário da app (**Definições > Aparência > Predefinições**), o seu delegado aprova ou rejeita por si em cada etapa de aprovação que o nomeia: por uma das suas funções, um dos seus grupos ou o seu utilizador. Os votos da tarefa dizem quem votou e por quem, `approved by john, for ldap/maria`, e conta uma vez no quórum da etapa, seja quem for a votar. Ver [Delegação](../forms/approval.html#delegation) na página da aprovação.

- O seu delegado nunca vota por si numa tarefa que lançou, salvo se a aprovação definir `allowSelf`.
- O seu delegado não pode passar a outro o que lhe delegou, e uma delegação não tem efeito enquanto um dos dois estiver bloqueado.
- Os seus grupos são os do seu último início de sessão: um utilizador de diretório que nunca iniciou sessão ainda não tem nenhum.

---

## As suas delegações

**Perfil > Aprovações** lista as suas delegações, com o utilizador, o primeiro e o último dia e um comentário. **Nova delegação**, na linha do título, abre uma caixa de diálogo:

| Campo | O que aceita |
|---|---|
| **Delegar em** | O utilizador, como `<type>/<username>`: `ldap/john`, `entraid/anna`, ou um nome só para um utilizador local |
| **Início**, **Fim** | O primeiro e o último dia |
| **Comentário** | Opcional, por exemplo o motivo |

É recusada uma delegação a si próprio, uma que termina antes de começar ou uma que se sobrepõe a outra sua. **Remover delegação**, no menu de uma linha, termina uma. Uma delegação guardada num repositório mostra um cadeado e é alterada nos seus ficheiros.

Por baixo, **Delegadas em mim** lista as delegações que outros lhe deram, só de leitura.

---

## Quem pode delegar

Qualquer utilizador pode, salvo se uma das suas funções desligar a opção de função `allowApprovalDelegation` (ver [Opções de função](../repositories/roles.html#role-options)). Nesse caso a vista di-lo e não oferece **Nova delegação**.

---

## Todas as delegações, nas definições

**Definições > Acesso > Delegações** lista as delegações de todos os utilizadores, para um admin. **Novo** e **Editar** abrem a mesma caixa de diálogo, também com **Utilizador**. Uma delegação pode também vir de um repositório com o tipo de utilização **Delegações**, numa lista `controller_approval_delegations:` (ver [Configuração em git](../repositories/config-as-code.html#approval-delegations)), ou da secção `approval_delegations:` do seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Cada entrada é identificada pelo seu utilizador e pelo seu primeiro dia.
