---
layout: default
title: "amd64 e arm64"
parent: "Builder AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 e arm64
{: .no_toc }

Costruire immagini per entrambe le architetture da un solo host
{: .fs-6 .fw-300 }

---

Per gli amministratori i cui job girano su amd64, su arm64 o su entrambi.

L'`arch` di un ambiente di esecuzione dice per cosa è costruito: `all` (il valore predefinito) crea un'immagine per amd64 e arm64. Il builder costruisce nativamente l'architettura del suo host; l'altra è emulata con QEMU, che l'host deve registrare una volta:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Eseguilo di nuovo dopo un riavvio dell'host, o avvialo con l'host. Le build emulate sono più lente, spesso di parecchie volte, quando pip compila un pacchetto senza wheel per quell'architettura. Senza QEMU, una build che ne ha bisogno si ferma e lo dice: imposta l'`arch` dell'ambiente di esecuzione su quella dell'host, o registra QEMU. Su Kubernetes, registralo sui nodi su cui gira il builder. Un [builder nativo](../../installation/installer.html#a-native-builder) non ne ha bisogno: il suo BuildKit porta i propri emulatori QEMU.
