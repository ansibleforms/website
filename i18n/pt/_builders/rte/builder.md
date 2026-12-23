---
layout: default
title: "Builder AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder AnsibleForms
{: .no_toc }

Executar o builder que constrói os ambientes de execução do Designer
{: .fs-6 .fw-300 }

---

## O que é

O builder AnsibleForms é um pequeno produto próprio, [ansibleforms/builder](https://github.com/ansibleforms/builder), lançado com cada release do AnsibleForms na mesma versão. Adiciona-se como um runner, em **Definições > Ligações > Builders**, e liga-se ao controlador com o seu nome e o seu token. Quando alguém compila um ambiente de execução, o controlador escreve o seu Dockerfile e entrega a compilação a um builder ligado, com o acesso ao registo e a chave de assinatura selados para esse builder. O builder compila a imagem com o BuildKit, envia-a, assina-a se lho pedirem, e devolve o log da compilação como uma tarefa na página **Tarefas**.

Envia a imagem para o registo que o ambiente de execução indica, um dos de [Ligações > Registos](../registries.html), com o endereço desse registo e o acesso da sua credencial. Com a **Verificação TLS** do registo desligada, envia e assina sem verificar o certificado do registo, para um certificado autoassinado.

Um builder precisa de um controlador com ambientes de execução, AnsibleForms 7.9.0 ou posterior. Nunca lê a base de dados do controlador nem os seus repositórios, e não executa nenhum playbook.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Instalação e adesão](builder/installing.html) | Três formas de instalar um builder, e três formas de o deixar entrar |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker e Podman](builder/docker.html) | Correr o builder com Docker, Docker Compose ou Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Correr o builder num cluster, com o Helm chart |
| <span id="amd64-and-arm64"></span>[amd64 e arm64](builder/architectures.html) | Compilar imagens para ambas as arquiteturas a partir de um só host |
| <span id="settings"></span>[Definições](builder/settings.html) | As variáveis de ambiente do builder, e compilações em paralelo |
| <span id="troubleshooting"></span>[Resolução de problemas](builder/troubleshooting.html) | O que significam as mensagens do builder, e o que verificar |
