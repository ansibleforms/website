---
layout: default
title: "Co widzą użytkownicy"
parent: "Zastrzeżenie"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Co widzą użytkownicy
{: .no_toc }

Okno dialogowe, kiedy wraca i co do tego czasu odpowiada API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: co włączone zastrzeżenie zmienia dla użytkowników i dla skryptów.

---

## Okno dialogowe

Gdy jakaś wersja jest włączona, każdy użytkownik, który się loguje, dostaje ją w oknie przed czymkolwiek innym, także admini:

1. Czytają jej tytuł i tekst.
2. Zaznaczają pole wyboru, a potem klikają **Akceptuj**. **Odrzuć**, na czerwono, zamiast tego ich wylogowuje.

Od wersji 7.3.0 strona za oknem jest rozmyta, dopóki nie odpowiedzą.

---

## Kiedy użytkownicy są pytani ponownie

Użytkownik akceptuje każdą wersję raz, więc następne logowanie nie pyta ponownie. Pytanie wraca, gdy:

| Co robi admin | Kto jest pytany ponownie |
|---|---|
| Włącza [inną wersję](versions.html#enabling-a-version) | Każdy użytkownik, który jej nie zaakceptował |
| Zapisuje [zmieniony tekst](versions.html#changing-the-text) z opcją **Zapytaj wszystkich ponownie** | Każdy użytkownik |
| Używa [**Poproś ponownie**](acceptances.html#asking-users-again) na akceptacjach | Ci użytkownicy |

Okno pojawia się przy ich następnej stronie lub akcji, bez ponownego logowania.

---

## Co odpowiada API

Dopóki użytkownik nie zaakceptuje, API odpowiada na wywołania z jego sesji statusem `403` i kodem `disclaimer_required`. Trzy rzeczy nadal działają:

- `/api/v2/disclaimer`, aby je przeczytać, zaakceptować lub odrzucić.
- `/api/v2/profile`, własny profil użytkownika.
- Zdarzenia na żywo, które śledzi przeglądarka.

[Token API](../profile/api-token.html) nigdy nie jest pytany, bo w skrypcie nie ma kto kliknąć.
