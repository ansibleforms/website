---
layout: default
title: "Builder AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder AnsibleForms
{: .no_toc }

Uruchom builder, który buduje środowiska wykonawcze Projektanta
{: .fs-6 .fw-300 }

---

## Czym jest

Builder AnsibleForms to mały, osobny produkt, [ansibleforms/builder](https://github.com/ansibleforms/builder), wydawany z każdym wydaniem AnsibleForms w tej samej wersji. Dodaje się go tak jak runner, w **Ustawienia > Połączenia > Buildery**, a on łączy się z kontrolerem swoją nazwą i tokenem. Gdy ktoś buduje środowisko wykonawcze, kontroler zapisuje jego Dockerfile i przekazuje budowanie builderowi, który jest online, z loginem rejestru i kluczem podpisu zapieczętowanymi dla tego buildera. Builder buduje obraz za pomocą BuildKit, wypycha go, podpisuje, gdy o to poproszono, i przesyła log budowania jako zadanie na stronie **Zadania**.

Wypycha do rejestru, który wskazuje środowisko wykonawcze, jednego z [Połączenia > Rejestry](../registries.html), pod adres tego rejestru i loginem jego poświadczenia. Gdy **Kontrola TLS** rejestru jest wyłączona, wypycha i podpisuje bez sprawdzania certyfikatu rejestru, dla certyfikatu z podpisem własnym.

Builder potrzebuje kontrolera ze środowiskami wykonawczymi, AnsibleForms 7.9.0 lub nowszego. Nigdy nie czyta bazy danych kontrolera ani jego repozytoriów i nie uruchamia żadnego playbooka.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Instalacja i dołączanie](builder/installing.html) | Trzy sposoby instalacji buildera i trzy sposoby wpuszczenia go |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker i Podman](builder/docker.html) | Uruchamianie buildera przez Docker, Docker Compose lub Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Uruchamianie buildera w klastrze, za pomocą chartu Helm |
| <span id="amd64-and-arm64"></span>[amd64 i arm64](builder/architectures.html) | Budowanie obrazów dla obu architektur z jednego hosta |
| <span id="settings"></span>[Ustawienia](builder/settings.html) | Zmienne środowiskowe buildera i równoległe budowanie |
| <span id="troubleshooting"></span>[Rozwiązywanie problemów](builder/troubleshooting.html) | Co znaczą komunikaty buildera i co sprawdzić |
