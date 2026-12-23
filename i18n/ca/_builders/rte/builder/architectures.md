---
layout: default
title: "amd64 i arm64"
parent: "Builder d'AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 i arm64
{: .no_toc }

Compilar imatges per a totes dues arquitectures des d'un sol amfitrió
{: .fs-6 .fw-300 }

---

Per a administradors amb tasques que s'executen en amd64, en arm64 o en totes dues.

L'`arch` d'un entorn d'execució indica per a què es construeix: `all` (el valor per defecte) crea una imatge per a amd64 i arm64. El builder construeix de manera nativa l'arquitectura del seu amfitrió; l'altra s'emula amb QEMU, que l'amfitrió ha de registrar una vegada:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Torna-ho a executar després de reiniciar l'amfitrió, o inicia-ho amb l'amfitrió. Les compilacions emulades són més lentes, sovint diverses vegades, quan pip compila un paquet que no té wheel per a aquella arquitectura. Sense QEMU, una compilació que el necessita s'atura i ho diu: posa l'`arch` de l'entorn d'execució a la de l'amfitrió, o registra QEMU. A Kubernetes, registra'l als nodes on s'executa el builder. Un [builder natiu](../../installation/installer.html#a-native-builder) no necessita res d'això: el seu BuildKit porta els seus propis emuladors QEMU.
