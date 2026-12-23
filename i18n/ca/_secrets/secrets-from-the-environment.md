---
layout: default
title: "Secrets des de l'entorn"
nav_order: 3
has_children: true
has_toc: false
translated_from: 7cabf1f4c40242061cf8395bfe9d30b452ad600b
---

# Secrets des de l'entorn
{: .no_toc }

Fes arribar una contrasenya o un token al config seed o a un repositori git sense escriure'l allà
{: .fs-6 .fw-300 }

---

Per a administradors que guarden la configuració d'AnsibleForms en un fitxer: com rep el seu valor un `${VARIABLE}` que hi ha dins, a cada plataforma.

---

## Com funciona

El [config seed](seed/) i els fitxers d'un [repositori git](repositories/config-as-code.html) anomenen un secret en lloc de contenir-lo. El valor ve d'una variable d'entorn del servidor:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

Així comença el fitxer d'un repositori; al config seed les mateixes entrades van sota `credentials:` i els seus `items:`, vegeu [Exemple](seed/example.html).

Per tant, un secret necessita dos passos:

1. Escriu `${LDAP_BIND_PASSWORD}` al fitxer, en lloc de la contrasenya.
2. Defineix `LDAP_BIND_PASSWORD` a l'entorn del servidor, com mostren les pàgines de sota.

Les variables es defineixen on s'executa l'**aplicació**, a cada node d'aplicació quan n'hi ha diversos. Un runner no les necessita.

---

## En aquesta secció

Comença per la pàgina de la teva plataforma:

| Pàgina | Què tracta |
|---|---|
| [Variables en un fitxer](secrets-from-the-environment/variables-in-files.html) | Com escriure'n una, i en què difereixen el seed i un repositori |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | Un `Secret`, External Secrets, Sealed Secrets, SOPS i l'injector de Vault |
| [Docker i Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, secrets de Podman i de Swarm, o un script |
| [Sense contenidor](secrets-from-the-environment/without-a-container.html) | La instal·lació nativa, un servei propi, o un shell |
| [Canviar un secret](secrets-from-the-environment/changing-a-secret.html) | Un valor nou, a cada plataforma |
| [Resolució de problemes](secrets-from-the-environment/troubleshooting.html) | Els missatges, i com comprovar que una variable ha arribat |

---

## Sense variables d'entorn

Un [magatzem de secrets](secret-stores/) evita les variables: AnsibleForms llegeix el secret de HashiCorp Vault o CyberArk quan el necessita.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

El fitxer indica llavors on és el secret, i no una variable. Un secret canviat es fa servir sense reiniciar, un cop passat el temps de memòria cau del magatzem (60 segons si no s'ha canviat). Només l'accés del magatzem mateix encara necessita una variable, o s'escriu a l'aplicació.
