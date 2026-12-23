---
layout: default
title: "amd64 et arm64"
parent: "Builder AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 et arm64
{: .no_toc }

Construire des images pour les deux architectures depuis un seul hôte
{: .fs-6 .fw-300 }

---

Pour les administrateurs dont les jobs s'exécutent sur amd64, sur arm64 ou sur les deux.

L'`arch` d'un environnement d'exécution dit pour quoi il est construit : `all` (la valeur par défaut) crée une image pour amd64 et arm64. Le builder construit nativement l'architecture de son hôte ; l'autre est émulée avec QEMU, que l'hôte doit enregistrer une fois :

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Relancez-le après un redémarrage de l'hôte, ou démarrez-le avec l'hôte. Les constructions émulées sont plus lentes, souvent plusieurs fois, quand pip compile un paquet qui n'a pas de wheel pour cette architecture. Sans QEMU, une construction qui en a besoin s'arrête et le dit : réglez l'`arch` de l'environnement d'exécution sur celle de l'hôte, ou enregistrez QEMU. Sur Kubernetes, enregistrez-le sur les nœuds où tourne le builder. Un [builder natif](../../installation/installer.html#a-native-builder) n'en a pas besoin : son BuildKit apporte ses propres émulateurs QEMU.
