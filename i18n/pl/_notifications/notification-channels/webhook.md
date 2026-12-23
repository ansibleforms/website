---
layout: default
title: "Webhook"
parent: "Kanały"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Żądanie JSON do dowolnego endpointu HTTP, zbudowane z szablonu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służy

Kanał webhook wysyła żądanie JSON pod dowolny adres internetowy: do systemu zgłoszeń, do czatu innego niż Slack czy Teams albo do własnego skryptu. O tym, jak wygląda JSON, decydujesz szablonem, więc strona odbierająca dostaje pola, których oczekuje. Formularz nocnych łatek może otworzyć zgłoszenie w twoim service desku, gdy jego przebieg się nie powiedzie, wskazując kanał webhook w swoich powiadomieniach.

---

## Dodawanie

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień**, nadaj mu nazwę, na przykład `servicedesk`, i wybierz typ **Webhook**. Następują trzy kroki:

- **Poświadczenia**: **Token bearer**, poświadczenie **api** z [Połączenia > Poświadczenia](../credentials.html), którego hasło jest wysyłane jako `Authorization: Bearer <password>`. Zostaw puste, gdy endpoint nie potrzebuje tokenu.
- **Endpoint**: **Url**, na który idzie żądanie, **Metoda**, domyślnie `POST`, lub `PUT`, oraz **Sprawdzaj certyfikat TLS**, domyślnie włączone. Wyłącz sprawdzanie tylko dla endpointu z certyfikatem samopodpisanym.
- **Treść**: dodatkowe **Nagłówki** jako obiekt JSON, na przykład `{ "X-Source": "ansibleforms" }`, oraz **Treść**, szablon JSON ciała żądania. Zostaw treść pustą, aby wysłać domyślną, pokazaną niżej.

Endpoint ma 10 sekund na odpowiedź ze statusem powodzenia; w przeciwnym razie dziennik podaje, dlaczego się nie udało, a żądanie nie jest wysyłane ponownie.

---

## Szablon

{% raw %}
Treść to JSON z symbolami zastępczymi w podwójnych nawiasach klamrowych, wypełnianymi dla każdej wiadomości:

- `{{title}}` i `{{text}}`: tytuł i tekst powiadomienia.
- `{{status}}` i `{{event}}`: status zadania, na przykład `failed`, i zdarzenie, na przykład `approval`.
- `{{statusMessage}}`: dlaczego zadanie [wymaga uwagi](../jobs/statuses.html#a-job-that-needs-attention), gdy jego status to `warning`; w przeciwnym razie puste (od 7.8.0).
- `{{jobId}}`, `{{form}}` i `{{user}}`: id zadania, jego formularz i użytkownik, który je uruchomił.
- `{{link}}`: link do zadania.
- `{{approveLink}}` i `{{rejectLink}}`: w prośbie o zatwierdzenie [linki Zatwierdź i Odrzuć](../notifications/approvals.html#deciding-from-the-message); w przeciwnym razie puste (od 7.12.0).

Symbol zastępczy, który jest całym ciągiem JSON, na przykład `"{{text}}"`, jest zastępowany wartością jako JSON. Wewnątrz dłuższego ciągu jego tekst jest escapowany dla JSON. Symbol zastępczy, którego aplikacja nie zna, zostaje tak, jak go zapisano. Pusta treść wysyła ten szablon:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Jako kod

W repozytorium lub w config seed kanał wskazuje swoje poświadczenie:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Zobacz [Jako kod](../notifications/as-code.html).

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu jego wiersza, wysyła żądanie testowe do endpointu. Test używa kanału w zapisanej postaci, więc najpierw zapisz zmiany, i działa też dla wyłączonego kanału. Gdy się nie powiedzie, okno podaje powód.
