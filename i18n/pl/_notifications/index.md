---
layout: default
title: Powiadomienia
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# Powiadomienia
{: .no_toc }

Co AnsibleForms mówi komu, kiedy i dokąd to wysyła
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co jest wysyłane

AnsibleForms informuje o zadaniach na trzy sposoby: mail lub wiadomość na kanale, o które prosi formularz, prośba o zatwierdzenie, i to, co widać w samej aplikacji.

| Co | Kiedy | Do kogo | Ustawiane w |
|---|---|---|---|
| [Powiadomienia o zadaniach](notifications/jobs.html) | Zadanie się kończy albo coś się z nim dzieje (uruchomione, zatwierdzone, usunięte...) | `recipients` i `channels` formularza | `notifications` formularza |
| [Prośby o zatwierdzenie](notifications/approvals.html) | Zadanie czeka na zatwierdzenie, na każdym etapie; krótka wiadomość uzupełniająca, gdy etap zostanie rozstrzygnięty | `notifications` i `channels` zatwierdzenia | `approval` formularza |
| [Dzwonek](notifications/in-the-app.html#the-bell) | Coś na Ciebie czeka: wstrzymane zadanie, zatwierdzenie, runner, nieudany pull | Ty, w nagłówku | Nic: podąża za Twoimi rolami |
| [Powiadomienia na pulpicie](notifications/in-the-app.html#desktop-notifications) | Uruchomione przez Ciebie zadanie się kończy, zadanie czeka na Twoje zatwierdzenie | Ty, w tej przeglądarce | **Profil > Preferencje** |

---

## Dokąd jest wysyłane

Maile i wiadomości na kanałach idą przez [kanały powiadomień](notification-channels.html), które admin dodaje w **Połączenia > Powiadomienia**: serwery mail, Microsoft 365, Slack, Microsoft Teams, Telegram i webhooki. Formularz wskazuje je po nazwie. Mogą też być w repozytorium lub w config seed: zobacz [Jako kod](notifications/as-code.html).

Powiadomienie, którego nie da się wysłać, jest zapisywane w logu; nigdy nie powoduje niepowodzenia zadania ani zatwierdzenia.

---

## W tej sekcji

| Strona | Co obejmuje |
|---|---|
| [Kanały powiadomień](notification-channels.html) | Serwery mail i kanały czatu, strona na każdy typ |
| [Powiadomienia o zadaniach](notifications/jobs.html) | `notifications` formularza: kto i kiedy dowiaduje się o jego zadaniach |
| [Prośby o zatwierdzenie](notifications/approvals.html) | Prośba o zatwierdzenie, Zatwierdź i Odrzuć z wiadomości, wiadomość uzupełniająca |
| [W aplikacji](notifications/in-the-app.html) | Dzwonek i powiadomienia na pulpicie |
| [Jako kod](notifications/as-code.html) | Kanały w repozytorium lub w config seed |
