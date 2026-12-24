---
layout: default
title: "El secret de xifratge"
parent: "Claus de xifratge"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# El secret de xifratge
{: .no_toc }

Què xifra, com fer-ne un de bo, i quins servidors el necessiten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) és la clau de tots els secrets desats a la base de dades.

---

## Què xifra

Cada secret desat es xifra amb AES-256, amb un valor inicial aleatori propi, així que dues contrasenyes iguals no s'assemblen a la base de dades:

| Secret desat | On l'introdueixes |
|---|---|
| Contrasenyes, tokens, claus de client i frases de pas de claus | [Credencials](../../credentials.html) |
| Adreces de webhook de Slack i Teams | [Canals de notificació](../../notification-channels.html) |
| La clau d'API del model, quan s'ha donat sense credencial | L'[assistent de xat](../../chat/) al config seed o en un repositori; l'aplicació demana una credencial |
| Els facts i les variables d'un playbook en pausa, fins que acaba la seva tasca | Enlloc: els guarden els [punts de control](../../jobs/pausing.html) |
| Els camps de contrasenya d'una tasca llançada, des de la 7.13.0 | El formulari |

Els camps de contrasenya de les tasques no es tornen a xifrar quan [canvia la clau](changing.html). Llavors es rebutja el rellançament d'una tasca feta amb la clau antiga, tret que [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) encara contingui aquella clau: torna a llançar el formulari i introdueix la contrasenya.

Això no en depèn:

- **Les contrasenyes dels usuaris locals** es guarden com a hash unidireccional, així que ningú no les pot recuperar, ni amb la clau ni sense.
- **Les sessions i els tokens d'API** se signen amb [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Els secrets d'un [magatzem de secrets](../../secret-stores/)** s'hi queden; a la base de dades només hi ha l'accés del magatzem mateix.

---

## Fer-ne un de bo

Això genera 32 caràcters aleatoris, que és tot el que pot contenir la clau:

```bash
openssl rand -base64 24
```

| Regla | Per què |
|---|---|
| 32 caràcters | Només compten els 32 primers. Una de més curta s'omple amb un text que és públic al codi font, així que és més feble del que sembla |
| Lletres simples, xifres i signes, sense accents | Amb una lletra accentuada no es pot xifrar res |
| No és la mateixa que `ACCESS_TOKEN_SECRET` | Si una es filtra, no delata l'altra |

---

## Definir-la

Defineix-lo a l'entorn del servidor, abans de desar la primera credencial:

| On s'executa el servidor | On definir-lo |
|---|---|
| Kubernetes | Els values del chart, un `Secret` generat o un de propi: vegeu [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker i Podman | El fitxer d'entorn de l'aplicació: vegeu [Docker](../../installation/docker.html) |
| Instal·lació nativa | `app.env`: vegeu [Nativa](../../installation/native.html) |

Les pàgines de configuració es neguen a editar-lo, i l'API no el retorna mai.

---

## Quins servidors el necessiten

Cada servidor que llegeix la base de dades necessita el mateix valor:

| Servidor | El necessita |
|---|---|
| Cada node del controlador i el worker | Sí, el mateix a tots: vegeu [Escalat](../../production/scaling.html) |
| Un runner en un mode de socket, `outbound` o `inbound` | No |
| Un [runner de Node](../../rte/run.html) en l'obsolet mode database que es registra ell mateix | Sí, vegeu [Modes](../../rte/modes.html) |

No el donis a res més: amb la clau i una còpia de la base de dades, qualsevol pot llegir tots els secrets desats.
