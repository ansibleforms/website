---
layout: default
title: "Zmiana sekretu"
parent: "Sekrety ze środowiska"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Zmiana sekretu
{: .no_toc }

Przekaż serwerowi nową wartość i spraw, by jej używał
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: serwer odczytuje swoje środowisko tylko przy starcie, więc nowa wartość wymaga restartu.

---

## Kroki

Repozytorium git wymaga po restarcie także pull:

1. Zmień wartość tam, gdzie jest przechowywana: w menedżerze sekretów, w obiekcie `Secret` lub w pliku.
2. [Uruchom ponownie serwer](#restarting-the-server).
3. Config seed jest stosowany przy starcie. Dla repozytorium git użyj **Pull** na repozytorium albo poczekaj na jego następny pull.

---

## Ponowne uruchamianie serwera

Sposób ponownego uruchomienia zależy od tego, gdzie działa serwer:

| Gdzie | Polecenie |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker lub Podman | Usuń kontener i uruchom go od nowa: sam restart zachowuje stare zmienne |
| Instalacja natywna | `sudo systemctl restart ansibleforms` |

Zmieniony `Secret` nie restartuje podów, które odczytują go jako zmienne, niezależnie od tego, kto go zmienił. Przy kilku węzłach aplikacji uruchom ponownie wszystkie.
