---
layout: default
title: "Resolução de problemas"
parent: "Builder AnsibleForms"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Resolução de problemas
{: .no_toc }

O que significam as mensagens do builder, e o que verificar
{: .fs-6 .fw-300 }

---

Para administradores cujo builder não arranca, não adere ou não envia as imagens.

O log do builder diz porque não consegue arrancar ou aderir; os erros de uma construção estão no log da sua tarefa.

| O que vê | O que verificar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Corra-o com as duas opções de segurança, ou defina `BUILDKIT_HOST`. Com o Podman sem root, acrescente `--user 0 --privileged` |
| `violates PodSecurity`, nenhum pod arranca | O seu namespace não está no nível **privileged**: etiquete-o, ou defina `builder.buildkitHost` |
| Uma ligação recusada com 401 | O seu `RTE_NAME` ou `RTE_TOKEN` não é o nome do builder e o token da sua credencial, ou o token de adesão está esgotado, expirado ou revogado |
| Uma ligação recusada com 409 | Um runner, e não um builder, tem o seu nome: defina outro `RTE_NAME` |
| `waiting for an admin to approve it` | Aprove-o em **Definições > Ligações > Builders** |
| **Compilar** diz `No builder is online` | Arranque um builder, aprove-o e ligue-o em **Definições > Ligações > Builders** |
| `cannot build linux/arm64`, ou `linux/amd64` | O host não tem QEMU para a outra arquitetura: consulte [amd64 e arm64](architectures.html) |
| Uma compilação espera com `Waiting for a free slot` | O builder executa todas as compilações que pode: aumente **Máximo de compilações em simultâneo** no seu separador **Definições**, ou adicione um builder |
| Um envio diz `unauthorized` | O utilizador, a palavra-passe ou o token da credencial do registo: **Testar ligação** no registo verifica-os |
| Um envio diz `x509: certificate signed by unknown authority` | O registo tem um certificado autoassinado: desligue a sua **Verificação TLS** |
| `server gave HTTP response to HTTPS client` | O registo responde em http simples: um registo só é contactado por https |
| **Compilar** diz `The registry '<name>' is disabled` | O registo está desligado: ligue-o em **Ligações > Registos** |
| `the signing key does not open with its password` | A palavra-passe da credencial de chave de assinatura não é a da chave; a imagem é enviada, sem assinatura |
