---
layout: default
title: "Tokens de API"
parent: "Sessões e tokens"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Tokens de API
{: .no_toc }

Quem pode criar um, quanto tempo vive, e de quem são as funções que tem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: decida que utilizadores podem criar tokens de API, e mantenha-os debaixo de olho. Como um utilizador cria um está em [Token de API](../profile/api-token.html).

---

## Quem pode criar um

Duas [opções de função](../repositories/role-options.html) decidem-no. A partir da 7.7.0, os administradores têm `allowApiTokens` a menos que uma das suas funções a desligue; todos os outros precisam de uma função que a dê:

| Opção de função | O que permite |
|---|---|
| `allowApiTokens` | Tokens de API que vivem um certo número de dias |
| `extendedTokenExpiration` | Com ela, também tokens que nunca expiram |

Dê-as só às funções que precisam da API a partir de scripts, como uma função para automatização:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Um administrador não pode criar um token para outra pessoa: um token é sempre criado pelo seu próprio utilizador. Para um pipeline, crie um utilizador local próprio, só com as funções de que precisa, e inicie sessão com esse utilizador para criar o token.

---

## Quanto tempo vive

O utilizador escolhe os dias, até [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` por predefinição); um pedido mais longo é reduzido a esse valor.

Um token que nunca expira vive 50 anos, e pode ser terminado como qualquer outro. Baixar `API_TOKEN_MAX_DAYS` não encurta os tokens já criados: revogue os que vivem demasiado tempo.

---

## O que protege a sua criação

Um token de API sobrevive à sessão a partir da qual é criado, por isso criá-lo exige mais do que ter a sessão iniciada:

| Regra | Porquê |
|---|---|
| Um utilizador local ou LDAP volta a escrever a sua palavra-passe; um utilizador SSO volta a iniciar sessão no fornecedor, no máximo 10 minutos antes | Um navegador deixado aberto não pode ser transformado num token de meses |
| Um token de API não pode criar outro | Um token não pode sobreviver a si próprio |
| O token é mostrado uma vez | O AnsibleForms não o pode voltar a mostrar: um token perdido é revogado, e cria-se um novo |

---

## De quem são as funções que tem

Um token de API atua como o seu utilizador, com as funções que esse utilizador tem agora, não as do dia em que foi criado. Uma alteração chega-lhe em 30 segundos:

- **Uma função** alterada na aplicação ou no git.
- **Os grupos de um utilizador local**, tal como um administrador os define.
- **Os grupos de um utilizador LDAP ou SSO**, tal como o seu último início de sessão os registou. Um grupo alterado no diretório chega ao token quando o utilizador voltar a iniciar sessão.

O que um script faz com ele fica no registo de auditoria com o nome do utilizador. Não lhe é pedido que aceite o [aviso legal](../disclaimer.html).

---

## Ver quem tem um

O separador **Tokens de API** da página de um utilizador, em **Definições > Acesso > Utilizadores**, lista os seus tokens com a data em que cada um foi criado, expira e foi usado pela última vez. Um token que não é usado há muito é um bom candidato a revogar, com **Revogar** no menu da sua linha.
