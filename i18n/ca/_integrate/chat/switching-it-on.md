---
layout: default
title: "Activar-lo"
parent: "Assistent de xat"
nav_order: 1
translated_from: c2374b382741e05764f70d49889bac1dbcfea977
---

# Activar-lo
{: .no_toc }

Activar l'assistent i oferir-hi formularis
{: .fs-6 .fw-300 }

---

L'assistent necessita aquestes quatre coses alhora:

1. **`ENABLE_CHAT=1`** - la variable d'entorn. Si s'activa o es desactiva a la pàgina de configuració (la pestanya **General**), s'aplica a l'instant, sense reiniciar; mentre està desactivada, els endpoints del xat responen `404`. Consulta [`ENABLE_CHAT`](../customization/features.html#env_ENABLE_CHAT).
2. **Un proveïdor de models** - Configuració -> Sistema -> **Assistent de xat**, a Connexions fins a la 7.13 (o el [config seed](../seed) a Kubernetes).
3. **Formularis que hi participin** - `enableForChat: true` a cada formulari; l'assistent ignora tots els altres.
4. **Usuaris que el puguin fer servir** - l'opció de rol `allowChat` (per defecte: true). Defineix `allowChat: false` en un rol per excloure'n els membres.

El botó del xat apareix per a un usuari quan es compleixen les dues primeres i l'última; sense cap formulari que hi participi, l'assistent no té res a oferir.
