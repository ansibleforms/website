---
layout: default
title: "Kanały"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Kanały powiadomień
{: .no_toc }

Maile i wiadomości czatu: poczta, Slack, Teams, Telegram, webhooki
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Czym jest kanał

Kanał powiadomień to jedno miejsce, do którego AnsibleForms może wysłać wiadomość: serwer poczty, kanał Slack, kanał Microsoft Teams, czat Telegram lub dowolny adres internetowy, który przyjmuje JSON. Administrator dodaje kanały raz, a formularze wskazują je potem w swoich `notifications` i w swoim `approval` przez `channels:`. Formularz nocnych łatek może wskazać `ops-teams`, a gdy webhook Teams się zmieni, zmieniasz go w tym jednym kanale, nie w każdym formularzu.

Wiadomość, której nie da się wysłać, trafia do dziennika. Nigdy nie powoduje niepowodzenia zadania ani zatwierdzenia, którego dotyczyła.

---

## Typy

Każdy kanał ma jeden typ, wybierany przy jego tworzeniu. Każdy typ ma tu własną stronę:

- [Poczta](notification-channels/mail.html): poczta przez serwer SMTP, najczęstszy wybór dla próśb o zatwierdzenie.
- [Microsoft 365](notification-channels/microsoft-365.html): poczta przez Microsoft 365 z rejestracją aplikacji zamiast hasła, od 7.6.0.
- [Slack](notification-channels/slack.html): wiadomość na kanale Slack, przez przychodzący webhook lub, od wersji 7.12.0, aplikację Slack.
- [Microsoft Teams](notification-channels/teams.html): karta na kanale Teams, przez webhook Workflows.
- [Telegram](notification-channels/telegram.html): wiadomość od bota na czacie Telegram.
- [Webhook](notification-channels/webhook.html): żądanie JSON do dowolnego endpointu HTTP, na przykład systemu zgłoszeń, zbudowane z szablonu.

Od 7.12.0 prośba o zatwierdzenie wysłana na Slack, do Teams, na Telegram lub pocztą zawiera oprócz linku do zadania także **Zatwierdź** i **Odrzuć**. Zobacz [Prośby o zatwierdzenie](notifications/approvals.html).

---

## Dodawanie kanału

Kanały znajdują się w **Połączenia > Powiadomienia**. Lista pokazuje, czy kanał jest włączony, oraz jego nazwę, typ i opis; domyślny serwer poczty ma po swoim typie pigułkę **Domyślny**.

**Dodaj kanał powiadomień** otwiera okno z krokami. Najpierw **Kanał**: jego nazwa, którą formularze wpisują w `channels:`, i opcjonalny opis. Potem **Typ**, którego później nie można zmienić. Kolejne kroki zależą od typu i są opisane na jego stronie: kanał pocztowy pyta o poświadczenie i nadawcę, kanał Slack o sposób dostarczania, a potem o webhook lub aplikację Slack, kanał Teams o webhook, kanał Telegram o bota, a webhook o endpoint i treść.

Po utworzeniu wiersz otwiera własną stronę kanału, z pozostałymi krokami jako kartami po **Szczegóły** oraz z **Wyślij test**, **Usuń** i **Zapisz** w prawym górnym rogu. Na karcie **Szczegóły** przełącznik **Włączony** włącza lub wyłącza kanał; wyłączony kanał jest pomijany, a dziennik to odnotowuje. Kanał pocztowy ma tam też przełącznik **Domyślny**; wyłącza go tylko ustawienie innego kanału jako domyślnego. Oba zapisuje przycisk **Zapisz**. Menu wiersza oferuje te same działania: **Edytuj**, **Włącz** lub **Wyłącz**, **Ustaw jako domyślny** dla poczty, **Wyślij test** i **Usuń**.

---

## Kto może zmieniać kanały

Administratorzy oraz użytkownicy z opcją roli `showConnectionsSettings`. Taki użytkownik nie może wybrać poświadczenia, które może wskazać tylko administrator (zobacz [Kto może zmienić poświadczenie](credentials.html#who-may-change-a-credential)). Gdy zmienia, dokąd kanał wysyła, na przykład adres webhooka lub adres Bot API Telegrama, kanał traci wskazane poświadczenie, chyba że w tej samej zmianie wybierze nowe, więc token nigdy nie trafia w nowe miejsce bez czyjegoś wyboru. W kanale pocztowym, który wysyła przez Microsoft 365, pola **Nadawca** i **Wysyłaj przez** może zmienić tylko administrator.

Kanał zadeklarowany w [config seed](seed/) jest na tej stronie tylko do odczytu, ale nadal można go przetestować. Kanały można też trzymać w repozytorium; zobacz [Jako kod](notifications/as-code.html).
