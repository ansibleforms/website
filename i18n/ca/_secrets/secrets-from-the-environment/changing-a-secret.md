---
layout: default
title: "Canviar un secret"
parent: "Secrets des de l'entorn"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Canviar un secret
{: .no_toc }

Dona al servidor un valor nou, i fes que el faci servir
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: el servidor només llegeix el seu entorn quan arrenca, així que un valor nou necessita un reinici.

---

## Els passos

Un repositori git també necessita un pull després del reinici:

1. Canvia el valor allà on es guarda: el gestor de secrets, el `Secret` o el fitxer.
2. [Reinicia el servidor](#restarting-the-server).
3. El config seed s'aplica en arrencar. Per a un repositori git, fes servir **Pull** al repositori, o espera el seu proper pull.

---

## Reiniciar el servidor

Com reiniciar depèn d'on s'executa el servidor:

| On | Ordre |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker o Podman | Elimina el contenidor i torna'l a executar: un simple reinici conserva les variables antigues |
| Instal·lació nativa | `sudo systemctl restart ansibleforms` |

Un `Secret` que canvia no reinicia els pods que el llegeixen com a variables, l'hagi canviat qui l'hagi canviat. Amb diversos nodes d'aplicació, reinicia'ls tots.
