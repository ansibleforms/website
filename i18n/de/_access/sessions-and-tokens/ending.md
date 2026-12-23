---
layout: default
title: "Vorzeitig beenden"
parent: "Sitzungen und Tokens"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Vorzeitig beenden
{: .no_toc }

Einen Benutzer abmelden, ein Token widerrufen oder alle Sitzungen auf einmal beenden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ein Token endet normalerweise, wenn es abläuft. Diese Ereignisse beenden es sofort, auf jedem App-Knoten.

---

## Was sie vorzeitig beendet

Jedes Ereignis beendet eine Anmeldung, ein API-Token oder alles, was der Benutzer hat:

| Ereignis | Was endet |
|-------|-----------|
| **Abmelden** | Nur diese Anmeldung: ihr Zugriffstoken und ihr Refresh-Token. Die anderen Browser und API-Token des Benutzers laufen weiter |
| Eine Passwortänderung, durch den Benutzer oder durch einen Admin | Jede Sitzung und jedes API-Token des Benutzers, auf jedem Gerät |
| Der Schalter **Anmeldung erlauben** eines Benutzers ausgeschaltet oder ein lokaler Benutzer gelöscht | Jede Sitzung und jedes API-Token des Benutzers |
| **Sitzungen beenden** auf der Seite eines [externen Benutzers](../users-and-groups/external.html) (LDAP oder SSO) | Jede Sitzung und jedes API-Token des Benutzers; er kann sich erneut anmelden, sofern er nicht gesperrt ist |
| **Widerrufen** bei einem API-Token | Dieses eine API-Token |

Ein Token eines Anbieters für [JWT-Authentifizierung](../authentication/jwt.html) gehört nicht zu denen von AnsibleForms: Weder **Sitzungen beenden** noch ein Widerruf beendet es. **Anmeldung erlauben** des Benutzers auszuschalten weist es innerhalb von 30 Sekunden ab; andernfalls gilt es bis zum Ablauf, den der Anbieter festlegt.

---

## Was Sie wann verwenden

Wählen Sie das kleinste Mittel, das ausreicht:

| Situation | Was zu tun ist |
|---|---|
| Ein Benutzer hat irgendwo einen Browser offen gelassen | Ein LDAP- oder SSO-Benutzer: **Sitzungen beenden**. Ein lokaler Benutzer: ein neues Passwort setzen, auf seiner Seite |
| Ein Benutzer verlässt das Unternehmen | **Anmeldung erlauben** ausschalten: siehe [Eine Anmeldung sperren](../users-and-groups/blocking-a-sign-in.html) |
| Ein API-Token ist in fremde Hände gelangt | **Widerrufen**, im Tab **API-Token** des Benutzers, und ein neues erstellen |
| Sie wissen nicht, was in fremde Hände gelangt ist | [Alle Sitzungen auf einmal beenden](#ending-every-session-at-once) |

Bei einem Konto, das in der Rolle admin genannt ist, kann das nur ein Admin: siehe [Konten, die Admin-Rechte geben](../users-and-groups/admin-accounts.html).

---

## Aus einem Skript

Ein Skript beendet sein eigenes API-Token, indem es sich damit abmeldet, zum Beispiel am Ende einer Pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

Das Skript eines Admins listet die Token eines Benutzers auf und widerruft sie oder beendet seine Sitzungen, mit diesen Aufrufen:

| Aufruf | Was er tut |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Listet die API-Token eines lokalen Benutzers auf, jedes mit seiner `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Widerruft eines davon |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | Dieselbe Liste für einen externen Benutzer, mit `ldap`, `azuread` oder `oidc` als Herkunft |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Widerruft eines davon |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Beendet jede Sitzung und jedes API-Token eines externen Benutzers |

---

## Alle Sitzungen auf einmal beenden

[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) zu ändern beendet beim nächsten Start jede Sitzung und jedes API-Token der Instanz. Alle melden sich erneut an, und jedes Skript braucht ein neues API-Token. Siehe [Der Signaturschlüssel](signing-key.html).
