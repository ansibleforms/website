---
layout: default
title: "Odpowiadanie na prośbę o zatwierdzenie"
parent: "Zatwierdzenia"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Odpowiadanie na prośbę o zatwierdzenie
{: .no_toc }

Zatwierdź lub odrzuć zadanie w aplikacji, w Slacku albo z wiadomości w Teams, Telegramie lub poczcie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego, kto zatwierdza zadania: gdzie docierają do ciebie prośby, jak odpowiedzieć i co robi twoja odpowiedź.

---

## Zadania, które na ciebie czekają

Formularz może mieć [punkt zatwierdzenia](../../forms/approval.html): jego zadanie zatrzymuje się tam, w stanie `approve`, aż odpowiedzą wskazane w nim osoby. Dowiadujesz się o tym w kilku miejscach:

- **Dzwonek** w nagłówku liczy zadania czekające na zatwierdzenie, którego możesz udzielić (zobacz [W aplikacji](../../notifications/in-the-app.html)).
- **Zadania > Oczekuje na zatwierdzenie** je wymienia.
- **Powiadomienie na pulpicie**, gdy masz je włączone (zobacz [Powiadomienia](../notifications.html)).
- **Wiadomość** w Slacku, Microsoft Teams, Telegramie lub poczcie, gdy formularz ją tam wysyła.

---

## Gdzie możesz odpowiedzieć

Od wersji 7.12.0 także wiadomość ma **Zatwierdź** i **Odrzuć**, więc możesz zacząć tam, gdzie ją czytasz:

| Gdzie | Co robią Zatwierdź i Odrzuć |
|---|---|
| **Aplikacja** | Decydujesz w przeglądzie zadania, w razie potrzeby z komentarzem |
| **Slack**, przez aplikację Slack | Głosują w samym Slacku, gdy Slack poprosi cię o potwierdzenie |
| **Slack**, przez webhook | Otwierają przegląd zadania w AnsibleForms, gdzie potwierdzasz |
| **Microsoft Teams** | Otwierają przegląd zadania w AnsibleForms, gdzie potwierdzasz |
| **Telegram** | Otwierają przegląd zadania w AnsibleForms, gdzie potwierdzasz; są to linki w tekście |
| **Poczta** | Otwierają przegląd zadania w AnsibleForms, gdzie potwierdzasz |
| **Powiadomienie na pulpicie**, w Chrome i Edge | Głosują od razu, bez otwierania aplikacji |

Bez aktywnej sesji link prowadzi najpierw przez logowanie, a potem do przeglądu. Link, którego zatwierdzenie jest już rozstrzygnięte, mówi o tym i niczego nie zmienia.

Sposób działania Slacka wybiera administrator przy dodawaniu kanału (zobacz [Głosowanie ze Slacka](../../notification-channels/slack.html#voting-from-slack)). Aby głosować w Slacku, twoje konto Slack musi mieć ten sam adres e-mail co twój użytkownik AnsibleForms. Jeśli logujesz się przez katalog lub logowanie jednokrotne, wymagane jest też wcześniejsze zalogowanie się do AnsibleForms. Jak wygląda każda wiadomość, pokazuje strona [Prośby o zatwierdzenie](../../notifications/approvals.html).

---

## Zatwierdzanie lub odrzucanie

**Rozpatrz zatwierdzenie**, na stronie zadania lub w menu jego wiersza, pokazuje, o co chodzi w prośbie, formularz, kto i kiedy uruchomił zadanie. Pokazuje też, ile zatwierdzeń już ma i kiedy wygasa, jeśli formularz to ustawia albo, od wersji 7.14.0, instancja ma [limit czasu](../../forms/approval.html#a-time-limit).

| Odpowiedź | Co się dzieje |
|---|---|
| **Zatwierdź** | Zadanie działa dalej albo czeka na pozostałych zatwierdzających lub na swój następny etap |
| **Odrzuć** | Zadanie kończy się jako `rejected`, niezależnie od tego, co odpowiedzieli inni zatwierdzający. W [workflow](../../workflows/running.html#approvals) błędem kończy się tylko zatwierdzenie, a workflow działa dalej po swoich połączeniach *przy błędzie* |

Od wersji 7.12.0 możesz dodać **Komentarz**, na przykład numer zgłoszenia lub powód odrzucenia. Jest zachowywany razem z twoim głosem. Głos ze Slacka lub z powiadomienia na pulpicie nie ma komentarza.

W jednym zatwierdzeniu głosujesz raz i nie możesz potem zmienić głosu.

---

## Czego nie możesz zatwierdzić

Zatwierdzający może spotkać się z odmową w dwóch przypadkach, aby na zadanie spojrzała więcej niż jedna osoba:

- **Własne zadanie, uruchomione przez ciebie**, chyba że jego formularz ustawia `allowSelf`. Jeśli jesteś jednym z zatwierdzających, nadal możesz je odrzucić, aby je wycofać.
- **Drugi etap tego samego zadania** (od wersji 7.12.0), gdy wcześniejszy etap jest już zatwierdzony przez ciebie, chyba że jego formularz ustawia `allowSameApprover`.

Żaden z nich nie dotyczy administratora, który może zatwierdzić każde zadanie.

---

## Kilku zatwierdzających, etapy i limity czasu

Od wersji 7.12.0 formularz może prosić o więcej niż jedną odpowiedź albo o odpowiedź na czas:

- **Kilku zatwierdzających**: zadanie czeka, aż zatwierdzi je wystarczająco wiele różnych osób, na przykład 2 z 3. Do odmowy wystarczy jedno odrzucenie.
- **Etapy**: grupy zatwierdzają jedna po drugiej, na przykład lider zespołu, a potem administratorzy baz danych. Dostajesz prośbę, gdy zaczyna się twój etap.
- **Limit czasu**: gdy nikt nie zdecyduje na czas, zadanie jest samo odrzucane lub zatwierdzane, zgodnie z formularzem.

Gdy cię nie ma, ktoś inny może odpowiadać za ciebie: zobacz [Delegowanie zatwierdzeń](delegating.html). Jak formularz ustawia resztę, opisuje strona [Punkty zatwierdzenia](../../forms/approval.html#approvers-and-stages).

---

## Kto głosował

Od wersji 7.12.0 strona zadania wymienia **Głosy**: kto zatwierdził lub odrzucił, kiedy, za kogo, jeśli był delegatem, oraz jego komentarz. Przy etapach pokazuje każdy etap i jego postęp.

Mówi o tym także wynik zadania, na przykład `approved by maria, 1 of 2`, oraz `in Slack` dla głosu oddanego tam. Telegram, a także Slack, gdy działa przez swoją aplikację, zmieniają swoją wiadomość przy każdym głosie; Teams i webhook Slack dostają jedną krótką wiadomość, gdy etap zostanie rozstrzygnięty.

Głosy istnieją dłużej niż zadanie: pozostają, gdy zadanie zostanie usunięte przy porządkowaniu. Administrator lub każdy, kto może widzieć dziennik audytu, odczytuje je wszystkie w API przez `GET /api/v2/approval-votes`.
