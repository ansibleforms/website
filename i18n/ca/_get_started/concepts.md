---
layout: default
title: "Conceptes"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Conceptes
{: .no_toc }

Els termes que es fan servir en aquesta documentació, cadascun enllaçat a la seva pàgina
{: .fs-6 .fw-300 }

---

## Glossari

Els termes en ordre alfabètic:

| Terme | Significat |
|---|---|
| **[Runner d'AnsibleForms](rte/runner/)** | El runner que executa els playbooks i els workflows, de tipus **AnsibleForms** a l'aplicació; executa cada tasca en un contenidor o pod propi |
| **[Punt d'aprovació](forms/approval.html)** | Una pausa en una tasca fins que prou dels seus aprovadors l'aproven, o un d'ells la rebutja |
| **[Builder](rte/builder.html)** | Un servei que compila els entorns d'execució definits al Dissenyador i en puja les imatges a un registre; no executa cap tasca |
| **[Categoria](repositories/categories.html)** | Un grup de l'arbre de formularis que es mostra a la pàgina Formularis, desat sota `controller_categories:` |
| **[Config seed](seed/)** | Un fitxer YAML (`CONFIG_SEED_PATH`) que declara els objectes d'administració, com ara runners i credencials |
| **[Configuració a git](repositories/config-as-code.html)** | Configuració com a codi: els ajustos, els accessos i les connexions desats en un repositori git, llegits i escrits en tots dos sentits |
| **[Constant](repositories/constants.html)** | Un valor que tots els formularis poden nomenar en un marcador, `$(NAME)`, desat sota `controller_constants:` |
| **[Controlador](how-it-works.html#architecture)** | El servidor d'AnsibleForms: la interfície web, l'API i la base de dades que hi ha al darrere; lliura cada tasca a un runner i no executa cap playbook ell mateix |
| **[Credencial](credentials.html)** | Un inici de sessió desat, xifrat amb `ENCRYPTION_SECRET`: un usuari i una contrasenya (i host, port, base de dades) o, des de la 7.3.0, l'adreça i els secrets d'un servei, com ara un directori LDAP, un proveïdor d'SSO, un runner o un HashiCorp Vault |
| **[Dissenyador](designer/)** | L'editor del navegador per a categories, constants, formularis, playbooks, inventaris, fitxers de variables, workflows i entorns d'execució, que fa servir una sola persona alhora |
| **[Entorn d'execució](runtime-environments.html)** | EE per abreujar: la imatge on s'executa una tasca, amb python, ansible-core i les col·leccions (`ansibleforms-rte-full` o una de pròpia) |
| **[Expressió](expressions/)** | JavaScript que calcula el valor d'un camp, al navegador (`runLocal: true`) o al servidor |
| **[Extravars](formfields/)** | Les variables que s'envien al playbook o a la plantilla, construïdes a partir dels valors dels camps |
| **[Formulari](forms/)** | Una definició YAML que recull dades i executa un playbook, una plantilla o un workflow |
| **[Camp de formulari](formfields/)** | Una entrada d'un formulari, com ara `text`, `enum` o `checkbox`; el seu valor es converteix en una extravar |
| **[Tasca](jobs/)** | Una execució d'un formulari, amb el seu estat, les seves extravars i la seva sortida, que es conserva a l'historial de tasques |
| **[Token d'unió](runners/list.html#join-tokens)** | Un token (`afj_...`) que aprova un runner o un builder nou a l'instant, sense esperar un admin |
| **[Validació del llançament](launch-validation/)** | La comprovació que fa el mateix servidor d'un llançament, de les seves regles i de les seves extravars, l'enviï qui l'enviï |
| **[Runner de Node](rte/run.html)** | El primer runner d'AnsibleForms, el servidor iniciat amb `AF_ROLE=rte`, que executa cada playbook dins del seu propi contenidor; obsolet, eliminat a la 8.0 |
| **[Canal de notificació](notification-channels.html)** | Un servidor de correu, un canal de Slack o Teams, un xat de Telegram o un webhook on van les notificacions i les sol·licituds d'aprovació |
| **[Carpeta persistent](customization/paths.html)** | La carpeta que conté els fitxers que AnsibleForms ha de conservar entre reinicis i actualitzacions |
| **[Marcador](expressions/placeholders.html)** | Una referència escrita `$(name)`, que se substitueix pel valor d'un altre camp, una constant o l'usuari actual |
| **[Registre d'imatges](registries.html)** | El registre de contenidors on es pugen i d'on es baixen les imatges dels entorns d'execució |
| **[Repositori](repositories/)** | Un remot de git que AnsibleForms clona i manté al dia, per als formularis, els playbooks o la configuració que anomenen els seus tipus d'ús |
| **[Rol](repositories/roles.html)** | Un conjunt d'usuaris i grups; un formulari llista els rols que el poden veure i executar, `default` per a tothom |
| **[Opció de rol](repositories/role-options.html)** | Un interruptor d'un rol que permet una funció als seus membres, com ara `showDesigner` o `allowJobRelaunch` |
| **[Runner](runners.html)** | On s'executa una tasca, afegit a **Connexions > Runners**: un runner d'AnsibleForms per a playbooks, o AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins per a plantilles i jobs. Un formulari en tria un amb `runner:`, o s'executa al runner predeterminat del seu tipus |
| **[Programació](jobs/schedules.html)** | Un formulari preparat per executar-se més tard, una vegada en un moment triat o de manera repetida |
| **[Magatzem de secrets](secret-stores/)** | Una connexió a HashiCorp Vault o CyberArk que proporciona l'usuari i la contrasenya d'una credencial |
| **[Subform](forms/subform.html)** | Un conjunt reutilitzable de camps que descriu les files d'un camp `list` o l'objecte d'un camp `yaml` |
| **[Worker](production/scaling.html#roles)** | La feina en segon pla del controlador, com ara les programacions, les còpies de seguretat i les sincronitzacions dels repositoris; és un procés propi quan hi ha diversos nodes del controlador |
| **[Workflow](workflows/)** | Un graf de playbooks, aprovacions i altres workflows enllaçats en cas d'èxit, en cas d'error o sempre, amb la sintaxi d'AWX |
{: .terms }
