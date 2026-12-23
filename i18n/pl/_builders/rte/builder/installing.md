---
layout: default
title: "Instalacja i dołączanie"
parent: "Builder AnsibleForms"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Instalacja i dołączanie
{: .no_toc }

Trzy sposoby instalacji buildera i trzy sposoby wpuszczenia go
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: umieść builder na hoście i połącz go z kontrolerem.

---

## Instalacja

Builder łączy się z kontrolerem i z rejestrami, do których wypycha; nic nie musi łączyć się z nim. Zainstaluj go na jeden z trzech sposobów:

| Jak | Gdzie jest opisany |
|---|---|
| Instalator | [Builder](../../installation/installer.html#a-builder): `--role builder`, na Dockerze, Podmanie, Kubernetes lub bezpośrednio na serwerze, z BuildKit jako usługą roota |
| Chart Helm | [Builder na Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): tryb builder chartu, `builder.enabled` |
| Ręcznie | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) lub [Podman](docker.html#podman) |

Instalator i chart dają builderowi własny token i pozwalają mu poprosić o dołączenie albo dołączyć tokenem dołączenia: zobacz [Dołączanie do kontrolera](#joining-the-controller).

---

## Dołączanie do kontrolera

Kontroler wpuszcza builder na jeden z trzech sposobów, tak jak [runner](../../runners/list.html#asking-to-join).

| Sposób | Jak |
|---|---|
| Najpierw dodany | Otwórz **Ustawienia > Połączenia > Buildery** i kliknij **Dodaj builder**: nadaj mu nazwę i poświadczenie AnsibleForms (**Dodaj poświadczenie** pod listą tworzy je, z tokenem o co najmniej 16 znakach). Uruchom builder z tą nazwą jako `RTE_NAME` i tokenem poświadczenia jako `RTE_TOKEN`: łączy się od razu |
| Zatwierdzony przez admina | Uruchomiony z nazwą i własnym tokenem builder prosi o dołączenie i czeka. Admin zatwierdza go w powiadomieniu nad listą w **Buildery**, po sprawdzeniu, że pokazany odcisk jest tym, który wypisał instalator |
| Tokenem dołączenia | [Token dołączenia](../../runners/list.html#join-tokens), utworzony przez `POST /api/v2/runner/jointoken` (`maxUses: 1` dla jednego buildera), podany jako `RTE_JOIN_TOKEN`: zatwierdza builder za pierwszym razem. Potem loguje się on własnym `RTE_TOKEN` |

Od wersji 7.12.0 buildery czekające na zatwierdzenie liczą się też w [dzwonku](../../notifications/in-the-app.html#the-bell) w nagłówku, dla użytkowników, którzy je widzą. Dodać, zatwierdzić i usunąć builder może tylko admin.

Po zatwierdzeniu builder loguje się własnym `RTE_TOKEN`, który kontroler trzyma w jego poświadczeniu: zachowaj ten token przy builderze.
