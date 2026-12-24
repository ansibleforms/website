---
layout: default
title: "Sekret szyfrowania"
parent: "Klucze szyfrowania"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# Sekret szyfrowania
{: .no_toc }

Co szyfruje, jak utworzyć dobry i które serwery go potrzebują
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) to klucz każdego sekretu zapisanego w bazie danych.

---

## Co szyfruje

Każdy zapisany sekret jest szyfrowany algorytmem AES-256, z własną losową wartością początkową, więc dwa jednakowe hasła nie wyglądają w bazie danych tak samo:

| Zapisany sekret | Gdzie go wpisujesz |
|---|---|
| Hasła, tokeny, klucze klienta i hasła kluczy | [Poświadczenia](../../credentials.html) |
| Adresy webhooków Slack i Teams | [Kanały powiadomień](../../notification-channels.html) |
| Klucz API modelu, gdy podano go bez poświadczenia | [Asystent czatu](../../chat/) w config seedzie lub repozytorium; aplikacja prosi o poświadczenie |
| Fakty i zmienne wstrzymanego playbooka, do końca jego zadania | Nigdzie: przechowują je [punkty kontrolne](../../jobs/pausing.html) |
| Pola haseł uruchomionego zadania, od wersji 7.13.0 | Formularz |

Pola haseł zadań nie są szyfrowane ponownie, gdy [zmienia się klucz](changing.html). Ponowne uruchomienie zadania utworzonego ze starym kluczem jest wtedy odrzucane, chyba że [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) nadal zawiera ten klucz: uruchom formularz od nowa i wprowadź hasło.

Od niego nie zależą:

- **Hasła użytkowników lokalnych** są przechowywane jako jednokierunkowy skrót (hash), więc nikt nie może ich odczytać, z kluczem ani bez niego.
- **Sesje i tokeny API** są podpisywane przez [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Sekrety w [magazynie sekretów](../../secret-stores/)** tam pozostają; w bazie danych jest tylko login samego magazynu.

---

## Jak utworzyć dobry sekret

To polecenie tworzy 32 losowe znaki, czyli tyle, ile mieści klucz:

```bash
openssl rand -base64 24
```

| Zasada | Dlaczego |
|---|---|
| 32 znaki | Liczą się tylko pierwsze 32. Krótszy jest dopełniany tekstem, który jest publiczny w kodzie źródłowym, więc jest słabszy, niż się wydaje |
| Zwykłe litery, cyfry i znaki, bez znaków diakrytycznych | Z literą diakrytyczną niczego nie da się zaszyfrować |
| Inny niż `ACCESS_TOKEN_SECRET` | Wyciek jednego nie zdradza drugiego |

---

## Ustawianie

Ustaw go w środowisku serwera, zanim zapiszesz pierwsze poświadczenie:

| Gdzie działa serwer | Gdzie go ustawić |
|---|---|
| Kubernetes | Wartości chartu, wygenerowany `Secret` lub własny: zobacz [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker i Podman | Plik środowiska aplikacji: zobacz [Docker](../../installation/docker.html) |
| Instalacja natywna | `app.env`: zobacz [Natywnie](../../installation/native.html) |

Strony ustawień nie pozwalają go edytować, a API nigdy go nie zwraca.

---

## Które serwery go potrzebują

Każdy serwer, który czyta bazę danych, potrzebuje tej samej wartości:

| Serwer | Czy go potrzebuje |
|---|---|
| Każdy węzeł kontrolera i worker | Tak, ten sam na wszystkich: zobacz [Skalowanie](../../production/scaling.html) |
| Runner w trybie gniazda, `outbound` lub `inbound` | Nie |
| [Runner Node](../../rte/run.html) w przestarzałym trybie bazy danych, który sam się rejestruje | Tak, zobacz [Tryby](../../rte/modes.html) |

Nie przekazuj go niczemu innemu: mając klucz i kopię bazy danych, każdy może odczytać wszystkie zapisane sekrety.
