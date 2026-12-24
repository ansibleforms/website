---
layout: default
title: "Zasoby"
nav_order: 4
translated_from: ad74fca748b99897dac1115aa617bda76a16b406
---

# Zasoby
{: .no_toc }

Procesor, pamięć i dysk, których używa serwer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Karty

Serwer mierzy się co 5 sekund, a strona za nim nadąża:

| Karta | Co pokazuje |
|---|---|
| **Procesor** | Jaką część swoich rdzeni serwer wykorzystuje, teraz i w ostatnich 10 minutach |
| **Pamięć** | Używana pamięć, teraz i w ostatnich 10 minutach; systemowa pamięć podręczna plików się nie liczy |
| **Dysk** | Jak zapełniony jest dysk folderu danych, tego, w którym jest [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), i ile jest wolnego miejsca |

Karta ma oznaczenie **Wysokie** od 85% i **Bardzo wysokie** od 95%.

---

## Co jest mierzone

W kontenerze z własnym limitem procesora lub pamięci użycie jest mierzone względem tego limitu, a bez limitu względem całej maszyny. Przy kilku węzłach kontrolera strona pokazuje węzeł, który odpowiada.
