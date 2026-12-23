---
layout: default
title: "Cambiar un secreto"
parent: "Secretos desde el entorno"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Cambiar un secreto
{: .no_toc }

Da al servidor un valor nuevo, y haz que lo use
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: el servidor solo lee su entorno al arrancar, así que un valor nuevo requiere un reinicio.

---

## Los pasos

Un repositorio git necesita además un pull después del reinicio:

1. Cambia el valor donde se guarda: el gestor de secretos, el `Secret` o el archivo.
2. [Reinicia el servidor](#restarting-the-server).
3. La semilla de configuración se aplica al arrancar. Para un repositorio git, usa **Pull** en el repositorio, o espera a su próximo pull.

---

## Reiniciar el servidor

Cómo reiniciar depende de dónde se ejecuta el servidor:

| Dónde | Comando |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker o Podman | Elimina el contenedor y ejecútalo de nuevo: un simple reinicio conserva las variables antiguas |
| Instalación nativa | `sudo systemctl restart ansibleforms` |

Un `Secret` que cambia no reinicia los pods que lo leen como variables, sea quien sea quien lo cambió. Con varios nodos de la aplicación, reinícialos todos.
