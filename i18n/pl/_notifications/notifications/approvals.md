---
layout: default
title: "Prośby o zatwierdzenie"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Prośby o zatwierdzenie
{: .no_toc }

Prośba o zatwierdzenie mailem lub na czacie i decyzja z wiadomości
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Jak to działa

Gdy zadanie dochodzi do [punktu zatwierdzenia](../forms/approval.html), zatrzymuje się i czeka na decyzję. AnsibleForms wysyła wtedy prośbę o zatwierdzenie do osób, które mogą zdecydować, mailem, na czacie lub na oba sposoby. Czytają one, co zadanie chce zrobić, i odpowiadają z samej wiadomości.

Na przykład zmiana w produkcyjnej bazie danych:

1. Ann uruchamia formularz; zadanie zatrzymuje się na zatwierdzeniu.
2. Zespół DBA dostaje mail i wiadomość na swoim kanale Teams.
3. Maria stuka **Zatwierdź** na telefonie, potwierdza, a zadanie rusza.
4. Kanał Teams dostaje krótką notkę: "Job 42: approved by maria at 10:42".

---

## Kogo się pyta

Zatwierdzenie wskazuje, dokąd trafia jego prośba, w dwóch listach:

- `notifications`: adresy e-mail, które dostają mail z prośbą o zatwierdzenie.
- `channels`: [kanały powiadomień](../notification-channels.html), które dostają ją jako wiadomość.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Kilka szczegółów:

- Kanał pocztowy w `channels` wysyła mail z prośbą o zatwierdzenie przez ten serwer.
- Kto może decydować, wynika z `roles`, `groups` i `users`, a nie z tych list.
- Wysłanie komuś prośby nie czyni go zatwierdzającym.

### Z etapami

Gdy zatwierdzenie ma [etapy](../forms/approval.html), każdy etap prosi w chwili, gdy się zaczyna:

- Jego tytuł mówi, który to etap: "Production database change: DBAs (stage 2 of 2)".
- Etap może wskazać własne `notifications` i `channels`.
- Etap, który nie wskazuje żadnych, używa tych z zatwierdzenia.

Dzięki temu kierownika zespołu można zapytać mailem, a administratorów baz danych później na ich własnym kanale.

---

## Decyzja z wiadomości

Od 7.12.0 każda prośba ma trzy przyciski:

- **Zatwierdź**: otwiera przegląd zadania z gotowym wyborem Zatwierdź.
- **Odrzuć**: otwiera przegląd zadania z gotowym wyborem Odrzuć.
- **Otwórz zadanie**: otwiera stronę zadania.

Gdzie się pojawiają:

- **Poczta, Microsoft Teams i Slack**: jako przyciski.
- **Telegram**: jako linki w tekście.
- **Webhook**: jako {% raw %}`{{approveLink}}`{% endraw %} i {% raw %}`{{rejectLink}}`{% endraw %}, do użycia w jego treści.

Zatwierdź i Odrzuć prowadzą do AnsibleForms, gdzie zatwierdzający potwierdza jednym kliknięciem. Kto nie jest zalogowany, najpierw się loguje, także przez single sign-on, i trafia do tego samego okna. Z [aplikacją Slack](../notification-channels/slack.html#voting-from-slack) zatwierdzający głosują zamiast tego w samym Slacku.

### Dlaczego link jest bezpieczny

- Link sam niczego nie rozstrzyga: zatwierdzający wciąż potwierdza.
- Głos jest sprawdzany jak każdy inny, więc oddać go może tylko zatwierdzający tego etapu.
- Skaner poczty lub podgląd czatu, który otworzy link, niczego nie zmienia.
- Link z zakończonego etapu mówi, że zatwierdzenie jest już rozstrzygnięte.

Link wygląda tak: `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Czego potrzebują linki

Linki są budowane z własnego adresu aplikacji, **Publiczny główny adres URL** w **System > Ogólne**, na karcie **Serwer** (zobacz [Za reverse proxy](../production/reverse-proxy.html)). Bez niego nie są wysyłane maile z prośbą o zatwierdzenie, a prośby w Teams, Telegramie i Slacku nie mają linków. Tylko [aplikacja Slack](../notification-channels/slack.html#voting-from-slack) zachowuje przyciski zatwierdzania i odrzucania, które głosują w Slacku.

---

## Gdy etap zostanie rozstrzygnięty

Od 7.12.0 kanały dowiadują się też, jak skończył się każdy etap, więc nikt nie otwiera prośby, na którą ktoś inny już odpowiedział.

- **Microsoft Teams i Slack**: jedna krótka wiadomość uzupełniająca, gdy etap się kończy.
- **Telegram**: jego wiadomość jest zmieniana przy każdym głosie i na końcu traci linki.
- **Aplikacja Slack**: jej wiadomość jest zmieniana przy każdym głosie i na końcu traci przyciski.
- **Poczta i webhooki**: po prośbie nic więcej.

Wiadomość uzupełniająca mówi, jak skończył się etap i kto zdecydował:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- tak samo dla etapu, któremu minął limit czasu, który przerwano albo którego zadanie usunięto.

Przychodzi raz na etap, niezależnie od liczby głosujących, więc etap wymagający trzech zatwierdzeń nie zapełnia kanału. Godziny są w strefie czasowej aplikacji (**Ustawienia > Wygląd > Wartości domyślne**). Głos zastępcy mówi, za kogo: "approved by john, for ldap/maria" (zobacz [Delegowanie](../forms/approval.html)).
