---
layout: default
title: Powiadomienia o zadaniach
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 3d9a2cbe6c19b1cc023a11194db461216b4162ba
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

W `channels` można też wskazać kanał pocztowy. Mail do `recipients` idzie wtedy przez ten serwer zamiast przez domyślny, co pasuje do formularza, którego maile muszą wychodzić przez określony przekaźnik.

---

## Kiedy jest wysyłane

Kiedy, mówią dwie listy, a formularz potrzebuje co najmniej jednej z nich.

`onStatus` działa, gdy zadanie się kończy:

- `success`, `failed` lub `aborted`, wynik zadania;
- `warning`, zadanie, które się zakończyło, ale [wymaga uwagi](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (od 7.12.0), zadanie, które zakończyło się ze statusem success, warning lub failed i coś zmieniło na hoście; wiadomość wymienia zmienione hosty;
- `any`, każde zakończenie.

`onEvent` działa, gdy coś dzieje się z zadaniem po drodze:

- `launch` i `relaunch`, gdy startuje lub startuje ponownie;
- `approve` i `reject`, gdy zapada decyzja o jego zatwierdzeniu, oraz `timeout`, gdy zdecydował o nim limit czasu zatwierdzenia;
- `delete`, gdy zadanie zostaje usunięte;
- `any`, każde z nich.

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

Nazwa kanału, który nie istnieje, albo wyłączony kanał czatu lub webhook jest pomijany, a dziennik serwera to odnotowuje. Wyłączony kanał pocztowy nie jest pomijany: mail idzie zamiast tego przez domyślny kanał pocztowy, co dziennik również odnotowuje. Wiadomość, której nie da się wysłać, trafia do dziennika i nigdy nie powoduje niepowodzenia zadania.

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
        {% if var.choices.size > 0 %}
        <div>
          <strong>Opcje:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (domyślnie)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Definicja w YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
