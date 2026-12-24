---
layout: default
title: "Środowisko produkcyjne"
nav_order: 1
permalink: /production/
translated_from: 9d4d9def9f79603cb8b589a5b934105af42b6560
---

# Środowisko produkcyjne
{: .no_toc }

Publikuj, zabezpieczaj kopiami i monitoruj instancję, od której zależą ludzie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Zanim uruchomisz produkcję

Wartości domyślne pozwalają szybko uruchomić instancję, ale kilka z nich służy tylko do pierwszego zapoznania się. AnsibleForms zapisuje przy starcie ostrzeżenie `[SECURITY]`, gdy `ENCRYPTION_SECRET` lub `ACCESS_TOKEN_SECRET` nie jest ustawione, a strona **Stan** raportuje kopie zapasowe, ustawienia retencji i sanitizer wyrażeń.

---

## Lista kontrolna dla produkcji

Przejdź przez te punkty raz, zanim użytkownicy zaczną polegać na instancji, i ponownie po dużej aktualizacji:

| Punkt | Co zrobić | Szczegóły |
|------|------------|---------|
| Hasło admina | Zmień hasło lokalnego konta admina | [Utwardzanie](../security/hardening.html#the-admin-account) |
| Sekret szyfrowania | Ustaw [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET), zanim zapiszesz jakiekolwiek poświadczenie | [Klucze szyfrowania](../security/secrets.html#the-two-master-secrets) |
| Sekret tokenów | Ustaw [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET), żeby sesje przetrwały restart | [Klucze szyfrowania](../security/secrets.html#the-two-master-secrets) |
| HTTPS | Terminuj TLS własnym certyfikatem, nie przykładowym | [HTTPS](../security/https.html) |
| Reverse proxy | Opublikuj instancję za proxy, opcjonalnie pod [`BASE_URL`](../customization/server.html#env_BASE_URL) | [Reverse proxy](reverse-proxy.html) |
| Endpoint schematu | Ustaw [`ALLOW_SCHEMA_CREATION`](../customization/server.html#env_ALLOW_SCHEMA_CREATION) na `0`, gdy schemat już istnieje | [Utwardzanie](../security/hardening.html#the-database) |
| Wywołania wychodzące | Ogranicz wyrażenia REST przez [`REST_DENIED_HOSTS`](../customization/security.html#env_REST_DENIED_HOSTS) | [Utwardzanie](../security/hardening.html#expressions-and-outbound-calls) |
| Funkcje opcjonalne | Zostaw MCP i asystenta czatu wyłączone, jeśli z nich nie korzystasz | [Utwardzanie](../security/hardening.html#optional-features) |
| Kopie zapasowe | Sprawdź, czy nocna kopia zapasowa działa, i kopiuj ją poza hosta | [Kopie zapasowe](backups.html) |
| Retencja | Zdecyduj, jak długo przechowywać zadania i wpisy audytu | [Dzienniki](logs.html#retention) |

---

## W tej sekcji

Każdy temat ma własną stronę; zabezpieczanie instancji opisuje strona [Utwardzanie](../security/hardening.html):

| Strona | Czego dotyczy |
|---|---|
| [Sieć](../network.html) | Reverse proxy przed AnsibleForms i HTTPS |
| [Kopie zapasowe](backups.html) | Nocne kopie zapasowe, ich zawartość, przywracanie i co jeszcze warto zachować |
| [Strony obserwowalności](../observability/) | Jak instancja działa teraz i co się na niej wydarzyło |
| [Dziennik serwera](logs.html) | Pliki dziennika, syslog oraz jak długo przechowywane są zadania i wpisy audytu |
| [Skalowanie](scaling.html) | Kilka węzłów kontrolera z workerem; runner ma własną sekcję, [Runner AnsibleForms](../rte/runner/) |
| [Monitorowanie](monitoring.html) | Sondy stanu dla load balancera lub Kubernetes oraz metryki Prometheus |
| [Śledzenie](tracing.html) | Ślad OpenTelemetry każdego zadania, dla Jaegera lub Grafana Tempo |
| [Konserwacja](../maintenance.html) | Procesy, które AnsibleForms uruchamia sam, i czyszczenie starych zadań |
