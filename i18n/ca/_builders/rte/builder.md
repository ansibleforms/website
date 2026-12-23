---
layout: default
title: "Builder d'AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder d'AnsibleForms
{: .no_toc }

Executa el builder que construeix els entorns d'execució del Dissenyador
{: .fs-6 .fw-300 }

---

## Què és

El builder d'AnsibleForms és un petit producte propi, [ansibleforms/builder](https://github.com/ansibleforms/builder), publicat amb cada versió d'AnsibleForms i amb el mateix número. S'afegeix com un runner, a **Configuració > Connexions > Builders**, i truca al controlador amb el seu nom i el seu token. Quan algú compila un entorn d'execució, el controlador n'escriu el Dockerfile i passa la compilació a un builder connectat, amb l'accés al registre i la clau de signatura segellats per a aquest builder. El builder compila la imatge amb BuildKit, la puja, la signa si se li demana, i retorna el log de la compilació com una tasca a la pàgina **Tasques**.

Puja la imatge al registre que nomena l'entorn d'execució, un de [Connexions > Registres](../registries.html), amb l'adreça d'aquest registre i l'accés de la seva credencial. Amb la **Comprovació TLS** del registre desactivada, puja i signa sense comprovar el certificat del registre, per a un d'autosignat.

Un builder necessita un controlador amb entorns d'execució, AnsibleForms 7.9.0 o posterior. Mai no llegeix la base de dades del controlador ni els seus repositoris, i no executa cap playbook.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Instal·lar-lo i unir-lo](builder/installing.html) | Tres maneres d'instal·lar un builder, i tres maneres d'admetre'l |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker i Podman](builder/docker.html) | Executar el builder amb Docker, Docker Compose o Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Executar el builder en un clúster, amb el chart de Helm |
| <span id="amd64-and-arm64"></span>[amd64 i arm64](builder/architectures.html) | Compilar imatges per a totes dues arquitectures des d'un sol amfitrió |
| <span id="settings"></span>[Configuració](builder/settings.html) | Les variables d'entorn del builder, i les compilacions en paral·lel |
| <span id="troubleshooting"></span>[Resolució de problemes](builder/troubleshooting.html) | Què volen dir els missatges del builder, i què has de comprovar |
