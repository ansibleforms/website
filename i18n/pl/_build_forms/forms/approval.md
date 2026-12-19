---
layout: default
title: Punkty zatwierdzenia
parent: "Typy formularzy"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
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

Od wersji 7.3.0 użytkownik, który uruchomił zadanie, nie może go zatwierdzić, nawet jeśli ma jedną z ról zatwierdzenia, więc potrzebna jest druga osoba; administrator zawsze może zatwierdzać, także własne zadania. Uruchamiający nadal może odrzucić (wycofać) własne zadanie. Ustaw `allowSelf: true`, jeśli on także może je zatwierdzić, na przykład w formularzu testowym:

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

Od 7.12.0 zatwierdzenie wskazuje zatwierdzających przez `roles`, lokalne `groups` (`local/<group>`) i `users` (`<type>/<username>`, sama nazwa oznacza użytkownika lokalnego), dowolne z tych trzech. Z `stages` zatwierdzenie przebiega po kolei: każdy etap ma własnych zatwierdzających, `required`, `timeout` i `onTimeout` oraz opcjonalny `title`. Następny etap zaczyna się, gdy poprzedni zostanie zatwierdzony; odrzucenie na dowolnym etapie kończy zadanie. Lider zespołu, potem 2 z 3 DBA:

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

Kto zatwierdził jeden etap, nie może zatwierdzić późniejszego, więc każdy etap wymaga innej osoby; ustaw `allowSameApprover: true`, aby na to pozwolić. Strona zadania pokazuje etapy jako łańcuch, z głosami bieżącego etapu i tym, kto jeszcze musi zdecydować. Formularz z jednym zatwierdzeniem bez `stages` działa jak dotąd, jako jeden etap.

W projektancie sekcja **Wymagaj zatwierdzenia** na karcie **Wizualny** formularza edytuje etapy: **Dodaj etap** dodaje etap, a każdy ma swój tytuł, role, grupy, użytkowników, kworum i limit czasu.

---

## Delegacja

Od 7.12.0 nieobecny użytkownik przekazuje swoje zatwierdzenia innemu użytkownikowi, grupie lub roli na pewien czas, w **Profil > Zatwierdzenia** (zobacz [Zatwierdzenia](../profile/approvals.html)). Od pierwszego do ostatniego dnia delegat zatwierdza lub odrzuca za niego na każdym etapie, który go wskazuje, a głosy zadania to pokazują: `approved by john, for ldap/maria`.

- Przy grupie lub roli głosować może każdy członek grupy lub każdy z rolą, sprawdzane w chwili głosowania.
- Jego głos mówi, przez którą: `approved by john (ldap/DBAs), for ldap/maria`.
- Użytkownik liczy się raz w `required` etapu, niezależnie od tego, czy głosuje on, czy jego delegat.
- Delegat nigdy nie głosuje za użytkownika, który uruchomił zadanie, chyba że ustawiono `allowSelf`.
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
        {% if var.required==true %}<span class="af-required"> / wymagane</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unikalne</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">dodano w wersji {{var.version}}</span>{% endif %}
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Definicja w YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
