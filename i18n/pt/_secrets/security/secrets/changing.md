---
layout: default
title: "Alterá-lo"
parent: "Chaves de cifragem"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Alterá-lo
{: .no_toc }

Defini-lo pela primeira vez, ou substituí-lo, sem perder um segredo guardado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: a partir da 7.3.0, um `ENCRYPTION_SECRET` novo volta a cifrar todos os segredos guardados no arranque seguinte. Em versões mais antigas, cada segredo tem de ser introduzido de novo.

---

## Como funciona

O worker fá-lo no seu arranque, antes de qualquer outra coisa escrever um segredo:

1. Descobre com que chave foram cifrados os segredos guardados: a nova, a anterior ou a predefinida pública.
2. Decifra cada segredo com essa chave, e cifra-o com a nova.
3. Guarda-os todos de uma vez: se algo falhar, nada é alterado e o servidor não arranca.

Uma instância sem `AF_ROLE` é o seu próprio worker, por isso basta reiniciá-la.

---

## O que definir

Depende da chave usada até agora:

| Até agora | O que definir |
|---|---|
| Nenhum `ENCRYPTION_SECRET`, logo a chave pública predefinida | Só `ENCRYPTION_SECRET`, com a chave nova |
| Uma chave sua | `ENCRYPTION_SECRET` com a chave nova, e [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) com a antiga, durante um arranque |

---

## Passo a passo

Para um só servidor, com a chave antiga à mão:

1. Faça uma [cópia de segurança](../../production/backups.html), e guarde a chave antiga no seu gestor de segredos: a cópia só pode ser lida com essa.
2. Deixe terminar os playbooks em pausa. O que guardaram não é cifrado de novo, por isso não podem continuar depois de um reinício com a chave nova.
3. Defina as variáveis como acima, por exemplo:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Reinicie o servidor, e procure esta linha no seu registo:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Remova `ENCRYPTION_SECRET_PREVIOUS`, e reinicie mais uma vez.
6. Guarde a chave nova no seu gestor de segredos.

---

## Com vários nós

Um nó do controlador com a chave antiga não consegue ler um segredo cifrado com a nova, e um que guarde uma credencial iria escrevê-la com a chave antiga. Por isso, altere-os todos em conjunto:

1. Pare os nós do controlador e o worker.
2. Defina o `ENCRYPTION_SECRET` novo em todos, e `ENCRYPTION_SECRET_PREVIOUS` no worker.
3. Arranque o worker, e espere pela linha no seu registo.
4. Arranque os nós do controlador.
5. Dê a chave nova a cada [runner Node](../../rte/run.html) em modo base de dados que se regista a si próprio. Um runner num modo socket não precisa de nada.

---

## Se houve uma fuga da chave

Uma chave nova protege o que é guardado a partir de agora, não o que já foi copiado. Quando alguém pode ter tido tanto a chave antiga como a base de dados ou uma cópia de segurança, altere também as próprias palavras-passe e tokens, nos sistemas a que pertencem.
