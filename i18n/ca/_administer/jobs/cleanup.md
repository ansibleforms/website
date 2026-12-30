---
layout: default
title: "Neteja"
parent: "Manteniment"
nav_order: 2
translated_from: fe829832120835fcc845a0225bf68610920d2180
---

# Neteja
{: .no_toc }

Tasques interrompudes per un reinici, i quant de temps es conserven les tasques acabades
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tasques abandonades

Una tasca en execució la segueix el procés d'AnsibleForms que l'ha iniciada. Quan aquest seguiment s'atura, la tasca es marca com a `abandoned`:

* **En arrencar**, les tasques que aquest procés seguia abans de reiniciar-se, i les tasques d'abans de la 7 que no segueix cap procés, es marquen com a abandonades si encara estan en `running` o avortant-se; el registre mostra `Abandoned <n> jobs`. També es marca una tasca de workflow que espera en una de les seves aprovacions. Una tasca que s'executa en un runner d'AnsibleForms no es toca: continua sense el procés que l'ha iniciada.
* **Cada minut**, el [procés del sistema](system-tasks.html) **Alliberar els nodes aturats** marca com a abandonades les tasques que segueix un altre procés d'AnsibleForms, o per un runner en mode database, que fa 2 minuts que no respon; el registre mostra `Abandoned <n> jobs followed by a node that stopped answering`. Un runner en un mode de socket té [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (60 per defecte) per tornar, i una tasca sense la qual torna s'abandona a l'instant. Un playbook que ha desat [punts de control](pausing.html#resuming-after-a-runner-restart) es posa en pausa en canvi.
* **Cada hora**, el procés del sistema **Acabar les tasques abandonades** marca com a abandonades les tasques que van començar fa més d'un dia, que encara estan en `running` i que no han escrit cap sortida en un dia. Una tasca que s'executa en un runner d'AnsibleForms tampoc no es toca aquí: aquest runner resol les seves pròpies tasques quan es reinicia.

A partir de la 7.3.0, una tasca de plantilla a AWX, AAP o Ascender que ha quedat abandonada per un reinici o per un node aturat es recupera, si va començar en les últimes 24 hores: un procés d'AnsibleForms se n'encarrega, la torna a seguir al runner, i la tasca acaba amb el que hi ha passat realment. Les tasques dels altres runners, els playbooks, els workflows i les tasques multipas continuen abandonades.

Des de la 7.14.0 una tasca abandonada envia la [notificació](../notifications/jobs.html#when-it-is-sent) del formulari per a `abandoned` o `any`, una sola vegada, 10 minuts o més després d'haver-se abandonat i només si encara ho està. Les tasques abandonades abans de l'actualització a la 7.14.0, les que fa 30 dies que no donen senyals i les tasques abandonades d'una còpia de seguretat restaurada no n'envien cap.

Un playbook abandonat pot haver-se executat en part. Comprova els hosts gestionats abans de rellançar-lo; vegeu [Una tasca mostra l'estat abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned).

---

## Retenció de les tasques

Les tasques acabades es conserven tants dies com l'administrador defineixi a [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS). El procés del sistema nocturn **Eliminar les tasques antigues** (a les 2:30) suprimeix les tasques acabades, amb la seva sortida i els seus passos, que van acabar fa més d'aquests dies. Només elimina tasques amb l'estat `success`, `failed`, `warning`, `aborted`, `rejected` o `abandoned`, de manera que les tasques en execució i les que esperen aprovació es conserven per antigues que siguin. El valor per defecte és `90` des de la 7.6.0 (`0` abans), i `0` conserva totes les tasques.

Des de la 7.14.0 també es conserva l'última tasca de compilació correcta de cada [entorn d'execució](../rte/designer.html), per antiga que sigui: conté la imatge on s'executen les tasques de l'entorn. Suprimir aquesta tasca a mà es rebutja mentre l'entorn existeix: abans torna'l a compilar. Les seves compilacions anteriors i les fallides s'eliminen com qualsevol altra tasca. Fins a la 7.13 els formularis d'un entorn fallaven quan aquesta tasca ja no hi era; torna a compilar un entorn així una vegada més.

Aquestes hores són les predeterminades: des de la 7.8.0 un administrador les canvia a la pàgina del procés, a **Tasques > Sistema**, i hi veu cadascuna de les seves execucions (vegeu [Processos del sistema](system-tasks.html)). Des de la 7.9.0 també s'hi pot desactivar **Eliminar les tasques antigues**.
