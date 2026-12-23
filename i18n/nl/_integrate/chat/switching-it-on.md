---
layout: default
title: "Inschakelen"
parent: "Chat-assistent"
nav_order: 1
translated_from: 357b8f11a69c8a98c006fa12853eb2f16638833e
---

# Inschakelen
{: .no_toc }

Schakel de assistent in en bied er formulieren in aan
{: .fs-6 .fw-300 }

---

De assistent vereist alle vier van de volgende:

1. **`ENABLE_CHAT=1`** - de omgevingsvariabele. In- of uitgeschakeld op de instellingenpagina (het tabblad **Algemeen**) geldt ze meteen, zonder herstart; zolang ze uit staat, antwoorden de chat-endpoints `404`. Zie [`ENABLE_CHAT`](../customization/features.html#env_ENABLE_CHAT).
2. **Een modelprovider** - Instellingen -> Verbindingen -> **Chat-assistent** (of de [config seed](../seed) op Kubernetes).
3. **Formulieren die meedoen** - `enableForChat: true` op elk formulier; de assistent negeert alle andere.
4. **Gebruikers die hem mogen gebruiken** - de rolinstelling `allowChat` (standaard: true). Zet `allowChat: false` op een rol om de leden ervan uit te sluiten.

De chatknop verschijnt voor een gebruiker zodra aan de eerste twee en de laatste is voldaan; zonder een formulier dat meedoet, heeft de assistent niets te bieden.
