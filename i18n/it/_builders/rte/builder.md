---
layout: default
title: "Builder AnsibleForms"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# Builder AnsibleForms
{: .no_toc }

Esegui il builder che costruisce gli ambienti di esecuzione del Designer
{: .fs-6 .fw-300 }

---

## Cos'è

Il builder AnsibleForms è un piccolo prodotto a sé, [ansibleforms/builder](https://github.com/ansibleforms/builder), rilasciato con ogni release di AnsibleForms alla stessa versione. Si aggiunge come un runner, in **Impostazioni > Connessioni > Builder**, e chiama il controller con il suo nome e il suo token. Quando qualcuno costruisce un ambiente di esecuzione, il controller ne scrive il Dockerfile e affida la build a un builder online, con il login del registro e la chiave di firma sigillati per quel builder. Il builder costruisce l'immagine con BuildKit, la invia, la firma se richiesto, e rimanda il log della build come job nella pagina **Job**.

Invia l'immagine al registro che l'ambiente di esecuzione nomina, uno di [Connessioni > Registri](../registries.html), con l'indirizzo di quel registro e il login della sua credenziale. Con la **Verifica TLS** del registro disattivata, invia e firma senza verificare il certificato del registro, per uno autofirmato.

Un builder richiede un controller con gli ambienti di esecuzione, AnsibleForms 7.9.0 o successivo. Non legge mai il database del controller né i suoi repository, e non esegue nessun playbook.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[Installare e unirsi](builder/installing.html) | Tre modi per installare un builder, e tre modi per farlo entrare |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker e Podman](builder/docker.html) | Eseguire il builder con Docker, Docker Compose o Podman |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | Eseguire il builder in un cluster, con il chart Helm |
| <span id="amd64-and-arm64"></span>[amd64 e arm64](builder/architectures.html) | Costruire immagini per entrambe le architetture da un solo host |
| <span id="settings"></span>[Impostazioni](builder/settings.html) | Le variabili d'ambiente del builder, e le build in parallelo |
| <span id="troubleshooting"></span>[Risoluzione dei problemi](builder/troubleshooting.html) | Cosa significano i messaggi del builder, e cosa verificare |
