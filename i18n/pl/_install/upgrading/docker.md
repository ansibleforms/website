---
layout: default
title: "Docker"
parent: "Aktualizacja"
nav_order: 3
translated_from: 7f0a0de4961a6428e3351b49ead98a20b037a8d7
---

# Docker
{: .no_toc }

Aktualizacja samodzielnego kontenera, bez docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Instalację samodzielną aktualizuje się, wymieniając jej kontenery: pobierz nowe obrazy, usuń stare kontenery i uruchom nowe tymi samymi poleceniami `run`. Od wersji 7 są dwa, zawsze w tym samym wydaniu: AnsibleForms i [runner](../rte/runner/docker.html), który uruchamia playbooki, każde zadanie we własnym kontenerze. Twoje pliki są przechowywane w zamontowanym folderze `/app/dist/persistent`, a dane w MySQL, więc jedno i drugie zostaje zachowane.

---

## Przed aktualizacją

Przygotuj aktualizację tak, aby można było wrócić, jeśli coś pójdzie nie tak:

* **Wykonaj kopię zapasową** w **Ustawienia → Kopie zapasowe**. Nowe wydanie aktualizuje schemat bazy danych przy pierwszym uruchomieniu.
* **Przeczytaj [dziennik zmian](../changelog)** dla wydań między twoją wersją a nową.
* **Przechodzisz na nową wersję główną?** Najpierw postępuj zgodnie z [Aktualizacja do v7](../upgrade-7.html).
* **Przechodzisz z 6.5?** Obrazy 7 działają jako uid 1000 zamiast roota: jednorazowo przekaż temu użytkownikowi montowane foldery, na przykład `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh`.
* **Przechodzisz z 7.2?** Runner dostaje własny plik, a aplikacja łączy się z nim: najpierw zobacz [Z 7.2 do 7.3](#from-72-to-73).
* **Używasz runnera Node?** Kontener `rte` z `ansibleforms-rte-full` przechodzi na runner AnsibleForms w [kroku 2](#2-replace-the-containers).

---

## Z 7.2 do 7.3

Do wersji 7.2.0 runner Node odczytywał plik środowiska aplikacji, z ustawieniami bazy danych, i dodawał się jako runner na podstawie `RTE_URL`. To jest tryb bazy danych, przestarzały w 7.3.0 i do usunięcia w 8.0.0. Od wersji 7.3.0 aplikacja łączy się z runnerem i utrzymuje otwarty jeden WebSocket (`RTE_MODE=inbound`, zobacz [Tryby](../rte/modes.html)), a runner nie przechowuje ustawień bazy danych. Jednorazowo, przed krokiem 2:

1. Utwórz `/srv/apps/ansibleforms/rte.env` tak jak przy [instalacji](../installation/docker.html#prepare-the-folders), z `RTE_MODE=inbound`, tym samym `RTE_TOKEN`, `RTE_FILES=local`, `PORT=8000`, `HTTPS=0`, `RTE_IMAGE` i `RTE_JOB_MOUNTS`. Bez `DB_*`, bez `ENCRYPTION_SECRET`, bez `RTE_URL`
2. Zadeklaruj runner w tym trybie. Albo dodaj [config seed](../seed/) z instalacji, `persistent/seed.yaml` z poświadczeniem AnsibleForms (`url: http://rte:8000`, `password: ${RTE_TOKEN}`) i runnerem `rte` (`rte_mode: inbound`), oraz dodaj `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` do pliku środowiska aplikacji. Albo, bez seeda, dodaj `CONTROLLER_URL` (adres aplikacji) i `RTE_URL=http://rte:8000` do `rte.env` na pierwsze uruchomienie runnera i ustaw `RTE_NAME` na nazwę, którą ma w **Połączenia → Runnery**: runner loguje się swoim tokenem, a AnsibleForms samo przenosi go do nowego trybu (zobacz [Tryby](../rte/modes.html#database-deprecated))

Przy użyciu seeda plik środowiska aplikacji również zawiera `RTE_TOKEN`, ten sam token, ponieważ seed odczytuje go stamtąd.

---

## 1. Pobierz nowe obrazy

Pobierz najnowsze obrazy dla używanego tagu: AnsibleForms, runner i środowisko wykonawcze, w którym działają jego zadania (`RTE_IMAGE`). Runner pobiera ten ostatni tylko wtedy, gdy host go nie ma, więc pobierz go tutaj ponownie:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. Wymień kontenery

Usuń stare kontenery i uruchom nowe poleceniami `run` z [instalacji](../installation/docker.html). Aplikacja odczytuje połączenie z bazą danych ze swojego pliku środowiska, z użytkownikiem bazy danych AnsibleForms (nie root). Runner odczytuje własny `rte.env`, bez ustawień bazy danych, montuje gniazdo silnika, aby uruchamiać kontenery zadań, a aplikacja łączy się z nim przez sieć wspólną dla obu kontenerów:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

Kontener `rte` uruchomiony z `ansibleforms-rte-full:7`, jak kiedyś pokazywała ta strona, to [runner Node](../rte/run.html), przestarzały i do usunięcia w 8.0. Aby przenieść go na runner AnsibleForms, dodaj `RTE_IMAGE` i `RTE_JOB_MOUNTS` do `rte.env`, jak pokazuje [instalacja](../installation/docker.html#prepare-the-folders), i uruchom go poleceniem powyżej. Aby do tego czasu zachować runner Node, uruchamiaj go jak wcześniej z `ansibleforms-rte-full:7`, bez gniazda, z `--stop-timeout 30`, aby jego playbooki mogły się zakończyć przy zatrzymaniu.

Przy przejściu z 6.5 nie ma jeszcze kontenera runnera: polecenia `stop` i `rm` znajdują tylko aplikację. Utwórz wspólną sieć jednorazowo poleceniem `docker network create ansibleforms` (lub `podman network create ansibleforms`). Tak jak przy [instalacji](../installation/docker.html#prepare-the-folders), umieść połączenie z bazą danych, `ENCRYPTION_SECRET`, `RTE_TOKEN` o długości co najmniej 16 znaków i `CONFIG_SEED_PATH` w pliku środowiska aplikacji oraz utwórz `rte.env` i config seed. Używaj własnych folderów tam, gdzie twoja instalacja 6.5 montowała inne. Seed dodaje runner w **Połączenia → Runnery** jako domyślny runner `rte`; zobacz [Aktualizacja do v7](../upgrade-7.html#playbooks-run-on-a-runner).

---

## 3. Sprawdź aktualizację

Śledź dziennik AnsibleForms podczas uruchamiania. Pierwsze uruchomienie nowego wydania aktualizuje schemat bazy danych:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

Runner zapisuje własny dziennik, który pokazuje `docker logs rte`. W AnsibleForms **Pomoc → O programie** pokazuje działającą wersję, a **Obserwowalność → Przegląd → Stan** pokazuje kondycję bazy danych, schematu i innych systemów, od których zależy AnsibleForms.

---

## Wycofanie aktualizacji

Powrót do **7.11.0 lub nowszej** wymaga tylko starego tagu: uruchom ponownie krok 2 z wersją używaną poprzednio, którą pokazywało **Pomoc → O programie**, zamiast `7`, dla obrazu AnsibleForms, obrazu runnera i obrazu zadań (`RTE_IMAGE`).

**Starsze wydanie** wymaga też kopii zapasowej wykonanej przed aktualizacją (zobacz [Powrót do starszego wydania](index.html#going-back-to-an-older-release)):

1. Zatrzymaj i usuń oba kontenery, tak jak w kroku 2
2. Opróżnij bazę danych i wczytaj kopię zapasową, gdzie `<folder>` to folder kopii zapasowej, z użytkownikiem bazy danych AnsibleForms:

   ```bash
   cd /srv/apps/ansibleforms/persistent
   mysql -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mysql -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

3. Przywróć jej konfigurację i formularze oraz usuń folder `roles` dodany przez 7.11.0 (poniżej 7.9.0 także `categories` i `constants`):

   ```bash
   sudo cp backups/<folder>/config.yaml config.yaml
   sudo cp -r backups/<folder>/forms/. forms/
   sudo rm -rf roles
   ```

4. Uruchom kontenery z tagiem starej wersji

Obraz runnera nie ma wydań starszych niż 7.8.0: dla starszego uruchom [runner Node](../rte/run.html) z `ansibleforms-rte-full` w tej samej wersji. 6.5 nie ma runnera i działa jako root: uruchom samą aplikację, z folderem `ssh` zamontowanym w `/root/.ssh`, i usuń `CONFIG_SEED_PATH` z jej pliku środowiska, ponieważ 6.5 odrzuca seed z 7. Usuń też `ENCRYPTION_SECRET`, jeśli został dodany wraz z 7.
