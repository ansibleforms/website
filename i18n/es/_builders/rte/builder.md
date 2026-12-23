---
layout: default
title: "Builder de AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder de AnsibleForms
{: .no_toc }

Ejecuta el builder que construye los entornos de ejecución del Diseñador
{: .fs-6 .fw-300 }

---

## Qué es

El builder de AnsibleForms es un pequeño producto propio, [ansibleforms/builder](https://github.com/ansibleforms/builder), publicado con cada versión de AnsibleForms y con el mismo número. Se añade como un runner, en **Configuración > Conexiones > Builders**, y llama al controlador con su nombre y su token. Cuando alguien compila un entorno de ejecución, el controlador escribe su Dockerfile y entrega la compilación a un builder conectado, con el inicio de sesión del registro y la clave de firma sellados para ese builder. El builder construye su imagen con BuildKit, la sube, la firma si se le pide, y envía el log de la compilación como un trabajo en la página **Trabajos**.

Sube la imagen al registro que nombra el entorno de ejecución, uno de [Conexiones > Registros](../registries.html), con la dirección de ese registro y el inicio de sesión de su credencial. Con la **Comprobación TLS** del registro desactivada, sube y firma sin comprobar el certificado del registro, para uno autofirmado.

Un builder necesita un controlador con entornos de ejecución, AnsibleForms 7.9.0 o posterior. Nunca lee la base de datos del controlador ni sus repositorios, y no ejecuta ningún playbook.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Instalarlo y unirlo](builder/installing.html) | Tres formas de instalar un builder, y tres formas de admitirlo |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker y Podman](builder/docker.html) | Ejecutar el builder con Docker, Docker Compose o Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Ejecutar el builder en un clúster, con el chart de Helm |
| <span id="amd64-and-arm64"></span>[amd64 y arm64](builder/architectures.html) | Construir imágenes para las dos arquitecturas desde un solo host |
| <span id="settings"></span>[Ajustes](builder/settings.html) | Las variables de entorno del builder, y las compilaciones en paralelo |
| <span id="troubleshooting"></span>[Resolución de problemas](builder/troubleshooting.html) | Qué significan los mensajes del builder, y qué comprobar |
