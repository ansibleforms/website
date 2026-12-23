---
layout: default
title: "Zustimmungen"
parent: "Haftungsausschluss"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Zustimmungen
{: .no_toc }

Wer welche Version akzeptiert hat, und einige Benutzer erneut fragen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: der Nachweis der Antwort jedes Benutzers, für ein Audit oder um erneut zu fragen.

---

## Wer akzeptiert hat

Der Tab **Zustimmungen** der [Seite einer Version](versions.html#a-versions-page) listet sie auf, die neuesten zuerst:

| Spalte | Bedeutung |
|---|---|
| **Benutzer** | Der Benutzername |
| **Anmeldung** | Wie er sich angemeldet hat: Lokal, LDAP, Microsoft Entra ID oder OpenID Connect |
| **Akzeptiert** | Wann |
| **IP-Adresse** | Von wo |
| **Browser** | Sein Browser |

Die Liste lässt sich exportieren, wie jede Tabelle. Hinter einem Reverse Proxy setzen Sie `TRUST_PROXY`, damit die Adresse die des Benutzers ist und nicht die des Proxys: siehe [Client-Adressen](../production/reverse-proxy.html#client-addresses).

---

## Benutzer erneut fragen

Ab 7.3.0 lassen sich ausgewählte Benutzer bitten, eine Version erneut zu akzeptieren, ohne alle zu fragen:

1. Öffnen Sie die Version und ihren Tab **Zustimmungen**.
2. Verwenden Sie **Erneut anfragen** im Zeilenmenü eines Benutzers, oder markieren Sie mehrere Zeilen und verwenden Sie **Erneut anfragen** über der Liste.
3. Bestätigen Sie.

Ihre Zustimmungen werden gelöscht, und sie erhalten den Haftungsausschluss bei ihrer nächsten Seite oder Aktion, ohne sich neu anzumelden.

---

## Im Audit-Protokoll

Das [Audit-Protokoll](../production/logs.html#audit-trail) hält außerdem jede Zustimmung, jede Ablehnung und jede Änderung des Haftungsausschlusses fest. Eine Ablehnung erscheint dort, nicht im Tab **Zustimmungen**.
