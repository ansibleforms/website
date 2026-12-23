---
layout: default
title: "Instalarlo y unirlo"
parent: "Builder de AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Instalarlo y unirlo
{: .no_toc }

Tres formas de instalar un builder, y tres formas de admitirlo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: pon un builder en un host y conéctalo al controlador.

---

## Instalarlo

Un builder llama al controlador y a los registros a los que sube; nada necesita llegar hasta él. Instálalo de una de estas tres formas:

| Cómo | Dónde se describe |
|---|---|
| El instalador | [Un builder](../../installation/installer.html#a-builder): `--role builder`, en Docker, Podman, Kubernetes o directamente en el servidor, con BuildKit como servicio root |
| El chart de Helm | [Un builder en Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): el modo builder del chart, `builder.enabled` |
| A mano | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) o [Podman](docker.html#podman) |

El instalador y el chart dan al builder un token propio y lo dejan pedir unirse, o unirse con un token de unión: consulta [Unirse al controlador](#joining-the-controller).

---

## Unirse al controlador

El controlador admite un builder de una de estas tres formas, igual que a un [runner](../../runners/list.html#asking-to-join).

| Forma | Cómo |
|---|---|
| Añadido primero | Abre **Configuración > Conexiones > Builders** y haz clic en **Añadir builder**: dale un nombre y una credencial AnsibleForms (**Añadir credencial** bajo la lista crea una, con un token de al menos 16 caracteres). Arranca el builder con ese nombre como `RTE_NAME` y el token de la credencial como `RTE_TOKEN`: se conecta enseguida |
| Aprobado por un admin | Arrancado con un nombre y un token propios, el builder pide unirse y espera. Un admin lo aprueba en el aviso sobre la lista en **Builders**, tras comprobar que la huella mostrada es la que imprimió el instalador |
| Con un token de unión | Un [token de unión](../../runners/list.html#join-tokens), creado con `POST /api/v2/runner/jointoken` (`maxUses: 1` para un solo builder), pasado como `RTE_JOIN_TOKEN`: aprueba el builder la primera vez. Después inicia sesión con su propio `RTE_TOKEN` |

Desde la 7.12.0 los builders pendientes de aprobación también cuentan en la [campana](../../notifications/in-the-app.html#the-bell) de la cabecera, para los usuarios que pueden verlos. Añadir, aprobar y quitar un builder requiere un admin.

Una vez aprobado, el builder inicia sesión con su propio `RTE_TOKEN`, que el controlador guarda en su credencial: conserva ese token junto al builder.
