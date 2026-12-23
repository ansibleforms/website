---
layout: default
title: "amd64 y arm64"
parent: "Builder de AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 y arm64
{: .no_toc }

Construir imágenes para las dos arquitecturas desde un solo host
{: .fs-6 .fw-300 }

---

Para administradores cuyos trabajos se ejecutan en amd64, en arm64 o en ambas.

El `arch` de un entorno de ejecución dice para qué se construye: `all` (por defecto) crea una imagen para amd64 y arm64. El builder construye de forma nativa la arquitectura de su host; la otra se emula con QEMU, que el host necesita registrar una vez:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Vuelve a ejecutarlo tras reiniciar el host, o arráncalo con el host. Las compilaciones emuladas son más lentas, a menudo varias veces, cuando pip compila un paquete que no tiene wheel para esa arquitectura. Sin QEMU, una compilación que lo necesita se detiene y lo dice: pon el `arch` del entorno de ejecución al del propio host, o registra QEMU. En Kubernetes, regístralo en los nodos donde se ejecuta el builder. Un [builder nativo](../../installation/installer.html#a-native-builder) no necesita nada de esto: su BuildKit trae sus propios emuladores QEMU.
