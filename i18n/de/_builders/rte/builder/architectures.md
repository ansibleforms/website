---
layout: default
title: "amd64 und arm64"
parent: "AnsibleForms-Builder"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 und arm64
{: .no_toc }

Images für beide Architekturen von einem Host aus bauen
{: .fs-6 .fw-300 }

---

Für Administratoren, deren Jobs auf amd64, auf arm64 oder auf beiden laufen.

Das `arch` einer Ausführungsumgebung sagt, wofür sie gebaut wird: `all` (der Standard) erzeugt ein Image für amd64 und arm64. Der Builder baut die Architektur seines Hosts nativ; die andere wird mit QEMU emuliert, das auf dem Host einmal registriert sein muss:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Führen Sie es nach einem Neustart des Hosts erneut aus, oder starten Sie es mit dem Host. Emulierte Builds sind langsamer, oft um ein Vielfaches, wenn pip ein Paket kompiliert, das für diese Architektur kein Wheel hat. Ohne QEMU hält ein Build, der es braucht, an und sagt es: Setzen Sie das `arch` der Ausführungsumgebung auf das des Hosts, oder registrieren Sie QEMU. Auf Kubernetes registrieren Sie es auf den Nodes, auf denen der Builder läuft. Ein [nativer Builder](../../installation/installer.html#a-native-builder) braucht nichts davon: Sein BuildKit bringt eigene QEMU-Emulatoren mit.
