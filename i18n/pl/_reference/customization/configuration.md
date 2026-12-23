---
layout: default
title: "Konfiguracja"
parent: "Zmienne środowiskowe"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Konfiguracja
{: .no_toc }

Config seed, miejsce przechowywania konfiguracji, git i ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Zmień je, aby zdecydować, skąd pochodzi konfiguracja: z config seed, bazy danych, gita lub szablonów ytt.

---

## Przykład

Zastosuj zamontowany config seed i sprawdzaj go co pięć minut. W `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Nieprawidłowy seed nie pozwala serwerowi się uruchomić. Format pliku opisuje [Config seed](../seed/).

---

## Gdzie przechowywane są role, kategorie i stałe

Role, kategorie i stałe są odczytywane każde z własnych plików, w tej kolejności:

1. Repozytorium z typem zastosowania **Role**, **Kategorie** lub **Stałe**: jego pliki podające `controller_roles:`, `controller_categories:` lub `controller_constants:`, a w przeciwnym razie dawny połączony plik w jego katalogu głównym (przestarzały).
2. W przeciwnym razie pliki jego lokalnego folderu podające ten klucz: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) lub [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. W przeciwnym razie to, co zostało w `config.yaml` (przestarzałe, zobacz niżej).

Zobacz [Konfiguracja w git](../repositories/config-as-code.html#roles-categories-and-constants), [Role](../repositories/roles.html), [Kategorie](../repositories/categories.html) i [Stałe](../repositories/constants.html).

### config.yaml jest przestarzały
{: .no_toc }

Od wersji 7.11.0 `config.yaml` jest przestarzały, a w 8.0 nie jest już odczytywany. Przy starcie, po punkcie przywracania, aplikacja przenosi jego `roles:`, `categories:` i `constants:` do `roles.yaml` z `ROLES_PATH`, `categories.yaml` z `CATEGORIES_PATH` i `constants.yaml` z `CONSTANTS_PATH`, razem z komentarzami. To samo robi z kopią przechowywaną w bazie danych przez [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Klucz jest przenoszony tylko wtedy, gdy żadne repozytorium go nie zawiera, a jego folder nie ma jeszcze pliku, który go podaje.

To, czego nie da się przenieść, zostaje w `config.yaml` i jest z niego odczytywane do wersji 8.0, co zaznacza dziennik serwera: szablon ytt albo plik, którego aplikacja nie może zapisać, np. zamontowany z ConfigMap. Przenieś takie klucze ręcznie do własnych plików albo do repozytorium dla nich.

`CONFIG_PATH` i `ENABLE_CONFIG_IN_DATABASE` zapisują przy starcie ostrzeżenie, dopóki są ustawione, tak samo jak każde wywołanie `PUT /api/v2/settings/importConfig` i `PUT /api/v2/settings/exportConfig`. **Ustawienia > System > Ogólne** nie ma już karty **Konfiguracja**: **Plik config seed** jest na karcie **Serwer**, od której strona się otwiera.

---

## Zmienne

Każda zmienna tej grupy, z typem, wartością domyślną i opisem:

{% include env_vars_table.html group="configuration" %}
