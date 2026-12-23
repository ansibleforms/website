---
layout: default
title: "Attivarla"
parent: "Assistente chat"
nav_order: 1
translated_from: 357b8f11a69c8a98c006fa12853eb2f16638833e
---

# Attivarlo
{: .no_toc }

Abilita l'assistente e offri dei moduli al suo interno
{: .fs-6 .fw-300 }

---

L'assistente richiede tutte e quattro le condizioni seguenti:

1. **`ENABLE_CHAT=1`** - la variabile d'ambiente. Attivata o disattivata nella pagina delle impostazioni (la scheda **Generale**), si applica subito, senza riavvio; finché è disattivata, gli endpoint della chat rispondono `404`. Vedi [`ENABLE_CHAT`](../customization/features.html#env_ENABLE_CHAT).
2. **Un fornitore del modello** - Impostazioni -> Connessioni -> **Assistente chat** (o il [config seed](../seed) su Kubernetes).
3. **Moduli che partecipano** - `enableForChat: true` su ogni modulo; l'assistente ignora tutti gli altri.
4. **Utenti che possono usarlo** - l'opzione di ruolo `allowChat` (predefinito: true). Imposta `allowChat: false` su un ruolo per escluderne i membri.

Il pulsante della chat compare per un utente una volta soddisfatte le prime due condizioni e l'ultima; senza un modulo che partecipa, l'assistente non ha nulla da offrire.
