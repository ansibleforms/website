---
layout: default
title: "Kubernetes"
parent: "Aktualizacja"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
---

# Kubernetes
{: .no_toc }

Aktualizacja instalacji wykonanej chartem Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Każda wersja chartu wdraża jedno wydanie AnsibleForms. Aktualizacja instaluje nowszą wersję chartu z Twoimi istniejącymi wartościami; dane na wolumenach trwałych zostają zachowane. Aktualizacja, która niczego nie zmienia, nie rusza podów.

---

## Przed aktualizacją

Przygotuj aktualizację tak, aby można było wrócić, jeśli coś pójdzie nie tak:

* **Wykonaj kopię zapasową** w **Ustawienia → Kopie zapasowe**. Nowe wydanie aktualizuje schemat bazy danych przy pierwszym uruchomieniu.
* **Zapisz bazę danych** także poza klastrem, jak opisano [poniżej](#save-the-database): wczytuje ją [wycofanie aktualizacji](#roll-back).
* **Twój plik wartości jest pełną kopią** pliku chartu? Zachowuje stare obrazy: najpierw zobacz [Twój plik wartości](#your-values-file).
* **Przeczytaj [dziennik zmian](../changelog)** dla wydań między twoją wersją a nową.
* **Przechodzisz na nową wersję główną?** Najpierw postępuj zgodnie z [Aktualizacja do v7](../upgrade-7.html).
* **Przeczytaj [dziennik zmian](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) chartu**, aby poznać zmiany w wartościach.
* **Przy generowanych poświadczeniach** (`secrets.generate`) wykonaj kopię zapasową Secretu `<release>-secrets`: `ENCRYPTION_SECRET` nie da się odzyskać.
* **Przechodzisz z 6.5?** Chart dostaje runner i inne ustawienia: najpierw zobacz [Z 6.5 do 7](#from-65-to-7).
* **Przechodzisz z 7.2?** Runner w podzie serwera zmienia tryb: zobacz [Z 7.2 do 7.3](#from-72-to-73).
* **Przechodzisz z wersji 7.6 lub starszej?** MySQL chartu przechodzi z 8.4 na 9.7: najpierw zobacz [Z 7.6 do 7.7](#from-76-to-77).
* **Przechodzisz z wersji 7.8 lub starszej?** Runner uruchamia każde zadanie we własnym podzie: zobacz [Z 7.8 do 7.9](#from-78-to-79).
* **Przechodzisz z wersji 7.13 lub starszej?** Root MySQL pozostaje otwarty dla dowolnego hosta, dopóki go nie zamkniesz: zobacz [Z 7.13 do 7.14](#from-713-to-714).
* **Trzymasz `config.yaml` w ConfigMapie** (`forms.configMap`)? Jest to przestarzałe od 7.11.0 i nie będzie już odczytywane w 8.0: trzymaj role, kategorie i stałe w służącym do nich repozytorium.

### Zapisz bazę danych

To polecenie zapisuje własną bazę danych MySQL chartu do pliku. Gdy plik jest kompletny, jego ostatni wiersz to `-- Dump completed`:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Twój plik wartości

Wersje obrazów należą do wartości chartu. Plik wartości, który zawiera je wszystkie, tak jak zapisuje go `helm show values`, przypina obrazy z dnia, w którym powstał: aktualizacja zgłasza nową wersję, ale nadal działa stare wydanie. Zachowaj tylko wartości, które zmieniasz. To polecenie je wyświetla, jako wiersze zaczynające się od `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Skopiuj te wiersze, pod ich kluczami nadrzędnymi, do nowego pliku i od tej pory używaj właśnie jego. Należy do niego także obraz wybrany samodzielnie.

---

## Z 6.5 do 7

Chart 7 dodaje runner obok aplikacji i uruchamia oba jako uid 1000. Pełną listę zawiera jego dziennik zmian w sekcji [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); od wersji 7.9.0 dochodzą te punkty:

* Zacznij od pliku wartości zawierającego [tylko twoje zmiany](#your-values-file): pełny plik z 6.5 zachowuje obraz 6.5 i sondy, które nie sprawdzają bazy danych
* Wykonaj kroki z [Z 7.6 do 7.7](#from-76-to-77) dla MySQL 9.7
* Pozostaw `ANSIBLE_PATH` w `applications.server.env`: runner dostaje playbooki od aplikacji
* To, co playbooki czytają spoza swojego folderu, na przykład role, kolekcje lub `ansible.cfg`, trafia do `containers.rte.podPerJob.mounts`: każde zadanie działa we własnym podzie
* Serwer działa w jednym egzemplarzu: usuń `replicas` większe niż 1
* Przy Argo CD, Flux lub `helm template` ustaw `applications.server.env.ACCESS_TOKEN_SECRET` i `applications.rte.token`, których chart nie może tam utworzyć

---

## Z 7.2 do 7.3

Chart 7.3.0 przenosi runner działający obok aplikacji, do chartu 7.9.0 runner Node, z trybu bazy danych, przestarzałego w 7.3.0 i do usunięcia w 8.0.0. Aplikacja łączy się z nim pod `127.0.0.1` i utrzymuje otwarty jeden WebSocket (`RTE_MODE=inbound`, zobacz [Tryby](../rte/modes.html)):

* Kontener `rte` nie dostaje już `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ani `RTE_URL`, a pliki zadania pobiera ze współdzielonego wolumenu (`RTE_FILES=local`)
* Config seed chartu deklaruje poświadczenie AnsibleForms z tokenem i adresem oraz runner, `rte_mode: inbound`, który się nim loguje. Przy seedzie chartu nie trzeba nic robić
* Przy `containers.rte.seedRunner: false` lub własnym config seed (`CONFIG_SEED_PATH`) runner nie dodaje się już sam. Zadeklaruj go samodzielnie, w swoim seedzie lub w **Połączenia → Runnery**: poświadczenie AnsibleForms z `http://127.0.0.1:<port>` i tokenem oraz runner typu AnsibleForms z `rte_mode: inbound`, który je wskazuje. Uwagi, które Helm wypisuje po aktualizacji, pokazują, jak to zrobić

Od wersji 7.3.0 chart instaluje też samodzielny runner, przez `runner.enabled` (zobacz [Runner na Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## Z 7.6 do 7.7

Chart 7.7.0 uruchamia MySQL 9.7, wydanie LTS następujące po 8.4. Baza danych aktualizuje się w miejscu przy restarcie jej poda, gdy wykonasz te kroki, póki jeszcze działa 8.4. Przy własnej bazie danych (`mysql.enabled: false`) nie trzeba nic robić:

1. Zrób kopię zapasową bazy danych, jak przed każdą aktualizacją
2. Wyświetl użytkowników, którzy nadal logują się przez `mysql_native_password`, którego MySQL 9 już nie ma, i przenieś każdego z nich na `caching_sha2_password` z jego własnym hasłem (nazwę deploymentu MySQL pokazuje `kubectl -n ansibleforms get deploy`):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Jeśli dodano `mysql_native_password=ON` do `mysql.config` w twoich wartościach, usuń ten wiersz: MySQL 9 odmawia z nim uruchomienia
4. Zaktualizuj wydanie. Aby na razie pozostać przy 8.4, ustaw w swoich wartościach `containers.mysql.image: mysql:8.4`

---

## Z 7.8 do 7.9

Chart 7.9.0 uruchamia [runner AnsibleForms](../rte/runner/) zamiast runnera Node, każde zadanie we własnym podzie (zobacz [Wybór obrazu EE](../installation/kubernetes.html#4-choose-the-ee-image)):

* Pliki playbooka ze wspólnego woluminu: w jego repozytorium lub w `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` zachowuje runner Node, każde zadanie w jego kontenerze jak wcześniej
* `keepOnUninstall` zachowuje woluminy i klucze przy `helm uninstall`, zobacz [Odinstalowanie](../installation/kubernetes.html#uninstalling)

### Playbooki korzystające z ról lub kolekcji z woluminu

W Dockerze każde zadanie dostaje role i kolekcje woluminu, w `/etc/ansible/roles` i `/etc/ansible/collections`. W Kubernetesie pod zadania montuje tylko to, co wymienia [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image), więc playbook, który ich używa, zawodzi.

Zamontuj oba w podzie każdego zadania, tylko do odczytu, w swoim pliku wartości:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # w kontenerze rte
          mountPath: /etc/ansible/roles                     # w podzie każdego zadania
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Ścieżka musi najpierw istnieć na woluminie, inaczej Kubernetes tworzy pusty folder roota: jako `ansible.cfg` psuje każde zadanie.

---

## Z 7.13 do 7.14

Chart 7.14.0 zamyka roota MySQL tylko w nowej instalacji, a ingress-nginx nie potrzebuje już twoich własnych adnotacji:

* **Root MySQL**: w instalacji utworzonej przez chart do 7.13.0 root loguje się z dowolnego hosta hasłem bazy danych aplikacji. MySQL odczytuje te ustawienia tylko przy pustym katalogu danych, więc aktualizacja nic tam nie zmienia, a aplikacja nadal działa. Zamknij go ręcznie, po utworzeniu kopii zapasowej, według kroków z [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) w README chartu
* **Hasło roota**: ustaw `applications.mysql.rootPassword` lub `containers.mysql.existingRootSecret` dopiero jako ostatni z tych kroków. Nie zmieniają one hasła w MySQL, a polecenia z tej strony logują się tym, które podają
* **ingress-nginx**: chart ustawia teraz `proxy-body-size: 10g` i nie ustawia już `rewrite-target`. Twoje własne `proxy-body-size` w `ingress.extraAnnotations` nadal ma pierwszeństwo, więc usuń je, jeśli jest niższe (zobacz [Otwarcie AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Z własną bazą danych (`mysql.enabled: false`) dotyczy cię tylko ostatni punkt.

---

## 1. Znajdź nową wersję chartu

Odśwież repozytorium chartów i wyświetl dostępne wersje chartu:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Zaktualizuj wydanie

Uruchom to samo polecenie `helm upgrade` co przy instalacji, ze swoim plikiem wartości i nową wersją chartu:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

W przypadku rejestru OCI użyj `oci://ghcr.io/ansibleforms/charts/ansibleforms` jako chartu.

---

## 3. Sprawdź aktualizację

Poczekaj na nowe pody, a potem wyświetl obrazy, których używają. Każdy obraz AnsibleForms musi mieć nową wersję; stary jest nadal przypięty w [twoim pliku wartości](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Test chartu sprawdza, czy odpowiadają strona internetowa i port MySQL. Nie sprawdza wersji, logowania ani runnera. Do chartu 7.13.0 kończy się niepowodzeniem, gdy ustawiono `BASE_URL`:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL aktualizuje swoje pliki, gdy zmienia się jego wersja. Przy wolnym dysku lub dużej bazie danych najpierw zwiększ `containers.mysql.startup.failureThreshold`, aby Kubernetes nie zrestartował go w połowie.

W AnsibleForms **Pomoc → O programie** pokazuje działającą wersję, a **Obserwowalność → Przegląd → Stan** pokazuje kondycję bazy danych, schematu i innych systemów, od których zależy AnsibleForms.

---

## Wycofanie aktualizacji

Powrót do **7.11.0 lub nowszej** wymaga tylko starego chartu. Wykonaj go jako aktualizację, a nie przez `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` przywraca też stary obraz MySQL. Przy przejściu z 7.7.0 lub nowszej do 7.6.x lub starszej jest to MySQL 8.4, który odrzuca pliki z 9.7: Helm zgłasza powodzenie, ale MySQL się nie uruchamia. Jeśli to polecenie zostało już wykonane, MySQL przywraca krok 5 poniżej.

**Starsze wydanie** wymaga też przywrócenia jego bazy danych i konfiguracji (zobacz [Powrót do starszego wydania](index.html#going-back-to-an-older-release)):

1. Znajdź kopię zapasową, którą AnsibleForms wykonało przed aktualizacją, z opisem *Before the upgrade to* i nową wersją:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Przywróć jej `config.yaml` i formularze oraz usuń folder `roles` dodany przez 7.11.0 (poniżej 7.9.0 także `categories` i `constants`), wraz ze zmianami wprowadzonymi w nich od tego czasu:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Zatrzymaj aplikację:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Opróżnij bazę danych i wczytaj [zapisany](#save-the-database) plik:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Zainstaluj stary chart, z MySQL pozostawionym na 9.7, co ponownie uruchamia też aplikację:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Zachowaj `containers.mysql.image: mysql:9.7` w swoich wartościach, dopóki używasz chartu starszego niż 7.7.0.
