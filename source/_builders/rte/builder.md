---
layout: default
title: AnsibleForms builder
nav_order: 1
has_children: true
has_toc: false
---

# AnsibleForms builder
{: .no_toc }

Run the builder that builds the Designer's execution environments
{: .fs-6 .fw-300 }

---

## What it is

The AnsibleForms builder is a small product of its own, [ansibleforms/builder](https://github.com/ansibleforms/builder), released with every AnsibleForms release at the same version. It is added as a runner is, under **Settings > Connections > Builders**, and dials the controller with its name and token. When someone builds an execution environment, the controller writes its Dockerfile and hands the build to a builder that is online, with the registry login and the signing key sealed for that builder. The builder builds its image with BuildKit, pushes it, signs it when asked, and streams the build's log back as a job on the **Jobs** page.

It pushes to the registry the execution environment names, one of [Connections > Registries](../registries.html), with that registry's address and its credential's login. With the registry's **TLS check** off, it pushes and signs without checking the registry's certificate, for a self-signed one.

A builder needs a controller with execution environments, AnsibleForms 7.9.0 or later. It never reads the controller's database nor its repositories, and runs no playbook.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Installing and joining](builder/installing.html) | Three ways to install a builder, and three ways to let it in |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker and Podman](builder/docker.html) | Run the builder with Docker, Docker Compose or Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Run the builder in a cluster, with the Helm chart |
| <span id="amd64-and-arm64"></span>[amd64 and arm64](builder/architectures.html) | Build images for both architectures from one host |
| <span id="settings"></span>[Settings](builder/settings.html) | The builder's environment variables, and builds in parallel |
| <span id="troubleshooting"></span>[Troubleshooting](builder/troubleshooting.html) | What the builder's messages mean, and what to check |
