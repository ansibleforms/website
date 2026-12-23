---
layout: default
title: "Typy formularzy"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Typy formularzy
{: .no_toc }

Co uruchamia formularz i właściwości każdego typu
{: .fs-6 .fw-300 }

---

Dla autorów formularzy: `type` formularza mówi, co on uruchamia i do którego [runnera](runners.html) trafia zadanie. [Wspólne właściwości](forms/common.html) dotyczą każdego typu.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Formularze Ansible](forms/ansible.html) | Właściwości specyficzne dla `type: ansible` |
| [Formularze AWX](forms/awx.html) | Właściwości specyficzne dla `type: awx` |
| [Formularze Semaphore](forms/semaphore.html) | Właściwości specyficzne dla `type: semaphore`, który uruchamia szablon Semaphore |
| [Formularze Rundeck](forms/rundeck.html) | Właściwości specyficzne dla `type: rundeck`, który uruchamia zadanie Rundeck |
| [Formularze Jenkins](forms/jenkins.html) | Właściwości specyficzne dla `type: jenkins`, który buduje zadanie Jenkins |
| [Formularze workflow](forms/workflow.html) | Właściwości specyficzne dla `type: workflow`, który uruchamia [workflow](workflows/) |
| [Formularze wieloetapowe](forms/multistep.html) | Właściwości specyficzne dla `type: multistep`, przestarzałego na rzecz `workflow` |

Na którym runnerze działa zadanie, opisuje [Gdzie działa formularz](forms/#where-a-form-runs).
