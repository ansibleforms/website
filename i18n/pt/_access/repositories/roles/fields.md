---
layout: default
title: "Campos de uma função"
parent: "Funções"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# Campos de uma função
{: .no_toc }

Tudo o que uma função pode conter
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que escrevem funções à mão, ou querem saber o que uma função pode limitar.

---

## Os campos

Cada entrada de `controller_roles:` tem estes campos; uma função nomeia pelo menos um grupo ou um utilizador, à exceção da função `default`.

| Campo | O que contém |
|---|---|
| `name` | O nome da função, único entre as funções; um formulário lista-o nas suas `roles` |
| `description` | Para que serve a função, mostrado na lista de funções |
| `groups` | Os grupos cujos membros recebem a função, cada um com o seu prefixo: `local/operators`, `ldap/Domain Admins` |
| `users` | Os utilizadores que recebem a função, cada um com o seu prefixo: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | O que os utilizadores da função podem fazer, consulte [Opções de função](../role-options.html) |
| `credentials` | As credenciais que os utilizadores da função podem usar, como expressões regulares que abrangem o nome inteiro (a partir da 7.0.0) |
| `secretStores` | Os cofres de segredos que os utilizadores da função podem ler diretamente, pelo nome (a partir da 7.0.0) |
| `runners` | Os runners em que as tarefas da função podem correr, pelo nome (a partir da 7.0.0) |

A função `default` só aceita `name`, `description` e `options`, sem a opção `admin`: um grupo, um utilizador ou um limite nela é recusado.

---

## Limites sobre credenciais, cofres de segredos e runners

Um utilizador em que nenhuma das funções lista `credentials` pode usar todas as credenciais. Assim que uma das suas funções as lista, pode usar o que qualquer das funções que as listam permite, e a função `admin` nunca é limitada; `__self__` é a própria base de dados do AnsibleForms. Um lançamento que precisa de uma credencial que as funções não permitem é recusado antes de a tarefa ser criada. Quando as funções listam `credentials` mas não `secretStores`, um segredo lido diretamente também tem de corresponder a `credentials`, com a sua referência completa, como `vault:secret/myapp/.*`. `secretStores` e `runners` combinam-se entre funções da mesma forma: `runners` limita o `runner` do formulário, ou o runner predefinido quando não nomeia nenhum.
