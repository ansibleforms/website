---
layout: default
title: "Gerir delegações"
parent: "Aprovações"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Gerir delegações
{: .no_toc }

Quem pode delegar, e as delegações de todos os utilizadores
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: a opção de função, a lista nas Definições, e as delegações guardadas em ficheiros.

---

## Quem pode delegar

Qualquer utilizador pode, salvo se uma das suas funções desligar a opção de função `allowApprovalDelegation` (consulte [Opções de função](../../repositories/role-options.html)). Nesse caso a vista di-lo e não oferece **Nova delegação**.

---

## Todas as delegações, nas definições

**Definições > Acesso > Delegações** lista as delegações de todos os utilizadores, para quem tem a opção de função `showSettings` ou, a partir da 7.13.0, `showAccessSettings`, com o ícone de um utilizador, um grupo ou uma função antes de cada delegado. **Adicionar delegação** e **Editar** abrem a mesma caixa de diálogo, também com **Utilizador**. Uma delegação pode também vir de um repositório com o tipo de utilização **Delegações**, numa lista `controller_approval_delegations:` (consulte [Configuração como código](../../repositories/config-types.html#approval-delegations)), ou da secção `approval_delegations:` do config seed:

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

`delegate_type` é `user`, `group` ou `role`, `user` se omitido, e diz o que `delegate_to` nomeia. Cada entrada é encontrada pelo seu utilizador e primeiro dia.
