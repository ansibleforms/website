---
layout: default
title: "Jak to działa"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Jak to działa
{: .no_toc }

Elementy instalacji, co dzieje się przy uruchomieniu i gdzie przechowywane są dane
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architektura

Kontroler to serwer Node.js, który udostępnia aplikację webową i API REST, z bazą danych MySQL. Odczytuje formularze z plików YAML i sam niczego nie uruchamia: każde zadanie przekazuje do [runnera](runners.html). Playbook trafia do [runnera AnsibleForms](rte/runner/), który uruchamia `ansible-playbook` w osobnym kontenerze dla każdego zadania, z obrazu [środowiska wykonawczego](runtime-environments.html), a szablon lub job trafia do AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architektura AnsibleForms</title>
<desc id="afd-desc">Przeglądarka i opcjonalny klient MCP komunikują się z kontrolerem. Kontroler przechowuje dane w MySQL i w folderze trwałym oraz łączy się ze źródłami danych, magazynami sekretów, repozytoriami git, dostawcami logowania, kanałami powiadomień, serwerami syslog, kolektorami śladów i opcjonalnym dostawcą modelu. Każde zadanie przekazuje runnerowi: playbook trafia do runnera AnsibleForms (jednego lub jednego z kilku, każdy z własnym WebSocketem), który uruchamia ansible-playbook w kontenerze na zadanie, z obrazu środowiska wykonawczego, i odsyła wynik, a szablon lub job do AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins. Opcjonalny builder AnsibleForms, któremu kontroler przekazuje budowania, buduje obrazy środowisk wykonawczych.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Przeglądarka</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">formularze, zadania, czat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Klient MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">opcjonalny</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Kontroler</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Aplikacja webowa i API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formularze, wyrażenia</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflow, harmonogramy</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Serwer MCP (opcjonalny)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Źródła danych</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">bazy danych, API, pliki</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Magazyny sekretów</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repozytoria git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formularze, playbooki, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Dostawcy logowania</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Powiadomienia</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">poczta, Slack, Teams, webhooki</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, śledzenie</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">dziennik, audyt, ślady</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Dostawca modelu</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">opcjonalny, asystent czatu</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Folder trwały</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">formularze, playbooki, role</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">zadania, ustawienia, audyt</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runnery</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">jeden lub kilka</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Kontener zadania</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">z obrazu EE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">kontener na zadanie</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">zadania, wynik</text>
<text class="afd-s" x="448" y="364">playbooki przez WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">Builder AnsibleForms</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">opcjonalny, buduje obrazy EE</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

Każdy z elementów na diagramie ma własną rolę:

| Element | Rola |
|---|---|
| **Przeglądarka** | Aplikacja webowa w Vue: formularze, [Projektant](gui/designer-and-git.html), historia zadań i ustawienia |
| **Kontroler** | Przetwarza formularze, zapisuje zadania, uruchamia workflow i harmonogramy, przekazuje każde zadanie jego runnerowi i śledzi je, a także udostępnia [API REST](api/) |
| **Runnery** | Miejsca, w których działają zadania, dodawane w **Połączenia > Runnery**: formularz wskazuje jeden przez `runner: <name>` albo używa domyślnego runnera swojego typu (zobacz [runnery](runners.html)) |
| **Runner AnsibleForms** | Jeden lub kilka [runnerów AnsibleForms](rte/runner/): każdy uruchamia [formularze ansible](forms/ansible.html) w kontenerze na zadanie, z obrazu [środowiska wykonawczego](runtime-environments.html) z jego bibliotekami pythona i kolekcjami, i odsyła wynik oraz stan końcowy do kontrolera przez jeden WebSocket, bez poświadczeń do bazy danych (zobacz [Jak przebiega zadanie](run/)) |
| **Builder AnsibleForms** | Opcjonalnie: jeden lub kilka [builderów](rte/builder.html), z których każdy buduje [środowiska wykonawcze](runtime-environments.html) zdefiniowane w Projektancie i wypycha ich obrazy do [rejestru](registries.html), z którego pobierają je runnery |
| **AWX** | Opcjonalnie, runner: [formularz AWX](forms/awx.html) uruchamia na nim szablon zadania lub workflow, a kontroler śledzi jego wynik |
| **AAP** | Opcjonalnie, runner: tak samo jak AWX, dla Red Hat Ansible Automation Platform |
| **Ascender** | Opcjonalnie, runner: tak samo jak AWX, dla Ascender |
| **Semaphore** | Opcjonalnie, runner: [formularz Semaphore](forms/semaphore.html) uruchamia na nim szablon, a kontroler śledzi jego wynik |
| **Rundeck** | Opcjonalnie, runner: [formularz Rundeck](forms/rundeck.html) uruchamia na nim job, a kontroler śledzi jego wynik |
| **Jenkins** | Opcjonalnie, runner: [formularz Jenkins](forms/jenkins.html) uruchamia na nim build joba, a kontroler śledzi jego wynik |
| **MySQL / MariaDB** | Przechowuje zadania i ich wyniki, dziennik audytu oraz użytkowników, poświadczenia i ustawienia, na których działa kontroler; odczytuje ją i zapisuje tylko kontroler |
| **Folder trwały** | Przechowuje pliki, których nie zawiera żadne repozytorium, na przykład formularze, playbooki i role, a także klony repozytoriów, dzienniki i kopie zapasowe |
| **Źródła danych** | Wypełniają pola: [zapytania do bazy danych](formfields/enum.html), [REST API](expressions/rest-apis.html), pliki i [inne funkcje](expressions/remote.html) |
| **Magazyny sekretów** | Dostarczają użytkownika i hasło poświadczenia w chwili użycia, zobacz [Magazyny sekretów](secret-stores/) |
| **Repozytoria git** | Przechowują formularze, playbooki i workflow, a od wersji 7.8.0 także użytkowników, poświadczenia, runnery i ustawienia, jako pliki YAML pod kontrolą wersji (zobacz [Konfiguracja w git](repositories/config-as-code.html)) |
| **Dostawcy logowania** | Logują użytkowników: [LDAP, Entra ID i OIDC](authentication/), obok użytkowników lokalnych |
| **Kanały powiadomień** | Przenoszą [powiadomienia](notifications/jobs.html) i prośby o zatwierdzenie: [poczta, Slack, Microsoft Teams, Telegram lub webhook](notification-channels.html) |
| **Serwery syslog** | Odbierają dziennik i ślad audytu na bieżąco, w miarę zapisywania, zobacz [Syslog](production/logs.html#syslog) |
| **Kolektory śladów** | Opcjonalne, od wersji 7.13.0: odbierają ślad OpenTelemetry każdego zadania, zobacz [Śledzenie](production/tracing.html) |
| **Klient MCP, czat** | Opcjonalne, oba domyślnie wyłączone: [serwer MCP](mcp/) i [asystent czatu](chat/), który wymaga dostawcy modelu |

Domyślnie jeden kontener uruchamia kontroler, z aplikacją webową i pracą w tle, obok jednego runnera AnsibleForms. Kilka węzłów aplikacji za load balancerem i workera wykonującego pracę w tle opisuje [Skalowanie](production/scaling.html), a więcej runnerów [Kilka runnerów](rte/several.html).

### Z czego jest zbudowany

Każda część jest zbudowana z tych komponentów:

| Część | Technologia |
|---|---|
| **Kontroler** | Node.js i Express |
| **Baza danych** | MySQL lub MariaDB |
| **Interfejs webowy** | Vue 3, z Bootstrap 5 i Font Awesome |
| **Runner AnsibleForms** | Go, uruchamia każde zadanie przez Docker, Podman lub Kubernetes |
| **Builder AnsibleForms** | Go, buduje obrazy za pomocą BuildKit |

---

## Co się dzieje, gdy uruchamiasz formularz

Uruchomienie przechodzi przez te same kroki, niezależnie od tego, czy pochodzi z przeglądarki, czy z [API REST](api/jobs.html):

1. **Wczytanie** : kontroler odczytuje formularze z ich plików, wysyła tylko te, na które pozwalają [role](repositories/roles.html) użytkownika, i oblicza wyrażenia serwerowe
2. **Wysłanie** : przeglądarka zamienia wartości pól na extravars i wysyła je do `POST /api/v2/job`
3. **Sprawdzenie** : kontroler ponownie wczytuje formularz dla ról użytkownika i, gdy włączona jest [weryfikacja uruchomienia](launch-validation/), sprawdza wartości
4. **Zapis** : zadanie jest zapisywane ze stanem `running`, a to, co AnsibleForms przekazuje playbookowi o zadaniu (jego id, formularz, użytkownik, wersja), jest dodawane do extravars jako `__ansibleforms__`
5. **Zatwierdzenie** : formularz z punktem [`approval`](forms/approval.html) czeka, aż osoba zatwierdzająca zaakceptuje zadanie
6. **Poświadczenia** : w przypadku playbooka kontroler (nigdy runner) odczytuje poświadczenia formularza z bazy danych lub z [magazynu sekretów](secret-stores/)
7. **Uruchomienie** : zadanie trafia do swojego runnera, tego, którego formularz wskazuje przez `runner:`, lub domyślnego dla swojego typu. W przypadku playbooka kontroler wysyła zadanie do jego runnera AnsibleForms przez WebSocket tego runnera, z poświadczeniami zaszyfrowanymi dla niego, a runner uruchamia `ansible-playbook` w nowym kontenerze (zobacz [Jak przebiega zadanie](run/)), natomiast AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins uruchamia szablon lub job. [Workflow](workflows/) uruchamia swoje węzły, każdy jako osobne zadanie na własnym runnerze
8. **Śledzenie** : kontroler zapisuje wynik w bazie danych w miarę jego napływania, wysyłany przez runner przez gniazdo w przypadku playbooka lub odczytywany z pozostałych runnerów. Od wersji 7.12.0, przy włączonym [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) (domyślnie wyłączony), AWX, AAP i Ascender wysyłają każdą zmianę przez swój websocket, zamiast być odpytywane. Strona formularza odczytuje zadanie co dwie sekundy, a strona Zadania śledzi je na żywo, gdy kontroler ogłasza każdą zmianę
9. **Zakończenie** : zadanie otrzymuje stan końcowy, a jego [`notifications`](notifications/jobs.html) są wysyłane pocztą i do jego [kanałów powiadomień](notification-channels.html), gdy formularz o to prosi

---

## Gdzie wszystko jest przechowywane

Niektóre rzeczy są przechowywane tylko w plikach, inne tylko w bazie danych MySQL. Użytkownicy, połączenia, harmonogramy i większość ustawień są w bazie danych, a można je też trzymać w git:

| Co | W plikach | W bazie danych MySQL |
|---|---|---|
| Formularze, playbooki, workflow, inwentarze, pliki zmiennych, role, kategorie i stałe | Zawsze: w [repozytorium git](repositories/) lub w folderze trwałym | Nie |
| [Środowiska wykonawcze](rte/designer.html) zdefiniowane w Projektancie | Zawsze: w repozytorium git | Nie |
| Użytkownicy, grupy, poświadczenia, magazyny sekretów, bazy danych, runnery, harmonogramy, kanały powiadomień, metody logowania i wygląd | Gdy [służy do nich](repositories/config-as-code.html) repozytorium git, od wersji 7.8.0 | Zawsze: kopia, na której działa kontroler |
| Ustawienia **Ogólne**, **Zadania**, **Bezpieczeństwo** i **MCP**, klucz SSH i znane hosty | Zawsze: w `.env` i folderze SSH serwera oraz w służącym do nich repozytorium git | Tylko **Publiczny główny adres URL** |
| Zadania, wyniki, zatwierdzenia, zapisane zadania, tokeny API i dziennik audytu | Nie | Zawsze |

### W git
{: .no_toc }

Repozytorium przechowuje każdy rodzaj obiektu w plikach YAML, odczytywanych i zapisywanych w obu kierunkach: pull przenosi zmiany z plików do bazy danych, a zapis w aplikacji wpisuje je z powrotem do pliku, gdzie czekają, aż **Push** wyśle go do gita. O tym, czym jest obiekt, decyduje wtedy plik, a baza danych zawiera działającą kopię, razem z tym, co nigdy nie trafia do gita. Na przykład harmonogram ma swój formularz i terminy w pliku, a ostatnie uruchomienie i status tylko w bazie danych. Bez służącego do nich repozytorium te obiekty są tylko w bazie danych.

Git nigdy nie zawiera sekretu: plik wskazuje zmienną, na przykład `${LDAP_BIND_PASSWORD}`, a jej wartość serwer przechowuje sam, zaszyfrowaną w bazie danych (zobacz [Sekrety ze środowiska](secrets-from-the-environment.html)). [Config seed](seed/) to drugi sposób deklarowania tych obiektów w pliku, stosowany przy każdym starcie.

### W bazie danych
{: .no_toc }

To baza danych MySQL `AnsibleForms`, tworzona przy pierwszym starcie, chyba że `ALLOW_SCHEMA_CREATION` ma wartość `0`. Ostatnia kolumna mówi, co może też przechowywać repozytorium git:

| Co | Zawartość | Także w git |
|---|---|---|
| **Zadania** | Każde [zadanie](jobs/), z jego statusem, extravars i wynikiem | Nie |
| **Zatwierdzenia** | Kto [zatwierdził lub odrzucił](forms/approval.html) zadanie, oraz [delegacje](profile/approvals/delegating.html) | Tak, delegacje |
| **Zapisane zadania** | Wartości formularzy, które użytkownicy [zapisali](jobs/stored-jobs.html), aby wczytać je ponownie | Nie |
| **Harmonogramy** | [Harmonogramy](jobs/schedules.html), z ich ostatnim uruchomieniem i statusem | Tak, bez ostatniego uruchomienia i statusu |
| **Użytkownicy i grupy** | Lokalni [użytkownicy i grupy](users-and-groups.html), z hasłami w postaci skrótu, oraz użytkownicy LDAP i SSO, tak jak ich ostatnio zauważono | Tak, bez ich haseł; dla użytkownika LDAP lub SSO tylko opis i zablokowane logowanie |
| **Poświadczenia** | [Poświadczenia](credentials.html), z sekretami zaszyfrowanymi kluczem [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Tak, bez ich sekretów |
| **Połączenia** | Runnery, magazyny sekretów, bazy danych, rejestry, repozytoria, kanały powiadomień, serwery syslog i kolektory śladów | Tak, bez ich sekretów |
| **Metody logowania** | Ustawienia [LDAP i SSO](authentication/) | Tak, bez ich sekretów |
| **Wygląd** | Ustawienia [wyglądu](appearance.html), etykiety i ogłoszenia | Tak |
| **Zastrzeżenie** | Wersje [zastrzeżenia](disclaimer.html) i to, kto je zaakceptował | Tak, wersje |
| **Tokeny API** | Jakie [tokeny API](profile/api-token.html) utworzyli użytkownicy, ale nie same tokeny, oraz sesje zakończone przed czasem | Nie |
| **Dziennik audytu** | Kto co zmienił i kiedy (zobacz [Dziennik audytu](observability/audit-log.html)) | Nie |

### W folderze trwałym
{: .no_toc }

Zawiera to, czego nie przechowuje żadne repozytorium, i to, co serwer zapisuje dla siebie. To `/app/dist/persistent` w obrazie i `server/persistent` przy instalacji ze źródeł; każda ścieżka ma własną [zmienną](customization/paths.html):

| Ścieżka domyślna | Zmienna | Zawartość |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | Role, których nie zawiera żadne repozytorium (zobacz [Role](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Kategorie, których nie zawiera żadne repozytorium (zobacz [Kategorie](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Stałe, których nie zawiera żadne repozytorium (zobacz [Stałe](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Pliki formularzy, `.yaml` lub `.yml`, w razie potrzeby w podfolderach |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | Pliki zmiennych ładowane przez formularze |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | Pliki [workflow](workflows/) |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Inwentarze |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Playbooki formularzy `ansible` i ich katalog roboczy |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Klony repozytoriów git, z plikami, które zawierają |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | Formularze zapisane w Projektancie i jeszcze niewypchnięte do swojego repozytorium |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Kopie, które Projektant tworzy przed zapisem |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Kopie zapasowe bazy danych |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Pliki przesłane przez pola `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Dziennik i dziennik błędów na każdy dzień, `ansibleforms.<date>.log` i `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Certyfikat i klucz, gdy `HTTPS` ma wartość `1` |
| `.env` | | Zmienne środowiskowe zapisane ze stron ustawień (chyba że `ALLOW_ENV_EDIT` ma wartość `0`) |

Wygenerowany klucz SSH znajduje się w [`HOME_PATH`](customization/paths.html#env_HOME_PATH), domyślnie poza folderem trwałym. Jak zrobić kopię zapasową tego wszystkiego, opisuje strona [Kopie zapasowe](production/backups.html).
