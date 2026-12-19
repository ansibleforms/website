---
layout: default
title: Kanały powiadomień
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: 7cfc2749d565772022e6c0d8ecf41493a0513790
---

# Kanały powiadomień
{: .no_toc }

Wysyłaj prośby o zatwierdzenie i powiadomienia o zadaniach pocztą, na Slack, do Microsoft Teams, na Telegram lub do dowolnego webhooka
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: dodaj serwery poczty i kanały czatu, do których formularze wysyłają powiadomienia i zatwierdzenia.

---

## W tej sekcji

| Strona | Czego dotyczy |
|---|---|
| [Poczta](notification-channels/mail.html) | Serwery poczty, serwer domyślny i sposób ich logowania |
| [Microsoft 365](notification-channels/microsoft-365.html) | Poczta przez Microsoft 365 z OAuth2, od wersji 7.6.0 |
| [Slack](notification-channels/slack.html) | Przychodzący webhook kanału w Slack |
| [Microsoft Teams](notification-channels/teams.html) | Webhook Workflows kanału w Teams |
| [Telegram](notification-channels/telegram.html) | Bot piszący na czacie Telegram |
| [Webhook](notification-channels/webhook.html) | Żądanie JSON do dowolnego endpointu HTTP |
| [Testowanie kanału](notification-channels/testing.html) | Wyślij test i co on dowodzi |


---

## Jak to działa

**Kanał powiadomień** to miejsce, do którego trafiają powiadomienia, dodawane w **Połączenia > Powiadomienia**. Każdy kanał ma jeden z tych typów:

| Typ | Co wysyła |
|---|---|
| Poczta | Pocztę przez serwer SMTP lub Microsoft 365: prośby o zatwierdzenie i powiadomienia o zadaniach. |
| Slack | Wiadomość na kanale Slack, przez jego webhook przychodzący, z przyciskiem do zadania (a przy zatwierdzeniu także Zatwierdź i Odrzuć). |
| Microsoft Teams | Kartę na kanale Teams, przez webhook Workflows, z przyciskiem do zadania (a przy zatwierdzeniu także Zatwierdź i Odrzuć). |
| Telegram | Wiadomość od bota na czacie Telegram, z linkiem do zadania. |
| Webhook | Żądanie JSON do dowolnego endpointu HTTP, zbudowane z szablonu. |

Formularz wskazuje swoje kanały w [powiadomieniach](notifications/jobs.html) i w [zatwierdzeniu](notifications/approvals.html), przez `channels:`. Powiadomienie, którego nie da się wysłać, trafia do dziennika; nigdy nie powoduje niepowodzenia zadania ani zatwierdzenia.

---

## Strona powiadomień

Strona w **Połączenia > Powiadomienia** wyświetla każdy kanał z tymi kolumnami:

| Kolumna | Znaczenie |
|---|---|
| Włączony | Czy wysyłane są do niego powiadomienia, zobacz [Powiadomienia o zadaniach](notifications/jobs.html#how-the-channels-are-used). |
| Nazwa | Jak formularze odwołują się do niego w `channels:`. |
| Typ | Poczta, Slack, Microsoft Teams, Telegram lub Webhook. Domyślny kanał pocztowy pokazuje po typie pigułkę **Domyślny**. |
| Opis | Do czego służy kanał. |

**Dodaj kanał powiadomień** otwiera okno: **Kanał** (nazwa i opis), **Typ**, a potem kroki wybranego typu. Typ ustala się przy tworzeniu kanału i potem się nie zmienia. Wiersz otwiera własną stronę kanału, z tymi samymi krokami jako kartami po **Szczegóły** oraz z **Wyślij test**, **Usuń** i **Zapisz** w prawym górnym rogu. Menu wiersza oferuje **Edytuj**, **Włącz** lub **Wyłącz** (zależnie od stanu), **Ustaw jako domyślny** (poczta), **Wyślij test** i **Usuń**.

Karta **Szczegóły** na stronie kanału zawiera przełącznik **Włączony**, który zapisuje się od razu, a dla poczty przełącznik **Domyślny**, który zapisuje się przyciskiem **Zapisz**.

Użytkownik, który otwiera te strony z `showConnectionsSettings`, ale bez roli admin, nie może wybrać poświadczenia, które może wskazać tylko admin, zobacz [Kto może zmienić poświadczenie](credentials.html#who-may-change-a-credential). Gdy taki użytkownik zmienia, dokąd kanał wysyła (url webhooka lub jego sprawdzanie certyfikatu, adres Bot API Telegrama), kanał traci wskazane poświadczenie, chyba że w tej samej zmianie wybierze nowe.

Kanał zadeklarowany w [config seed](seed/) jest na tej stronie tylko do odczytu, ale nadal można go przetestować.

