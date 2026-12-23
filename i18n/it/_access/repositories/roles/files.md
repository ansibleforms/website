---
layout: default
title: "Dove sono conservati i ruoli"
parent: "Ruoli"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Dove sono conservati i ruoli
{: .no_toc }

In un repository git, o in una cartella locale
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin che tengono i ruoli in file: dove vanno, e come vengono controllati.

---

## I ruoli in un repository

I ruoli sono una lista sotto `controller_roles:`, letta dal repository con il tipo di utilizzo **Ruoli**, un repository al massimo.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Il tipo di utilizzo **Ruoli** si trova sotto **Accesso** nel passo **Utilizzo** di un repository (vedi [I tipi di utilizzo](../config-as-code.html#the-usage-types)). Ogni file YAML del repository, con qualsiasi nome e in qualsiasi cartella, che dà `controller_roles:` al primo livello contiene dei ruoli: un solo file può contenerli tutti, oppure possono essere distribuiti su più file, serviti nell'ordine dei loro file. Un ruolo viene trovato dal suo nome, quindi è dato una sola volta, in un solo file.

---

## Come viene controllato il file

Ogni ruolo viene controllato per conto suo: uno non valido viene rifiutato da solo, intanto viene servita l'ultima versione letta, e gli altri vengono serviti. Un ruolo che indica un gruppo o un utente locale, un runner o un archivio di segreti che non esiste viene servito così com'è, e il nome viene segnalato nella pagina del repository e nell'output del suo pull, così un errore di battitura non passa inosservato. I ruoli `admin` e `default` ci sono sempre: uno che un pull non dà più mantiene la sua ultima versione, altrimenti `admin` contiene `local/admins` e `default` nient'altro che i valori predefiniti dell'app.

---

## Senza un repository

Senza un repository per loro, i ruoli sono file della cartella locale [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) dalla 7.11.0, nello stesso formato e controllati allo stesso modo, modificati nella pagina **Ruoli**. Dalla 7.12.0 una nuova installazione parte lì con un `roles.yaml`, che contiene i ruoli `admin` e `default`. I ruoli di `config.yaml`, deprecato, vengono spostati nel `roles.yaml` di questa cartella all'avvio (vedi [Dove sono conservati ruoli, categorie e costanti](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Attivare **Ruoli** per un repository ve li scrive, in attesa del suo **Push** (vedi [Attivare o disattivare un utilizzo](../config-as-code.html#turning-a-usage-on-or-off)).
