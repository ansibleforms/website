---
layout: default
title: Microsoft Teams
parent: Kanały powiadomień
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Karta na kanale Teams, przez webhook Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tworzenie webhooka

Teams publikuje przez webhook Workflows kanału:

1. W Teams, na kanale, otwórz **...** > **Workflows**.
2. Wybierz **Post to a channel when a webhook request is received**, nazwij go i potwierdź zespół i kanał.
3. Skopiuj URL, który workflow pokazuje po utworzeniu.

---

## Kanał

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień** z typem **Microsoft Teams**. Jego krok **Webhook** ma jedno pole:

| Pole | Znaczenie |
|---|---|
| Webhook | URL webhooka Workflows. |

Adres jest sekretem, który pozwala każdemu publikować na kanale: jest przechowywany zaszyfrowany i po zapisaniu nigdy więcej nie jest pokazywany.

W repozytorium lub w config seed kanał to `type: teams` z `webhook_url: ${TEAMS_WEBHOOK}`; zobacz [Jako kod](../notifications/as-code.html).

---

## Co publikuje

Adaptive Card z pogrubionym tytułem, tekstem i przyciskami:

| Co | Przyciski |
|---|---|
| [Powiadomienie o zadaniu](../notifications/jobs.html) | Jeden do zadania |
| [Prośba o zatwierdzenie](../notifications/approvals.html) | **Zatwierdź**, **Odrzuć** i **Otwórz zadanie** (od 7.12.0) |
| Rozstrzygnięty etap | Jedna krótka wiadomość uzupełniająca, "Job 42: approved by maria at 10:42", z przyciskiem do zadania (od 7.12.0) |

**Zatwierdź** i **Odrzuć** otwierają okno przeglądu zadania w AnsibleForms z tym wyborem; głos to wciąż kliknięcie tam. Bez **Publiczny główny adres URL** wiadomości nie mają przycisków.

Opublikowanej karty nie da się już zmienić: to, co stało się z zatwierdzeniem, przychodzi jako wiadomość uzupełniająca.

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu wiersza, publikuje wiadomość testową na kanale: zobacz [Testowanie kanału](testing.html).
