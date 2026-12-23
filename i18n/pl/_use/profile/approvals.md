---
layout: default
title: "Zatwierdzenia"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Zatwierdzenia
{: .no_toc }

Zatwierdzaj lub odrzucaj zadania, które na ciebie czekają, i przekazuj swoje zatwierdzenia, gdy cię nie ma
{: .fs-6 .fw-300 }

---

Dla każdego, kto zatwierdza zadania: co na ciebie czeka i kto odpowiada, gdy cię nie ma.

---

## Jak działają zatwierdzenia

Formularz może prosić o zatwierdzenie przed uruchomieniem lub między dwoma krokami. Jego zadanie czeka wtedy, aż odpowiedzą osoby wskazane w formularzu, i zależnie od ich odpowiedzi działa dalej lub się kończy.

Możesz odpowiedzieć w aplikacji albo zacząć od wiadomości: od wersji 7.12.0 prośba w Slacku, Microsoft Teams, Telegramie lub poczcie ma **Zatwierdź** i **Odrzuć**. Z [aplikacją Slack](../notification-channels/slack.html#voting-from-slack) głosujesz w samym Slacku; pozostałe otwierają zadanie w AnsibleForms, gdzie potwierdzasz (zobacz [Gdzie możesz odpowiedzieć](approvals/answering.html#where-you-can-answer)).

Gdy cię nie ma, delegacja pozwala komuś innemu odpowiadać za ciebie. Jak formularz prosi o zatwierdzenie, opisuje strona [Punkty zatwierdzenia](../forms/approval.html), dla osób, które tworzą formularze.

---

## Co potrafi zatwierdzenie

Wszystko to wprowadziło wydanie 7.12.0. Formularz ustawia zatwierdzających, etapy i limit czasu; reszta jest dostępna dla każdego zatwierdzenia:

| Co | Co to oznacza dla ciebie | Więcej informacji |
|---|---|---|
| **Kilku zatwierdzających (wymagana liczba głosów)** | Zadanie czeka, aż zatwierdzi je wystarczająco wiele różnych osób, na przykład 2 z 3 | [Kilku zatwierdzających](../forms/approval.html#several-approvers) |
| **Etapy** | Grupy zatwierdzają jedna po drugiej, a każdy etap ma własnych zatwierdzających i wymaganą liczbę głosów | [Zatwierdzający i etapy](../forms/approval.html#approvers-and-stages) |
| **Grupy i użytkownicy** | Zatwierdzających wskazuje się przez grupę lub użytkownika, a nie tylko przez rolę | [Zatwierdzający i etapy](../forms/approval.html#approvers-and-stages) |
| **Limit czasu** | Gdy nikt nie zdecyduje na czas, zadanie jest samo odrzucane lub zatwierdzane | [Limit czasu](../forms/approval.html#a-time-limit) |
| **Delegacja** | Gdy cię nie ma, za ciebie odpowiada użytkownik, grupa lub rola | [Delegowanie zatwierdzeń](approvals/delegating.html) |
| **Odpowiadanie z wiadomości** | Wiadomości w Slacku, Teams, Telegramie i poczcie mają **Zatwierdź** i **Odrzuć** | [Gdzie możesz odpowiedzieć](approvals/answering.html#where-you-can-answer) |
| **Komentarze i głosy** | Podajesz powód, a zadanie pokazuje, kto głosował, kiedy i za kogo | [Kto głosował](approvals/answering.html#who-voted) |

Dwie zasady zapewniają, że spojrzy na to druga osoba: od wersji 7.3.0 nie zatwierdzasz zadania uruchomionego przez ciebie, a od wersji 7.12.0 nie zatwierdzasz dwóch etapów tego samego zadania. Formularz może znieść każdą z nich.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Odpowiadanie na prośbę o zatwierdzenie](approvals/answering.html) | Zatwierdź lub odrzuć zadanie w aplikacji, w Slacku albo z wiadomości w Teams, Telegramie lub poczcie |
| [Delegowanie zatwierdzeń](approvals/delegating.html) | Pozwól komuś innemu zatwierdzać za ciebie, gdy cię nie ma |
| [Zarządzanie delegacjami](approvals/managing.html) | Kto może delegować i delegacje wszystkich użytkowników |
