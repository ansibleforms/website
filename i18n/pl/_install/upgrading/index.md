---
layout: default
title: "Aktualizacja"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Aktualizacja
{: .no_toc }

Przenieś AnsibleForms na nowsze wydanie
{: .fs-6 .fw-300 }

---

Dla administratorów działającej instancji: przejdź na nowsze wydanie, tą samą metodą, którą zostało zainstalowane.

---

## W tej sekcji

Procedura aktualizacji zależy od sposobu instalacji AnsibleForms. Każda metoda jest opisana na osobnej stronie:

| Strona | Czego dotyczy |
|---|---|
| [Aktualizacja do v7](../upgrade-7.html) | Co zmienić, będąc jeszcze na 6.5, przed przejściem na 7 |
| [Instalatorem](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, dla instalacji wykonanej instalatorem lub takiej, którą może on przejąć: kopia zapasowa, informacje o wydaniu i wycofanie |
| [Docker](docker.html) | Pobierz nowy obraz i utwórz ponownie kontener z tymi samymi ustawieniami |
| [Docker Compose](docker-compose.html) | Pobierz nowy obraz i uruchom ponownie projekt docker-compose |
| [Ze źródeł](from-source.html) | Pobierz nowy kod, zbuduj go ponownie i uruchom ponownie aplikację |
| [Kubernetes](kubernetes.html) | Odśwież repozytorium chartów i uruchom `helm upgrade` ze swoimi wartościami |

{: .note }
> **Najpierw kopia zapasowa** Przed aktualizacją wykonaj kopię zapasową (**Ustawienia → Kopie zapasowe**). Schemat bazy danych jest aktualizowany przy pierwszym uruchomieniu nowego wydania, więc kopia zapasowa jest Twoim punktem powrotu, jeśli coś pójdzie nie tak. Od wersji 7.3.0 worker również sam wykonuje kopię przed aktualizacją ze starszego wydania, nazwaną od wydania, chyba że [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) ma wartość `0`.

Wydanie, które otrzymujesz, zależy od tagu obrazu, którego używasz: `latest` podąża za najnowszą wersją główną, a tag taki jak `7` pozostaje na tej wersji głównej. Wszystkie tagi są wymienione w [Tagi obrazów](../installation/#image-tags).

---

## Z 7.13 do 7.14

7.14.0 grupuje ustawienia według tego, do czego służą, a kilka z nich znika lub jest odczytywanych inaczej. Sprawdź to po aktualizacji, niezależnie od metody:

* **Przeniesione ustawienia**: ustawienia zadań mają własną stronę, **Ustawienia > System > Zadania**, a ustawienia logowania, tokenów, HTTPS, nagłówków i wyrażeń są w **Ustawienia > System > Bezpieczeństwo**. **SSH**, **Asystent czatu** i **MCP** przeszły z **Połączenia** do **System**. Ich wartości się nie zmieniają
* **Poziom dziennika na konsoli**: konsola stosuje [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Jeśli `LOG_CONSOLE_LEVEL` (`notice`, gdy nie jest ustawiony) różnił się od niego, `docker logs` i `kubectl logs` pokazują więcej lub mniej wierszy niż wcześniej
* **Filtr wyniku zadania**: jego wartością domyślną jest słowo `low`, a nie już tekst `[low]`. Wartość ustawiona samodzielnie zostaje (zobacz [Śledzenie zadania](../jobs/following.html#follow-a-job))
* **Wyszukiwanie w dzienniku serwera**: szuka wpisanego tekstu, a nie już wyrażenia regularnego

Cztery zmienne nie są już odczytywane. Usuń je ze środowiska: zmienna nadal ustawiona jest wymieniana w dzienniku przy starcie, a zmienna w `controller_general:` repozytorium jest pomijana i wymieniana w wyniku pull:

| Zmienna | Co obowiązuje teraz |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` jest też poziomem konsoli |
| `JOBS_LIST_SIZE` | Lista zadań pokazuje każde zadanie, na stronach |
| `LOG_VIEW_LINES` | Dziennik serwera pokazuje każdy wiersz, na stronach |
| `RTE_FILES_MAX_MB` | Foldery wysyłane do runnera nie mają limitu rozmiaru |

Stare adresy przeniesionych stron nie są znajdowane i nie przekierowują. Zmień zakładki i linki, które ich używają:

| Do wersji 7.13 | Od wersji 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security` albo `/settings/jobs` dla walidacji uruchomień, maskowanych extravars i pól użytkownika |
| `/settings/general/jobs` | `/settings/jobs` albo `/settings/general/folders` dla folderów |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` i `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Powrót do starszego wydania

Starsze wydanie uruchamia się na bazie danych zaktualizowanej przez nowsze i może wyglądać na sprawne, ale nie znajduje już wszystkiego, co aktualizacja przeniosła. To, co trzeba przywrócić, zależy od wydania, do którego wracasz:

| Powrót do | Co przywrócić | Dlaczego |
|---|---|---|
| 7.11.0 lub nowszej | Nic | Te wydania czytają tę samą bazę danych i te same pliki |
| od 7.8.0 do 7.10.x | `config.yaml` z kopii zapasowej lub całą kopię zapasową | Role przeszły z `config.yaml` do własnego folderu w 7.11.0, a kategorie i stałe w 7.9.0. Bez nich nie ma formularzy i żadne zadanie się nie uruchamia |
| 7.7.x lub starszej | Całą kopię zapasową | 7.8.0 zmieniło też sposób, w jaki harmonogram jednorazowy przechowuje swój termin, a 7.6.0 zmieniło nazwę kolumny ustawień |
| 6.5 | Całą kopię zapasową | Połączenia AWX, ustawienia poczty i definicje źródeł danych zostały przeniesione lub usunięte, a 6.5 pokazuje stronę schematu zamiast formularzy |

Użyj kopii zapasowej wykonanej **przed** aktualizacją: własnej lub tej, którą AnsibleForms wykonuje samo przed aktualizacją bazy danych, od wersji 7.3.0, z opisem *Before the upgrade to* i nową wersją. Od wersji 7.15.0 retencja z czasem usuwa tę drugą, więc pobierz ją, jeśli może być potrzebna później. Kopia wykonana w nowym wydaniu zawiera pusty `config.yaml`. Wszystko, co zapisano po wykonaniu kopii zapasowej, także zadania, przepada przy przywróceniu całości.

Trzy rzeczy dotyczą każdej metody:

* **Najpierw opróżnij bazę danych**, a potem wczytaj kopię zapasową: w przeciwnym razie tabele, które ma tylko nowsze wydanie, pozostałyby i zakłóciłyby następną aktualizację
* **Usuń folder `roles`**, gdy `config.yaml` jest już na miejscu, jeśli schodzisz poniżej 7.11.0, a poniżej 7.9.0 także `categories` i `constants`, nigdy w 7.9 ani 7.10, które ich używają: starsze wydanie pomija to, co usuwasz, ale następna aktualizacja użyłaby ich zamiast twojego `config.yaml`
* **Pozostaw MySQL na 9.7**, jeśli aktualizacja go tam przeniosła: MySQL 8.4 odmawia uruchomienia na plikach z 9.7, a starsze wydania AnsibleForms działają na 9.7

Kroki każdej metody są w sekcji **Wycofanie aktualizacji** na jej stronie: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Ze źródeł](from-source.html#roll-back) i [Kubernetes](kubernetes.html#roll-back). [Instalator](../installation/installer.html#load-a-backup-by-hand) proponuje własne wycofanie, gdy nowa wersja nie odpowiada; przywraca ono bazę danych, a od instalatora 7.14.0 także `config.yaml` wersji starszej niż 7.11.0. Zewnętrzną bazę danych na Kubernetes przywracasz samodzielnie.
