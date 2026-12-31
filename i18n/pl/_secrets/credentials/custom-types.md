---
layout: default
title: "Własne typy poświadczeń"
parent: "Poświadczenia"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# Własne typy poświadczeń
{: .no_toc }

Określanie, o co pytają Twoje poświadczenia i co dostaje z nich zadanie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów i projektantów formularzy: od 7.15.0 można utworzyć typ poświadczeń dla usługi, której nie obejmują [wbudowane typy](types.html).

---

{% raw %}
## Jak to działa

Typ poświadczeń określa, o jakie pola pytają jego poświadczenia i jak zadanie dostaje ich wartości. Typy tworzy się w projektancie i przechowuje w git, w formacie, którego AWX używa dla własnych typów niestandardowych.

1. Zaznacz **Typy poświadczeń** na karcie użycia [repozytorium](../repositories/config-as-code.html#the-usage-types). Może je mieć kilka repozytoriów.
2. Otwórz **Projektant &gt; Typy poświadczeń**, wybierz **Nowy typ poświadczeń**, dodaj pola i to, co dostaje zadanie, a potem zapisz i wypchnij. Podgląd pokazuje jedno i drugie.
3. Na [stronie poświadczeń](list.html) okno dodawania pokazuje teraz typ pod jego nazwą. Wypełnij jego pola.
4. Wskaż poświadczenie w `credentials` formularza, jak każde inne:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Definiowanie typu

Projektant zapisuje to za Ciebie, a import YAML przyjmuje typ wyeksportowany z AWX. Plik może mieć dowolną nazwę i leżeć w dowolnym folderze repozytorium:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Klucz | Znaczenie |
|---|---|
| `name`, `description` | Nazwa pokazywana w oknie dodawania i opcjonalny opis |
| `inputs.fields` | O co pyta poświadczenie. `type` to `string` (domyślnie) lub `boolean`; `secret`, `multiline`, `choices`, `default` i `help_text` są opcjonalne |
| `inputs.required` | Pola, które nie mogą pozostać puste |
| `injectors` | Co zadanie dostaje oprócz wartości, zobacz [Co dostaje zadanie](#what-a-job-gets) |

---

## Co dostaje zadanie

Playbook zawsze dostaje wartości pod nazwą, którą formularz nadaje poświadczeniu: w przykładzie `{{ snow.host }}`. Typ może dodać jeszcze trzy rzeczy:

| Część | Co daje | Runnery |
|---|---|---|
| `extra_vars` | Zmienne playbooka | Wszystkie |
| `env` | Zmienne środowiska playbooka | Tylko AnsibleForms |
| `file` | Pliki, prywatne dla zadania i usuwane po jego zakończeniu | Tylko AnsibleForms |

W ich tekstach `{{ host }}` to wartość pola, a `{{ tower.filename }}` to ścieżka pliku, lub `{{ tower.filename.ca }}` dla pliku `template.ca`. Plik może podawać ścieżkę innego pliku. Na runnerze AWX, Semaphore, Rundeck lub Jenkins zadanie działa bez zmiennych środowiskowych i plików, a jego wyjście o tym mówi.

---

## Warto wiedzieć

Te reguły zapobiegają uruchomieniu zadania z niewłaściwym logowaniem:

- **Sekrety**: tajne pola są przechowywane zaszyfrowane, nigdy więcej niepokazywane i maskowane w wyjściu zadania, bez względu na nazwę.
- **Używanego typu** nie można przemianować ani usunąć, a jego repozytorium nie można usunąć ani wyłączyć.
- **Zadanie zatrzymuje się** i podaje powód, gdy typu już nie ma, wymagane pole nie ma wartości albo dwa jego poświadczenia ustawiają tę samą zmienną na różne wartości.
- **Odrzucane zmienne**: typ nie może ustawiać tych, które zmieniają działanie playbooka lub aplikacji, takich jak `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` lub własnych zmiennych aplikacji.
- **Typy z AWX**: filtry i `{% if %}` nie są obsługiwane; typ, który je zawiera, jest odrzucany z komunikatem.
- **Magazyny sekretów**: własne poświadczenie przechowuje swoje wartości i nie czyta ich z [magazynu sekretów](../secret-stores/).
- **Starszy runner**, sprzed 7.15.0, odrzuca tylko zadania, które potrzebują zmiennych środowiskowych lub plików.
- **Utracony runner**: gdy wznawiasz playbook, którego runner został utracony, jego pliki powstają na nowo pod nowymi ścieżkami. Za każdym razem używaj zmiennej typu, a nie kopii ścieżki zachowanej przez `set_fact`.
{% endraw %}
