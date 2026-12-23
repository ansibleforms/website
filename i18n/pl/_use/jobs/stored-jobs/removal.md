---
layout: default
title: "Kiedy jest usuwane"
parent: "Zapisane zadania"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Kiedy jest usuwane
{: .no_toc }

W określonym dniu, po dniach bez użycia albo nigdy
{: .fs-6 .fw-300 }

---

Dla użytkowników, którzy zapisują zadania, i dla administratora, który ustawia limit dla nich wszystkich.

Każde zapisane zadanie określa, kiedy jest usuwane: nigdy, w danym dniu albo gdy przez kilka dni nie jest używane.

| Wybór | Co robi |
|---|---|
| **Nigdy** | Zachowuje je, dopóki ktoś go nie usunie. Niedostępne, gdy ustawiono `STORED_JOB_UNUSED_DAYS` |
| **W dniu** | Usuwa je w tym dniu |
| **Gdy nieużywany przez N dni** | Usuwa je, gdy przez tyle dni nie uruchomiono z niego żadnego zadania |

Administrator może ustawić [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Ustawienia > System > Ogólne**, karta **Przechowywanie**). Wtedy usuwane jest każde zapisane zadanie nieużywane przez tyle dni, własne dni zapisanego zadania mogą być tylko mniejsze, okno Zapisz zaczyna od tej wartości, a zadanie usuwane w danym dniu jest usuwane także wtedy, gdy tak długo pozostaje nieużywane. Dni liczą się od ostatniego użycia albo, dla zapisanego zadania nigdy nieużytego, od jego zapisania. Wartość domyślna, 0, nigdy nie usuwa zadania z powodu braku użycia.

Usuwa je [proces systemowy](../system-tasks.html) **Usuń nieużywane zapisane zadania**, domyślnie codziennie o 04:00 (w `LOG_TZ`), gdy nadejdzie pierwszy z terminów: ich data albo ich dni.
