---
layout: default
title: "Ostatnie użycie i uruchomienia"
parent: "Zapisane zadania"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Ostatnie użycie i uruchomienia
{: .no_toc }

Kiedy zapisane zadanie było ostatnio użyte i jakie zadania z niego uruchomiono
{: .fs-6 .fw-300 }

---

Dla każdego, kto dba o porządek na liście: które zapisane zadania są jeszcze używane.

Od wersji 7.7.0 zapisane zadanie zapamiętuje ostatnie użycie i zadania z niego uruchomione, więc widać, które są nadal w użyciu.

Te uruchomienia liczą się jako użycie zapisanego zadania:

| Uruchomienie | Kiedy się liczy |
|---|---|
| Formularz otwarty z niego (**Otwórz w formularzu**) lub wypełniony przez **Wczytaj z zapisanych** | Gdy zadanie zostaje uruchomione |
| **Uruchom później** z tego formularza | Gdy zaplanowane uruchomienie się wykona, nie gdy zostaje zaplanowane |
| **Ponowne uruchomienie** zadania uruchomionego z niego | Gdy ponowne uruchomienie startuje, z tymi samymi lub zmienionymi wartościami |
| `launch_job` lub `plan_job` z MCP z tym zadaniem | Jak wyżej |

Uruchomienia harmonogramu nigdy się nie liczą, nawet harmonogramu utworzonego z zapisanego zadania: harmonogram ma własną kopię wartości. Uruchomienie liczy się tylko wtedy, gdy użytkownik może widzieć zapisane zadanie; takie, które zostało od tego czasu usunięte lub ukryte, jest pomijane, a zadanie i tak się uruchamia.

Strona zadania wskazuje, z linkiem, zapisane zadanie, z którego je uruchomiono, jeśli możesz je widzieć. Karta **Uruchomienia** na stronie zapisanego zadania wyświetla uruchomione z niego zadania, które możesz widzieć, z ich stanem, początkiem, końcem i czasem trwania.
