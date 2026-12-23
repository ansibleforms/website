---
layout: default
title: "Bloquejar un inici de sessió"
parent: "Usuaris i grups"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Bloquejar un inici de sessió
{: .no_toc }

Deixar fora un usuari sense suprimir res
{: .fs-6 .fw-300 }

---

Per a administradors: acaba les sessions d'un usuari i rebutja'n el proper inici de sessió.

L'interruptor **Permet l'inici de sessió** de la pàgina d'un usuari el bloqueja, tant si és local com d'un directori, sense suprimir res.

Si es desactiva i es desa amb **Desa**, després d'una confirmació, les sessions i els tokens d'API de l'usuari acaben a l'instant i es rebutja qualsevol inici de sessió fins que el tornis a activar. La llista d'usuaris té **Bloqueja l'inici de sessió** i **Permet l'inici de sessió** al menú de cada fila per fer el mateix, sense desar. Un token d'un proveïdor d'[Autenticació JWT](../authentication/jwt.html) es rebutja en 30 segons com a màxim.

No pots bloquejar l'usuari `admin`, ni el teu propi inici de sessió.
