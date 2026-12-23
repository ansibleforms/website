---
layout: default
title: "Projektant i push"
parent: "Repozytoria git"
nav_order: 4
translated_from: 28b6311b981eaca9e46e8e4fc93ada3bb2d7a08a
---

# Projektant i push
{: .no_toc }

Edycja formularzy w projektancie i wypychanie ich do repozytorium
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Edycja i push z projektanta

Przy repozytorium używanym do formularzy projektant edytuje pliki w jego kopii roboczej i wypycha je z powrotem do repozytorium zdalnego.

| Przycisk | Co robi |
|---|---|
| **Zapisz (lokalnie)** | Zapisuje formularze, kategorie i stałe w kopiach roboczych, bez commitowania |
| **Zapisz (repozytorium)** | Commituje i wypycha zapisane zmiany; aktywny, gdy są niewypchnięte zmiany |
| **Wczytaj (repozytorium)** | Wykonuje pull repozytoriów formularzy i przeładowuje projektant, po potwierdzeniu, jeśli są niezapisane zmiany |

Formularze pozostają w swoim repozytorium; nowe czekają, już gotowe do użycia, w [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), aż wykonasz push. Formularz zapisany w podfolderze zachowuje swoją ścieżkę względną: `team/deploy.yaml` jest wypychany do `team/deploy.yaml` w folderze formularzy repozytorium. Nowy formularz, którego ścieżka już tam istnieje, nie jest nadpisywany; pozostaje w folderze przejściowym, więc zmień jego nazwę. Przy kilku repozytoriach formularzy **Zapisz (repozytorium)** i **Wczytaj (repozytorium)** pytają, którego użyć, domyślnie tego z dawnym połączonym plikiem konfiguracji, a w przeciwnym razie pierwszego; od wersji 7.9.0 push pyta w oknie [Wypychania treści lokalnej](#pushing-local-content), z **Push wszystkich** obok **Push**.

Push przechodzi przez te kroki, zarówno z projektanta, jak i przez **Push** na stronie Repozytoria:

1. Dodaje do commita wszystkie zmiany albo tylko te z [folderu](adding.html#one-folder-as-the-root) repozytorium, gdy odczytuje ono jeden folder.
2. Commituje je jako `AnsibleForms`, z komunikatem mówiącym, co wypchnięto i kto to zrobił.
3. Wykonuje fetch, rebase na zdalne repozytorium i push, ponawiając do pięciu razy.
4. Ustawienia i połączenia, które rebase przyniósł ze zdalnego repozytorium, są wczytywane do aplikacji, jak po pull.

| Wypchnięto z | Komunikat commita |
|---|---|
| Formularze albo własny **Push** repozytorium **Formularze** | `Forms sync by <user>` |
| Inna sekcja projektanta | `Playbooks sync by <user>` i tak samo z `Vars files`, `Inventories`, `Workflows` lub `Execution environments` |
| Repozytorium, które zawiera tylko ustawienia i połączenia | Typy, które zawiera, na przykład `Credentials, runners sync by <user>` |

Przy konflikcie rebase jest przerywany, a pliki w konflikcie są wymieniane; popraw je w zdalnym repozytorium albo użyj **Resetuj** na stronie Repozytoria.

Gdy jedyne repozytorium formularzy zostanie sklonowane jako puste, AnsibleForms kopiuje konfigurację bazową i formularze do jego kopii roboczej, więc push (**Zapisz (repozytorium)** lub **Push** na stronie Repozytoria) je publikuje. Więcej o projektancie w [Projektant i git](../gui/designer-and-git.html).

---

## Wypychanie treści lokalnej

Od wersji 7.9.0 treść, której nie ma jeszcze w żadnym repozytorium, też ma **Push**, który pyta, dokąd ma trafić, w tym samym oknie w każdej sekcji. Treść lokalna to formularz w trybie lokalnym (bez repozytorium formularzy), kategorie lub stałe, których nie zawiera żadne repozytorium, playbook, plik zmiennych lub plik workflow z folderów lokalnych oraz [inwentarz lokalny](../designer/#local-inventories). Po zapisie jej **Push**, zatytułowany **Wypchnij do repozytorium**, robi się pomarańczowy. Otwiera jedno okno: repozytoria sekcji na liście rozwijanej, a pod nią w osobnym wierszu **Nowe repozytorium**, które otwiera okno **Nowe** repozytoriów z zaznaczonym zastosowaniem sekcji i wybiera nowe po jego sklonowaniu. **Wypchnij** przenosi wtedy treść do wybranego repozytorium i ją wypycha:

| Sekcja | Co robi Push |
|---|---|
| **Formularze** | Nowe repozytorium formularzy przejmuje lokalne formularze przy pierwszym klonowaniu; potem repozytorium formularzy jest commitowane i wypychane |
| **Kategorie**, **Stałe** | Ich pliki lokalne przechodzą do repozytorium, w tych samych plikach, a potem jest wypychane |
| **Playbooki**, **Pliki zmiennych** | Każdy plik lokalny przechodzi pod tę samą ścieżkę w repozytorium, a potem jest ono wypychane |
| **Przepływy pracy** | Otwarty plik przechodzi pod tę samą ścieżkę w repozytorium, a potem jest ono wypychane |
| **Inwentarze** | Tylko nowe repozytorium: każde repozytorium inwentarzy to jeden inwentarz. Nosi nazwę inwentarza, który przechodzi do niego po sklonowaniu, i jest od razu wypychane |

Plik zachowuje swoją ścieżkę w repozytorium. Gdy repozytorium ma już plik pod przenoszoną ścieżką, przeniesienie jest odrzucane i nic się nie przenosi.

**Nowe repozytorium** wymaga dostępu do **Ustawienia > Połączenia > Repozytoria**; bez niego lista oferuje istniejące repozytoria, a gdy nie ma żadnego, okno pisze `No repository yet: an admin adds one in Settings > Repositories.` Treść już w repozytorium zachowuje swój **Push** jednym kliknięciem, który o nic nie pyta.
