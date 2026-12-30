---
layout: default
title: "Docker Compose"
parent: "Aktualizacja"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Aktualizacja instalacji wykonanej projektem docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Projekt docker-compose uruchamia trzy kontenery: MySQL (`mysqldb`), AnsibleForms (`app`) i [runner](../rte/runner/), który uruchamia playbooki (`rte`), każde zadanie we własnym kontenerze. AnsibleForms, runner i obraz zadań (`RTE_IMAGE`) używają tagu obrazu `7`, który zawsze wskazuje najnowsze wydanie 7.x. Aktualizacja ponownie pobiera obrazy i tworzy od nowa kontenery, których obraz się zmienił. Wszystko, co musi przetrwać, jest przechowywane w folderze `data` i zostaje zachowane.

---

## Przed aktualizacją

Przygotuj aktualizację tak, aby można było wrócić, jeśli coś pójdzie nie tak:

* **Wykonaj kopię zapasową** w **Ustawienia → Kopie zapasowe**. Nowe wydanie aktualizuje schemat bazy danych przy pierwszym uruchomieniu.
* **Zachowaj kopię `docker-compose.yml`, `.env` i `data/seed.yaml`** poza folderem projektu: potrzebuje ich [wycofanie aktualizacji](#roll-back).
* **Przeczytaj [dziennik zmian](../changelog)** dla wydań między twoją wersją a nową.
* **Przechodzisz na nową wersję główną?** Najpierw postępuj zgodnie z [Aktualizacja do v7](../upgrade-7.html).
* **Przechodzisz z 6.5?** Projekt dostaje runner, nowe ustawienia i innego użytkownika dla swoich plików: najpierw zobacz [Z 6.5 do 7](#from-65-to-7).
* **Przechodzisz z wersji 7.6 lub starszej, także 6.5?** MySQL projektu przechodzi z 8.4 na 9.7: zanim weźmiesz nowy `docker-compose.yml`, zobacz [Z 7.6 do 7.7](#from-76-to-77).
* **Przechodzisz z 7.2?** Zaktualizuj razem `docker-compose.yml` i `data/seed.yaml`: najpierw zobacz [Z 7.2 do 7.3](#from-72-to-73).
* **Przechodzisz z wersji 7.8 lub starszej?** Runner uruchamia każde zadanie we własnym kontenerze: zobacz [Z 7.8 do 7.9](#from-78-to-79).
* **Przechodzisz z wersji 7.9, 7.10 lub 7.11?** Weź nowy `docker-compose.yml`: od wersji 7.12.0 zadania mogą zapisywać w `data/ansible/roles` i `data/ansible/collections`, czego potrzebuje przykładowy playbook instalujący z Galaxy.

---

## Z 6.5 do 7

Projekt 6.x, na gałęzi `release/6.x`, nie ma runnera, działa jako root i łączy się z MySQL jako root. Wykonaj te kroki jednorazowo, w folderze projektu, przed uruchomieniem 7:

1. Wykonaj kroki od 1 do 3 z [Z 7.6 do 7.7](#from-76-to-77), póki MySQL działa jeszcze w wersji 8.4
2. Weź `docker-compose.yml` i `data/seed.yaml` z gałęzi `main` repozytorium, zachowując swój `.env` i folder `data`. Seed deklaruje runner; bez niego aplikacja nie uruchomi się
3. W `.env` zmień `HOME_DIR=/root` na `HOME_DIR=/home/node`. Kontenery montują tam `data/ssh` i `data/git`; ze starą wartością AnsibleForms tworzy nowy klucz SSH, a twoje serwery i repozytoria go odrzucają
4. Dodaj do `.env` ustawienia, których potrzebuje 7: hasło roota MySQL (to, które zawiera `MYSQLDB_PASSWORD`, gdy `MYSQLDB_USER` to `root`), token o długości co najmniej 16 znaków i silnik runnera:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. Obrazy 7 działają jako uid 1000 zamiast roota. Utwórz foldery, które dodaje 7, a potem przekaż temu użytkownikowi cały folder `data` z wyjątkiem plików MySQL:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Następnie pobierz obrazy i uruchom, jak niżej. Pierwsze uruchomienie przenosi połączenia AWX do **Połączenia → Runnery**, ustawienia poczty do kanału pocztowego, a role, kategorie i stałe z `config.yaml` do ich własnych folderów. Administrator, który nadal ma domyślne hasło, wybiera nowe przy następnym logowaniu.

---

## Z 7.2 do 7.3

Do wersji 7.2.0 usługa `rte`, wtedy runner Node, dostawała ustawienia bazy danych, a jej runner, zadeklarowany w `data/seed.yaml`, działał w trybie bazy danych, przestarzałym w 7.3.0 i do usunięcia w 8.0.0. Od wersji 7.3.0 aplikacja łączy się z runnerem pod `http://rte:8000` i utrzymuje otwarty jeden WebSocket (`RTE_MODE=inbound`, zobacz [Tryby](../rte/modes.html)), a runner nie przechowuje ustawień bazy danych. Weź oba pliki z gałęzi `main` repozytorium, zachowując swój `.env`:

| Plik | Co się zmienia |
|---|---|
| `docker-compose.yml` | Usługa `rte` nie odczytuje już `.env`: dostaje `RTE_MODE=inbound`, `RTE_TOKEN` i `RTE_FILES=local`, a nie dostaje `DB_*` |
| `data/seed.yaml` | Poświadczenie AnsibleForms `rte`, z `url: http://rte:8000` i `password: ${RTE_TOKEN}`, oraz runner `rte` z `rte_mode: inbound` i `credential: rte` |

Zmień oba. Przy samym nowym pliku compose seed pozostawia runner `rte` w trybie bazy danych: aplikacja wywołuje runner jak runner z 7.2, na co nowy runner nie odpowiada, i żaden playbook się nie uruchamia. Seed zmieniony samodzielnie wymaga tego samego poświadczenia i `rte_mode`.

Runner utworzony przez seed pozostaje zarządzany, tylko do odczytu w **Połączenia → Runnery**, nawet po usunięciu `CONFIG_SEED_PATH`: tylko zastosowany seed zwalnia runner, którego już nie deklaruje. Dlatego zachowaj seed i ustaw w nim `rte_mode`, zamiast usuwać `CONFIG_SEED_PATH`, aby zmienić runner ręcznie.

[Instalator](../installation/installer.html#upgrade) robi to sam: jego aktualizacja zastępuje `docker-compose.yml`, a także `data/seed.yaml`, gdy jest to niezmieniony plik dostarczony z repozytorium. Plik zmieniony ręcznie zostaje zachowany, a nowy jest zapisywany obok niego.

---

## Z 7.6 do 7.7

Od wersji 7.7.0 `docker-compose.yml` projektu uruchamia MySQL 9.7, wydanie LTS następujące po 8.4. MySQL aktualizuje swoje pliki w miejscu przy pierwszym starcie, gdy wykonasz te kroki, póki jeszcze działa 8.4:

1. Zrób kopię zapasową bazy danych, jak przed każdą aktualizacją
2. Wyświetl użytkowników, którzy nadal logują się przez `mysql_native_password`, którego MySQL 9 już nie ma, i przenieś każdego z nich na `caching_sha2_password` z jego własnym hasłem:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Usuń wiersz `mysql_native_password=ON` z `data/mysql/my.cnf`: MySQL 9 odmawia z nim uruchomienia
4. Weź nowy `docker-compose.yml`, a potem pobierz obrazy i uruchom, jak niżej

[Instalator](../installation/installer.html#upgrade) wykonuje te kroki sam, dla roota i użytkownika aplikacji.

---

## Z 7.8 do 7.9

Od 7.9.0 usługa `rte` to [runner AnsibleForms](../rte/runner/), zamiast runnera Node: uruchamia każde zadanie we własnym kontenerze, z `RTE_IMAGE`, przez gniazdo silnika. Weź `docker-compose.yml` z gałęzi `main` repozytorium, zachowując swój plik `.env`:

* Dodaj `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` i `RTE_USER` do swojego `.env`, tak jak ma je `.env` repozytorium
* Ustaw `ENGINE_SOCKET_GID` na grupę gniazda silnika na swoim hoście, a nie na `0` z repozytorium. Z niewłaściwą grupą każde zadanie kończy się błędem `permission denied` na `/run/engine.sock`. Runner w wersji 7.14.0 lub nowszej jest wtedy pokazywany jako niesprawny, a jego dziennik podaje grupę, którą trzeba ustawić; starszy wygląda na sprawny:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Utwórz foldery montowane przez zadania, zanim uruchomi się pierwsze zadanie. Brakujący folder Docker tworzy jako root, a wtedy przesyłanie plików, pliki zmiennych i `pip install` kończą się błędem `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Zadanie widzi swoje playbooki i te z `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` i `uploads`
* Inne pliki z `data`, które czyta playbook, trafiają do jego repozytorium lub do [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

[Instalator](../installation/installer.html#upgrade) sam zapisuje nowy plik compose i dodaje te ustawienia do `.env`. Zadania czytają `vars` i `uploads`, ale nie mogą ich zmieniać, a plik z `data`, który twoje playbooki czytają poza tymi folderami, nadal wymaga swojego repozytorium lub `RTE_JOB_MOUNTS`.

---

## 1. Pobierz nowe obrazy

Pobierz najnowsze obrazy dla tagów z `docker-compose.yml`:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. Utwórz ponownie kontenery

Uruchom projekt ponownie; kontenery, których obraz się zmienił, zostaną utworzone od nowa:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

MySQL aktualizuje swoje pliki, gdy zmienia się jego wersja, co na wolnym dysku może potrwać kilka minut. Gdy polecenie kończy się w tym czasie komunikatem `container af_db is unhealthy`, śledź `sudo docker compose logs -f mysqldb`, aż pojawi się `ready for connections`, a potem uruchom je ponownie.

---

## 3. Sprawdź aktualizację

Śledź dziennik AnsibleForms podczas uruchamiania. Pierwsze uruchomienie nowego wydania aktualizuje schemat bazy danych, a aplikacja łączy się z runnerem, gdy tylko zacznie działać:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

W AnsibleForms **Pomoc → O programie** pokazuje działającą wersję, a **Obserwowalność → Przegląd → Stan** pokazuje kondycję bazy danych, schematu i innych systemów, od których zależy AnsibleForms.

---

## Wycofanie aktualizacji

Powrót do **7.11.0 lub nowszej** wymaga tylko starych tagów: przypnij wersję używaną poprzednio, którą pokazywało **Pomoc → O programie**, dla obrazu AnsibleForms, obrazu runnera i `RTE_IMAGE` w `docker-compose.yml`, zamiast `7`, i uruchom ponownie krok 2. Ustaw z powrotem tagi na `7`, aby znów otrzymywać aktualizacje.

**Starsze wydanie** wymaga też przywrócenia jego plików i kopii zapasowej (zobacz [Powrót do starszego wydania](index.html#going-back-to-an-older-release)):

1. Znajdź kopię zapasową wykonaną przed aktualizacją. Ta, którą AnsibleForms wykonało samo, ma opis *Before the upgrade to* i nową wersję:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Zatrzymaj aplikację i runner, a MySQL pozostaw uruchomiony:

   ```bash
   sudo docker compose stop app rte
   ```

3. Opróżnij bazę danych i wczytaj kopię zapasową, gdzie `<folder>` to folder kopii zapasowej:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Przywróć jej konfigurację i formularze oraz usuń folder `roles` dodany przez 7.11.0 (poniżej 7.9.0 także `categories` i `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Przywróć zachowane pliki `docker-compose.yml`, `.env` i `data/seed.yaml` (repozytorium oznacza je też tagiem `v<version>`, od wersji 7.3.0) i przypnij starą wersję zamiast tagu wersji głównej. Jeśli aktualizacja przeniosła MySQL na 9.7, zmień w starym pliku obraz MySQL na `mysql:9.7`: 8.4 nie uruchamia się na zaktualizowanych plikach
6. Uruchom projekt. `--remove-orphans` usuwa kontener runnera, gdy stary plik go nie ma, jak w 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

Przy powrocie do wersji od 7.8.0 do 7.10.x możesz zachować to, co zapisano po aktualizacji: pomiń krok 3. Role, kategorie i stałe są wtedy tymi z kopii zapasowej. Obraz runnera nie ma wydań starszych niż 7.8.0: starszy `docker-compose.yml` uruchamia usługę `rte` z `ansibleforms-rte-full`.

**WIDEO**: [Jak zaktualizować AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
