---
layout: default
title: "Ustawienia"
parent: "Builder AnsibleForms"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Ustawienia
{: .no_toc }

Zmienne środowiskowe buildera i równoległe budowanie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: co builder odczytuje przy starcie i ile budowań wykonuje naraz.

---

## Ustawienia

Każde ustawienie to zmienna środowiskowa kontenera buildera; wymagane są tylko `CONTROLLER_URL` i `RTE_TOKEN`.

| Zmienna | Co ustawia |
|---|---|
| `CONTROLLER_URL` | Adres kontrolera, pod którym otwierają go ludzie |
| `RTE_NAME` | Jego nazwa w **Buildery** (domyślnie `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Token jego poświadczenia, co najmniej 16 znaków |
| `RTE_JOIN_TOKEN` | Tylko dla buildera, którego nie dodano wcześniej w **Buildery**: token dołączenia, który zatwierdza go za pierwszym razem |
| `CONTROLLER_TLS_VERIFY` | `0` akceptuje certyfikat kontrolera z podpisem własnym, tylko wewnątrz jednej zaufanej sieci |
| `NODE_EXTRA_CA_CERTS` | Plik PEM z CA, które podpisało certyfikat kontrolera, jeśli jest prywatne |
| `BUILDKIT_HOST` | Inny BuildKit do budowania; puste: własny bez roota |
| `BUILDKIT_SNAPSHOTTER` | Tylko pod Podmanem bez roota: snapshotter jego buildkitd (`overlayfs`), `native` lub `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Jego spool, pliki jego budowań i pamięć podręczna BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Ile budowań wykonuje naraz (1), dopóki **Maks. równoczesnych buildów** na jego stronie pozostaje bez zmian |
| `HTTPS_PROXY`, `NO_PROXY` | Proxy, przez które łączy się z kontrolerem. Kroki budowania (`apt-get`, `pip`, `ansible-galaxy`) go nie dostają: potrzebują własnego wyjścia na zewnątrz |
| `PORT` | Jego `/live` i `/ready` (8000) |
| `LISTEN_HOST` | Adres, na którym nasłuchują `/live` i `/ready` (każdy, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (domyślnie), `warning` lub `error` |

---

## Równoległe budowanie

Builder domyślnie wykonuje jedno budowanie naraz; pozostałe czekają na wolne miejsce jako uruchomione zadania i kończą się błędem po `RTE_QUEUE_MINUTES` (domyślnie 60). Aby budować równolegle, dodaj buildery albo zwiększ **Maks. równoczesnych buildów** na karcie **Ustawienia** buildera (Połączenia > Buildery > builder), na hoście z wystarczającym CPU, pamięcią i dyskiem: każde budowanie pobiera swoje obrazy bazowe i instaluje swoje kolekcje i pakiety, a druga architektura działa pod QEMU, znacznie wolniej. Pole pokazuje 1 albo własne `BUILDER_MAX_JOBS` buildera, gdy je ustawia; zapisana tam liczba ma pierwszeństwo przed `BUILDER_MAX_JOBS` i od razu trafia do buildera, bez restartu.

---

## Strona buildera

Builder z **Ustawienia > Połączenia > Buildery** otwiera się na własnej stronie, z **Testuj połączenie**, **Usuń** i **Zapisz** na górze:

| Karta | Co zawiera |
|---|---|
| Szczegóły | Jego nazwa, opis, połączenie i wersja, a potem **Włączony**: po wyłączeniu nie trafia do niego żadne budowanie, a sam builder pozostaje połączony |
| Ustawienia | **Maks. równoczesnych buildów** |
| Poświadczenia | Poświadczenie AnsibleForms, którego tokenem się loguje |
| Buildy | Wykonane przez niego budowania, każde z obrazem, odwołaniem, pod którym został wypchnięty, i statusem; wiersz otwiera zadanie budowania |

Budowanie trafia do buildera, który jest online i ma najmniej trwających budowań, a jest odrzucane, gdy żaden nie jest online.
