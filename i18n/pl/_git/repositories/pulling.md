---
layout: default
title: "Pobieranie zmian"
parent: "Repozytoria git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Pobieranie zmian
{: .no_toc }

Pull zaplanowany, ręczny i przez API oraz zmiany lokalne
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pobieranie zmian

Pull repozytorium jest wykonywany według jego harmonogramu, przy starcie, ze strony lub przez API; nie ma punktu końcowego webhooka. Od wersji 7.9.0 wyłączone repozytorium nie jest pobierane przez żaden z nich (zobacz [Wyłączanie repozytorium](adding.html#turning-a-repository-off)).

| Wyzwalacz | Jak |
|---|---|
| Harmonogram | **Włącz zaplanowany pull** i **Harmonogram pull**, na przykład `0 * * * *` co godzinę |
| Start | **Pull przy starcie aplikacji** klonuje repozytorium lub wykonuje jego pull, gdy jest już sklonowane |
| Strona ustawień | **Pull** w menu wiersza lub **Pull wszystkich** nad listą (obok, od wersji 7.7.0, **Push wszystkich** wykonuje push każdego repozytorium ze zmianami, które nie zostały jeszcze wypchnięte) |
| Projektant | **Wczytaj (repozytorium)**, przycisk Wczytaj ponownie w Formularzach, Kategoriach i Stałych, który wykonuje pull repozytoriów formularzy i przeładowuje projektant; przejęcie blokady projektanta również najpierw wykonuje pull każdego repozytorium formularzy |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` lub `showConnectionsSettings`) lub `POST /api/v2/forms-repos/pull/<name>` (zobacz niżej) |

Od wersji 7.11.0 repozytorium, którego ostatni pull się nie powiódł, liczy się w [dzwonku](../notifications/in-the-app.html#the-bell) w nagłówku, aż pull się powiedzie.

### Pull z potoku lub webhooka

AnsibleForms nie ma dedykowanego odbiornika webhooków, ale zadanie CI lub webhook serwera git może wywołać punkt końcowy pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Utwórz token zgodnie z opisem w [Tokeny API](../profile/api-token.html), dla użytkownika, którego rola ma `showSettings` lub `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` wymaga zamiast tego `showDesigner` i `allowFormDesign`, przy włączonym projektancie ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` zwraca `head`, `pull_status` i `pull_output`, więc pipeline może sprawdzić, na którym commicie działa instancja po pull.

### Zmiany lokalne

Pull nigdy nie nadpisuje pracy, której jeszcze nie wypchnięto: każdy pull najpierw sprawdza w drzewie roboczym, czy są niezatwierdzone zmiany i niewypchnięte commity.

| Pull | Przy niewypchniętych zmianach |
|---|---|
| Według harmonogramu | Pomijany, także wtedy, gdy ktoś trzyma blokadę projektanta |
| **Pull wszystkich** | Pomijane, a komunikat wymienia repozytorium; pull pozostałych jest wykonywany |
| **Pull** lub API | Odrzucany (`409` w API), z poniższym komunikatem |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Wypchnij zmiany lub odrzuć je przez **Resetuj** w menu wiersza, co usuwa kopię roboczą i klonuje ją ponownie.
