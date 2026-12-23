---
layout: default
title: "Edycja w projektancie"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Edycja w projektancie
{: .no_toc }

Narysuj workflow i wypróbuj go, niczego nie uruchamiając
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sekcja Przepływy pracy

**Projektant > Przepływy pracy** wyświetla pliki workflow w eksploratorze plików, z kartami YAML, Wizualny i Podgląd, takimi jak w każdej sekcji [projektanta](../designer/).

- **Nowy workflow** na pasku narzędzi tworzy plik workflow z pustym workflow na początek.
- **YAML** pokazuje plik w takiej postaci, w jakiej jest zapisany. Komentarze i kolejność kluczy są zachowywane także przez pozostałe karty.
- **Wizualny** rysuje każdy workflow z pliku jako graf, z nazwą i opisem pod nim. Plik z dwoma workflow pokazuje oba, jeden pod drugim, każdy z **Usuń workflow**.
- **Podgląd** to próbne uruchomienie workflow: zobacz [Wypróbowanie](#trying-it-out).

Problemy są wymienione nad grafem, każdy z linkiem otwierającym YAML w odpowiednim wierszu: połączenie do węzła, który nie istnieje, pętla, playbook, inwentarz, poświadczenie, runner lub repozytorium, których projektant nie zna.

---

## Graf

Graf czyta się od lewej do prawej, od **START** do ostatnich węzłów. Każdy węzeł pokazuje swój identyfikator, a pod nim to, co uruchamia; połączenia są pokolorowane według tego, co je uruchamia, jak mówi legenda wewnątrz grafu: przy sukcesie, przy błędzie, zawsze i, od wersji 7.12.0, przy warunku. Najechanie na połączenie warunkowe pokazuje jego warunek.

- **Kliknij START**, aby dodać pierwszy węzeł: węzeł bez rodzica, który uruchamia się, gdy tylko wystartuje workflow.
- **Kliknij węzeł**, aby go edytować.
- **Kliknij połączenie**, aby zmienić to, co je uruchamia, wraz z warunkiem połączenia warunkowego, lub je usunąć.

---

## Dodawanie węzła

Nowy węzeł dodaje się kreatorem. Kliknij START, aby dodać pierwszy, albo węzeł i, na jego karcie **Uruchamia potem**, przycisk pod **Połącz z nowym węzłem:**: **Przy sukcesie**, **Przy błędzie**, **Zawsze** lub **Przy warunku**.

1. **Co uruchamia**: identyfikator węzła, **Uruchamia** (jakiego rodzaju jest węzeł i, dla węzła playbooka, gdzie działa) oraz to, co uruchamia: playbook albo szablon lub zadanie, workflow, zatwierdzenie albo repozytorium. Zatwierdzenie ma **Limit czasu (sekundy)**, **Wymagane zatwierdzenia** i **Po upływie czasu**; pozostałe mają warunek (**Działa, gdy**) i **Wartości z** (zobacz [Własne klucze AnsibleForms](file.html#ansibleforms-own-keys) i [Gdzie działa węzeł](#where-a-node-runs)).
2. **Jak działa**, dla węzła, który uruchamia playbook, szablon lub zadanie: ustawienia uruchamiania (zobacz [plik workflow](file.html#run-settings)). Są to, dla węzła playbooka **Repozytorium**, z którego działa jego playbook (przy kilku repozytoriach playbooków; **Repozytorium tego workflow (name)** to to, w którym jest plik workflow), inwentarz, poświadczenia, limit, tagi, szczegółowość oraz tryb check i diff.
3. **Dokąd prowadzi**: węzeł, po którym działa, w jakim przypadku, wraz z warunkiem połączenia **Przy warunku**, oraz **Wszyscy rodzice muszą się zbiec**.

**Utwórz** dodaje węzeł do YAML.

---

## Gdzie działa węzeł

**Uruchamia** mówi, co węzeł uruchamia i gdzie, na jednej liście: **Playbook na runnerze AnsibleForms**, **Szablon na AWX**, **Szablon na Semaphore**, **Zadanie na Rundeck**, **Zadanie na Jenkins**, a potem **Workflow**, **Zatwierdzenie** i **Pull repozytorium**.

| Uruchamia | Pole pod nim | Runner |
|---|---|---|
| **Playbook na runnerze AnsibleForms** | **Playbook**: playbook z projektanta | **Domyślny runner** lub runner AnsibleForms wskazany z nazwy |
| **Szablon na AWX** (łącznie z AAP i Ascender) | **Szablon**: wpisana nazwa szablonu | runnery AWX, każdy ze swoim wariantem |
| **Szablon na Semaphore** | **Szablon**: wpisana nazwa szablonu | runnery Semaphore |
| **Zadanie na Rundeck** | **Zadanie**: wpisana nazwa zadania | runnery Rundeck |
| **Zadanie na Jenkins** | **Zadanie**: wpisana nazwa zadania | runnery Jenkins |

- **Playbook na runnerze AnsibleForms** jest zawsze dostępny; pozostałe tylko wtedy, gdy instancja ma [runner](../runners.html) danego typu.
- **Runner** wyświetla tylko runnery danego typu, z oznaczonym i wstępnie wybranym domyślnym (lub pierwszym według nazwy).
- Wybór innego miejsca czyści to, co węzeł uruchamia, więc trzeba to wybrać ponownie.
- Węzeł, którego runnera projektant nie zna, pokazuje **Szablon lub zadanie na** tym runnerze.

Plik workflow się nie zmienia: taki węzeł to węzeł `job_template` z `runner:` (zobacz [Własne klucze AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Edycja węzła

Kliknięcie węzła otwiera jego okno, z czterema kartami albo z trzema dla węzła, który nie uruchamia playbooka, szablonu ani zadania:

| Karta | Co zawiera |
|---|---|
| **Co uruchamia** | Identyfikator, **Uruchamia**, co uruchamia, runner playbooka, szablonu lub zadania, **Działa, gdy** i **Wartości z**; dla zatwierdzenia jego limit czasu i wymagane zatwierdzenia |
| **Jak działa** | Ustawienia uruchamiania, z **Repozytorium** węzła playbooka; poświadczenia wybiera się z listy, każde jest dodawane po wybraniu |
| **Uruchamia się po** | Połączenia prowadzące do węzła oraz **Wszyscy rodzice muszą się zbiec** |
| **Uruchamia potem** | Połączenia wychodzące z niego, z **Połącz z istniejącym węzłem:** i **Połącz z nowym węzłem:** |

**Pokaż w YAML** otwiera YAML na węźle, a **Usuń węzeł** usuwa go wraz z jego połączeniami. Każda zmiana jest od razu zapisywana w YAML; **Zapisz** zapisuje plik.

---

## Wypróbowanie

Karta **Podgląd** odtwarza workflow bez uruchamiania czegokolwiek, według zasad AWX. Każdy węzeł zaczyna jako sukces. Kliknij węzeł, aby zakończył się błędem, i kliknij ponownie, aby znów zakończył się sukcesem; graf pokazuje wtedy, które węzły by się uruchomiły, które by się nie uruchomiły i czy workflow zakończyłby się błędem. Połączenie warunkowe zaczyna jako niepasujące; kliknij je, aby przełączyć je na **pasuje** i z powrotem. **Resetuj** sprawia, że każdy węzeł znów kończy się sukcesem.
