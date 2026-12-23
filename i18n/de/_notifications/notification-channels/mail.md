---
layout: default
title: "Mail"
parent: "Kanäle"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Mail
{: .no_toc }

Mail über einen SMTP-Server, und der Standard-Mailserver
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür er da ist

Ein Mailkanal ist ein Mailserver, über den AnsibleForms sendet: die Genehmigungsanfragen eines Formulars, seine Job-Benachrichtigungen und die eigenen Mails der App. Er kann ein SMTP-Server sein oder ab 7.6.0 Microsoft 365, beschrieben unter [Microsoft 365](microsoft-365.html). Sie können mehrere haben, etwa einen pro Abteilung, und ein Formular wählt einen, indem es ihn in `channels:` nennt. Ein Formular, das keinen Mailkanal nennt, sendet seine Mails über den **Standard**-Kanal.

---

## Was Sie zuerst brauchen

Adresse und Port des Mailservers, ob er TLS nutzt, und das Konto, mit dem er sich anmeldet, falls nötig. In AnsibleForms gehört das in Anmeldedaten: Unter [Verbindungen > Anmeldedaten](../credentials.html) legen Sie **smtp**-Anmeldedaten mit **Mail-Server**, **Mail-Port**, **TLS verwenden** und der Anmeldung an. Ein Relay, das Mail ohne Anmeldung annimmt, bekommt smtp-Anmeldedaten mit **Keine Anmeldung**: nur Server, Port und TLS, ohne Benutzer oder Passwort.

---

## Ihn anlegen

Unter **Verbindungen > Benachrichtigungen**, **Benachrichtigungskanal hinzufügen**, geben Sie ihm einen Namen wie `mail-ops` und wählen den Typ **Mail**. Zwei Schritte folgen:

- **Anmeldedaten**: die **Anmeldedaten**, die Sie angelegt haben, die smtp-Anmeldedaten oder Microsoft-Entra-ID-Anmeldedaten, um über Microsoft 365 zu senden. Mit Entra ID erscheint auch **Senden über**; siehe [Microsoft 365](microsoft-365.html).
- **Absender**: **Mail-Absender**, die Adresse, von der die Mail für die Empfänger kommt, etwa `ansibleforms@example.com`.

Der erste Mailkanal wird zum Standard.

---

## Der Standard-Mailkanal

Immer ist ein Mailkanal der Standard, in der Liste mit einer Plakette **Standard** markiert. **Als Standard festlegen** im Menü einer Zeile verlegt ihn auf einen anderen Kanal, ebenso der Schalter **Standard** auf dem Tab **Details** der Seite eines Kanals.

Ab 7.6.0 sendet die App keine Mail, solange kein Mailkanal der Standard ist oder der Standard ausgeschaltet ist; nur ein Formular, das einen eigenen Mailkanal nennt, sendet weiterhin über diesen. Vor 7.6.0 lagen die Mail-Einstellungen auf der Einstellungsseite; das Upgrade machte daraus einen Standard-Mailkanal namens `default`, mit neuen smtp-Anmeldedaten `mail-login` für seine Anmeldung.

---

## Ältere Kanäle mit eigenem Server

Ein Kanal, der angelegt wurde, bevor Anmeldedaten einen Server enthielten, behält **Mail-Server**, **Mail-Port** und **TLS verwenden** auf seiner Seite und meldet sich mit der Anmeldung seiner Anmeldedaten an. Ein Kanal ganz ohne Anmeldedaten ist ein Relay: Er sendet ohne Anmeldung über den Server auf seiner Seite. Sobald ein Kanal Anmeldedaten mit einem Server nennt, wird der am Kanal eingetragene Server vergessen.

---

## Was er sendet

Eine Genehmigungsanfrage ist eine Mail mit Titel und Nachricht des Formulars und ab 7.12.0 drei Schaltflächen: **Genehmigen**, **Ablehnen** und **Job öffnen**. Genehmigen und Ablehnen öffnen die Prüfung des Jobs in AnsibleForms mit dieser Wahl; der Genehmiger bestätigt dort noch. Eine Job-Benachrichtigung ist eine Mail mit Titel, Text und einer Schaltfläche zum Job; wenn ein Job endet, ist der Text die Ausgabe des Jobs. Solange die **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**) leer ist, wird keine von beiden gesendet, und das Protokoll sagt es, obwohl **Test senden** funktioniert.

---

## Als Code

In einem Repository oder im Config-Seed nennt ein Mailkanal seine Anmeldedaten:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # der Standard-Mailkanal
```

Im [Config-Seed](../seed/) steht derselbe Eintrag unter `notifications:` (`notification_channels:` vor 7.8.0, noch gelesen, aber veraltet); die alten `mail_*`-Schlüssel unter `settings:` funktionieren noch, sind aber ebenfalls veraltet. Siehe [Als Code](../notifications/as-code.html).

---

## Testen

**Test senden** fragt nach einer Adresse und sendet über den Kanal, wie er gespeichert ist, eine Testmail dorthin. Es funktioniert auch bei einem ausgeschalteten Kanal, und schlägt es fehl, sagt der Dialog warum.
