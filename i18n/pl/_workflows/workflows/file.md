---
layout: default
title: "Plik workflow"
nav_order: 2
translated_from: b5663bdfc3255e414cf79ae523ba86f8c6d33d9b
---

# Plik workflow
{: .no_toc }

Składnia workflow, typy węzłów i ustawienia uruchamiania każdego węzła
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Gdzie znajdują się pliki workflow

Pliki workflow to pliki YAML w lokalnym folderze workflow i w każdym repozytorium używanym do workflowów.

- **Folder lokalny** to [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), domyślnie `workflows` w folderze trwałym.
- **Repozytorium** z włączonym **Używać do workflowów?** jest odczytywane w całości, więc jego pliki workflow mogą leżeć w dowolnym folderze. Projektant zapisuje je z powrotem do repozytorium, a **Push** wysyła je do repozytorium zdalnego.

Odczytywany jest każdy plik YAML zawierający `controller_workflows` lub `workflow_job_templates`, do sześciu poziomów folderów w głąb, a jeden plik może zawierać kilka workflowów. Plik podaje jeden z tych dwóch kluczy: plik z oboma nie jest odczytywany. Formularz wskazuje workflow po jego `name`, więc nazwy muszą być unikalne: gdy dwa workflowy mają tę samą nazwę, zadanie, które go uruchamia, kończy się błędem z informacją, by zmienić nazwę jednego z nich.

---

## Składnia

Plik workflow zapisuje się w składni eksportu AWX, z workflowami pod `controller_workflows:` i ich węzłami pod `related.workflow_nodes`. Plik wyeksportowany z AWX, pod `workflow_job_templates:`, jest czytany bez zmian:

```yaml
controller_workflows:
  - name: deploy-app
    description: Builds, approves and deploys the application
    extra_vars:
      app_name: orders-api
    related:
      workflow_nodes:
        - identifier: build
          unified_job_template:
            name: build.yaml
            type: job_template
          inventory:
            name: staging
          related:
            credentials:
              - name: deploy-ssh
            success_nodes:
              - identifier: approve
            failure_nodes:
              - identifier: notify
        - identifier: approve
          unified_job_template:
            name: Approve the deploy
            type: workflow_approval_template
            timeout: 3600
          related:
            success_nodes:
              - identifier: deploy
        - identifier: deploy
          unified_job_template:
            name: deploy.yaml
            type: job_template
          inventory:
            name: production
          limit: web
          job_tags: deploy
        - identifier: notify
          unified_job_template:
            name: notify.yaml
            type: job_template
```

Odczytywany jest też kształt z kolekcji `awx.awx`: `workflow_nodes` bezpośrednio pod workflow i nazwy zapisane jako zwykłe ciągi (`inventory: staging`), a nie mapy (`inventory: {name: staging}`).

### Workflow

Wpis workflow ma obok swoich węzłów kilka własnych kluczy:

| Klucz | Co to jest |
|---|---|
| `name` | Nazwa workflow, którą wskazuje `workflow:` formularza |
| `description` | Do czego służy, wyświetlane w projektancie |
| `extra_vars` | Zmienne, które otrzymuje każdy węzeł; wartości formularza mają nad nimi pierwszeństwo |
| `related.workflow_nodes` | Węzły |

### Węzeł

Każdy węzeł ma identyfikator, to, co uruchamia, i swoje połączenia:

| Klucz | Co to jest |
|---|---|
| `identifier` | Id węzła: litery, cyfry, kropki, myślniki, dwukropki i podkreślenia, unikalne w workflow |
| `unified_job_template.type` | Co uruchamia węzeł: zobacz [typy węzłów](#node-types) |
| `unified_job_template.name` | Playbook, workflow, zatwierdzenie lub repozytorium, które uruchamia |
| `related.success_nodes` | Węzły uruchamiane, gdy ten zakończy się sukcesem |
| `related.failure_nodes` | Węzły uruchamiane, gdy ten zakończy się błędem |
| `related.always_nodes` | Węzły uruchamiane, gdy ten się zakończy, w dowolny sposób |
| `related.condition_nodes` | Węzły, które działają, gdy pasuje wartość przekazana przez ten węzeł: zobacz [połączenia warunkowe](#conditional-links) |
| `all_parents_must_converge` | `true`: węzeł czeka, aż zadziałają wszystkie prowadzące do niego połączenia, a nie tylko jedno |

Połączenia muszą prowadzić do przodu: workflow, którego połączenia tworzą pętlę, nie zostanie uruchomiony.

### Połączenia warunkowe

Od wersji 7.12.0 połączenie może też zależeć od tego, co jego węzeł przekazał przez `set_stats`, tak jak połączenia warunkowe Ascender:

```yaml
- identifier: build
  unified_job_template:
    name: build.yaml
    type: job_template
  related:
    condition_nodes:
      - identifier: deploy-prod      # działa, gdy build przekazał target_env: prod
        trigger: success
        artifact_key: target_env
        operator: eq
        expected_value: prod
      - identifier: deploy-test      # działa, gdy przekazał inną wartość
        artifact_key: target_env
        operator: ne
        expected_value: prod
```

Każdy wpis wskazuje węzeł, do którego prowadzi, i swój warunek:

| Klucz | Co to jest |
|---|---|
| `identifier` | Węzeł, do którego prowadzi połączenie; węzeł ma najwyżej jedno połączenie z danym innym węzłem, warunkowe lub nie |
| `trigger` | Wynik, na który czeka: `success` (domyślnie), `failure` lub `always` |
| `artifact_key` | Klucz przekazany przez węzeł, wymagany. Klucz, którego nie przekazał, nigdy nie pasuje, także przy `ne` |
| `operator` | `eq`, równe (domyślnie), lub `ne`, różne |
| `expected_value` | Wartość, odczytywana najpierw jako JSON, więc `true`, `3` lub `["a"]` pasują wraz z typem, a w przeciwnym razie porównywana jako tekst |

Połączenie, którego warunek nie jest spełniony, podaje przyczynę pod swoim węzłem w wyniku, na przykład `skipping: [deploy-prod] target_env ≠ prod`. Węzeł, do którego nie dociera żadne połączenie, się nie uruchamia.

---

## Typy węzłów

Węzeł uruchamia jedną z czterech rzeczy, nazwanych tak jak w AWX:

| Typ | Co uruchamia węzeł |
|---|---|
| `job_template` | Jeden z playbooków projektanta, jako osobne zadanie na runnerze AnsibleForms; albo, z `runner:`, szablon lub zadanie tego runnera |
| `workflow_job_template` | Inny workflow, jako podrzędne zadanie workflow; workflowy można zagnieżdżać do pięciu poziomów |
| `workflow_approval_template` | Zatwierdzenie: zadanie workflow czeka, aż ktoś je zatwierdzi lub odrzuci |
| `project` | Pull wskazanego repozytorium (aktualizacja projektu w AWX) |

Węzeł zatwierdzenia przyjmuje kilka dodatkowych kluczy, w swoim `unified_job_template`:

| Klucz | Co to jest |
|---|---|
| `description` | Wiadomość zatwierdzenia |
| `timeout` | Jak długo czeka, w sekundach; `0` lub brak: `timeout` z zatwierdzenia formularza, a bez niego czeka tak długo, jak trzeba, albo, od wersji 7.14.0, do [limitu czasu](../forms/approval.html#a-time-limit) instancji |
| `required_approvals` | Ilu różnych użytkowników musi zatwierdzić (od wersji 7.12.0); brak: `required` z zatwierdzenia formularza, w przeciwnym razie jeden |
| `on_timeout` | Co robi upływ limitu czasu (od wersji 7.12.0): `approve` albo `deny`, które kończy węzeł błędem; brak: `onTimeout` z zatwierdzenia formularza |

Jedno odrzucenie kończy węzeł błędem, a workflow działa dalej po jego połączeniach. Gdy zatwierdzenie formularza ma etapy, decydują one zamiast tych kluczy (zobacz [Zatwierdzenia](running.html#approvals)).

---

## Ustawienia uruchamiania

Węzeł `job_template` przyjmuje ustawienia węzła AWX, na samym węźle:

| Klucz | Co robi |
|---|---|
| `inventory` | Inwentarz, na którym działa playbook, wskazany z nazwy, jak `inventory:` formularza |
| `related.credentials` | Poświadczenia: każde trafia do playbooka pod własną nazwą, a pierwsze typu *SSH* jest też loginem, którym łączy się ansible. Poświadczenie vault służy tylko do otwierania vaultów |
| `limit` | Uruchamia tylko na tych hostach (`--limit`) |
| `job_tags` | Uruchamia tylko zadania z tymi tagami (`--tags`) |
| `skip_tags` | Pomija zadania z tymi tagami (`--skip-tags`) |
| `verbosity` | Od `0` do `5`: liczba `-v` |
| `diff_mode` | `true`: pokazuje zmiany (`--diff`) |
| `job_type` | `check`: uruchomienie próbne (`--check`); `run` lub brak: rzeczywiste uruchomienie |
| `extra_data` | Zmienne, które otrzymuje ten węzeł, poniżej `extra_vars` workflow i wartości formularza |

Zadanie węzła otrzymuje wartości formularza jako extra vars. Wartości formularza mają pierwszeństwo przed `extra_vars` workflow, które mają pierwszeństwo przed `extra_data` węzła, tak jak odpowiedzi ankiety w AWX.

---

## Własne klucze AnsibleForms

Cztery klucze węzła należą do AnsibleForms, a AWX je ignoruje, dzięki czemu workflow może robić to, co formularz wieloetapowy:

| Klucz | Co robi |
|---|---|
| `runner` | W węźle `job_template` uruchamia szablon lub zadanie tego runnera zamiast playbooka projektanta: AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins. Runner AnsibleForms uruchamia tam playbook węzła. Jeden workflow może je łączyć. |
| `playbook_repository` | W węźle playbooka repozytorium, z którego działa jego playbook, z katalogu głównego, jak `playbookRepository` formularza (od 7.8.0): playbook węzła podaje się wtedy od tego katalogu głównego (`playbooks/site.yml`). `__self__` to repozytorium, w którym jest plik workflowu. Zobacz [Repozytorium we własnym układzie Ansible](../repositories/ansible-layout.html) |
| `if_extra_var` | Węzeł uruchamia się tylko wtedy, gdy ta extra var zadania, na przykład pole formularza, ma wartość `true`, jak `ifExtraVar` kroku formularza wieloetapowego. Gdy warunek nie jest spełniony, węzeł jest pomijany, a to, co następuje po nim, działa jak po sukcesie. Nie dotyczy węzła zatwierdzenia, który zawsze działa. |
| `extra_vars_key` | Węzeł otrzymuje tylko ten klucz extra vars, ze skopiowanym użytkownikiem, jak `key` kroku formularza wieloetapowego |

Na runnerze szablonów `unified_job_template.name` to szablon lub zadanie do uruchomienia, a `limit`, `job_tags`, tryb check i tryb diff węzła są przekazywane tak, jak przekazałby je formularz typu tego runnera. `verbosity` powyżej `0` włącza `verbose` formularza, a `skip_tags` nie jest przekazywany. Tylko runner AWX (AWX, AAP lub Ascender) otrzymuje inwentarz węzła, a poświadczenia jako swoje poświadczenia AWX; Semaphore, Rundeck i Jenkins otrzymują poświadczenia jako `credentials` formularza.
