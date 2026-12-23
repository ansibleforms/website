---
layout: default
title: "Ponowne uruchamianie i audyt"
parent: "Asystent czatu"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Ponowne uruchamianie i audyt
{: .no_toc }

Ponowne uruchamianie z czatu, ślad audytu i ograniczenia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ponowne uruchamianie

Prośba typu „Uruchom ponownie zadanie 1234” (użytkownik musi wpisać ID zadania, chyba że uruchomił je sam czat), dla zadania z formularza, który bierze udział, pokazuje podgląd ponownego uruchomienia według tych samych zasad co `relaunch_job` serwera MCP, łącznie z zasadą dotyczącą haseł w [weryfikacji uruchomienia](../launch-validation), i wyświetla podsumowanie **Uruchom ponownie**; przycisk uruchamia je raz. „Uruchom ponownie zadanie 1234 z serwerem web02” zmienia tylko to pole.

---

## Audyt

Każde uruchomienie z czatu jest zapisywane jako **chat.launch** z użytkownikiem, zadaniem, formularzem, dostawcą, skrótem (hash) ładunku zatwierdzonego podsumowania i, przy ponownym uruchomieniu, zadaniem, które jest uruchamiane ponownie. Zmiany w ustawieniach czatu są zapisywane tak jak każda inna zmiana ustawień.

---

## Ograniczenia

Asystent czatu nie robi jeszcze wszystkiego, co przeglądarka:

- Hasła i przesyłane pliki nie są wypełniane: formularz, który ich wymaga, uruchamia się z przeglądarki.
- **Formularze typu kreator** biorą udział dopiero od wersji 7.4.1. Opcjonalny krok, dla którego użytkownik nie poda odpowiedzi, jest pomijany, a asystent o tym mówi.
- Odpowiedzi przychodzą w całości; strumieniowanie nie jest jeszcze obsługiwane.
- Model może źle zrozumieć prośbę. Karta podsumowania pokazuje dokładnie, co zostanie wysłane; przejrzyj ją, zanim klikniesz **Uruchom**.
