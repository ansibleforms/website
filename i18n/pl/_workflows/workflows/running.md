---
layout: default
title: "Uruchamianie workflow"
nav_order: 4
translated_from: e7891abb83b04d3aa2070ca755fe5d694cc40a13
---

# Uruchamianie workflow
{: .no_toc }

Uruchom workflow z formularza i śledź go na stronie zadań
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Formularz

Formularz [typu `workflow`](../forms/workflow.html) uruchamia workflow wskazany przez `workflow:`, tak jak playbook: przez jego **plik** w folderze workflow, z podfolderami (`team/deploy-app.yml`), albo przez **nazwę** workflow wewnątrz pliku (`deploy-app`):

```yaml
- name: Deploy the app
  type: workflow
  workflow: team/deploy-app.yml
  roles:
    - admin
  fields:
    - name: app_name
      type: text
      default: orders-api
```

Pola formularza trafiają do każdego węzła jako extra vars, podobnie jak jego [`credentials`](../forms/workflow.html#workflow_credentials), pod nazwami, które nadaje im formularz, tak jak w formularzu wieloetapowym trafiają do jego kroków:

```yaml
- name: Provision NAS storage
  type: workflow
  workflow: nas.yml
  credentials:
    ontap: ontap_automation   # every node's playbook gets `ontap`
```

Własne poświadczenia węzła, ustawione w pliku workflow, trafiają do jego playbooka pod własną nazwą i wygrywają przy nazwie używanej przez oba. Na karcie Wizualny formularza w projektancie **Workflow** to lista plików workflow projektanta.

Sama nazwa pliku zostanie znaleziona także w podfolderze, jeśli ma ją tylko jeden plik. Dwa workflowy o tej samej nazwie blokują formularz, który wskazuje workflow po nazwie, a projektant ostrzega przy zapisywaniu drugiego: zmień nazwę jednego z nich albo wskaż jego plik. Pliku, który zawiera kilka workflowów, nie można wskazać samego: podaj nazwę workflow, który ma działać. Workflow, którego nie da się znaleźć, kończy zadanie błędem, z powodem w wyniku.

---

## Zadanie

Zadanie workflow działa na kontrolerze, a każdy węzeł playbooka działa jako osobne zadanie, podrzędne wobec zadania workflow, tak jak kroki formularza wieloetapowego: playbook projektanta na runnerze AnsibleForms albo, dla węzła z `runner:`, szablon lub zadanie tego runnera na AWX, AAP, Ascender, Semaphore, Rundeck lub Jenkins (zobacz [Gdzie działa węzeł](designer.html#where-a-node-runs)). Strona zadania rysuje workflow na żywo: każdy węzeł pokolorowany według stanu, połączenia, które zadziałały, i węzły, które się nie uruchomią. Informacje na górze wskazują workflow zamiast playbooka.

- **Kliknij węzeł**, który się zakończył, aby otworzyć jego wynik w oknie dialogowym.
- **Wynik** zawiera wynik każdego węzła pod banerem `WORKFLOW NODE [identifier] (status) #n`, w kolejności, w jakiej węzły się zakończyły. Pod nim połączenie warunkowe, które nie zadziałało, podaje przyczynę, na przykład `skipping: [deploy-prod] target_env ≠ prod`.
- **Pokaż extravars** i **Pokaż artefakty**, w nagłówku każdego węzła w wyniku i w oknie dialogowym otwieranym z grafu, pokazują własne extravars i artefakty tego węzła (`{}`, gdy ich nie ma), jako JSON lub YAML, z przyciskiem Kopiuj.

Extravars węzła zawierają to, co przekazały mu wcześniejsze węzły, a jego artefakty to, co jego playbook zebrał przez `set_stats`. Oba przyciski zależą od [opcji ról](../repositories/role-options.html) `showExtravars` i `showArtifacts`. Te same dane zwraca `GET /api/v2/job/{id}/node/{nodeId}`, dla każdego, kto może widzieć zadanie.

Zadanie kończy się błędem, gdy węzeł zakończył się błędem i nic go nie obsłużyło, zgodnie z zasadą AWX; w przeciwnym razie kończy się sukcesem.

---

## Zatwierdzenia

Węzeł zatwierdzenia wstrzymuje zadanie workflow, dopóki ktoś nie udzieli odpowiedzi. Gdy workflow dochodzi do węzła zatwierdzenia, stan zadania zmienia się na **Oczekuje na zatwierdzenie**: widać to przy dzwonku i na stronie zadania, tak jak w przypadku [punktu zatwierdzenia](../forms/approval.html) formularza. Nazwa węzła jest tytułem zatwierdzenia, a jego opis komunikatem; reszta pochodzi z `approval` formularza:

- jego `roles`, a od wersji 7.12.0 także `groups` i `users`, decydują, kto może je zatwierdzić lub odrzucić, a `allowSelf`, czy uruchamiający także może je zatwierdzić;
- jego `required`, `timeout` i `onTimeout` (od wersji 7.12.0) mówią, ile osób musi zatwierdzić i jak długo czeka, chyba że węzeł ustawia własne `required_approvals`, `timeout` i `on_timeout` (zobacz [Typy węzłów](file.html#node-types)); bez żadnego z nich obowiązuje, od wersji 7.14.0, [limit czasu](../forms/approval.html#a-time-limit) instancji;
- jego `stages` (od wersji 7.12.0) obowiązują w każdym węźle zatwierdzenia, a wymagana liczba głosów i limit czasu samego węzła nie są wtedy używane;
- do jego `notifications` i `channels` wysyłana jest prośba.

Formularz workflow bez `approval` również wstrzymuje zadanie na węźle zatwierdzenia, ale wtedy zatwierdzić je może tylko administrator. Zadanie workflow czeka naraz na jedno zatwierdzenie: inne osiągnięte w tym czasie węzły zatwierdzenia ustawiają się za nim w kolejce, a pozostałe gałęzie działają dalej.

- **Zatwierdzone**: węzeł kończy się sukcesem, a workflow idzie dalej połączeniami *przy sukcesie*.
- **Odrzucone**: węzeł kończy się błędem, a workflow idzie dalej połączeniami *przy błędzie*.
- **Upływ limitu czasu** bez odpowiedzi także kończy węzeł błędem albo sukcesem, gdy jego limit czasu zatwierdza.

---

## Przerywanie

**Przerwij** w działającym zadaniu workflow zatrzymuje je: działające zadania węzłów są przerywane, nic więcej nie startuje, a zatwierdzenie, na które czeka, jest anulowane. Od wersji 7.14.0 zadanie workflow czekające na zatwierdzenie też ma **Przerwij**, dla tych, którzy mogą [przerwać zadanie](../jobs/actions.html#abort-a-job), a nie dla kogoś, kto może je tylko zatwierdzić; do wersji 7.13 poproś o odrzucenie zatwierdzenia albo przerwij zadanie przez [API](../api/jobs.html). Aby wstrzymać workflow, a nie go zatrzymać, [użyj pauzy](../jobs/pausing.html) (od wersji 7.10.0): jego działające węzły dobiegają końca i nic więcej nie startuje, dopóki nie zostanie wznowiony.

---

## Ponowne uruchomienie od nieudanego węzła

Od wersji 7.7.0 zadanie workflow, które się nie powiodło, można uruchomić ponownie od nieudanego węzła, z przeniesieniem węzłów zakończonych sukcesem. **Uruchom zadanie ponownie** na stronie zadania ma wtedy strzałkę z **Od pierwszego węzła**, pełnym ponownym uruchomieniem, i **Od nieudanego węzła**. Nowe zadanie przechodzi to samo zatwierdzenie, weryfikację uruchomienia i uprawnienia co każde [ponowne uruchomienie](../jobs/actions.html#relaunch-a-job):

- **Węzły zakończone sukcesem** niczego nie uruchamiają. Graf pokazuje je wyszarzone, *z poprzedniego uruchomienia*, a wynik ma dla każdego baner `WORKFLOW NODE [identifier] (successful) #n carried over`, bez wyniku węzła do otwarcia.
- **To, co przekazały**, nadal trafia do węzłów po nich: ich artefakty z `set_stats` są zapisane z zadaniem i przekazywane dalej.
- **Przebieg zaczyna się** od nieudanego węzła (lub węzłów) i idzie dalej połączeniami workflow, jak przy pierwszym uruchomieniu.
- **Strona zadania** pokazuje zadanie, które uruchomiono ponownie, jako **ponowienie**, **Węzeł z błędem** jako **uruchomione ponownie od** oraz jego **oczekujące węzły**. Jego wynik zaczyna się od `ok: [Relaunch of job N from its failed node: 2 node(s) carried over]`.

Zadanie workflow AnsibleForms oferuje **Od nieudanego węzła** tylko wtedy, gdy spełnione są wszystkie te warunki; w przeciwnym razie **Uruchom zadanie ponownie** jest zwykłym przyciskiem:

| Warunek | Dlaczego |
|---|---|
| Zadanie nie powiodło się, z węzłem nieudanym i węzłem zakończonym sukcesem | Bez węzła do przeniesienia jest to pełne ponowne uruchomienie |
| Zadanie działało w wersji 7.7.0 lub nowszej | Od wersji 7.7.0 zadanie workflow zapisuje każdy węzeł tak, jak się zakończył, z tym, co przekazał dalej |
| Workflow jest taki sam jak wtedy, gdy zadanie działało | Zadanie zapisuje jego hash: zmieniony węzeł, połączenie, extra var lub nazwa daje tylko pełne ponowne uruchomienie |

Zadanie workflow, które działało na Ascender, używa własnego ponownego uruchomienia nieudanych węzłów przez Ascender, które tak samo przenosi węzły zakończone sukcesem. AWX i AAP nie mają takiego ponownego uruchomienia, więc ich zadania workflow oferują tylko pełne ponowne uruchomienie, tak jak zadania wieloetapowe.
