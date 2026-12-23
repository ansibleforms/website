---
layout: default
title: "Problemen oplossen"
parent: "Geheimen uit de omgeving"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Problemen oplossen
{: .no_toc }

Een variabele die ontbreekt, geweigerd wordt of niet is wat je verwacht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de meldingen van de seed staan in het serverlog, die van een repository in haar pull-uitvoer.

---

## De meldingen

De melding noemt de variabele of het veld:

| Bericht | Wat te doen |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | In de seed: stel de variabele in waar de app draait, en start die opnieuw. Een lege waarde telt als ingesteld |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | Hetzelfde, voor een item van een repository: stel de variabele in, herstart, en pull opnieuw |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Vervang het leesbare geheim door een variabele, en wijzig dat geheim, want git bewaart zijn geschiedenis |
| `it references DB_PASSWORD, the server's own` | Gebruik een variabele met een andere naam: een repository leest nooit die van de server zelf |

---

## Is de variabele er?

Deze zeggen of een variabele de server heeft bereikt, zonder haar waarde te tonen:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## De waarde is ingesteld, maar de aanmelding mislukt

De waarde die aankwam, is waarschijnlijk niet de waarde die je hebt getypt:

| Waar ze wordt ingesteld | Wat je controleert |
|---|---|
| Een `env_file` van Compose | Een `$` in de waarde wordt vervangen: zet de waarde tussen enkele aanhalingstekens |
| Een bestand voor `docker run --env-file` | Aanhalingstekens worden deel van de waarde: laat ze weg |
| Een `Secret` van Kubernetes, gemaakt uit een bestand of met `base64` | Een regeleinde aan het eind hoort bij de waarde: gebruik `--from-literal`, of `printf '%s'` in plaats van `echo` |
| Overal, na een wijziging | De server heeft nog de oude waarde: [herstart hem](changing-a-secret.html#restarting-the-server) |
