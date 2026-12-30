---
layout: default
title: "Powiadomienia o zadaniach"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Powiadomienia o zadaniach
{: .no_toc }

Mail lub wiadomość, gdy zadanie się kończy lub coś się z nim dzieje
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służą

Formularz może informować ludzi o przebiegu swoich zadań. Formularz nocnych łatek może na przykład milczeć, gdy wszystko idzie dobrze, a gdy tylko przebieg się nie powiedzie, opublikować wpis na kanale Teams zespołu operacyjnego i wysłać mu mail. Wszystko ustawia się w `notifications` formularza, więc każdy formularz sam decyduje, kto i kiedy się o tym dowie.

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## Kto się dowiaduje

`recipients` to adresy e-mail: każdy dostaje mail. `channels` to nazwy [kanałów powiadomień](../notification-channels.html), które administrator dodał w **Połączenia > Powiadomienia**: Slack, Microsoft Teams, Telegram lub webhook, a każdy z nich dostaje krótką wiadomość z nazwą formularza, zadaniem i tym, co się stało, z linkiem do zadania. Formularz potrzebuje jednego z dwóch albo obu.

W `channels` można też wskazać kanał pocztowy. Mail do `recipients` idzie wtedy przez ten serwer zamiast przez domyślny, co pasuje do formularza, którego maile muszą wychodzić przez określony przekaźnik. Bez `recipients` kanał pocztowy niczego nie wysyła.

Mail o zakończonym zadaniu zawiera wynik zadania; kanały czatu i webhooki dostają tylko krótką wiadomość.

---

## Kiedy jest wysyłane

Kiedy wysyłać, mówią dwie listy: `onStatus` dla tego, jak zadanie się kończy, `onEvent` dla tego, co dzieje się z nim po drodze. Bez `onStatus` wysyłane jest każde zakończenie, jak przy `any`, także wtedy, gdy formularz ustawia `onEvent`; pusta lista, `onStatus: []`, nie wysyła żadnego.

`onStatus` działa, gdy zadanie się kończy:

- `success`, `failed` lub `aborted`, wynik zadania;
- `warning`, zadanie, które się zakończyło, ale [wymaga uwagi](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (od 7.12.0), zadanie, które zakończyło się ze statusem success, warning lub failed i coś zmieniło na hoście; wiadomość wymienia zmienione hosty;
- `abandoned` (od 7.14.0), zadanie, które AnsibleForms utracił, bo zniknął jego runner lub węzeł, który je śledził;
- `any`, każde z tych zakończeń.

Odrzucone zadanie nie jest tu zakończeniem, lecz zdarzeniem `reject` poniżej, albo `timeout`, gdy upłynął limit czasu jego zatwierdzenia. Do wersji 7.13 zadanie `abandoned` nie wysyła niczego.

Od wersji 7.14.0 `any` lub brak `onStatus` obejmuje [porzucone zadanie](../jobs/cleanup.html#abandoned-jobs), a `failed` go nie obejmuje. Jego wiadomość jest wysyłana raz, co najmniej 10 minut po porzuceniu zadania i tylko wtedy, gdy nadal jest porzucone: zadanie, które znów jest śledzone i kończy się w tym czasie, wysyła zamiast tego swoje rzeczywiste zakończenie.

`onEvent` działa, gdy coś dzieje się z zadaniem po drodze:

- `launch` i `relaunch`, gdy startuje lub startuje ponownie;
- `approve` i `reject`, gdy zapada decyzja o jego zatwierdzeniu, oraz `timeout`, gdy zdecydował o nim limit czasu zatwierdzenia lub, od wersji 7.14.0, limit czasu instancji (`APPROVAL_MAX_HOURS`);
- `delete`, gdy zadanie zostaje usunięte;
- `any`, każde z nich.

Zatwierdzenie w kilku [etapach](../forms/approval.html#approvers-and-stages) wysyła `approve` raz, gdy zatwierdzony zostaje jego ostatni etap. Krok formularza wieloetapowego może mieć własne `notifications`: wysyłają one jego `launch` i to, jak się zakończył, a zdarzeniami jego zatwierdzenia rządzą `notifications` formularza.

Formularz, który chce wiedzieć o każdej decyzji w swoich zatwierdzeniach oraz o niepowodzeniach, łączy obie listy:

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## Gdy wiadomość nie może wyjść

Nazwa kanału, który nie istnieje, albo wyłączony kanał czatu lub webhook jest pomijany, a dziennik serwera to odnotowuje. Wyłączony kanał pocztowy nie jest pomijany: mail idzie zamiast tego przez domyślny kanał pocztowy, co dziennik również odnotowuje. Żaden mail nie jest wysyłany, dopóki **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**) jest pusty. Wiadomość, której nie da się wysłać, trafia do dziennika i nigdy nie powoduje niepowodzenia zadania.

Maile są budowane z szablonów HTML, które możesz zastąpić własnymi: zobacz [Szablony maili](#mail-templates).

---

## Szablony maili

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Atrybuty

Atrybuty obiektu `notifications`:

<table>
  <thead>
    <tr>
      <th>Atrybut</th>
      <th>Komentarze</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
        {% if var.choices.size > 0 %}
        <div>
          <strong>Opcje:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }} {{ site.data.ui[site.docs_language].default_choice }}</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Domyślnie:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Przykłady

Przykładowe powiadomienia w YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
