---
layout: default
title: "Wersje"
parent: "Zastrzeżenie"
nav_order: 2
translated_from: e1005be5280055be5157552984ddfeb270d12560
---

# Wersje
{: .no_toc }

Dodawanie, włączanie, zmienianie i usuwanie wersji zastrzeżenia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: każda wersja zachowuje jeden tekst w postaci, na którą się zgodzono, więc zawsze wiadomo, co użytkownik zaakceptował.

---

## Lista wersji

Od wersji 7.3.0 **Ustawienia > Dostęp > Zastrzeżenie** wyświetla wersje, od najnowszej:

| Kolumna | Znaczenie |
|---|---|
| **Włączona** | Czy to ta wersja, którą akceptują użytkownicy; włączona może być najwyżej jedna |
| **Wersja** | Jej numer, liczony od 1 |
| **Tytuł** | Tytuł jej okna |
| **Opublikował** | Kto ją dodał |
| **Opublikowano** | Kiedy |
| **Akceptacje** | Ilu użytkowników ją zaakceptowało |

Kliknięcie wiersza albo **Edytuj** w menu wiersza otwiera [stronę wersji](#a-versions-page). W menu są też **Włącz** lub **Wyłącz** oraz **Usuń**.

---

## Dodawanie wersji

**Dodaj zastrzeżenie** otwiera okno nowej wersji, z kolejnym numerem, która nie jest włączona, dopóki jej nie włączysz:

| Pole | Znaczenie |
|---|---|
| **Tytuł** | Tytuł okna, np. Warunki korzystania, najwyżej 200 znaków |
| **Tekst** | Na co zgadzają się użytkownicy, najwyżej 20000 znaków. Zwykły tekst: podziały wierszy są zachowane |
| **Pole wyboru** | Co użytkownicy zaznaczają, zanim mogą zaakceptować, na początku "Przeczytałem i akceptuję te warunki.", najwyżej 200 znaków |

Wszystkie trzy są wymagane. Wersja włączona do tej pory pozostaje tą, którą akceptują użytkownicy, więc nowy tekst można przygotować z wyprzedzeniem.

---

## Strona wersji

Od wersji 7.3.0 każda wersja ma własną stronę z dwiema kartami:

| Karta | Co zawiera |
|---|---|
| **Szczegóły** | Tytuł, tekst, etykieta pola wyboru i przełącznik **Włączone**, wszystkie zapisywane przyciskiem **Zapisz** |
| **Akceptacje** | Kto zaakceptował tę wersję, zobacz [Akceptacje](acceptances.html) |

**Podgląd** pokazuje okno tak, jak zobaczą je użytkownicy, z twoimi zmianami jeszcze przed ich zapisaniem. Pole wyszukiwania nad kartami przeszukuje obie naraz: pola w **Szczegóły** i wiersze w **Akceptacje**.

---

## Włączanie wersji

**Włącz** w menu wiersza albo przełącznik **Włączona** na stronie wersji czyni tę wersję tą, którą akceptują użytkownicy, i wyłącza pozostałe.

Użytkownicy, którzy już zaakceptowali tę wersję, nie są pytani ponownie, więc wcześniejszą wersję można włączyć znowu bez pytania wszystkich.

**Wyłącz** na włączonej wersji wyłącza zastrzeżenie, dopóki jakaś wersja nie zostanie znowu włączona; wersje i akceptacje zostają.

---

## Zmiana tekstu

**Zapisz** przy zmienionym tytule, tekście lub etykiecie pola wyboru, które użytkownicy już zaakceptowali, pyta **Zapytać wszystkich ponownie?**:

| Odpowiedź | Co się dzieje |
|---|---|
| **Zapytaj wszystkich ponownie** | Akceptacje tej wersji są usuwane, a każdy użytkownik akceptuje ją ponownie |
| **Zachowaj jako poprawkę** | Tekst zostaje przepisany, np. z powodu literówki, a akceptacje nadal się liczą: nikt nie jest pytany ponownie |

Wersja, której nikt jeszcze nie zaakceptował, jest zapisywana bez pytania.

Obie odpowiedzi zastępują tekst, na który zgodzili się użytkownicy. Jeśli musisz zachować ten tekst i informację, kto go zaakceptował, [dodaj nową wersję](#adding-a-version) i włącz właśnie ją.

---

## Usuwanie wersji

**Usuń**, w menu wiersza lub na stronie wersji, usuwa wersję **i zapis tego, kto ją zaakceptował**. Usunięcie włączonej wersji wyłącza zastrzeżenie.

Aby przestać pytać użytkowników, ale zachować zapis, wyłącz wersję, zamiast ją usuwać.
