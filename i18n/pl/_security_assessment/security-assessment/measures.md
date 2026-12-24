---
layout: default
title: "Zabezpieczenia"
nav_order: 3
translated_from: 1e4b56874d8cc5acdec75808fa3c7ac5754de9b3
---

# Zabezpieczenia
{: .no_toc }

Jak chronione są logowanie, uprawnienia, sekrety i połączenia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Gdzie działa

AnsibleForms jest hostowany samodzielnie, na twojej infrastrukturze, z danymi w utrzymywanej przez ciebie bazie danych.

* Nie ma usługi chmurowej AnsibleForms ani serwera licencji, nie ma też telemetrii ani sprawdzania aktualizacji.
* Interfejs jest serwowany przez samą aplikację i nie ładuje niczego z innych witryn.
* Aplikacja łączy się tylko z systemami skonfigurowanymi przez administratora, wymienionymi w [Połączeniach wychodzących](#outbound-connections).

Elementy i to, co każdy z nich przechowuje:

| Element | Co robi | Co przechowuje |
|---|---|---|
| Aplikacja | Interfejs webowy, REST API, harmonogram | Żadnych własnych danych: wszystko jest w bazie danych |
| MySQL lub MariaDB | Baza danych aplikacji | Użytkowników, grupy, poświadczenia (zaszyfrowane), zadania z ich extravars (pola haseł zaszyfrowane) i wynikiem, dziennik audytu |
| Runner AnsibleForms | Uruchamia każdy playbook w osobnym kontenerze, z obrazu środowiska wykonawczego | Pliki uruchamianych zadań, sekrety zadania tylko w czasie jego działania oraz dostęp do gniazda lub API silnika kontenerów |
| Builder AnsibleForms | Opcjonalny: buduje obrazy środowisk wykonawczych i wypycha je do twojego rejestru | Login do rejestru i klucz podpisu danego buildu, tylko na czas jego trwania |
| Folder trwały | Konfiguracja, formularze, playbooki i przesłane pliki | Pliki używane przez formularze i playbooki |

Pełny obraz znajdziesz w [Jak to działa](../how-it-works.html), a opis runnera w [Granica bezpieczeństwa](../rte/runner/#the-security-boundary).

---

## Logowanie

Każda strona i każde wywołanie API, które odczytuje lub zmienia dane, wymaga zalogowanego użytkownika. Nieliczne punkty końcowe dostępne bez logowania obsługują samo logowanie, sondy stanu, wersję, wygląd instancji (nazwę, logo, ikonę, etykiety, ogłoszenia i wartości domyślne), dokumentację API oraz konfigurację bazy danych przy pierwszym starcie, którą wyłącza [`ALLOW_SCHEMA_CREATION`](../security/hardening.html#the-database)`=0`. Metryki i własne punkty końcowe runnerów sprawdzają zamiast tego własny token:

| Metoda | Jak działa |
|---|---|
| Konta lokalne | Hasła haszowane bcrypt, [minimalna długość](../security/hardening.html#sign-in-limits-and-passwords), a publiczne domyślne hasło administratora trzeba zmienić przy pierwszym logowaniu |
| LDAP / Active Directory | Katalog sprawdza hasło, a jego grupy są mapowane na role. Zobacz [LDAP](../authentication/ldap.html) |
| OpenID Connect, Entra ID | Single sign-on przez twojego dostawcę tożsamości, który zapewnia też własne uwierzytelnianie wieloskładnikowe. Zobacz [Uwierzytelnianie](../authentication/) |
| Uwierzytelnianie JWT | Od wersji 7.10.0 API przyjmuje tokeny, które twój dostawca OpenID Connect podpisał dla użytkownika, gdy administrator doda tego dostawcę. Zobacz [JWT](../authentication/jwt.html) |

* Nieudane logowania [blokują konto](../security/hardening.html#sign-in-limits-and-passwords), a logowanie ma limit częstotliwości.
* Logowanie zwraca podpisany token dostępu ważny 30 minut i token odświeżania ważny 24 godziny.
* Tokeny można unieważnić przed wygaśnięciem: wylogowanie, zmiana hasła, zablokowanie użytkownika i odwołanie tokenu API unieważniają je na wszystkich węzłach jednocześnie, zobacz [Wcześniejsze kończenie](../sessions-and-tokens/ending.html).
* AnsibleForms nie ma własnego uwierzytelniania wieloskładnikowego: tam, gdzie jest wymagane, używaj single sign-on.

---

## Uprawnienia

To, co użytkownik może robić, wynika z ról jego grup i jest sprawdzane przez serwer przy każdym żądaniu:

* [Role](../repositories/roles.html) definiuje się w git lub w **Ustawienia > Dostęp > Role**: które formularze widzi użytkownik i jakie ma opcje, takie jak projektant, strony ustawień czy zadania innych użytkowników.
* Serwer sprawdza każde uruchomienie względem reguł formularza (jego pól, ich wartości i dostępu użytkownika), także uruchomienia przez REST API, zobacz [Weryfikacja uruchomienia](../launch-validation/).
* Rola administratora z założenia uruchamia dowolny playbook. Pozostałe role dostają tylko to, co zostało przyznane: użytkownik z kilkoma rolami otrzymuje opcję tylko wtedy, gdy żadna z tych ról jej nie odmawia, więc jedna restrykcyjna rola wystarczy, by ją wstrzymać. Wyjątkiem jest opcja `admin`: wystarczy jedna rola, która ją daje.

---

## Przechowywane sekrety

Hasła, tokeny i klucze są szyfrowane przed zapisaniem do bazy danych:

* Każdy przechowywany sekret, czyli poświadczenia, hasło powiązania LDAP, tokeny runnerów, sekrety klientów single sign-on, adresy webhooków i klucze API, jest szyfrowany algorytmem AES-256 z losowym wektorem inicjalizującym dla każdej wartości, przy użyciu ustawionego przez ciebie [`ENCRYPTION_SECRET`](../security/secrets/encryption-secret.html).
* Żadne wywołanie API ani strona ustawień nie pokazuje przechowywanego sekretu, a kopie zapasowe pomijają sekrety główne.
* Sekrety mogą zostać w twoim vaulcie: [HashiCorp Vault i CyberArk](../secret-stores/) są odczytywane wtedy, gdy zadanie ich potrzebuje.
* Od wersji 7.13.0 pola haseł formularza zadania są szyfrowane AES-256-GCM także w zapisanym zadaniu, kluczem wyprowadzonym z `ENCRYPTION_SECRET`.
* Sekrety zadania docierają do runnera zapieczętowane AES-256-GCM, kluczem wyprowadzonym z jego tokenu.
* Extravars, których nazwa wygląda na sekret, są maskowane w widoku zadania, a pola haseł zawsze, zobacz [Dane zadań](../security/hardening.html#job-data). Sekrety poświadczeń, których używa zadanie, są maskowane także w jego wyniku.

Reszta bazy danych, łącznie z pozostałymi extravars zadań i ich wynikami, jest przechowywana bez zmian: chroń ją szyfrowaniem w spoczynku i kontrolą dostępu samej bazy danych, zobacz [Baza danych](../security/hardening.html#the-database).

---

## Dziennik audytu

Każda zmiana i każda odrzucona próba są rejestrowane:

* Każde utworzenie, zmiana i usunięcie, przez interfejs lub API, trafia do dziennika audytu z użytkownikiem, jego adresem, akcją, obiektem i wynikiem. Rejestrowane są też odmowy i logowania, łącznie z nieudanymi.
* Wartości wyglądające na sekrety są redagowane przed zapisaniem.
* Dziennik jest domyślnie przechowywany 365 dni i można go kopiować do syslog przez UDP, TCP lub TLS.

---

## W przeglądarce

Interfejs jest chroniony przed kodem wstrzykniętym do strony:

* [Content-Security-Policy](../security/hardening.html#the-content-security-policy) dopuszcza tylko własne skrypty i ramki aplikacji.
* Każda odpowiedź zawiera nagłówki ochronne: nosniff, ochronę przed osadzaniem w ramkach i HSTS przez HTTPS.
* HTML formularzy, teksty pomocy i odpowiedzi czatu są oczyszczane, a wynik zadań jest escapowany.

---

## Na serwerze

Kod obsługujący dane od użytkownika unika klasycznych wstrzyknięć:

* Zapytania do bazy danych przekazują wartości jako parametry, nigdy jako tekst wklejony w zapytanie.
* Polecenia, łącznie z git, są uruchamiane z listy argumentów, nigdy przez powłokę, więc znaki powłoki nic nie robią.
* Wyrażenia serwerowe przechodzą przez [sanitizer wyrażeń](../security/hardening.html#expressions-and-outbound-calls), a ich wywołania REST przez filtr hostów.
* [Serwer MCP](../mcp/), [asystent czatu](../chat/) i punkt końcowy metryk są wyłączone, dopóki ich nie włączysz.

---

## Połączenia

Ruch do i z AnsibleForms może być szyfrowany od końca do końca:

* Aplikacja sama serwuje [HTTPS](../security/https.html) lub działa za twoim reverse proxy.
* Runner komunikuje się z aplikacją przez WebSocket, `wss://` przy adresie HTTPS, a aplikacja przypina certyfikat przychodzącego, zobacz [Tryby](../rte/modes.html).
* LDAP, single sign-on, runnery, git, magazyny sekretów i wywołania REST wyrażeń sprawdzają certyfikat serwera, z którym się łączą, chyba że administrator wyłączy to sprawdzanie dla serwera z certyfikatem samopodpisanym.

### Połączenia wychodzące

AnsibleForms łączy się tylko z tym, co skonfiguruje administrator:

| Połączenie | Kiedy |
|---|---|
| LDAP, dostawcy OpenID Connect i JWT, Entra ID (logowanie Microsoft i Graph) | Gdy skonfigurowano tę metodę logowania |
| AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins | Gdy formularz działa na tym runnerze |
| Runner AnsibleForms w trybie przychodzącym | Gdy taki zostanie dodany; w drugim trybie to runner łączy się z aplikacją |
| Rejestry kontenerów | Gdy administrator testuje logowanie do rejestru |
| Serwery git | Gdy skonfigurowano repozytorium |
| Serwer poczty, Slack, Teams, Telegram, webhooki | Gdy skonfigurowano kanał powiadomień |
| HashiCorp Vault, CyberArk | Gdy skonfigurowano magazyn sekretów |
| Kolektory śladów OpenTelemetry, od wersji 7.13.0 | Gdy jakiś skonfigurowano, w [Śledzenie](../production/tracing.html) lub w środowisku |
| Dostawca modeli (Anthropic, OpenAI i inni) | Tylko przy włączonym [asystencie czatu](../chat/), który domyślnie jest wyłączony |
| Hosty, API i bazy danych wskazane w formularzach | Gdy wywołują je wyrażenia formularza, jego zapytania lub playbook |
| Serwery syslog | Gdy skonfigurowano przekazywanie audytu lub logów |

---

## Kontenery

Obrazy są budowane tak, aby działały z jak najmniejszymi uprawnieniami:

* Aplikacja, runner, builder i kontenery zadań działają jako nieuprzywilejowany użytkownik `node`, a nie jako root.
* Są zbudowane na odchudzonych obrazach Debiana lub Alpine przypiętych przez digest, zobacz [Bezpieczne wytwarzanie](development.html#code-analysis-and-dependencies).
* Aplikacja nasłuchuje na jednym porcie, 8000.

Kroki zabezpieczania nowej instancji opisuje [Utwardzanie](../security/hardening.html).
