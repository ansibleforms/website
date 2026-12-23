---
layout: default
title: "amd64 i arm64"
parent: "Builder AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 i arm64
{: .no_toc }

Budowanie obrazów dla obu architektur z jednego hosta
{: .fs-6 .fw-300 }

---

Dla administratorów, których zadania działają na amd64, na arm64 lub na obu.

`arch` środowiska wykonawczego mówi, dla czego jest budowane: `all` (domyślnie) tworzy jeden obraz dla amd64 i arm64. Builder buduje architekturę swojego hosta natywnie; drugą emuluje przez QEMU, które host musi raz zarejestrować:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Uruchom to ponownie po restarcie hosta albo uruchamiaj razem z hostem. Emulowane budowanie jest wolniejsze, często kilkakrotnie, gdy pip kompiluje pakiet, który nie ma wheela dla tej architektury. Bez QEMU budowanie, które go potrzebuje, zatrzymuje się i to mówi: ustaw `arch` środowiska wykonawczego na architekturę hosta albo zarejestruj QEMU. Na Kubernetes zarejestruj je na węzłach, na których działa builder. [Natywny builder](../../installation/installer.html#a-native-builder) nie potrzebuje niczego z tego: jego BuildKit ma własne emulatory QEMU.
