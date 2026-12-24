---
layout: default
title: "Topologia"
nav_order: 3
translated_from: 85cc3a83b0dcca59edbc839dab8af85219276037
---

# Topologia
{: .no_toc }

Węzły kontrolera, runnery i buildery oraz sposób połączenia każdego z nich
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Graf

Węzły kontrolera są po lewej, buildery po prawej, a runnery pod nimi. Linia do każdego jest ciągła, gdy jest połączony, i przerywana, gdy nie jest. Graf można przeciągać, powiększać i otworzyć na pełnym ekranie. Odświeża się co 10 sekund, a **Odśwież** ponownie odpytuje każdy runner. Pole wyszukiwania zostawia runnery i buildery, których karta zawiera tekst, na przykład nazwę lub stan.

---

## Szczegóły karty

Kliknięcie karty pokazuje, co o niej wiadomo:

* Jej stan i powód, gdy nie ma połączenia
* Jej wersja, oznaczona, gdy jest starsza niż wersja kontrolera
* Zadania, które teraz wykonuje
* **Włączony** dla runnera lub buildera, który włącza go lub wyłącza od razu; zadeklarowany w [config seedzie](../seed/) zmienia się tam
* **Testuj połączenie** i przycisk do jej strony, dla użytkownika, który może tę stronę otworzyć

Runner lub builder oczekujący na zatwierdzenie jest tam zatwierdzany lub odrzucany przez użytkownika, który może to zrobić.

---

## Dodawanie runnera lub buildera

Admin może dodać z tej strony runner, a użytkownik z opcją roli `manageBuilders` builder. Okna są te same co w **Ustawienia > Połączenia**.
