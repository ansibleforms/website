---
layout: default
title: "Wer eine Rolle erhält"
parent: "Rollen"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Wer eine Rolle erhält
{: .no_toc }

Benutzer und Gruppen, lokale oder externe, in einer Rolle nennen
{: .fs-6 .fw-300 }

---

Für Admins: wie eine Rolle ihre Mitglieder findet, nach Herkunft und Name.

Eine Rolle nennt ihre Mitglieder mit ihrer Quelle und ihrem Namen, und ein Benutzer erhält jede Rolle, die ihn oder eine seiner Gruppen nennt.

| Präfix | Nennt | Zuordnung |
|---|---|---|
| `local/` | Einen lokalen Benutzer oder eine lokale Gruppe | [Lokale Konten](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Einen LDAP-Benutzer an seinem Benutzernamen, eine Gruppe an ihrem CN, beides mit Groß- und Kleinschreibung | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Einen Microsoft-Entra-ID-Benutzer an seinem UPN, eine Gruppe an ihrer Objekt-ID (bevorzugt) oder ihrem Anzeigenamen | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Einen OIDC-Benutzer an seinem `preferred_username`, eine Gruppe so, wie der Groups-Claim des Anbieters sie liefert | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, das Entra-ID-Präfix vor 7.3, funktioniert weiterhin wie `entraid/`, veraltet und ab 8.0 entfernt; die App schreibt `entraid/`. Ein [JWT](../../authentication/jwt.html)-Bearer-Token wird wie eine OIDC-Anmeldung zugeordnet. Wie eine Anmeldung die Gruppen eines Benutzers findet, beschreibt [Vom Benutzer zu den Rollen](../../authentication/#from-user-to-roles), und die Ansichten [Konto](../../profile/account.html) und [Berechtigungen](../../profile/permissions.html) des Profils zeigen jedem Benutzer, was er erhalten hat.
