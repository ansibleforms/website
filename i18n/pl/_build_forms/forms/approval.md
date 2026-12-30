---
layout: default
title: "Punkty zatwierdzenia"
parent: "Pliki formularzy"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# Punkty zatwierdzenia
{: .no_toc }

Wstrzymanie zadania, dopóki ktoś go nie zatwierdzi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Jak to działa

Punkt zatwierdzenia wstrzymuje zadanie w swoim miejscu formularza, dopóki zatwierdzający nie udzieli odpowiedzi:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Zatwierdzanie własnego zadania

Od wersji 7.3.0 użytkownik, który uruchomił zadanie, nie może go zatwierdzić, nawet jeśli ma jedną z ról zatwierdzenia, więc potrzebna jest druga osoba; administrator zawsze może zatwierdzać, także własne zadania. Uruchamiający, który jest jednym z zatwierdzających, nadal może odrzucić własne zadanie, aby je wycofać. Ustaw `allowSelf: true`, jeśli może je także zatwierdzić, na przykład w formularzu testowym:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Zatwierdzający i etapy

Od wersji 7.12.0 zatwierdzenie wskazuje zatwierdzających przez `roles`, `groups` (`<type>/<group>`) i `users` (`<type>/<username>`), dowolne z tych trzech. Typ to `local`, `ldap`, `entraid` lub `oidc`, a sama nazwa oznacza lokalnego użytkownika lub grupę. Zatwierdzenie, które nie wskazuje nikogo, czeka na admina. Z `stages` zatwierdzenie przebiega po kolei: każdy etap ma własnych zatwierdzających, `required`, `timeout` i `onTimeout` oraz opcjonalnie własne `title`, `notifications` i `channels`. Następny etap zaczyna się, gdy poprzedni zostanie zatwierdzony; odrzucenie na dowolnym etapie kończy zadanie. Lider zespołu, potem 2 z 3 DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Kto zatwierdził jeden etap, nie może zatwierdzić późniejszego, więc każdy etap wymaga innej osoby; ustaw `allowSameApprover: true`, aby na to pozwolić. Admin zawsze może. Strona zadania pokazuje etapy jako łańcuch, z głosami bieżącego etapu i tym, kto jeszcze musi zdecydować. Formularz z jednym zatwierdzeniem bez `stages` działa jak dotąd, jako jeden etap.

W projektancie sekcja **Wymagaj zatwierdzenia** na karcie **Wizualny** formularza edytuje etapy: **Dodaj etap** dodaje etap, a każdy ma swój tytuł, role, grupy, użytkowników, kworum i limit czasu.

---

## Kilku zatwierdzających

Od wersji 7.12.0 `required` mówi, ile różnych osób musi zatwierdzić zadanie, zanim się uruchomi, domyślnie 1. Tutaj muszą się zgodzić dwaj z DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- Zadanie czeka do tego momentu, a jego wynik liczy głosy: `approved by alice, 1 of 2`.
- Każda osoba głosuje raz. Głos delegata liczy się na konto osoby, którą zastępuje.
- Jedno odrzucenie wystarczy do odmowy, niezależnie od tego, ile osób zatwierdziło wcześniej.
- Admin liczy się jako jeden zatwierdzający.
- `required` większe niż liczba `users`, bez ról i grup, jest odrzucane przy zapisie formularza: takie zatwierdzenie nigdy nie mogłoby się powieść.

Z `stages` każdy etap ma własne `required`.

---

## Limit czasu

Od wersji 7.12.0 `timeout` mówi, ile sekund zadanie czeka na zatwierdzenie, a `onTimeout`, co dzieje się potem: `reject`, domyślnie, lub `approve`. To zadanie jest odrzucane po dobie:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Bez `timeout` lub z wartością `0` zadanie czeka, aż ktoś zdecyduje, albo, od wersji 7.14.0, do limitu czasu instancji, jeśli go ma.
- Przy `required` większym niż 1 decyduje `onTimeout`, bez względu na to, ile osób do tego czasu zatwierdziło.
- Z `stages` każdy etap ma własny limit; etap zatwierdzony przez upływ czasu rozpoczyna następny.
- Mówi o tym wynik zadania: `expired after 86400 seconds` lub `automatically approved after 86400 seconds`. To nie jest głos.
- Informuje o tym [powiadomienie](../notifications/jobs.html) z `onEvent: [timeout]`.

Od wersji 7.14.0 admin może ustawić limit czasu w godzinach dla każdego zatwierdzenia bez własnego `timeout`: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), w **Ustawienia > System > Zadania**, na karcie **Limity**. Domyślnie wynosi `0`, co nie ustawia limitu.

- Zadanie, które czeka tak długo, jest odrzucane, a jego wynik mówi `expired after 48 h (APPROVAL_MAX_HOURS)`. Wysyłane jest też zdarzenie `timeout`.
- Zatwierdzenie z `timeout` zachowuje go, krótszy lub dłuższy, wraz z jego `onTimeout`.
- Z `stages` każdy etap bez `timeout` liczy czas od własnego początku.
- Zmiana działa bez restartu, także dla zadań, które już czekają.

[Proces systemowy](../jobs/system-tasks.html) **Zakończ wygasłe akceptacje** sprawdza oba co minutę.

---

## Kto głosował

Od wersji 7.12.0 każdy głos jest zachowywany: kto zatwierdził lub odrzucił, kiedy, za kogo, oraz opcjonalny komentarz. Strona zadania pokazuje je w **Głosy**, a pozostają one także po wyczyszczeniu zadania. Zobacz [Kto głosował](../profile/approvals/answering.html#who-voted).

---

## W workflow

[Workflow](../workflows/running.html#approvals) prosi o zatwierdzenie w swoich węzłach zatwierdzenia, z zatwierdzającymi, etapami i kanałami z `approval` swojego formularza. Węzeł może ustawić własną wymaganą liczbę głosów i własny limit czasu.

---

## Prośba w Slack, Teams, Telegram lub pocztą

Zatwierdzenie wysyła swoją prośbę na adresy e-mail z `notifications` i do [kanałów powiadomień](../notification-channels.html) z `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

Od wersji 7.12.0 wiadomość ma **Zatwierdź** i **Odrzuć**. Przyciski głosują w samym Slacku, gdy kanał używa [aplikacji Slack](../notification-channels/slack.html#voting-from-slack), a z webhooka Slack, Microsoft Teams, Telegram i poczty otwierają przegląd zadania w AnsibleForms. Zobacz [Prośby o zatwierdzenie](../notifications/approvals.html).

---

## Delegacja

Od 7.12.0 nieobecny użytkownik przekazuje swoje zatwierdzenia innemu użytkownikowi, grupie lub roli na pewien czas, w **Profil > Zatwierdzenia** (zobacz [Zatwierdzenia](../profile/approvals.html)). Od pierwszego do ostatniego dnia delegat zatwierdza lub odrzuca za niego na każdym etapie, który go wskazuje, a głosy zadania to pokazują: `approved by john, for ldap/maria`.

- Przy grupie lub roli głosować może każdy członek grupy lub każdy z rolą, sprawdzane w chwili głosowania.
- Jego głos mówi, przez którą: `approved by john (ldap/DBAs), for ldap/maria`.
- Użytkownik liczy się raz w `required` etapu, niezależnie od tego, czy głosuje on, czy jego delegat.
- Delegat nigdy nie zatwierdza za użytkownika, który uruchomił zadanie, chyba że ustawiono `allowSelf`, ale może je za niego odrzucić.
- Delegat nie może przekazać dalej tego, co mu delegowano, a zablokowany użytkownik ani nie deleguje, ani nie jest delegatem.

---

## Atrybuty

Atrybuty punktu zatwierdzenia:

<table>
  <thead>
    <tr>
      <th>Atrybut</th>
      <th>Komentarze</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Przykłady

Przykładowe punkty zatwierdzenia w YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
