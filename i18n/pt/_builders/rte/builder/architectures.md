---
layout: default
title: "amd64 e arm64"
parent: "Builder AnsibleForms"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 e arm64
{: .no_toc }

Compilar imagens para ambas as arquiteturas a partir de um só host
{: .fs-6 .fw-300 }

---

Para administradores cujas tarefas correm em amd64, em arm64 ou em ambos.

O `arch` de um ambiente de execução diz para que é construído: `all` (a predefinição) cria uma imagem para amd64 e arm64. O builder constrói nativamente a arquitetura do seu host; a outra é emulada com QEMU, que o host precisa de registar uma vez:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Execute-o de novo depois de o host reiniciar, ou arranque-o com o host. As compilações emuladas são mais lentas, muitas vezes várias vezes, quando o pip compila um pacote sem wheel para essa arquitetura. Sem QEMU, uma compilação que precisa dele para e indica-o: defina o `arch` do ambiente de execução para a do host, ou registe o QEMU. Em Kubernetes, registe-o nos nós onde o builder corre. Um [builder nativo](../../installation/installer.html#a-native-builder) não precisa de nada disto: o seu BuildKit traz os seus próprios emuladores QEMU.
