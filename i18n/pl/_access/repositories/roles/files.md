---
layout: default
title: "Gdzie przechowywane są role"
parent: "Role"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Gdzie przechowywane są role
{: .no_toc }

W repozytorium git lub w lokalnym folderze
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów, którzy trzymają role w plikach: gdzie je umieścić i jak są sprawdzane.

---

## Role w repozytorium

Role są listą pod `controller_roles:`, odczytywaną z repozytorium z typem zastosowania **Role**, najwyżej jednego.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Typ zastosowania **Role** jest pod **Dostęp** w kroku **Zastosowanie** repozytorium (zobacz [Typy zastosowania](../config-as-code.html#the-usage-types)). Każdy plik YAML repozytorium, o dowolnej nazwie i w dowolnym folderze, który podaje `controller_roles:` na najwyższym poziomie, zawiera role: jeden plik może zawierać je wszystkie albo mogą być rozłożone na kilka, podawane w kolejności swoich plików. Rola jest rozpoznawana po nazwie, więc podaje się ją raz, w jednym pliku.

---

## Jak sprawdzany jest plik

Każda rola jest sprawdzana osobno: niepoprawna jest odrzucana sama, a do tego czasu obowiązuje jej ostatnia odczytana wersja, a pozostałe są używane. Rola wskazująca lokalną grupę lub użytkownika, runner albo magazyn sekretów, którego nie ma, jest używana bez zmian, a nazwa jest podawana na stronie repozytorium i w wyniku jego pull, więc literówka nie przejdzie niezauważona. Role `admin` i `default` zawsze istnieją: taka, której pull już nie podaje, zachowuje swoją ostatnią wersję, a w przeciwnym razie `admin` zawiera `local/admins`, a `default` nic poza wartościami domyślnymi aplikacji.

---

## Bez repozytorium

Bez repozytorium dla nich role są plikami lokalnego folderu [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) od wersji 7.11.0, w tym samym formacie i sprawdzane w ten sam sposób, edytowane na stronie **Role**. Od wersji 7.12.0 nowa instalacja zaczyna z plikiem `roles.yaml` w tym folderze, zawierającym role `admin` i `default`. Role z przestarzałego `config.yaml` są przy starcie przenoszone do `roles.yaml` tego folderu (zobacz [Gdzie przechowywane są role, kategorie i stałe](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Włączenie **Role** dla repozytorium zapisuje je do niego i czeka na jego **Push** (zobacz [Włączanie i wyłączanie zastosowania](../config-as-code.html#turning-a-usage-on-or-off)).
