---
layout: default
title: "Resolució de problemes"
parent: "Secrets des de l'entorn"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Resolució de problemes
{: .no_toc }

Una variable que falta, que es rebutja o que no és la que esperes
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: els missatges del seed són al registre del servidor, els d'un repositori a la sortida del seu pull.

---

## Els missatges

El missatge indica la variable o el camp:

| Missatge | Què cal fer |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | Al seed: defineix la variable on s'executa l'aplicació, i torna-la a iniciar. Un valor buit compta com a definit |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | El mateix, per a una entrada d'un repositori: defineix-la, reinicia, i torna a fer pull |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Substitueix el secret en clar per una variable, i canvia aquest secret, ja que git en conserva l'historial |
| `it references DB_PASSWORD, the server's own` | Fes servir una variable amb un altre nom: un repositori mai llegeix les del servidor mateix |

---

## La variable hi és?

Això diu si una variable ha arribat al servidor, sense mostrar-ne el valor:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## El valor està definit, però l'inici de sessió falla

Probablement el valor que ha arribat no és el que has escrit:

| On es defineix | Què cal comprovar |
|---|---|
| Un `env_file` de Compose | Un `$` del valor se substitueix: posa el valor entre cometes simples |
| Un fitxer per a `docker run --env-file` | Les cometes passen a formar part del valor: no en posis |
| Un `Secret` de Kubernetes fet a partir d'un fitxer o amb `base64` | Un salt de línia al final forma part del valor: fes servir `--from-literal`, o `printf '%s'` en lloc de `echo` |
| A qualsevol lloc, després d'un canvi | El servidor encara té el valor antic: [reinicia'l](changing-a-secret.html#restarting-the-server) |
