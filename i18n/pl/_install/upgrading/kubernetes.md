---
layout: default
title: "Kubernetes"
parent: "Aktualizacja"
nav_order: 4
translated_from: 06ca93b0794bea35157131a67d87d5960d8f503b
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
* **Przeczytaj [dziennik zmian](../changelog)** dla wydań między twoją wersją a nową.
* **Przechodzisz na nową wersję główną?** Najpierw postępuj zgodnie z [Aktualizacja do v7](../upgrade-7.html).
* **Przeczytaj [dziennik zmian](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) chartu**, aby poznać zmiany w wartościach.
* **Przy generowanych poświadczeniach** (`secrets.generate`) wykonaj kopię zapasową Secretu `<release>-secrets`: `ENCRYPTION_SECRET` nie da się odzyskać.
* **Przechodzisz z 7.2?** Runner w podzie serwera zmienia tryb: zobacz [Z 7.2 do 7.3](#from-72-to-73).
* **Przechodzisz z wersji 7.6 lub starszej?** MySQL chartu przechodzi z 8.4 na 9.7: najpierw zobacz [Z 7.6 do 7.7](#from-76-to-77).
* **Przechodzisz z 7.8?** Runner uruchamia każde zadanie we własnym podzie: zobacz [Z 7.8 do 7.9](#from-78-to-79).
* **Trzymasz `config.yaml` w ConfigMapie** (`forms.configMap`)? Jest to przestarzałe od 7.11.0 i nie będzie już odczytywane w 8.0: trzymaj role, kategorie i stałe w służącym do nich repozytorium.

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

Poczekaj na nowe pody, a potem uruchom test chartu, który sprawdza zarówno serwer webowy, jak i połączenie z bazą danych:

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

W AnsibleForms **Pomoc → O programie** pokazuje działającą wersję, a **Ustawienia → Stan** pokazuje kondycję bazy danych, schematu i innych systemów, od których zależy AnsibleForms.

---

## Wycofanie aktualizacji

Helm przechowuje historię wydania. Aby wrócić do poprzedniej rewizji:

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Jeśli nie uruchamia się na zaktualizowanej bazie danych, przywróć kopię zapasową (zobacz [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) chartu).
