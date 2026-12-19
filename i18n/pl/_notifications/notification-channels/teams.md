---
layout: default
title: Microsoft Teams
parent: Kanały powiadomień
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Karta na kanale Teams, przez webhook Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służy

Kanał Microsoft Teams publikuje karty na jednym kanale zespołu, na przykład na kanale Ogólny zespołu operacyjnego: nieudany nocny przebieg łatek albo prośbę o zatwierdzenie z przyciskami. AnsibleForms publikuje przez webhook Workflows, tajny adres, który Teams daje ci dla tego kanału, więc Teams nigdy nie musi łączyć się z AnsibleForms.

---

## Tworzenie webhooka w Teams

Webhook to przepływ pracy kanału:

1. W Teams, na kanale, otwórz **...** i wybierz **Workflows**.
2. Wybierz **Post to a channel when a webhook request is received**, nadaj mu nazwę i potwierdź zespół oraz kanał.
3. Skopiuj URL, który przepływ pokazuje po utworzeniu.

Każdy kanał Teams potrzebuje własnego przepływu: dla dwóch kanałów dodaj dwa przepływy i dwa kanały w AnsibleForms.

---

## Dodawanie

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień**, nadaj mu nazwę, na przykład `ops-teams`, i wybierz typ **Microsoft Teams**. Krok **Webhook** pyta o jedno, pole **Webhook**: wklej skopiowany URL.

Każdy, kto zna ten adres, może publikować na twoim kanale, więc AnsibleForms traktuje go jako sekret: jest przechowywany zaszyfrowany i po zapisaniu nigdy więcej nie jest pokazywany. Aby go zmienić, wklej nowy.

---

## Co publikuje

Każda wiadomość to Adaptive Card z pogrubionym tytułem, tekstem i przyciskami pod nim:

- [Powiadomienie o zadaniu](../notifications/jobs.html) ma jeden przycisk, do zadania.
- [Prośba o zatwierdzenie](../notifications/approvals.html) ma, od 7.12.0, **Zatwierdź**, **Odrzuć** i **Otwórz zadanie**. Zatwierdź i Odrzuć otwierają przegląd zadania w AnsibleForms z gotowym wyborem; zatwierdzający wciąż potwierdza go tam, po zalogowaniu, jeśli trzeba. Teams nie przyjmie głosu w samej karcie bez bota, którego Microsoft wywołuje pod publicznym adresem, a tego AnsibleForms nie potrzebuje.
- Gdy etap zatwierdzenia zostanie rozstrzygnięty, przychodzi krótka karta uzupełniająca, na przykład "Job 42: approved by maria at 10:42", z przyciskiem do zadania (od 7.12.0). Opublikowanej karty nie da się zmienić, więc z karty uzupełniającej kanał dowiaduje się o wyniku.

Bez **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**) karty nie mają przycisków, bo nie ma adresu, do którego mogłyby prowadzić.

---

## Jako kod

W repozytorium lub w config seed webhook pochodzi ze zmiennej środowiskowej, więc nigdy nie trafia do git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Zobacz [Jako kod](../notifications/as-code.html).

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu jego wiersza, publikuje kartę testową na kanale Teams. Test używa kanału w zapisanej postaci, więc najpierw zapisz zmiany, i działa też dla wyłączonego kanału. Gdy się nie powiedzie, okno podaje powód.
