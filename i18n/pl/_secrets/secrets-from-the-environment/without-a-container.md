---
layout: default
title: "Bez kontenera"
parent: "Sekrety ze środowiska"
nav_order: 4
translated_from: b467281525878a3c52b54d2c8228a67c18346e6b
---

# Bez kontenera
{: .no_toc }

Instalacja natywna, własna usługa lub powłoka
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: serwer działający jako osobny proces dostaje swoje zmienne od swojej usługi albo z powłoki, która go uruchamia.

---

## Instalacja natywna

[Instalacja natywna](../installation/native.html) uruchamia aplikację jako usługę systemd z ustawieniami z `app.env`. Dodaj tam zmienne i uruchom usługę ponownie:

```bash
sudo systemctl restart ansibleforms
```

---

## Własna usługa

W napisanej przez siebie jednostce trzymaj sekrety w pliku, który może odczytać tylko root:

```ini
[Service]
EnvironmentFile=/etc/ansibleforms/secrets.env
```

---

## Z powłoki

Gdy uruchamiasz serwer [ze źródeł](../installation/from-source.html), najpierw wyeksportuj zmienną:

```bash
export LDAP_BIND_PASSWORD='<password>'
npm start
```
