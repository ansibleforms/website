---
layout: default
title: "Tryby"
parent: "Runner AnsibleForms"
nav_order: 1
translated_from: ccd7d5597dd80a1a87b5c558e0317acd324378e4
---

# Jak runner komunikuje się z kontrolerem
{: .no_toc }

Wychodzący, przychodzący, bazy danych: kto łączy się z kim i co tym płynie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od wersji 7.3.0 runner komunikuje się z kontrolerem przez jeden WebSocket i nie ma poświadczeń do bazy danych. Wybierz tryb, który pasuje do sieci między nimi: kto może otworzyć połączenie do kogo i przez jakie proxy i zapory ono przechodzi.

---

## Trzy tryby

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) na runnerze mówi, jak łączy się on z kontrolerem; jego wpis w **Połączenia > Runnery** pokazuje ten sam **Tryb**:

| Tryb | Kto otwiera połączenie | Co ma runner | Dla |
|---|---|---|---|
| `outbound` | Runner łączy się z kontrolerem pod [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) i utrzymuje jeden otwarty WebSocket | Swój `RTE_TOKEN`, bez poświadczeń do bazy danych | DMZ, NAT lub strefy, która nie dopuszcza połączeń przychodzących: nic nie dociera do runnera z zewnątrz |
| `inbound` | Kontroler łączy się z runnerem pod adresem z jego poświadczenia i utrzymuje jeden otwarty WebSocket | Swój `RTE_TOKEN`, bez poświadczeń do bazy danych | Sieci, w której każde połączenie otwiera strona centralna, projektu compose, poda |
| `database` (przestarzały) | Kontroler wywołuje API runnera przez HTTP, a runner sam czyta i zapisuje bazę danych kontrolera | Poświadczenia bazy danych (`DB_*`) i `ENCRYPTION_SECRET` | Zachowanie z wersji 7.0 do 7.2, do usunięcia w 8.0.0 |

Bez `RTE_MODE` [runner AnsibleForms](runner/) jest wychodzący; nie ma trybu bazy danych i odmawia uruchomienia z nim. [Runner Node](run.html) działa wtedy w trybie bazy danych, przez całą serię 7.x, i zapisuje przy starcie ostrzeżenie `[DEPRECATED] This runner runs in database mode`. Runner dodany przed wersją 7.3.0 ma tryb **Baza danych (przestarzały)**, dopóki go [nie przeniesiesz](#database-deprecated).

---

## Wychodzący

Połączenie otwiera runner, więc działa to z sieci, która w ogóle nie przyjmuje połączeń przychodzących:

* **Gniazdo** : runner łączy się z `CONTROLLER_URL` z dopisanym `/api/v2/rte/socket`, przez `wss://` (`ws://` dla adresu `http://`), ze swoim `RTE_TOKEN` i nazwą swojego runnera, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Gdy gniazdo zostanie zerwane, łączy się ponownie
* **Za pierwszym razem** : prosi o dołączenie, a jego runner czeka na zatwierdzenie przez admina w **Połączenia > Runnery**, połączony, ale bez zadań (zobacz [Prośba o dołączenie](../runners/list.html#asking-to-join)). Token dołączenia, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), zatwierdza go od razu. Od tej pory loguje się własnym tokenem
* **Sieć** : tylko ze strefy runnera do kontrolera, na porcie kontrolera, przez proxy, gdy tak mówi `HTTPS_PROXY`. Reverse proxy przed kontrolerem musi przepuszczać WebSocket na tej ścieżce (zobacz [WebSockety runnerów](../production/reverse-proxy.html#runner-websockets))
* **Certyfikat** : certyfikat kontrolera jest sprawdzany. Prywatne CA wskaż przez `NODE_EXTRA_CA_CERTS` albo, tylko wewnątrz jednej zaufanej sieci, wyłącz sprawdzanie przez [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **Runner** : nie potrzebuje adresu, więc jego poświadczenie AnsibleForms zawiera tylko token
* **Gotowość** : `/ready` odpowiada `503`, dopóki gniazdo do kontrolera nie jest otwarte, a w [runnerze AnsibleForms](runner/) od wersji 7.14.0 także wtedy, gdy nie może używać swojego silnika

Przy kilku węzłach kontrolera za load balancerem gniazdo trzyma ten węzeł, do którego dotrze runner. Zadanie może uruchomić dowolny węzeł: węzeł, który trzyma gniazdo, wysyła je do runnera, w ciągu dwóch sekund, gdy zadanie uruchomiono na innym węźle.

---

## Przychodzący

Runner nasłuchuje na swoim `PORT`, a kontroler łączy się z nim pod adresem z jego poświadczenia, z dopisanym `/rte/v1/socket` i tokenem runnera. Przy kilku węzłach kontrolera gniazdo każdego runnera w trybie przychodzącym trzyma naraz jeden węzeł; gdy ten się zatrzyma, przejmuje je inny i łączy się ponownie. Kontroler potrzebuje wpisu runnera w **Połączenia > Runnery**, zanim będzie mógł się z nim połączyć: typ AnsibleForms, tryb **Przychodzący** i poświadczenie AnsibleForms z adresem runnera i jego `RTE_TOKEN`. Trafia on tam na jeden z dwóch sposobów:

| Jak | Co ustawić |
|---|---|
| Runner prosi o dołączenie | `CONTROLLER_URL` i [`RTE_URL`](../customization/server.html#env_RTE_URL) (adres, pod który łączy się kontroler). Runner wykonuje jedno wywołanie, `POST /api/v2/rte/register`, i czeka na zatwierdzenie przez admina: kontroler łączy się z nim, gdy zostanie zatwierdzony (zobacz [Prośba o dołączenie](../runners/list.html#asking-to-join)). Z `RTE_JOIN_TOKEN` jest zatwierdzany od razu. Runner przychodzący z `CONTROLLER_URL`, ale bez `RTE_URL` odmawia startu |
| Ty dodajesz runner | Bez `CONTROLLER_URL`: dodaj runner w **Połączenia > Runnery** lub w [config seed](../seed/), jak w [Runner Node](run.html#start-it) |

Projekt Docker Compose, chart Helm i kontroler instalatora uruchamiają w ten sposób własny runner, w trybie przychodzącym, zadeklarowany przez seed.

**Przez HTTPS.** Przy [`HTTPS=1`](../customization/server.html#env_HTTPS) runner udostępnia swoje gniazdo przez TLS, z kluczem i certyfikatem z [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) i [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (domyślnie `key.pem` i `cert.pem` w jego folderze `certificates`). Runner z `RTE_URL` w postaci `https://` wysyła ten certyfikat, gdy prosi o dołączenie, a kontroler go przypina: łączy się z runnerem tylko wtedy, gdy przedstawia on ten sam certyfikat, więc samopodpisany działa bez CA. Runner zapisuje przy starcie odcisk certyfikatu (pierwsze 8 cyfr szesnastkowych SHA-256 jego bajtów DER, jako `abcd-ef12`), a okno zatwierdzania pokazuje odcisk, który otrzymał kontroler: sprawdź, czy się zgadzają, zanim zatwierdzisz. [Instalator](../installation/installer.html#a-runner) konfiguruje w ten sposób swoje runnery w trybie przychodzącym, z certyfikatem ich własnego adresu.

---

## Baza danych (przestarzały)

Runner z wersji 7.0 do 7.2: kontroler wywołuje jego API przez HTTP, a runner przejmuje zadanie w bazie danych, zapisuje tam wynik i aktualizuje własny wiersz runnera, z [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Tryb bazy danych](run.html#database-mode-deprecated) opisuje, czym różnią się jego kroki. Nadal działa w 7.x, z ostrzeżeniem przy każdym starcie, i zostanie usunięty w 8.0.0. Aby przenieść taki runner do trybu gniazda, zachowaj jego wpis w **Połączenia > Runnery** i jego token:

1. Runner z [config seed](../seed/): najpierw ustaw dla niego w seedzie `rte_mode: outbound` lub `rte_mode: inbound` (przychodzący: z adresem, pod który łączy się kontroler, w `url` jego poświadczenia). Runner nie może sam zmienić wpisu z seeda
2. Na runnerze ustaw `RTE_MODE=outbound` z `CONTROLLER_URL` albo `RTE_MODE=inbound` (z `CONTROLLER_URL` i `RTE_URL`, aby wykonał swoje jedno wywołanie rejestracji) i ustaw [`RTE_NAME`](../customization/server.html#env_RTE_NAME) na nazwę, jaką ma jego runner w **Połączenia > Runnery**. Zachowaj jego `RTE_TOKEN`
3. Usuń `DB_*` i `ENCRYPTION_SECRET` z jego środowiska oraz `RTE_REGISTER`, które odczytuje tylko tryb bazy danych, a potem go zrestartuj

Gdy zaktualizowany runner zaloguje się nazwą i tokenem swojego wpisu, kontroler od razu przenosi ten wpis do trybu runnera, bez zatwierdzania, i zapisuje w dzienniku *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. Wpis nie jest już wierszem zarejestrowanym przez runner, więc worker nigdy go nie usuwa, gdy stary kontener przestaje odpowiadać. Runner z config seeda, który nadal jest w trybie bazy danych, jest natomiast odrzucany, z *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. Nie używaj do tego tokenu dołączenia: token dołączenia jest odrzucany dla runnera, który jest już zatwierdzony. Runner przychodzący bez `CONTROLLER_URL` nie wykonuje żadnego wywołania, więc jego wpis pozostaje w trybie bazy danych: ustaw `CONTROLLER_URL` i `RTE_URL`, aby go przenieść. Strona wpisu pokazuje jego tryb, ale nie może go zmienić. [Instalator](../installation/installer.html#a-72-runner) aktualizuje w ten sposób runner z wersji 7.2.

---

## Co przechodzi przez gniazdo

W obu trybach gniazda kontroler wysyła runnerowi każde zadanie ze wszystkim, co runner wcześniej czytał w bazie danych, i zapisuje to, co wraca: wynik, zdarzenia, dziennik zadania i zakończenie, dokładnie raz. Kontroler wysyła też powiadomienia o zakończeniu. **Spool.** Każda paczka wyniku, paczka zdarzeń, dziennik, start i zakończenie są numerowane i zapisywane w pliku spoola zadania ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)), zanim zostaną wysłane, i przechowywane, dopóki kontroler nie potwierdzi ich zapisania. Po ponownym połączeniu, z tym samym węzłem kontrolera lub innym, runner wysyła ponownie to, co nie zostało potwierdzone, a kontroler pomija to, co już zapisał: nic nie ginie i nic nie jest zapisane dwukrotnie. Trzymaj spool na wolumenie, żeby runner, który się restartuje, nadal wysłał to, czego nie dostarczył. Co restart robi z działającym playbookiem, zależy od runnera: zobacz [Gdy runner się zatrzyma lub padnie](several.html#when-a-runner-stops-or-dies).

**Pojemność.** Runner uruchamia naraz do [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooków albo tyle, ile ustawiono na jego [stronie runnera](../runners/runner-page.html#the-settings-tab), i co 20 sekund mówi kontrolerowi, ile ich działa. Zadanie dla pełnego runnera czeka, jak opisano w [Kilka runnerów](several.html#several-jobs-on-one-runner).

**Pliki zadania.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES) albo ustawienie **Pliki zadań** na stronie jego runnera mówi, skąd runner bierze playbooki i inwentarze:

| `RTE_FILES` | Skąd pochodzą pliki |
|---|---|
| `transfer` (domyślnie) | Kontroler wysyła folder playbooków i inwentarze z zadaniem, każde spakowane i nazwane hashem swojej zawartości. Runner trzyma je spakowane w [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), ostatnio używane do [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (domyślnie 1024 MB), i prosi tylko o hash, którego nie ma: niezmieniony folder nigdy nie jest wysyłany dwa razy. Runner nie potrzebuje współdzielonego dysku ani dostępu do repozytoriów |
| `local` | Runner działa z własnych folderów, jak runner w trybie bazy danych: zamontuj na nim playbooki ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), inwentarze ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH)) i repozytoria ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) |

Przy `transfer` każde zadanie rozpakowuje swoje pliki we własnym prywatnym folderze, usuwanym po zakończeniu zadania: żadne zadanie nie widzi tego, co zapisało inne, i żaden plik inwentarza ani extravars nie zostaje rozpakowany na dysku runnera. Runnery mogą współdzielić jeden `RTE_CACHE_PATH`; każdy trzyma swoje zadania w osobnym folderze, a folder runnera, który się zatrzymał (zabity w trakcie zadania lub odtworzony z inną nazwą hosta), pozostałe usuwają po 10 minutach. Od wersji 7.14.0 wysyłany jest folder o dowolnym rozmiarze. Do wersji 7.13 folder większy niż `RTE_FILES_MAX_MB` (domyślnie 512, odczytywane przez kontroler) nie był wysyłany: zadanie kończyło się błędem z informacją, by zamiast tego zamontować folder na runnerze. Folder ssh nigdy nie jest wysyłany. Runner Node trzyma własny klucz prywatny i `known_hosts` w `/home/node/.ssh`; zadanie runnera AnsibleForms dostaje klucz z [poświadczenia SSH](../credentials/types.html#an-ssh-credentials-private-key) albo z folderu runnera przez [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs).

**Zapisane zdarzenia.** Od wersji 7.3.0 runner w każdym trybie zapisuje strukturalne zdarzenia playbooka obok jego wyniku tekstowego: każdy play, task i wynik hosta oraz podsumowanie, zapisywane przez jego wtyczkę callback `af_events`. Kliknięcie wyniku w danych wyjściowych otwiera go na ich podstawie (zobacz [Śledzenie zadania](../jobs/following.html#task-results)).

---

## Sieć

Co otworzyć między kontrolerem, runnerem i zarządzanymi hostami, w zależności od trybu:

| Tryb | Skąd | Dokąd | Port |
|---|---|---|---|
| Wychodzący | Runner | Kontroler, pod `CONTROLLER_URL` | Port kontrolera (`443` za większością proxy) |
| Przychodzący | Węzły kontrolera | Runner, pod adresem z jego poświadczenia | `PORT` runnera (`8000`) |
| Baza danych (przestarzały) | Runner oraz węzły kontrolera i worker | Baza danych oraz runner | `3306` i `PORT` runnera |
| Każdy tryb | Runner Node lub kontenery zadań runnera AnsibleForms | Zarządzane hosty | ssh (`22`), WinRM, ich API |

W trybie gniazda runner nigdy nie łączy się z bazą danych. Odpowiada tylko gniazdu i sondom: `/live` i `/ready`, a na runnerze Node także `/metrics`.
