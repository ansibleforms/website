---
layout: default
title: "Ze źródeł"
parent: "Aktualizacja"
nav_order: 5
translated_from: 8472071e9dd92026454870d8159ef3c1039cdad0
---

# Ze źródeł
{: .no_toc }

Aktualizacja instalacji zbudowanej ze źródeł
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Instalację zbudowaną ze źródeł aktualizuje się, przełączając się na nowe wydanie, budując je ponownie i uruchamiając ponownie aplikację. Twoje ustawienia, formularze, playbooki, certyfikaty i dzienniki są przechowywane w `server/persistent`, którego Git ani budowanie nie modyfikują.

---

## Przed aktualizacją

Przygotuj aktualizację tak, aby można było wrócić, jeśli coś pójdzie nie tak:

* **Wykonaj kopię zapasową** w **Ustawienia → Kopie zapasowe**. Nowe wydanie aktualizuje schemat bazy danych przy pierwszym uruchomieniu.
* **Przeczytaj [dziennik zmian](../changelog)** dla wydań między twoją wersją a nową.
* **Przechodzisz na nową wersję główną?** Najpierw postępuj zgodnie z [Aktualizacja do v7](../upgrade-7.html).
* **Sprawdź wersję Node.js**, z którą budowane jest nowe wydanie: wypisuje ją `git show <version>:.nvmrc`, po `git fetch` z kroku 1.
* **Zainstaluj klienta MariaDB** (`mariadb-client` lub `mariadb` na RHEL), jeśli go brakuje: potrzebują go kopie zapasowe, a AnsibleForms nie zaktualizuje bazy danych, dopóki takiej kopii nie wykona.
* **Przechodzisz z 6.5?** Playbooki działają na osobnym runnerze: zobacz też [Z 6.5 do 7](#from-65-to-7).

---

## Z 6.5 do 7

6.5 uruchamiało playbooki wewnątrz aplikacji; 7 uruchamia je na runnerze, drugim procesie. Jednorazowo, oprócz poniższych kroków:

1. Zanim zatrzymasz 6.5, zainstaluj klienta MariaDB i `sshpass`, wykonaj kopię zapasową i zachowaj kopię całego folderu `persistent`. Kopia zapasowa pomija playbooki, certyfikaty i `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Przejdź na wersję Node.js nowego wydania, zatrzymaj aplikację poleceniem `pm2 stop ansibleforms` i wykonaj poniższe kroki 1 i 2
3. Przed pierwszym uruchomieniem dodaj `RTE_TOKEN` i `CONFIG_SEED_PATH` do `persistent/.env` i utwórz config seed `persistent/seed.yaml`, jedno i drugie tak, jak pokazuje [instalacja](../installation/from-source.html#run)
4. Zamiast poniższego kroku 3 uruchom aplikację, a potem po raz pierwszy runner:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Administrator, który nadal ma domyślne hasło, wybiera nowe przy następnym logowaniu. `ADMIN_PASSWORD` nie zmienia istniejącego administratora.

---

## 1. Pobierz nowe wydanie

Pobierz tagi wydań i przełącz się na wybrane wydanie. Tagi wydań zawierają numer wersji, a `git tag` je wyświetla; gałąź `main` może zawierać zmiany, które nie zostały jeszcze wydane:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Zbuduj ponownie

Zbuduj ponownie w tych samych trzech krokach co przy instalacji. Najpierw zbuduj ponownie klienta:

```bash
cd client
npm ci
npm run build
```

Następnie zaktualizuj zależności serwera:

```bash
cd ../server
npm ci --omit=dev
```

Na koniec ponownie skopiuj przebudowanego klienta do folderu `views` serwera:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Porównaj `.env.example`, w katalogu głównym repozytorium, ze swoim `persistent/.env`, aby uwzględnić ustawienia dodane w wydaniu.

---

## 3. Uruchom ponownie

Uruchom ponownie aplikację i jej runner, [runner Node](../rte/run.html) (ten sam serwer z `AF_ROLE=rte`), aby wczytać nowy kod. Schemat bazy danych jest aktualizowany przy pierwszym uruchomieniu:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Przy przejściu z 7.2 runner działał w trybie bazy danych, z ustawieniami bazy danych i `RTE_URL`, przestarzałym w 7.3.0 i do usunięcia w 8.0.0. Uruchom go ponownie w trybie przychodzącym i zadeklaruj go z poświadczeniem AnsibleForms w seedzie lub w **Połączenia → Runnery**, tak jak pokazuje [instalacja](../installation/from-source.html#run): `pm2 delete ansibleforms-rte`, a potem jego polecenie `pm2 start`.

Jeśli uruchamiasz aplikację bez PM2, zatrzymaj `npm run start` i proces runnera, a potem uruchom je ponownie.

---

## 4. Sprawdź aktualizację

Śledź dziennik aplikacji podczas uruchamiania:

```bash
pm2 logs ansibleforms
```

Sama wersja nie mówi, czy baza danych jest zaktualizowana. To polecenie, z adresem i portem twojej instalacji, zwraca `{"status":"ready"}`, gdy już jest:

```bash
curl -k https://localhost:8443/api/v2/ready
```

W AnsibleForms **Pomoc → O programie** pokazuje działającą wersję, a **Obserwowalność → Przegląd → Stan** pokazuje kondycję bazy danych, schematu i innych systemów, od których zależy AnsibleForms.

---

## Wycofanie aktualizacji

Powrót do **7.11.0 lub nowszej** wymaga tylko starego kodu: przełącz się na wersję używaną poprzednio, którą pokazywało **Pomoc → O programie**, poleceniem `git checkout <version>`, a potem zbuduj ponownie i uruchom ponownie jak w krokach 2 i 3.

**Starsze wydanie** wymaga też kopii zapasowej wykonanej przed aktualizacją (zobacz [Powrót do starszego wydania](index.html#going-back-to-an-older-release)):

1. Zatrzymaj oba procesy poleceniem `pm2 stop ansibleforms ansibleforms-rte`, przełącz się na starą wersję i zbuduj ją ponownie jak w kroku 2
2. Opróżnij bazę danych i wczytaj kopię zapasową, gdzie `<folder>` to folder kopii zapasowej, z użytkownikiem bazy danych z `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Gdy serwer MySQL z własnym certyfikatem jest odrzucany z komunikatem `self-signed certificate in certificate chain`, dodaj `--ssl-verify-server-cert=OFF`
3. Przywróć jej konfigurację i formularze oraz usuń folder `roles` dodany przez 7.11.0 (poniżej 7.9.0 także `categories` i `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Uruchom ponownie oba procesy poleceniem `pm2 restart ansibleforms ansibleforms-rte`

**Przy powrocie do 6.5**, które nie ma runnera i odrzuca config seed z 7, usuń też runner przed uruchomieniem aplikacji: `pm2 delete ansibleforms-rte`, a potem `pm2 save`. Usuń `RTE_TOKEN` i `CONFIG_SEED_PATH` z `persistent/.env`, a także `ENCRYPTION_SECRET`, jeśli został dodany wraz z 7: hasła w kopii zapasowej zaszyfrowano bez niego.
