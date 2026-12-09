---
layout: default
title: Konfiguracja
parent: Zmienne środowiskowe
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Konfiguracja
{: .no_toc }

Config seed, miejsce przechowywania zawartości projektanta, git i ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Zmień je, aby zadeklarować konfigurację w config seed oraz użyć gita lub szablonów ytt.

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

## Gdzie przechowywana jest zawartość projektanta

Od wersji 7.11.0 zawartość projektanta jest przechowywana w bazie danych: formularze, role, kategorie, stałe, workflowy, pliki zmiennych, inwentarze i środowiska wykonawcze. Playbooki pozostają plikami, w [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) lub w kopii roboczej repozytorium.

| Zawartość | Skąd pochodzi |
|---|---|
| Pliki repozytorium | Jego kopia robocza, odczytywana do bazy danych po każdym clone, pull i push. Zapis w projektancie zapisuje plik także w kopii roboczej, więc **Push** go zatwierdza |
| Pliki lokalne | Tylko baza danych. Każdy zachowuje swoje ostatnie dziesięć wersji, a **Przywróć** projektanta odtwarza je z kopii zapasowej |

Lokalne inwentarze i pliki zmiennych są przy każdej zmianie zapisywane także w [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) i [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH), dla runnera współdzielącego pliki aplikacji i playbooka, który odczytuje któryś po jego ścieżce.

### Aktualizacja do 7.11.0
{: .no_toc }

Pierwsze uruchomienie 7.11.0 jednorazowo importuje dawną zawartość, po kopii zapasowej z aktualizacji:

1. Konfiguracja bazowa, jej kopia w bazie danych, gdy tam była przechowywana, w przeciwnym razie `config.yaml` repozytorium formularzy, w przeciwnym razie plik z `CONFIG_PATH`: jej role, kategorie i stałe stają się lokalnymi plikami `roles.yaml`, `categories.yaml` i `constants.yaml`, chyba że repozytorium już podaje dany klucz.
2. Foldery lokalne: `FORMS_FOLDER_PATH` (gdy żadne repozytorium nie służy do formularzy), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` i `CONSTANTS_PATH`.
3. Formularze czekające w `FORMS_STAGING_PATH`, przeniesione do pierwszego repozytorium formularzy.

Nic na dysku nie jest usuwane, a import nie uruchamia się ponownie. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` i `OLD_BACKUP_DAYS` są przestarzałe: serwer zapisuje ostrzeżenie przy starcie, dopóki któraś jest ustawiona, a w 8.0 znikają. Ustawienia > Ogólne nie mają już karty **Konfiguracja**; **Config seed file** jest na karcie **Serwer**.

`GET /api/v2/settings/config` nadal zwraca role jako `config_yaml`, dla Ustawienia > Role; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` i `GET /api/v2/config/mode` odpowiadają `410 Gone`.

---

## Zmienne

Każda zmienna tej grupy, z typem, wartością domyślną i opisem:

{% include env_vars_table.html group="configuration" %}
