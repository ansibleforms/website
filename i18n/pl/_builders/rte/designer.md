---
layout: default
title: "W Projektancie"
parent: "Środowiska wykonawcze"
nav_order: 2
translated_from: 0ca880ea6918df0b1248499bd5d03b7ec7e66c7a
---

# Środowiska wykonawcze w Projektancie
{: .no_toc }

Zdefiniuj środowisko wykonawcze w Projektancie, trzymaj w git, zbuduj
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla autorów formularzy i administratorów: opisz obraz, którego potrzebują twoje playbooki, i zleć jego zbudowanie builderowi, od 7.9.0.

---

## Zbuduj je w Projektancie

Od 7.9.0 opisujesz środowisko wykonawcze w Projektancie; [builder](builder.html) buduje jego obraz, wypycha go i podpisuje.

1. Nadaj repozytorium zastosowanie **Środowiska wykonawcze** (**Ustawienia > Połączenia > Repozytoria**); przechowuje ono definicje.
2. Otwórz **Środowiska wykonawcze** Projektanta, kliknij **Nowe środowisko wykonawcze**, nadaj mu nazwę i wypełnij je na karcie **Wizualny** lub **YAML**.
3. **Zapisz**, potem **Push**, aby zatwierdzić je w repozytorium, i **Zbuduj**: budowanie jest zadaniem na stronie **Zadania**, z logiem na żywo.

Każde środowisko wykonawcze jest budowane z `ansibleforms-rte-base` w wydaniu aplikacji, więc środowisko z tagiem `app`, którego obraz zbudowano dla starszego wydania, jest wymieniane w powiadomieniu nad edytorem, z **Przebuduj**. **Zbuduj** wymaga buildera, który jest online, i zmienia kolor na pomarańczowy, gdy definicja zmieniła się od ostatniego udanego budowania.

Formularz uruchamia swoje zadania w środowisku wykonawczym z udanym buildem, wskazując je przez `executionEnvironment: rte-netapp`, na runnerze, który uruchamia każde zadanie w osobnym kontenerze (zobacz [Środowisko wykonawcze](../forms/ansible.html#its-execution-environment)). Znajduje obraz przez zadanie ostatniego udanego buildu, które od wersji 7.14.0 jest [zachowywane](../jobs/cleanup.html#job-retention), dopóki środowisko istnieje.

---

## Definicja

Każde środowisko wykonawcze to osobny folder w repozytorium, nazwany jak ono, który zawiera tylko jego definicję:

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

Jego `execution_environment.yaml` wymienia, co trafia do obrazu, pod `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Każdy klucz poza nazwą można pominąć, choć budowanie wymaga `registry`; pasek narzędzi karty **YAML** ustawia każdą część w oknie dialogowym.

Przed 7.10.0 klucz nazywał się `runner_rte:` i nadal jest odczytywany: Projektant zmienia jego nazwę, gdy zapisuje wpis pliku. Przed 7.11.0 plik nazywał się `rte.yaml` i również jest odczytywany.

| Klucz | Co to jest |
|---|---|
| `name` | Nazwa środowiska wykonawczego, jego folderu i obrazu: małe litery, cyfry, kropki, myślniki i podkreślenia |
| `arch` | `all`, jeden obraz dla amd64 i arm64 jak opublikowane, albo tylko `amd64` lub `arm64`; `all`, gdy pominięty. Architektura inna niż hosta buildera wymaga [QEMU na tym hoście](builder/architectures.html) |
| `python` | Python obrazu, od 3.11 do 3.15; 3.15, gdy pominięty |
| `ansible_core` | Wydanie ansible-core (`2.22`) lub wersja (`2.22.0`) działająca na tym pythonie; najnowsze pasujące, gdy pominięty |
| `ansible_collections` | Kolekcje, każda ze swoim `name` (namespace.name), opcjonalną `version` (najnowsza, gdy pominięta) i opcjonalnym `source`, czyli serwerem Galaxy, z którego pochodzi. To, czego każda kolekcja potrzebuje, jej `requirements.txt` i `bindep.txt` (lub jej `meta/execution-environment.yml`), jest instalowane razem z nią, jak robi to ansible-builder |
| `python_packages` | Pakiety pythona, jako wiersze pliku `requirements.txt`; wiersz zaczynający się od `-`, czyli opcja taka jak `-r` lub `--index-url`, jest odrzucany |
| `os_packages` | Pakiety Debiana 13 (trixie) |
| `registry` | `name`: rejestr z [Połączenia > Rejestry](../registries.html), który zawiera jego adres, sprawdzanie TLS i login; `path`: ścieżka obrazu w nim, jego nazwa, gdy pominięta; `tag`: `app`, wydanie aplikacji (`7.9.0`), aby ponowne budowanie podążało za każdą aktualizacją, albo własny tag |
| `sbom` | Wypycha razem z obrazem wykaz składników oprogramowania (SBOM); włączone, gdy pominięte, `false` go wyłącza |
| `sign` | `credential`: poświadczenie typu **Klucz podpisu**, którym builder podpisuje obraz za pomocą cosign 3; sprawdź go poleceniem `cosign verify --key <klucz publiczny>` z cosign 3 (cosign 2 nie czyta jego podpisów) |

Dockerfile, `ansible.cfg` i pliki wymagań są zapisywane od nowa przy każdym budowaniu, z definicji i wydania aplikacji, więc nigdy nie dezaktualizują się w repozytorium. Karta **Pliki** pokazuje je tak, jak otrzymuje je builder.

---

## Sekcja Środowiska wykonawcze

Sekcja ma eksplorator plików i edytor Projektanta, tak jak pozostałe. Eksplorator wyświetla każdą definicję, z **Nowe środowisko wykonawcze** w nagłówku. Karta **Wizualny** pokazuje **Obraz bazowy**, na którym jest budowane środowisko wykonawcze, karta **YAML** ma przyciski edytora tekstu, a **Weryfikuj** sprawdza otwarty YAML. **Importuj** na pasku narzędzi dodaje definicje z pliku YAML. Historia środowiska wykonawczego to historia git jego pliku, a każda wersja pokazuje swój wpis (zobacz [Projektant](../designer/)).

O tym, kto może je zmieniać i budować, decydują dwie [opcje ról](../repositories/role-options.html): `allowRteDesign`, domyślnie włączona, pozwala edytować definicje, a `allowRteBuild`, domyślnie tylko dla admina, pozwala je budować. Bez pierwszej sekcja jest tylko do odczytu.
