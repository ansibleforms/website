---
layout: default
title: Prośby o zatwierdzenie
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Prośby o zatwierdzenie
{: .no_toc }

Prośba o zatwierdzenie mailem lub na kanale i decyzja z wiadomości
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Kogo się pyta

Gdy zadanie dochodzi do [punktu zatwierdzenia](../forms/approval.html), czeka, a prośba o zatwierdzenie zostaje wysłana:

- `notifications`: adresy e-mail, które dostają mail z prośbą o zatwierdzenie;
- `channels`: [kanały powiadomień](../notification-channels.html), które dostają wiadomość z prośbą, Slack, Microsoft Teams, Telegram lub webhook. Kanał mail na liście wysyła mail z prośbą przez ten serwer zamiast domyślnego.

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

Przy [etapach](../forms/approval.html#approvers-and-stages) każdy etap wysyła własną prośbę na początku, z etapem w tytule ("Tytuł: DBAs (etap 2 z 2)"). Etap może wskazać własne `notifications` i `channels`; bez nich używa tych z zatwierdzenia.

---

## Linki Zatwierdź i Odrzuć

Od 7.12.0 prośba ma trzy przyciski, **Zatwierdź**, **Odrzuć** i **Otwórz zadanie**: na karcie Teams, w wiadomości Slack, w mailu, a w Telegramie jako linki w tekście. Webhook dostaje pierwsze dwa jako `{{approveLink}}` i `{{rejectLink}}`.

**Zatwierdź** i **Odrzuć** otwierają okno przeglądu zadania z tym wyborem zaznaczonym, po zalogowaniu, gdy trzeba (także przez single sign-on):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Link sam niczego nie rozstrzyga: zatwierdzający wciąż klika wybór w oknie, sprawdzany jak każdy inny głos, więc skaner poczty, który go otworzy, niczego nie zmienia. Link zakończonego etapu mówi, że zatwierdzenie jest już rozstrzygnięte, a kto nie może decydować, dowiaduje się o tym. Bez **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**, zobacz [Reverse proxy](../production/reverse-proxy.html)) wiadomości nie mają linków.

---

## Gdy etap zostanie rozstrzygnięty

Od 7.12.0 kanały dowiadują się, jak się skończył:

| Kanał | Co dostaje |
|---|---|
| Microsoft Teams, Slack | Jedną krótką wiadomość uzupełniającą, gdy etap się kończy: "Job 42: approved by maria at 10:42", albo odrzucone, przekroczony czas, przerwane, usunięte |
| Telegram | Jego wiadomość jest edytowana przy każdym głosie, z tym kto i kiedy głosował, i traci linki Zatwierdź i Odrzuć, gdy etap się kończy |
| Mail, webhook | Nic więcej |

Godziny są w strefie czasowej aplikacji (**Ustawienia > Wygląd > Wartości domyślne**). Wiadomość uzupełniająca przychodzi raz na etap, niezależnie od liczby głosujących. Głos zastępcy mówi, za kogo: "approved by john, for ldap/maria" (zobacz [Delegowanie](../forms/approval.html#delegation)).
