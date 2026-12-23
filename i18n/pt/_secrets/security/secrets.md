---
layout: default
title: "Chaves de cifragem"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Chaves de cifragem
{: .no_toc }

Os dois segredos mestres, o que protegem, e como alterá-los
{: .fs-6 .fw-300 }

---

Para administradores: as chaves de que o próprio AnsibleForms precisa. Os segredos com que inicia sessão noutros sistemas são [credenciais](../credentials.html), e a forma de lhes fazer chegar um segredo está em [Segredos do ambiente](../secrets-from-the-environment.html).

---

## Os dois segredos mestres

Dois segredos protegem tudo o resto, e cada um tem a sua própria função:

| Segredo | O que protege | Se não estiver definido | Se mudar |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | As palavras-passe e os tokens guardados na base de dados | É usada uma chave predefinida, que é pública no código-fonte | Os segredos guardados são [cifrados de novo](secrets/changing.html), quando dá também a chave antiga |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | As sessões e os tokens de API | É criada uma chave aleatória em cada arranque, por isso cada reinício termina a sessão de todos | Todas as sessões e todos os tokens de API terminam |

Defina ambos antes de a instância conter dados reais:

1. Crie dois valores aleatórios diferentes, um para cada.
2. Ponha-os no ambiente do servidor, nunca num ficheiro de que faça commit.
3. Guarde uma cópia de ambos no seu gestor de segredos: o AnsibleForms nunca os mostra, e deixa-os de fora das suas cópias de segurança.

Enquanto faltar um deles, cada arranque regista um aviso `[SECURITY]`, e a verificação **Segredos** da [Monitorização](../production/monitoring.html) fica âmbar.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [O segredo de cifragem](secrets/encryption-secret.html) | O que cifra, como criar um bom, e que servidores precisam dele |
| [Alterá-lo](secrets/changing.html) | Defini-lo pela primeira vez, ou substituí-lo, sem perder um segredo guardado |
| [Cópias de segurança e uma chave perdida](secrets/backups-and-loss.html) | Restaurar noutro host, ou recomeçar sem a chave antiga |
| [Resolução de problemas](secrets/troubleshooting.html) | As mensagens no arranque, e o que fazer |
| [A chave de assinatura](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, na secção Sessões e tokens |
