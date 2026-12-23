---
layout: default
title: "amd64 en arm64"
parent: "AnsibleForms-builder"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 en arm64
{: .no_toc }

Images voor beide architecturen bouwen vanaf één host
{: .fs-6 .fw-300 }

---

Voor beheerders van wie de jobs op amd64, op arm64 of op beide draaien.

De `arch` van een uitvoeringsomgeving zegt waarvoor ze gebouwd wordt: `all` (de standaard) maakt één image voor amd64 en arm64. De builder bouwt de eigen architectuur van zijn host native; de andere wordt geëmuleerd met QEMU, dat de host één keer moet registreren:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Draai het opnieuw na een herstart van de host, of start het met de host. Geëmuleerde builds zijn trager, vaak meerdere keren, als pip een package compileert dat geen wheel voor die architectuur heeft. Zonder QEMU stopt een build die het nodig heeft en zegt dat: zet de `arch` van de uitvoeringsomgeving op die van de host, of registreer QEMU. Op Kubernetes registreer je het op de nodes waarop de builder draait. Een [native builder](../../installation/installer.html#a-native-builder) heeft dit allemaal niet nodig: zijn BuildKit brengt zijn eigen QEMU-emulators mee.
