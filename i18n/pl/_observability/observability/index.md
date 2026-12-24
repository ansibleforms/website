---
layout: default
title: "Strony obserwowalności"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Strony obserwowalności
{: .no_toc }

Jak instancja działa teraz i co się na niej wydarzyło
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Strony

Od wersji 7.13.0 **Obserwowalność** w nagłówku otwiera strony, które pokazują, jak działa instancja i co się na niej wydarzyło. Niczego się tam nie konfiguruje: to pozostaje w **Ustawienia**. Każda strona wymaga [opcji roli](../repositories/role-options.html):

| Strona | Co pokazuje | Opcja roli |
|---|---|---|
| [**Podsumowanie**](summary.html) | Co teraz działa, jak minął dzień i co wymaga uwagi | `showObservability` |
| [**Topologia**](topology.html) | Węzły kontrolera, runnery i buildery oraz sposób połączenia każdego z nich | `showObservability` |
| [**Zasoby**](resources.html) | Procesor, pamięć i dysk, których używa serwer | `showObservability` |
| [**Stan**](status.html) | Kondycja instancji i systemów, od których zależy | `showObservability` |
| [**Dziennik audytu**](audit-log.html) | Kto co zmienił i czy było to dozwolone | `showAuditLog` |
| [**Dziennik serwera**](../production/logs.html) | Własny dziennik serwera, do rozwiązywania problemów | `showLogs` |

`showSettings` otwiera wszystkie oprócz **Dziennik serwera**, który zawsze wymaga `showLogs`. Przed wersją 7.13.0 **Stan**, **Dziennik audytu** i **Dziennik serwera** były w **Ustawienia**.

---

## Dla innych narzędzi

System monitorowania, narzędzie do śledzenia lub SIEM otrzymuje dane bez tych stron:

| Strona | Co pokazuje |
|---|---|
| [Monitorowanie](../production/monitoring.html) | Sondy stanu i metryki Prometheus |
| [Śledzenie](../production/tracing.html) | Ślad OpenTelemetry każdego zadania |
| [Syslog](../production/logs.html#syslog) | Dziennik serwera i wpisy audytu, wysyłane w chwili zapisu |
