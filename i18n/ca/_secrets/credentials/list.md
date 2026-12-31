---
layout: default
title: "La pàgina de credencials"
parent: "Credencials"
nav_order: 2
translated_from: d977fe95ec221c03ac94a15d27de3807df0b208a
---

# La pàgina de credencials
{: .no_toc }

La llista de credencials i el diàleg que n'afegeix una
{: .fs-6 .fw-300 }

La pàgina de **Connexions > Credencials** llista totes les credencials amb el seu **Activat**, **Nom**, **Tipus**, **Descripció** i **Usat per**, el nombre de registres, formularis i workflows que la nomenen (vegeu [Credencials en ús](../credentials.html#credentials-in-use)).

**Afegeix una credencial** obre un diàleg per passos:

| Pas | Camps |
|---|---|
| Credencial | Nom (obligatori) i descripció. |
| Tipus | Un de 21 tipus, vegeu més avall. Des de la 7.15.0, també els teus [tipus personalitzats](custom-types.html), pel seu nom. |
| Magatzem | On es guarden l'usuari i la contrasenya: **Base de dades** (xifrats a la base de dades d'AnsibleForms) o **Magatzem de secrets**. Sota **Magatzem de secrets**, **Apunta a una clau** llegeix un secret que ja és al magatzem, i **Escriu a una clau** escriu al magatzem, en prémer **Desa**, l'usuari i la contrasenya escrits al pas **Accés**. Després tria el magatzem i omple la **Referència**; el seu exemple segueix el magatzem: un camí de HashiCorp Vault o un compte de CyberArk. No per a CyberArk ni HashiCorp Vault, amb els quals inicia la sessió un magatzem de secrets. |
| Accés | Amb què i on inicia sessió el tipus, vegeu més avall. |

El pas **Tipus** llista els tipus pel seu nom: AAP, AnsibleForms, API, Ascender, AWX, Registre de contenidors, CyberArk, Base de dades, Git, HashiCorp Vault, Jenkins, LDAP, Microsoft Entra ID, Open ID, Rundeck, Semaphore, Clau de signatura, SMTP, SSH, Col·lector de traces i Usuari i contrasenya (vegeu [Tipus de credencial](types.html)).

El pas **Accés** conté tots els camps del tipus, l'adreça inclosa; no hi ha cap pas de connexió a part. Des de la 7.6.0 alguns tipus pregunten primer com inicien la sessió, i després mostren només el que cal (vegeu [Com inicia la sessió una credencial](types.html#how-a-credential-signs-in)):

| Tipus | Camps del pas Accés |
|---|---|
| Tots els tipus excepte CyberArk i Clau de signatura | La contrasenya, o el que en fa les funcions: la **Contrasenya de l'usuari d'enllaç** de LDAP, el **Secret del client** d'Entra ID i Open ID, el **Token** d'HashiCorp Vault, d'AnsibleForms i de Col·lector de traces, el **Token d'API** de Semaphore, Rundeck i Jenkins, el **Token** o la **Contrasenya** d'AWX, AAP, Ascender i Git, la **Contrasenya o token** d'un registre de contenidors. Cap per a una clau privada SSH o un relay SMTP; opcional amb un certificat d'Entra ID |
| Tots els tipus excepte HashiCorp Vault, AnsibleForms, Semaphore, Rundeck i Clau de signatura | L'usuari: l'AppID de CyberArk, el DN de bind de LDAP, l'ID de client d'Entra ID i Open ID; obligatori per a un registre de contenidors, opcional per a un col·lector de traces. Cap amb **Token** (AWX, AAP, Ascender, Git) o **Sense inici de sessió** (SMTP) |
| SSH, Base de dades | **Amfitrió** i **Port**; per a una base de dades també el seu **Motor** i la **Base de dades** |
| SSH | Des de la 7.6.0 **Inicia la sessió amb**: **Contrasenya**, o **Clau privada** amb la **Clau privada** i la seva **Frase de pas** opcional |
| AWX, AAP, Ascender, Git | Des de la 7.6.0 **Inicia la sessió amb**: **Token** (sense usuari) o **Contrasenya** (un usuari i la seva contrasenya) |
| Usuari i contrasenya, API | Des de la 7.6.0 l'interruptor **Afegeix un host i un port**, després de la contrasenya, mostra un **Amfitrió** i un **Port** opcionals |
| SMTP | **Servidor de correu** (obligatori), **Port de correu** i **Utilitza TLS**; des de la 7.6.0 **Inicia la sessió amb**: **Sense inici de sessió** (un relay) o **Inici de sessió** (un usuari i la seva contrasenya) |
| LDAP | Els **Servidors** del directori (obligatori), el seu **Port** i **Activa TLS**; amb TLS, **Ignora els certificats**, o el **Paquet de CA** i un **Certificat** de client |
| Microsoft Entra ID | **ID del tenant** (obligatori) i **URI de redirecció**; des de la 7.6.0 **Inicia la sessió amb**: **Secret** (el **Secret del client**) o **Certificat** (un **Certificat** i la seva clau privada, només correu) |
| Open ID | **Emissor** (obligatori) i **URI de redirecció** |
| HashiCorp Vault, CyberArk, AnsibleForms, AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | **Servidor**, l'adreça on inicia sessió, obligatori, amb **Omet la verificació del certificat** i el **Paquet de CA** |
| CyberArk | **Certificat de client** i **Clau del client** |
| Col·lector de traces | **Capçalera del token**, la capçalera que porta el token, `Authorization` si és buida |
| Clau de signatura | La **Clau privada** de cosign (obligatòria) i la seva contrasenya, la **Frase de pas** |

Amb **Apunta a una clau**, no es demanen l'usuari ni la contrasenya: els dona el magatzem. El pas **Accés** només conserva llavors els camps d'adreça del tipus (SSH, base de dades, servidors de correu i de directori, l'adreça d'un servidor, l'amfitrió i el port opcionals d'Usuari i contrasenya i d'API des de la 7.6.0, l'usuari i la capçalera del token d'un col·lector de traces), i un accés Git o de registre de contenidors no té pas **Accés**: es desa des del pas **Magatzem**.

Amb **Escriu a una clau** (des de 7.6.0), el pas **Accés** demana l'usuari i la contrasenya, i només ofereix les tries d'inici de sessió amb contrasenya (vegeu [Com inicia la sessió una credencial](types.html#how-a-credential-signs-in)), i **Desa** els escriu al magatzem a la **Referència**; AnsibleForms només en conserva el magatzem i la referència. Només s'ofereixen els magatzems que permeten escriure, i **Afegeix un magatzem de secrets** en crea un amb l'escriptura ja activada. Una clau que ja té un secret només es reemplaça si **Sobreescriu un secret que ja hi sigui** està marcat, vegeu [Escriure credencials](../secret-stores/#writing-credentials).

Una fila obre la pàgina pròpia de la credencial. El seu menú ofereix **Edita**, **Prova la connexió** (només credencials de base de dades), **Activa** o **Desactiva** (des de la 7.9.0, a l'instant, vegeu [Desactivar una credencial](../credentials.html#turning-a-credential-off)) i **Suprimeix**. La contrasenya es canvia a la pàgina de la credencial, a la seva pestanya **Accés**.
