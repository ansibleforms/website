---
layout: default
title: "Aceitações"
parent: "Aviso legal"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Aceitações
{: .no_toc }

Quem aceitou que versão, e pedir de novo a alguns utilizadores
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o registo da resposta de cada utilizador, para uma auditoria ou para pedir de novo.

---

## Quem aceitou

O separador **Aceitações** da [página de uma versão](versions.html#a-versions-page) lista-as, a mais recente primeiro:

| Coluna | Significado |
|---|---|
| **Utilizador** | O nome de utilizador |
| **Início de sessão** | Como iniciou sessão: Local, LDAP, Microsoft Entra ID ou OpenID Connect |
| **Aceite** | Quando |
| **Endereço IP** | De onde |
| **Navegador** | O seu navegador |

A lista pode ser exportada, como qualquer tabela. Atrás de um reverse proxy, defina `TRUST_PROXY` para que o endereço seja o do utilizador e não o do proxy: consulte [Endereços dos clientes](../production/reverse-proxy.html#client-addresses).

---

## Pedir de novo aos utilizadores

A partir da 7.3.0, pode pedir-se a utilizadores escolhidos que aceitem uma versão de novo, sem pedir a todos:

1. Abra a versão, e o seu separador **Aceitações**.
2. Use **Pedir novamente** no menu da linha de um utilizador, ou selecione várias linhas e use **Pedir novamente** acima da lista.
3. Confirme.

As aceitações deles são apagadas, e o aviso legal aparece-lhes na página ou ação seguinte, sem iniciarem sessão de novo.

---

## No registo de auditoria

O [registo de auditoria](../production/logs.html#audit-trail) também regista cada aceitação, cada recusa e cada alteração do aviso legal. Uma recusa aparece aí, não no separador **Aceitações**.
