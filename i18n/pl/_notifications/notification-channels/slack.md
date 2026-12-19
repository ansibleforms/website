---
layout: default
title: Slack
parent: Kanały powiadomień
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Wiadomość na kanale Slack, przez przychodzący webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tworzenie webhooka

Slack publikuje przez przychodzący webhook aplikacji Slack:

1. Na [api.slack.com/apps](https://api.slack.com/apps) wybierz **Create New App** (from scratch) w swoim workspace.
2. W **Incoming Webhooks** włącz **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, wybierz kanał i zezwól.
4. Skopiuj URL webhooka, `https://hooks.slack.com/services/...`.

---

## Kanał

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień** z typem **Slack**. Jego krok **Webhook** ma jedno pole:

| Pole | Znaczenie |
|---|---|
| Webhook | URL przychodzącego webhooka. |

Adres jest sekretem, który pozwala każdemu publikować na kanale: jest przechowywany zaszyfrowany i po zapisaniu nigdy więcej nie jest pokazywany.

W repozytorium lub w config seed kanał to `type: slack` z `webhook_url: ${SLACK_WEBHOOK}`; zobacz [Jako kod](../notifications/as-code.html).

---

## Co publikuje

Wiadomość z pogrubionym tytułem, tekstem i przyciskami:

| Co | Przyciski |
|---|---|
| [Powiadomienie o zadaniu](../notifications/jobs.html) | Jeden do zadania |
| [Prośba o zatwierdzenie](../notifications/approvals.html) | **Zatwierdź**, **Odrzuć** i **Otwórz zadanie** (od 7.12.0) |
| Rozstrzygnięty etap | Jedna krótka wiadomość uzupełniająca, "Job 42: approved by maria at 10:42", z przyciskiem do zadania (od 7.12.0) |

**Zatwierdź** i **Odrzuć** otwierają okno przeglądu zadania w AnsibleForms z tym wyborem; głos to wciąż kliknięcie tam. Bez **Publiczny główny adres URL** wiadomości nie mają przycisków.

Wiadomości opublikowanej przez przychodzący webhook też nie da się zmienić: to, co stało się z zatwierdzeniem, przychodzi jako wiadomość uzupełniająca.

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu wiersza, publikuje wiadomość testową na kanale: zobacz [Testowanie kanału](testing.html).
