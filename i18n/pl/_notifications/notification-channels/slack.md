---
layout: default
title: "Slack"
parent: "Kanały"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: bfe1e7a09fb89a8eabaa7c04bcea1c40e961a4b7
---

# Slack
{: .no_toc }

Wiadomość na kanale Slack, przez przychodzący webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Do czego służy

Kanał Slack publikuje wiadomości na jednym kanale twojego workspace Slack, na przykład `#ops`: nieudany nocny przebieg łatek albo prośbę o zatwierdzenie, na którą zespół może odpowiedzieć z telefonu. AnsibleForms publikuje przez przychodzący webhook, tajny adres, który Slack daje ci dla tego kanału, więc Slack nigdy nie musi łączyć się z AnsibleForms.

Publikuje na jeden z dwóch sposobów, określony przez **Dostarczanie**. **Webhook przychodzący** jest najprostszy: jego przyciski Zatwierdź i Odrzuć otwierają AnsibleForms, gdzie zatwierdzający potwierdza. **Aplikacja Slack**, od 7.12.0, pozwala zatwierdzającym głosować w samym Slacku, jak wyjaśnia [Głosowanie ze Slacka](#voting-from-slack).

---

## Tworzenie webhooka w Slacku

Przychodzący webhook należy do aplikacji Slack, którą tworzysz raz dla swojego workspace:

1. Na [api.slack.com/apps](https://api.slack.com/apps) wybierz **Create New App**, potem **From scratch**, i wskaż swój workspace.
2. W **Incoming Webhooks** włącz **Activate Incoming Webhooks**.
3. Wybierz **Add New Webhook to Workspace**, wskaż kanał, na przykład `#ops`, i zezwól.
4. Skopiuj URL webhooka. Zaczyna się od `https://hooks.slack.com/services/`.

Każdy kanał Slack potrzebuje własnego webhooka: dla `#ops` i `#dba-approvals` dodaj dwa webhooki i dwa kanały w AnsibleForms.

---

## Dodawanie

W **Połączenia > Powiadomienia** wybierz **Dodaj kanał powiadomień**, nadaj mu nazwę, na przykład `ops-slack`, i wybierz typ **Slack**. W kroku **Dostarczanie** (od wersji 7.12.0) pozostaw **Webhook przychodzący**. Krok **Webhook** pyta o jedno, pole **Webhook**: wklej skopiowany URL.

Każdy, kto zna ten adres, może publikować na twoim kanale, więc AnsibleForms traktuje go jako sekret: jest przechowywany zaszyfrowany i po zapisaniu nigdy więcej nie jest pokazywany. Aby go zmienić, wklej nowy.

---

## Co publikuje

Każda wiadomość ma pogrubiony tytuł, tekst i przyciski pod nim:

- [Powiadomienie o zadaniu](../notifications/jobs.html) ma jeden przycisk, do zadania.
- [Prośba o zatwierdzenie](../notifications/approvals.html) ma, od 7.12.0, **Zatwierdź**, **Odrzuć** i **Otwórz zadanie**. Zatwierdź i Odrzuć otwierają przegląd zadania w AnsibleForms z gotowym wyborem; zatwierdzający wciąż potwierdza go tam, po zalogowaniu, jeśli trzeba.
- Gdy etap zatwierdzenia zostanie rozstrzygnięty, przychodzi krótka wiadomość uzupełniająca, na przykład "Job 42: approved by maria at 10:42", z przyciskiem do zadania (od 7.12.0). Wiadomości opublikowanej przez webhook nie da się potem zmienić, więc z wiadomości uzupełniającej kanał dowiaduje się o wyniku.

Bez wartości w polu **Publiczny główny adres URL** (**System > Ogólne**, karta **Serwer**) wiadomości nie mają przycisków, bo nie ma adresu, do którego mogłyby prowadzić. Pozostają tylko przyciski zatwierdzania i odrzucania z aplikacji Slack, bo głosują w Slacku.

---

## Jako kod

W repozytorium lub w config seed webhook pochodzi ze zmiennej środowiskowej, więc nigdy nie trafia do git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Zobacz [Jako kod](../notifications/as-code.html).

---

## Testowanie

**Wyślij test**, na stronie kanału lub w menu jego wiersza, publikuje wiadomość testową na kanale Slack. Test używa kanału w zapisanej postaci, więc najpierw zapisz zmiany, i działa też dla wyłączonego kanału. Gdy się nie powiedzie, okno podaje powód.

---

## Głosowanie ze Slacka

Od wersji 7.12.0 kanał Slack może publikować przez aplikację Slack zamiast przez webhook. Jego prośby o zatwierdzenie mają wtedy przyciski **Zatwierdź** i **Odrzuć**, które głosują w samym Slacku, gdy Slack poprosi zatwierdzającego o potwierdzenie. Wiadomość jest zmieniana przy każdym głosie, na przykład "Approved by maria at 10:42. 1 of 2 approvals.", i traci przyciski, gdy etap zostanie rozstrzygnięty.

Nic z internetu nie musi łączyć się z AnsibleForms. To AnsibleForms otwiera połączenie ze Slackiem (Slack nazywa to Socket Mode), a kliknięcia wracają przez nie.

### Tworzenie aplikacji Slack

1. Na [api.slack.com/apps](https://api.slack.com/apps) wybierz **Create New App**, potem **From an app manifest**, i wskaż swój workspace.
2. Wklej poniższy manifest i utwórz aplikację.
3. W **Basic Information** utwórz **App-Level Token** z zakresem `connections:write`. Zaczyna się od `xapp-`.
4. W **Install App** zainstaluj ją w swoim workspace i skopiuj **Bot User OAuth Token**. Zaczyna się od `xoxb-`.
5. Na kanale Slack zaproś bota poleceniem `/invite @AnsibleForms`, a potem skopiuj ID kanału z dołu jego szczegółów, na przykład `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Utwórz jedną aplikację Slack dla każdej instancji AnsibleForms. Slack przekazuje każde kliknięcie tylko jednemu połączeniu aplikacji, więc instancja testowa i produkcyjna dzielące jedną aplikację gubiłyby kliknięcia.

### Dodawanie w AnsibleForms

Najpierw zapisz każdy token w poświadczeniu typu **api** w **Połączenia > Poświadczenia**, z tokenem jako hasłem: jedno dla tokenu bota, jedno dla tokenu aplikacji. Potem dodaj kanał z typem **Slack** i dostarczaniem **Aplikacja Slack**. Pyta on o poświadczenie **Token bota** i poświadczenie **Token aplikacji**, a potem o **ID kanału**.

Po zapisaniu strona kanału pokazuje jego **Połączenie**: nawiązane albo powód, dla którego go nie ma. **Wyślij test** sprawdza oba tokeny i publikuje wiadomość testową, więc bot, którego nie zaproszono na kanał, od razu wychodzi na jaw.

### Kto głosuje

Osoba, która klika, to użytkownik AnsibleForms z tym samym adresem e-mail co jej konto Slack: użytkownik lokalny albo użytkownik z katalogu lub jednokrotnego logowania, który już kiedyś zalogował się do AnsibleForms. Jej głos liczy się jak oddany w aplikacji: obowiązują zatwierdzający danego zatwierdzenia, delegacje, wymagana liczba zatwierdzeń i zasada, że zgłaszający nie zatwierdza własnego zadania. Mówi o tym wynik zadania, na przykład "approved by maria, in Slack".

Gdy kliknięcie nie może zostać policzone, tylko osoba, która kliknęła, widzi w Slacku dlaczego: jej e-mail nie pasuje do żadnego użytkownika, ma go kilku użytkowników, osoba nie jest zatwierdzającym tego etapu albo etap jest już rozstrzygnięty.

### Jako kod

Kanał aplikacji Slack wskazuje swoje dwa poświadczenia, tutaj zadeklarowane obok niego, z tokenami w zmiennych środowiskowych:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Kanał aplikacji Slack wywołuje `https://slack.com/api`. Dla innego Slacka, np. GovSlack, ustaw w nim `api_url` na adres jego Web API: nie ma na to pola w aplikacji.
