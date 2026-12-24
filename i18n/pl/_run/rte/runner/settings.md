---
layout: default
title: "Ustawienia"
parent: "Runner AnsibleForms"
nav_order: 2
translated_from: 26245991cbe25bcec25ba7523e124366bb229f57
---

# Ustawienia runnera
{: .no_toc }

Każda zmienna środowiskowa, którą odczytuje runner, i jej wartość domyślna
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Kontroler

Te zmienne mówią, jak runner łączy się z kontrolerem; zawsze wymagany jest tylko `RTE_TOKEN`.

| Zmienna | Co ustawia |
|---|---|
| `RTE_MODE` | `outbound` (domyślnie): łączy się z kontrolerem. `inbound`: kontroler łączy się z nim |
| `CONTROLLER_URL` | Adres kontrolera, pod którym otwierają go ludzie: ten, z którym się łączy (wychodzący) lub w którym się rejestruje (przychodzący) |
| `CONTROLLER_TLS_VERIFY` | `1` (domyślnie) sprawdza certyfikat kontrolera. `0` akceptuje certyfikat z podpisem własnym, tylko wewnątrz jednej zaufanej sieci |
| `RTE_TOKEN` | Jego własny token, co najmniej 16 znaków: kontroler przechowa go dla niego, gdy dołączy |
| `RTE_JOIN_TOKEN` | [Token dołączenia](../../runners/list.html#join-tokens) (`afj_...`), który zatwierdza go od razu, za pierwszym razem; bez niego zatwierdza go admin |
| `RTE_NAME` | Jego nazwa wśród runnerów kontrolera (domyślnie `rte-<hostname>-<port>`) |
| `RTE_URL` | Przychodzący: jego własny adres, ten, z którym łączy się kontroler |
| `HTTPS_PROXY`, `NO_PROXY` | Proxy, przez które łączy się z kontrolerem, i hosty, z którymi łączy się bezpośrednio (oddzielone przecinkami, `.example.com` dla domeny) |
| `NODE_EXTRA_CA_CERTS` | Plik z certyfikatem prywatnego CA, zaufanego dla certyfikatu kontrolera |

Runner wychodzący potrzebuje `CONTROLLER_URL`. Przychodzący z `CONTROLLER_URL` prosi o dołączenie i potrzebuje też `RTE_URL`; bez `CONTROLLER_URL` czeka, aż kontroler się z nim połączy. `APP_URL` i `APP_TLS_VERIFY`, nazwy sprzed wersji 7.8.0, nadal są odczytywane, gdy nowe nie są ustawione.

---

## Zadania

Te zmienne mówią, gdzie i jak działają jego zadania.

| Zmienna | Co ustawia |
|---|---|
| `RTE_MAX_JOBS` | Ile zadań uruchamia naraz, domyślnie `10` (`0`: bez limitu) |
| `RTE_FILES` | `transfer` (domyślnie): kontroler wysyła pliki każdego zadania. `local`: są zamontowane na runnerze |
| `ANSIBLE_PATH`, `INVENTORY_PATH`, `REPO_PATH` | Przy `RTE_FILES=local`: jego foldery playbooków, inwentarzy i repozytoriów (domyślnie `playbooks`, `inventories` i `repositories` w `/app/dist/persistent`) |
| `RTE_CACHE_MB` | Ile najwyżej zajmuje na dysku jego pamięć podręczna plików zadań, w MB, domyślnie `1024` (`0`: bez pamięci podręcznej) |
| `RTE_DRAIN_SECONDS` | Domyślnie `25`. Przyjmowane, bo ustawia je strona runnera, i nieużywane: kontener zadania działa dalej przez restart |
| `RTE_IMAGE` | Obraz, który uruchamia kontener każdego zadania, z pythonem i ansible-core (domyślnie `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` lub `kubernetes`: co uruchamia kontenery zadań (domyślnie `kubernetes` w podzie, w przeciwnym razie `docker`) |
| `RTE_ENGINE_SOCKET` | Gniazdo unix silnika (domyślnie `DOCKER_HOST` lub `CONTAINER_HOST`, gdy to adres `unix://`, każdy inny jest ignorowany, w przeciwnym razie `/var/run/docker.sock` lub `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Obrazy, które zadanie może wskazać, wzorce oddzielone przecinkami, `*` dla dowolnego tekstu (puste: każdy, który wysyła kontroler; zobacz [Obraz dla zadania](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Foldery lub pliki, które dostaje kontener każdego zadania, `source:container[:ro\|rw]` oddzielone przecinkami, tylko do odczytu, chyba że `rw`. Źródło to własna ścieżka runnera: zobacz [Foldery hosta w zadaniach](docker.html#host-folders-in-the-jobs), a na Kubernetes [Wolumeny runnera w zadaniach](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PROCESS_MAX_BUFFER` | Maksymalna ilość wyniku zadania wysyłana na strumień, w bajtach, domyślnie `52428800` (50 MB) |
| `MASK_EXTRAVARS_REGEX` | Klucze, których wartości są maskowane w zdarzeniach zadania, wyrażenie regularne, domyślnie `password\|secret\|token` |
| `PYTHONPATH` | Ustawiony na runnerze, dociera też do każdego zadania: dla bibliotek pythona zamontowanych przez `RTE_JOB_MOUNTS` |
| `TZ` | Strefa czasowa, która dociera też do każdego zadania |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` i `RTE_DRAIN_SECONDS` można też ustawić na stronie runnera, na karcie Ustawienia, tak jak dla runnera Node: wartość tam wygrywa ze zmienną (zobacz [Karta Ustawienia](../../runners/runner-page.html#the-settings-tab)). Zmienna poza [swoimi limitami](../../runners/runner-page.html#the-settings-tab) lub niebędąca liczbą całkowitą nie jest używana: obowiązuje wartość domyślna, z ostrzeżeniem w dzienniku.

---

## Kubernetes

Te zmienne są odczytywane tylko przy silniku `kubernetes`.

| Zmienna | Co ustawia |
|---|---|
| `RTE_NAMESPACE` | Przestrzeń nazw podów zadań (domyślnie: własna przestrzeń runnera) |
| `RTE_RUNNER_IMAGE` | Własny obraz runnera, którego binarka jest kopiowana do poda każdego zadania (domyślnie: obraz jego wersji) |
| `RTE_IMAGE_PULL_SECRETS` | Sekrety pobierania obrazów podów zadań, oddzielone przecinkami |
| `POD_NAME` | Własny pod runnera, którego wolumeny czyta `RTE_JOB_MOUNTS`, ustawiany z downward API (domyślnie: nazwa hosta) |
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector` podów zadań, obiekt JSON z ciągami znaków (zobacz [Rozmieszczanie podów zadań](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | `tolerations` podów zadań, tablica JSON obiektów |
| `RTE_JOB_AFFINITY` | `affinity` podów zadań, obiekt JSON; claim ReadWriteOnce z `RTE_JOB_MOUNTS` nadal przypina je do węzła runnera |
| `RTE_JOB_PRIORITY_CLASS_NAME` | Klasa priorytetu podów zadań |
| `RTE_JOB_RESOURCES` | `resources` kontenera zadania i jego kontenera init `agent`, obiekt JSON z `requests` i `limits` (domyślnie: brak, więc domyślne wartości daje LimitRange) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Jak długo attach poda zadania jest ponawiany, gdy API odpowiada 5xx, jak na świeżo dodanym węźle (zob. [Zadanie na świeżo dodanym węźle](kubernetes.html#a-job-on-a-node-just-added)), całkowita liczba sekund od 0 do 3600, 0 oznacza brak ponawiania (domyślnie: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | Najdłuższe oczekiwanie między dwiema próbami tego attach, całkowita liczba sekund od 1 do 60 (domyślnie: 2) |

---

## Sam runner

Te zmienne ustawiają jego foldery, port i log.

| Zmienna | Co ustawia |
|---|---|
| `RTE_SPOOL_PATH` | Gdzie linie każdego zadania czekają, aż kontroler je zapisze (domyślnie `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Gdzie przechowywane są pliki wysłane przez kontroler (domyślnie `/app/dist/persistent/rte-files`) |
| `PORT` | Jego `/live` i `/ready` oraz gniazdo kontrolera w trybie przychodzącym (domyślnie `8000`) |
| `LISTEN_HOST` | Adres, na którym nasłuchuje, domyślnie każdy interfejs |
| `HTTPS` | `1` udostępnia jego port przez TLS, dla runnera przychodzącego (domyślnie: zwykły `http`) |
| `HTTPS_CERT`, `HTTPS_KEY` | Certyfikat i klucz, których wtedy używa (domyślnie `cert.pem` i `key.pem` w `/app/dist/persistent/certificates`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (domyślnie), `warning` lub `error` |

[.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) runnera wymienia większość tych ustawień z przykładową wartością.
