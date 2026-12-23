---
layout: default
title: "Quan s'elimina"
parent: "Tasques desades"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Quan s'elimina
{: .no_toc }

En una data, després de dies sense ús, o mai
{: .fs-6 .fw-300 }

---

Per als usuaris que desen tasques, i per a l'admin que fixa un límit per a totes.

Cada tasca desada indica quan s'elimina: mai, en una data o quan fa uns dies que no es fa servir.

| Opció | Què fa |
|---|---|
| **Mai** | La conserva fins que algú la suprimeix. No s'ofereix mentre `STORED_JOB_UNUSED_DAYS` està definida |
| **En una data** | L'elimina en aquella data |
| **Si no es fa servir en N dies** | L'elimina quan fa aquests dies que no s'ha llançat cap tasca des d'ella |

Un admin pot definir [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Configuració > Sistema > General**, pestanya **Retenció**). Llavors s'eliminen totes les tasques desades que porten aquest nombre de dies sense fer-se servir; els dies propis d'una tasca desada només poden ser menys, el diàleg Desa proposa d'entrada aquest nombre, i una que s'elimina en una data també s'elimina quan passa aquest temps sense fer-se servir. Els dies compten des de l'últim ús o, per a una tasca desada que no s'ha fet servir mai, des que es va desar. El seu valor per defecte, 0, no n'elimina mai cap pel fet de no fer-se servir.

El [procés del sistema](../system-tasks.html) **Netejar tasques desades** les elimina, cada dia a les 04:00 per defecte (a `LOG_TZ`), quan arriba el primer de la seva data o dels seus dies.
