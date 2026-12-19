---
layout: default
title: Telegram
parent: Kanały powiadomień
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Wiadomość od bota na czacie, w grupie lub na kanale Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służy

Kanał Telegram sprawia, że twój bot publikuje na czacie, w grupie lub na kanale Telegram, na przykład w grupie dyżurnej: nieudany nocny przebieg łatek albo prośbę o zatwierdzenie z jej linkami. AnsibleForms wywołuje Bot API Telegrama; Telegram nigdy nie musi łączyć się z AnsibleForms.

---

## Czego potrzebujesz najpierw

Bota i id czatu, na którym publikuje:

1. W Telegramie napisz do **@BotFather**, wyślij `/newbot` i odpowiedz na jego pytania. Odpowie tokenem bota, na przykład `123456789:AAE...`.
2. Dodaj bota do grupy lub kanału, w którym ma publikować. Na kanale zrób go administratorem, który może publikować wiadomości.
3. Znajdź id czatu: wyślij wiadomość w grupie, potem otwórz w przeglądarce `https://api.telegram.org/bot<token>/getUpdates` i odczytaj `chat.id` z odpowiedzi. Id grupy lub kanału jest liczbą ujemną, na przykład `-1001234567890`.

W AnsibleForms zapisz token w poświadczeniu: w [Połączenia > Poświadczenia](../credentials.html) utwórz poświadczenie **api**, którego hasłem jest token bota.

---

## Dodawanie

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień**, nadaj mu nazwę, na przykład `oncall-telegram`, i wybierz typ **Telegram**. Następują dwa kroki:

- **Poświadczenia**: **Token bota**, czyli utworzone przez ciebie poświadczenie api.
- **Bot**: **Id czatu**, na którym publikuje bot, oraz **Adres Bot API**, który zostawiasz pusty, chyba że masz własny serwer Bot API; puste oznacza `api.telegram.org`.

---

## Co publikuje

Każda wiadomość ma pogrubiony tytuł, tekst i linki pod nim:

- [Powiadomienie o zadaniu](../notifications/jobs.html) ma link do zadania.
- [Prośba o zatwierdzenie](../notifications/approvals.html) ma, od 7.12.0, **Zatwierdź**, **Odrzuć** i **Otwórz zadanie** jako linki w tekście. Zatwierdź i Odrzuć otwierają przegląd zadania w AnsibleForms z gotowym wyborem; zatwierdzający wciąż potwierdza go tam. To linki, a nie przyciski, bo Telegram odrzuca przyciski do adresów, które uznaje za nieprawidłowe, na przykład nazwy z intranetu, i odrzuciłby całą wiadomość.
- W przeciwieństwie do Slacka i Teams wiadomość w Telegramie można zmienić: od 7.12.0 sama prośba o zatwierdzenie jest aktualizowana przy każdym głosie, na przykład "Approved by maria at 10:42. 1 of 2 approvals.", i traci linki Zatwierdź i Odrzuć, gdy etap zostanie rozstrzygnięty.

Bez **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**) wiadomości nie mają linków.

---

## Jako kod

W repozytorium lub w config seed kanał wskazuje swoje poświadczenie:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Zobacz [Jako kod](../notifications/as-code.html).

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu jego wiersza, sprawia, że bot publikuje wiadomość testową na czacie. Test używa kanału w zapisanej postaci, więc najpierw zapisz zmiany, i działa też dla wyłączonego kanału. Gdy się nie powiedzie, okno podaje powód.
