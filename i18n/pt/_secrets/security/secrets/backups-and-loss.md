---
layout: default
title: "Cópias de segurança e uma chave perdida"
parent: "Chaves de cifragem"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Cópias de segurança e uma chave perdida
{: .no_toc }

Restaurar noutro host, ou recomeçar sem a chave antiga
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: uma cópia de segurança contém os segredos guardados, cifrados, e nunca a chave de que precisam.

---

## De que precisa uma cópia de segurança

Uma cópia de segurança deixa de fora `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` e `ACCESS_TOKEN_SECRET` de propósito: quem encontrar a cópia não consegue ler os segredos que ela contém. Guarde com cada cópia de segurança, noutro sítio, a chave que estava em uso quando foi feita. Consulte [Cópias de segurança](../../production/backups.html).

---

## Restaurá-la

O que definir depende da chave do servidor em que restaura:

| O servidor tem | O que fazer |
|---|---|
| A chave com que a cópia de segurança foi feita | Mais nada: restaure-a |
| Outra chave, como a de um host novo ou uma chave alterada entretanto | Restaure-a, defina `ENCRYPTION_SECRET_PREVIOUS` com a chave da cópia de segurança e reinicie: os segredos restaurados são [cifrados de novo](changing.html) com a chave do servidor |

Até esse reinício, tudo o que usa um segredo guardado falha ao iniciar sessão.

---

## Quando a chave se perde

Nada pode recuperar os segredos guardados: nem o AnsibleForms, nem uma cópia de segurança. Procure primeiro nos sítios onde pode haver uma cópia:

- O `Secret` no cluster. O que o Helm chart gerou sobrevive a `helm uninstall`.
- O ficheiro de ambiente da aplicação, e as cópias de segurança desse host.
- Um contentor ainda em execução, ou um parado: `docker inspect <container>` mostra as suas variáveis.

Sem a chave, o servidor recusa-se a arrancar, porque não consegue ler o que está guardado. Para continuar sem os segredos antigos:

1. Pare o servidor, e faça uma cópia da base de dados.
2. Defina um `ENCRYPTION_SECRET` novo, e desta vez guarde uma cópia dele.
3. Remova da base de dados a marca da chave antiga:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Arranque o servidor. Os segredos guardados ainda lá estão, mas ilegíveis.
5. Introduza de novo cada segredo: as credenciais, os endereços de webhook, e a chave de API do assistente de chat quando não é uma credencial.

{: .warning }
> Faça isto só quando a chave se perdeu mesmo. Se a encontrar mais tarde, só a cópia da base de dados do passo 1 ainda pode ser lida com ela.

Os utilizadores locais iniciam sessão como antes. Os segredos guardados no [config seed](../../seed/) voltam no arranque, e os de um [repositório](../../repositories/config-as-code.html) com o seu próximo pull.
