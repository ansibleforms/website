---
layout: default
title: "Sitzungen und Tokens"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sitzungen und Tokens
{: .no_toc }

Wie lange eine Anmeldung und ein API-Token gelten und was sie vorzeitig beendet
{: .fs-6 .fw-300 }

---

Für Administratoren: Legen Sie fest, wie lange Benutzer angemeldet bleiben, und erfahren Sie, wie Sie eine Sitzung oder ein Token sofort beenden.

---

## Was Zugriff gibt

Alles, was AnsibleForms aufruft, zeigt ein Token vor, und davon gibt es drei Arten:

| Token | Wer es verwendet | Wie lange es gilt |
|---|---|---|
| Eine **Sitzung** | Ein Browser, nach einer Anmeldung | Solange sie verwendet wird; standardmäßig `24h` ohne Verwendung, siehe [Browser-Sitzungen](sessions-and-tokens/sessions.html) |
| Ein **API-Token** | Ein Skript, eine Pipeline oder ein KI-Agent, als der Benutzer, der es erstellt hat | Die bei der Erstellung gewählten Tage, standardmäßig höchstens `90`, oder unbegrenzt, siehe [API-Token](sessions-and-tokens/api-tokens.html) |
| Ein **Token Ihres Identitätsanbieters** | Eine Integration, die das Token ihres Benutzers bereits hat, ab 7.10.0 | So lange, wie der Anbieter es festlegt, siehe [JWT-Authentifizierung](authentication/jwt.html) |

AnsibleForms signiert die ersten beiden mit einem Schlüssel und führt eine Liste der beendeten, die alle App-Knoten teilen. So lässt sich eine Sitzung oder ein API-Token jederzeit vor dem Ablauf beenden.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Browser-Sitzungen](sessions-and-tokens/sessions.html) | Wie eine Sitzung bestehen bleibt, wie lange sie dauert und wann eine neue Rolle sie erreicht |
| [API-Token](sessions-and-tokens/api-tokens.html) | Wer eines erstellen darf, wie lange es gilt und wessen Rollen es hat |
| [Vorzeitig beenden](sessions-and-tokens/ending.html) | Einen Benutzer abmelden, ein Token widerrufen oder alle Sitzungen auf einmal beenden |
| [Der Signaturschlüssel](sessions-and-tokens/signing-key.html) | Der Schlüssel hinter jedem Token, auf einem Knoten oder mehreren |
| [Fehlerbehebung](sessions-and-tokens/troubleshooting.html) | Zu früh abgemeldete Benutzer und Skripte, die 401 als Antwort erhalten |
