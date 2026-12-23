---
layout: default
title: "Co jest wysyłane"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Co jest wysyłane
{: .no_toc }

Każda wiadomość, którą wysyła AnsibleForms, kiedy i do kogo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wiadomości o zadaniach

Formularz może informować ludzi o przebiegu swoich zadań. Jego powiadomienia wysyłają wieści pocztą, na Slack, do Microsoft Teams, na Telegram lub przez webhook: gdy zadanie kończy się z danym statusem albo gdy coś się z nim dzieje, na przykład gdy zostaje uruchomione lub zatwierdzone. Nieudany nocny przebieg łatek może wysłać mail do zespołu operacyjnego i opublikować wpis na jego kanale Teams, a udany pozostaje cichy. Zobacz [Powiadomienia o zadaniach](jobs.html).

---

## Prośby o zatwierdzenie

Zadanie, które wymaga zatwierdzenia, prosi o nie. Pole `approval` formularza wskazuje adresy e-mail i kanały, do których trafia prośba, osobno dla każdego etapu, gdy zatwierdzenie ma ich kilka, a prośba o każdy etap wychodzi w chwili, gdy się on zaczyna. Od 7.12.0 wiadomość zawiera **Zatwierdź** i **Odrzuć**, które otwierają przegląd zadania w AnsibleForms z gotowym wyborem, więc zatwierdzający decyduje dwoma kliknięciami z maila lub czatu; z aplikacją Slack głosuje w samym Slacku. Gdy etap zostanie rozstrzygnięty, Slack i Teams dostają krótką wiadomość uzupełniającą, kto i kiedy go rozstrzygnął; wiadomość w Telegramie lub z aplikacji Slack zostaje odpowiednio zmieniona. Zobacz [Prośby o zatwierdzenie](approvals.html).

---

## W aplikacji

Niektóre powiadomienia nigdy nie opuszczają AnsibleForms. Dzwonek w nagłówku liczy to, co na ciebie czeka, na przykład zadanie czekające na twoje zatwierdzenie, wstrzymane zadanie lub nieudany pull repozytorium; dopasowuje się do twoich ról i nie wymaga żadnych ustawień. Powiadomienia na pulpicie pojawiają się w przeglądarce, gdy kończy się uruchomione przez ciebie zadanie albo gdy zadanie czeka na twoje zatwierdzenie; włączasz je w **Profil > Powiadomienia**. Zobacz [W aplikacji](in-the-app.html).

---

## Dokąd jest wysyłane

Maile i wiadomości czatu przechodzą przez [kanały powiadomień](../notification-channels.html), które administrator dodaje w **Połączenia > Powiadomienia**: serwery poczty, Microsoft 365, Slack, Microsoft Teams, Telegram i webhooki. Formularz wskazuje kanał po nazwie, więc webhook lub hasło kanału zmienia się w jednym miejscu. Kanały można też trzymać w repozytorium lub w config seed, jak opisano w [Jako kod](as-code.html).

Wiadomość, której nie da się wysłać, trafia do dziennika. Nigdy nie powoduje niepowodzenia zadania ani zatwierdzenia. Maile o zadaniach i zatwierdzeniach wymagają pola **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**): dopóki jest puste, żaden nie jest wysyłany.
