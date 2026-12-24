---
layout: default
title: "Contas que dão administração"
parent: "Utilizadores e grupos"
nav_order: 5
translated_from: 039d1fab585d306325f61d6f7fa1457f82a0a9a4
---

# Contas que dão administração
{: .no_toc }

Os utilizadores e grupos que só um administrador pode alterar
{: .fs-6 .fw-300 }

---

Para administradores que dão `showSettings` ou, a partir da 7.13.0, `showAccessSettings` a utilizadores sem a função admin.

A [função admin](../repositories/roles/admin-and-default.html#the-admin-role) nomeia grupos e utilizadores locais, por isso só um administrador pode alterar as contas e os grupos que ela nomeia. A partir da 7.6.0, o mesmo vale para qualquer outra função com a [opção `admin`](../repositories/role-options.html): abaixo, a função admin representa todas elas. Um utilizador com `showSettings` mas sem a função admin não pode alterar, bloquear, mudar de grupo, definir a palavra-passe, revogar os tokens de API nem eliminar uma conta local que a função admin nomeia (diretamente ou através de um dos seus grupos). Também não pode criar, renomear nem eliminar um grupo que a função admin nomeia, nem colocar um utilizador num deles. O mesmo vale para um utilizador LDAP ou SSO que corresponde à função admin: bloqueá-lo, terminar as suas sessões, esquecê-lo e revogar os seus tokens de API cabem a um administrador. O servidor responde a um pedido destes com `403`.

Um utilizador com `showAccessSettings` mas sem `showSettings` está ainda mais limitado: só pode alterar as contas e os grupos que não têm mais direitos do que os seus, sejam ou não de um administrador.
