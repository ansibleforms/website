---
layout: default
title: "Cambiarlo"
parent: "Claves de cifrado"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Cambiarlo
{: .no_toc }

Definirlo por primera vez, o sustituirlo, sin perder ningún secreto guardado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: desde la 7.3.0, un `ENCRYPTION_SECRET` nuevo vuelve a cifrar todos los secretos guardados en el siguiente arranque. En versiones anteriores hay que introducir de nuevo cada secreto.

---

## Cómo funciona

El worker lo hace al arrancar, antes de que nada más escriba un secreto:

1. Averigua con qué clave se cifraron los secretos guardados: la nueva, la anterior o la predeterminada pública.
2. Descifra cada secreto con esa clave, y lo cifra con la nueva.
3. Los guarda todos a la vez: si algo falla, no se cambia nada y el servidor no arranca.

Una instancia sin `AF_ROLE` es su propio worker, así que basta con reiniciarla.

---

## Qué definir

Depende de la clave en uso hasta ahora:

| Hasta ahora | Qué definir |
|---|---|
| Ningún `ENCRYPTION_SECRET`, es decir, la clave predeterminada pública | Solo `ENCRYPTION_SECRET`, con la clave nueva |
| Una clave propia | `ENCRYPTION_SECRET` con la clave nueva, y [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) con la antigua, para un solo arranque |

---

## Paso a paso

Para un solo servidor, con la clave antigua a mano:

1. Haz una [copia de seguridad](../../production/backups.html), y guarda la clave antigua en tu gestor de secretos: la copia solo se puede leer con esa clave.
2. Deja que terminen los playbooks en pausa. Lo que guardaron no se vuelve a cifrar, así que no pueden continuar tras un reinicio con la clave nueva.
3. Define las variables como se indica arriba, por ejemplo:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Reinicia el servidor, y busca esta línea en su registro:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Elimina `ENCRYPTION_SECRET_PREVIOUS`, y reinicia una vez más.
6. Guarda la clave nueva en tu gestor de secretos.

---

## Con varios nodos

Un nodo del controlador con la clave antigua no puede leer un secreto cifrado con la nueva, y uno que guarde una credencial la escribiría con la clave antigua. Así que cámbialos todos a la vez:

1. Detén los nodos del controlador y el worker.
2. Define el `ENCRYPTION_SECRET` nuevo en todos ellos, y `ENCRYPTION_SECRET_PREVIOUS` en el worker.
3. Arranca el worker, y espera a que aparezca la línea en su registro.
4. Arranca los nodos del controlador.
5. Da la clave nueva a cada [runner de Node](../../rte/run.html) en modo base de datos que se registra a sí mismo. Un runner en un modo de socket no necesita nada.

---

## Si la clave se filtró

Una clave nueva protege lo que se guarda a partir de ahora, no lo que ya se copió. Cuando alguien pueda haber tenido tanto la clave antigua como la base de datos o una copia de seguridad, cambia también las propias contraseñas y los propios tokens, en los sistemas a los que pertenecen.
