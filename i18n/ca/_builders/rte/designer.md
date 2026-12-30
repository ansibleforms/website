---
layout: default
title: "Al Dissenyador"
parent: "Entorns d'execució"
nav_order: 2
translated_from: 0ca880ea6918df0b1248499bd5d03b7ec7e66c7a
---

# Entorns d'execució al Dissenyador
{: .no_toc }

Defineix un entorn d'execució al Dissenyador, desa'l a git i compila'l
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a autors de formularis i administradors: descriu la imatge que necessiten els teus playbooks, i deixa que un builder la construeixi, des de la 7.9.0.

---

## Construeix-lo al Dissenyador

Des de 7.9.0 descrius un entorn d'execució al Dissenyador; un [builder](builder.html) construeix la seva imatge, la puja i la signa.

1. Dona a un repositori l'ús **Entorns d'execució** (**Configuració > Connexions > Repositoris**); hi desa les definicions.
2. Obre **Entorns d'execució** al Dissenyador, fes clic a **Nou entorn d'execució**, posa-li un nom i omple'l a **Visual** o a **YAML**.
3. **Desa**, després **Push** per fer-ne commit al repositori, i **Compila**: la compilació és una tasca a la pàgina **Tasques**, amb el seu log en directe.

Tots els entorns d'execució es compilen a partir de l'`ansibleforms-rte-base` de la versió de l'aplicació; per això un que té l'etiqueta `app` i la imatge compilada per a una versió anterior surt en un avís a sobre de l'editor, amb **Recompila**. **Compila** necessita un builder en línia, i es posa taronja quan la definició ha canviat des de l'última compilació correcta.

Un formulari executa les seves tasques en un entorn d'execució amb una compilació correcta indicant-lo, `executionEnvironment: rte-netapp`, en un runner que executa cada tasca en un contenidor propi (vegeu [El seu entorn d'execució](../forms/ansible.html#its-execution-environment)). Troba la imatge a través de la tasca de l'última compilació correcta, que des de la 7.14.0 es [conserva](../jobs/cleanup.html#job-retention) mentre l'entorn existeix.

---

## La definició

Cada entorn d'execució és una carpeta pròpia al repositori, amb el seu nom, que només conté la seva definició:

```text
execution_environments/
  rte-netapp/
    execution_environment.yaml
```

El seu `execution_environment.yaml` llista el que va a la imatge, sota `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Totes les claus excepte el nom es poden ometre, tot i que una compilació necessita un `registry`; la barra d'eines de la pestanya **YAML** ajusta cada part en un diàleg.

Abans de la 7.10.0 la clau era `runner_rte:`, i encara es llegeix: el Dissenyador la reanomena quan desa una entrada del fitxer. Abans de la 7.11.0 el fitxer es deia `rte.yaml`, que també es llegeix.

| Clau | Què és |
|---|---|
| `name` | El nom de l'entorn d'execució, el de la seva carpeta i el de la seva imatge: lletres minúscules, dígits, punts, guions i guions baixos |
| `arch` | `all`, una imatge per a amd64 i arm64 com les publicades, o només `amd64` o `arm64`; `all` si s'omet. Una arquitectura diferent de la del host del builder necessita [QEMU en aquest host](builder/architectures.html) |
| `python` | El python que executa la imatge, de 3.11 a 3.15; 3.15 si s'omet |
| `ansible_core` | Una release d'ansible-core (`2.22`) o una versió (`2.22.0`) que funcioni amb aquest python; la més recent que ho faci si s'omet |
| `ansible_collections` | Les col·leccions, cadascuna amb el seu `name` (namespace.name), una `version` opcional, l'última si s'omet, i un `source` opcional, el servidor Galaxy d'on ve. El que cada col·lecció necessita, el seu `requirements.txt` i `bindep.txt` (o el seu `meta/execution-environment.yml`), s'instal·la amb ella, com fa ansible-builder |
| `python_packages` | Paquets de python, com a línies d'un `requirements.txt`; es rebutja una línia que comença per `-`, una opció com ara `-r` o `--index-url` |
| `os_packages` | Paquets de Debian 13 (trixie) |
| `registry` | `name`: un registre de [Connexions > Registres](../registries.html), que en conté l'adreça, la comprovació TLS i el login; `path`: el camí de la imatge, el seu nom si s'omet; `tag`: `app`, la versió de l'app (`7.9.0`), perquè una recompilació segueixi cada actualització, o una etiqueta pròpia |
| `sbom` | Puja una llista de materials de programari (SBOM) amb la imatge; activat si s'omet, `false` per no pujar-la |
| `sign` | `credential`: una credencial de **Clau de signatura**, amb què el builder signa la imatge amb cosign 3; comprova-la amb `cosign verify --key <public key>` de cosign 3 (cosign 2 no llegeix les seves signatures) |

El Dockerfile, `ansible.cfg` i els fitxers de requisits es tornen a escriure a cada compilació, a partir de la definició i de la versió de l'app, de manera que mai no queden desfasats al repositori. La pestanya **Fitxers** els mostra tal com els rep el builder.

---

## La secció Entorns d'execució

La secció té l'explorador de fitxers i l'editor del Dissenyador, com les altres. L'explorador llista cada definició, amb **Nou entorn d'execució** a la seva capçalera. La pestanya **Visual** mostra la **Imatge base** sobre la qual es construeix l'entorn d'execució, la pestanya **YAML** té els botons de l'editor de text, i **Valida** comprova el YAML obert. **Importa**, a la barra d'eines, afegeix les definicions d'un fitxer YAML. L'historial d'un entorn d'execució és l'historial de git del seu fitxer, i cada versió mostra la seva entrada (vegeu [El Dissenyador](../designer/)).

Dues [opcions de rol](../repositories/role-options.html) diuen qui els pot canviar i compilar: `allowRteDesign`, activada per defecte, edita les definicions, i `allowRteBuild`, d'un admin per defecte, les compila. Sense la primera, la secció és només de lectura.
