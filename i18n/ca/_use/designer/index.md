---
layout: default
title: "Dissenyador"
nav_order: 6
has_children: true
has_toc: false
permalink: /designer/
translated_from: 5f9e2b8dd0243955e6370eb148ef759aaa1c8e99
---

# Dissenyador
{: .no_toc }

Edita formularis, playbooks, inventaris i workflows al navegador
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per als autors de formularis: les seccions del dissenyador, i què mostra cadascuna de les seves pestanyes.

El dissenyador necessita l'[opció de rol](../repositories/role-options.html) `showDesigner`. Edita un element alhora, un formulari, un playbook o un fitxer de workflow, amb les seves seccions al menú de l'esquerra. Cada tipus de fitxer també necessita la seva pròpia opció, totes activades per defecte: `allowPlaybookDesign` per als **Playbooks**, `allowWorkflowDesign` per als **Workflows**, `allowInventoryDesign` per als **Inventaris**, `allowVarsFileDesign` per als **Fitxers de variables** i `allowRteDesign` per als **Entorns d'execució** (per compilar-ne un cal `allowRteBuild`, reservada als admins tret que un rol la doni). Sense l'opció, la seva secció és només de lectura i el servidor es nega a desar, crear, treure o fer push dels seus fitxers; els formularis i els workflows encara els poden triar. Els **Formularis**, les **Categories** i les **Constants** necessiten `allowFormDesign` de la mateixa manera: sense aquesta opció són només de lectura, i el servidor es nega a desar-los, fer-ne pull o fer-ne push. Un rol també pot amagar els formularis, playbooks i workflows d'altres equips: vegeu [Dissenyadors limitats](#limited-designers). Només edita una persona alhora: vegeu [El bloqueig del dissenyador](lock.html).

---

## Les seves seccions

Cada secció edita un tipus de fitxer, desat localment o en un [repositori](../repositories/):

| Secció | Què edita |
|---|---|
| **Formularis** | Els fitxers de formulari |
| **Categories** | Les categories, en un fitxer o repartides en diversos (vegeu [Rols, categories i constants](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constants** | Les constants, en un fitxer o repartides en diversos, com les categories |
| **Fitxers de variables** | Els fitxers de variables que carreguen els formularis |
| **Playbooks** | Els playbooks que executen els formularis i els workflows: els del primer repositori de playbooks, i després cada altre en una carpeta amb el seu nom |
| **Inventaris** | Els inventaris: `inventory.yaml`, `group_vars` i `host_vars` |
| **Fluxos de treball** | Els fitxers de [workflow](../workflows/) |
| **Entorns d'execució** | Els [entorns d'execució](../rte/designer.html#build-it-in-the-designer) que construeix un builder, des de la 7.9.0 |

Cada secció mostra els seus fitxers en un explorador de fitxers al costat del seu editor i obre el primer; una secció que encara no té fitxers ho indica. Des de la 7.10.0 el menú de l'esquerra compta els elements de cada secció mentre el dissenyador està activat.

---

## Els exploradors de fitxers

Des de la 7.9.0 l'explorador de fitxers de cada secció funciona igual, amb els mateixos botons a la capçalera.

| Botó | Què fa |
|---|---|
| **>** | Plega l'explorador per donar espai a l'editor; el mateix botó el torna a mostrar |
| **Plega-ho tot** | Plega totes les carpetes, i les desplega totes de nou quan ja estan plegades |
| **Cerca** | La lupa obre un quadre que filtra els fitxers pel nom |
| **Carpeta nova**, **Fitxer nou** | Una carpeta o un fitxer al camí que escrius; als Inventaris, dins de l'inventari seleccionat; als Entorns d'execució, una definició nova. A les seccions de fitxers amb diversos llocs (fitxers locals, repositoris) el diàleg també pregunta on va |
| **Inventari nou** | Només als Inventaris: un [inventari local](#local-inventories) nou |

El fitxer clicat és el que obre l'editor, i un fitxer se suprimeix amb la **×** vermella de la seva fila, després d'una pregunta que l'anomena. Una carpeta es conserva un cop s'hi desa un fitxer. Un fitxer nou apareix a l'instant a l'explorador i s'escriu amb **Desa**; la seva **×** vermella o **Reverteix** el descarta. Als Formularis, les Categories i les Constants, un fitxer suprimit desapareix amb el proper **Desa**; a les altres seccions se suprimeix a l'instant. Desar sobre un fitxer canviat mentrestant, en una altra pestanya o per un pull, es rebutja: torna'l a carregar abans. Els Inventaris llisten cada inventari amb els seus fitxers `group_vars` i `host_vars`, i els Entorns d'execució cada definició. Als Formularis, un clic dret en una carpeta, un fitxer o un formulari obre un menú per reanomenar-lo, duplicar-lo, moure'l, baixar-lo o suprimir-lo, segons el que hi sigui aplicable; un formulari també es pot arrossegar a un altre fitxer.

El quadre de cerca de la línia del títol troba un text al YAML que està obert: marca tots els llocs on apareix. Funciona a la pestanya **YAML**, un cop tens el bloqueig del dissenyador.

---

## Les seves pestanyes

Totes les seccions tenen les mateixes tres pestanyes, totes sobre el mateix YAML: una edició en una es veu a les altres, i **Desa** la desa.

- **YAML** és el fitxer tal com està escrit.
- **Visual** l'edita amb camps. Només canvien les claus que toca una edició, de manera que els comentaris i la resta queden tal com estaven escrits.
- **Previsualització** mostra què fa, i no edita res. Als Entorns d'execució s'anomena **Fitxers**.

Què mostren les pestanyes Visual i Previsualització, secció per secció:

| Secció | Visual | Previsualització |
|---|---|---|
| **Formularis** | La configuració del formulari i els seus camps, amb llistes dels playbooks (i el seu repositori), inventaris i workflows del dissenyador | El formulari tal com és ara, edicions no desades incloses; el seu enviament no executa res |
| **Categories** | Les categories com a taula, editables | El menú de la pàgina Formularis, construït a partir d'elles |
| **Constants** | Les constants com un esquema, editables (una clau es mou amb les tecles de fletxa) | Cada constant amb la seva referència, `$(NAME)`, per copiar-la, i els formularis que la fan servir |
| **Fitxers de variables** | Les variables, editables | Cada variable amb la seva referència en un playbook, {% raw %}`{{ name }}`{% endraw %}, per copiar-la, i els formularis que carreguen el fitxer |
| **Playbooks** | Els plays: el nom de cada play, els hosts, **Become**, **Recollir facts** i els rols, i les seves tasques, cadascuna amb el seu mòdul i els seus arguments | L'esquema del playbook: els seus plays, amb els hosts, els rols i les tasques, i els playbooks que importa |
| **Inventaris** | Els grups, els seus grups fills, els seus hosts i les variables que defineix cadascun | L'inventari en forma d'arbre, amb els seus `group_vars` i `host_vars` |
| **Fluxos de treball** | El graf del workflow, per [editar-lo](../workflows/designer.html) | Una [simulació](../workflows/designer.html#trying-it-out): fes clic en un node perquè falli |
| **Entorns d'execució** | Els camps de la definició: imatge base, versions, col·leccions, paquets, registre i clau de signatura | **Fitxers**: el Dockerfile a partir del qual es compila, i els fitxers que copia |

Quan el YAML no es pot llegir, les pestanyes Visual i Previsualització diuen per què, amb **Mostra en YAML** per obrir el YAML a la línia.

---

## La barra d'eines

Des de la 7.9.0 totes les seccions tenen la mateixa barra d'eines: la mateixa acció té la mateixa icona, al mateix lloc, a totes les seccions. Un botó que té una secció sempre es mostra, i es posa en gris mentre no pot actuar, com **Push** abans que hi hagi res a enviar.

| Botó | Què fa |
|---|---|
| **Fitxer nou** | En primer lloc a cada barra d'eines: un fitxer de formulari nou, un fitxer de categories o de constants nou, un playbook, un fitxer de variables. Als Inventaris és **Inventari nou**, als Fluxos de treball **Nou workflow**, als Entorns d'execució **Nou entorn d'execució** |
| **Importa** | Porta contingut d'un fitxer del teu ordinador, vegeu [Importa](#import) |
| **Valida** | Comprova el que està obert. A Formularis, Categories i Constants tota la configuració, com abans; a cada fitxer YAML (playbooks, fitxers de variables, inventaris, workflows, entorns d'execució) el seu YAML: `The YAML is valid.`, o per què no |
| **Desa** | Escriu les edicions; **Desa (local)** en una secció amb un repositori |
| **Push** | Fa commit i push del repositori, en taronja mentre hi ha canvis desats pendents. El contingut que encara no és en cap repositori pregunta on va, vegeu [Enviar contingut local](../repositories/designer.html#pushing-local-content) |
| **Restaura** | Torna una versió anterior, vegeu [Restaura una versió anterior](#restore-an-earlier-version) |
| **Compila** | Als Entorns d'execució: compila el que hi ha obert en un [builder](../rte/designer.html#build-it-in-the-designer), en taronja mentre ha canviat des de la seva última compilació correcta |
| **Afegeix** | A la pestanya Visual: un camp, una categoria, una constant, o una variable del fitxer de variables obert. Les Categories i les Constants també el tenen a la pestanya YAML, amb **Edita** per a totes en un diàleg |
| **Torna a carregar** | Un a cada secció. Formularis, Categories i Constants fan primer pull dels seus repositoris quan en tenen (**Carrega (repositori)**), si no es tornen a llegir; les altres seccions tornen a llegir els seus fitxers |
| **Canvis des de l'últim desament** | El que canvien les edicions, línia per línia |
| **Baixa el YAML** | El YAML obert, com a fitxer |
| **Reverteix** | Torna al fitxer tal com es va desar per última vegada |

La pestanya YAML afegeix els botons de l'editor de text a cada secció: desfer, refer, retallar, copiar, enganxar, formatar, i cercar i substituir. Als Entorns d'execució també afegeix botons que defineixen l'arquitectura, les versions, les col·leccions, els paquets, el registre i la clau de signatura.

Els Formularis afegeixen botons per al formulari obert. Per a un subformulari només funcionen la configuració, les propietats del camp i les constants:

| Botó | Què fa |
|---|---|
| **Configuració del formulari**, **Propietats del camp** | Obren la pestanya **Visual** |
| **Tria una icona**, **Tria un fons**, **Imatge del formulari** | L'aspecte del seu mosaic a la pàgina Formularis |
| **Assigna categories**, **Assigna rols** | On es llista, i qui el pot fer servir |
| **Insereix una constant** | Posa la referència d'una constant al cursor |

---

## Importa

Des de la 7.9.0 cada secció té un botó **Importa**, en gris mentre la secció no pot escriure.

| Secció | Què importa |
|---|---|
| **Formularis** | Els formularis d'un fitxer YAML, marcats en una llista, al fitxer de formularis triat; un nom que ja és agafat s'importa amb un de nou |
| **Categories**, **Constants**, **Entorns d'execució** | Les entrades d'un fitxer YAML, marcades en una llista. Les categories i les constants van al fitxer obert, un entorn d'execució es desa com un de nou; un nom que ja hi és es marca **ja hi és** i s'omet |
| **Playbooks**, **Fitxers de variables**, **Fluxos de treball** | Un fitxer del teu ordinador com a fitxer nou, al camí que donis, comprovat mentre l'escrius. Un fitxer de variables o de workflow ha de ser YAML |
| **Inventaris** | Un fitxer YAML o INI com a [inventari local](#local-inventories) nou: el seu `inventory.yaml` o `inventory.ini`, amb el nom que donis, comprovat com ho fa **Inventari nou** |

---

## Restaura una versió anterior

Des de la 7.9.0 cada secció pot tornar una versió anterior del que està obert.

| Secció | Les versions llistades |
|---|---|
| **Playbooks**, **Fitxers de variables**, **Inventaris**, **Fluxos de treball** | Un fitxer en un repositori: el seu historial de git, els últims 30 commits, seguint els canvis de nom. Un fitxer local: una instantània de cada desat, el text que el desat ha reemplaçat, les últimes 10 per fitxer |
| **Entorns d'execució** | L'historial de git del fitxer que conté la definició, cada versió amb l'entrada d'aquesta definició |
| **Formularis**, **Categories**, **Constants** | Les còpies de seguretat de la configuració, com abans (només sense repositori de formularis, o amb la configuració a la base de dades) |

Els Formularis, les Categories i les Constants restauren tota una còpia de seguretat de cop, amb **Vols fer una còpia de seguretat abans de restaurar ?** per conservar el que hi ha ara. A les altres seccions, **Restaura una versió anterior** llista les versions, la més nova primer. Una versió triada mostra en què difereix del text obert, sota **El que canvia Restaura**; **Restaura** la posa a l'editor, sense desar, de manera que **Desa** la conserva i **Reverteix** la descarta. Una versió del fitxer d'un entorn d'execució sense la seva entrada mostra tot el fitxer, i no es pot restaurar. Les instantànies locals es guarden en una carpeta oculta de [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Inventaris locals

Des de la 7.9.0 **Inventari nou** crea l'inventari primer a la carpeta d'inventaris locals, de manera que no cal cap repositori per començar-ne un. Primer demana el nom de l'inventari, comprovat mentre s'escriu: lletres, xifres, punts, guions i guions baixos, i que encara no hi hagi cap inventari amb aquest nom. L'inventari és llavors una carpeta de [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) amb el seu `inventory.yaml` i `group_vars/all.yaml`, i un formulari el nomena amb `inventory:` com qualsevol altre.

A l'explorador, dos botons a la fila d'un inventari, **Fitxer nou de variables de grup** i **Fitxer nou de variables de host**, demanen el nom d'un grup o d'un host i en creen el fitxer, `group_vars/<name>.yaml` o `host_vars/<name>.yaml`. Un inventari dinàmic, un fitxer YAML amb un `plugin:`, no mostra cap grup ni cap host: les pestanyes **Visual** i **Previsualització** diuen quin plugin en llegeix els hosts quan s'executa el playbook, i s'edita a la pestanya **YAML**.

El seu **Push**, en taronja un cop desat, el desa a git: cada repositori d'inventaris és un inventari, de manera que sempre va a un repositori nou. L'opció **Repositori nou** del seu diàleg obre el diàleg **Nou** dels repositoris, amb el nom de l'inventari i l'ús **Inventaris** marcat; un cop clonat el repositori, l'inventari s'hi mou i se'n fa push. Cal `allowInventoryDesign` i accés a **Configuració > Connexions > Repositoris**.

---

## Dissenyadors limitats

Des de la 7.5.0 tres opcions de rol limiten quins formularis, playbooks i workflows mostra el dissenyador, perquè cada equip dissenyi els seus. Totes tres estan activades per defecte i sempre activades per als admins:

| Opció | Desactivada, el dissenyador mostra només |
|---|---|
| `designAllForms` (**Editar Tots els Formularis**) | Els formularis amb uns `roles` que contenen un dels rols de l'usuari, i els subformularis que cap formulari amagat fa servir |
| `designAllPlaybooks` (**Editar Tots els Playbooks**) | Els playbooks que executen els formularis de l'usuari, i els que cap formulari fa servir encara |
| `designAllWorkflows` (**Editar Tots els Fluxos de treball**) | Els fitxers de workflow que executen els formularis de l'usuari, inclosos els imbricats, i els que cap formulari fa servir encara |

Un formulari executa un playbook amb el seu `playbook`, els seus passos d'ansible i els workflows que executa, comptat amb el repositori que indica (`playbookRepository`, des de la 7.8.0, on `__self__` és aquell on és el formulari): `playbooks/site.yml` d'un repositori no és `site.yml` d'un altre. Vegeu [Un repositori amb l'estructura pròpia d'Ansible](../repositories/ansible-layout.html). El que un dissenyador limitat no pot fer:

- **Veure un fitxer amagat.** Mai no es llista ni s'anomena: obrir-ne un respon com un fitxer que no existeix, i un fitxer nou amb el seu nom com un fitxer que ja existeix.
- **Apuntar-hi.** Un formulari que anomena un formulari amagat com a subformulari no en mostra res, i es rebutja un formulari o un fitxer de workflow que anomena un playbook o un workflow amagat.
- **Canviar un subformulari compartit.** Un subformulari que també fa servir un formulari amagat és de només lectura, i un formulari desat ha de conservar un dels rols de l'usuari.
- **Tocar els formularis amagats d'un fitxer.** Un fitxer amb diversos formularis conserva els amagats tal com són en desar, i es rebutja restaurar una còpia de seguretat dels formularis.
- **Afegir codi que executa el servidor.** Un formulari desat no pot guanyar cap expressió ni cap consulta que executi el servidor, i la previsualització d'un formulari encara no desat no executa cap expressió pròpia.
- **Llegir noms de fitxer a la sortida de git.** La sortida d'un pull o d'un push omet les línies que anomenen fitxers.

`allowFormDesign`, `allowPlaybookDesign` i `allowWorkflowDesign` continuen decidint si els fitxers mostrats es poden canviar. Els inventaris, els fitxers de variables, les categories i les constants continuen visibles per a tot dissenyador. Un usuari amb només una part de la configuració veu només els seus propis formularis i fitxers de workflow a les pestanyes **Formularis** de les pàgines de configuració i a la pestanya **Usat per** d'una credencial.
