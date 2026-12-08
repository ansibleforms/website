---
layout: default
title: Predefinições
parent: Aparência
nav_order: 1
translated_from: 10ca7ddd084d519e1df311e9dad9d9a8943dda09
---

# Predefinições
{: .no_toc }

O tema, o idioma, as datas e a largura do menu para quem não escolheu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## As predefinições

**Predefinições** define o aspeto da aplicação para um utilizador que não fez uma escolha própria nas suas [preferências](../profile/preferences.html); a escolha do próprio utilizador prevalece sempre:

| Campo | Opções | Sem escolha |
|---|---|---|
| **Tema predefinido** | Seguir o navegador, Claro, Escuro ou Cor, com uma de 12 cores para Cor | Seguir o navegador (Claro até à 7.2) |
| **Idioma predefinido** | Os idiomas da aplicação, guardado em [`DEFAULT_LANGUAGE`](../customization/server.html#env_DEFAULT_LANGUAGE) | Inglês |
| **Vista de formulários predefinida** | Mosaicos ou Lista, para a página de formulários | Mosaicos |
| **Largura predefinida do menu** | De 16 a 32 rem, para os menus da esquerda | 21 rem |
| **Fuso horário predefinido** | UTC, o navegador de cada utilizador, ou qualquer fuso pelo nome | UTC |
| **Formato de data predefinido** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`, mostrado com a data de hoje | `YYYY-MM-DD` |

O idioma é uma variável de ambiente e aplica-se sem reiniciar. Com [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT) a `0`, a página mostra-o só de leitura.

A largura do menu é a dos menus da esquerda dos utilizadores que não fixaram a sua, arrastando a borda ou nas suas [preferências](../profile/preferences.html).

A partir da 7.11.0, a página está organizada nos separadores das preferências do perfil: primeiro **Tema**, depois os outros por ordem alfabética do seu título no idioma do utilizador, em português **Data e hora** (fuso horário e formato de data, com uma pré-visualização da hora atual), **Disposição** (vista de formulários e largura do menu) e **Idioma**. A sua caixa de pesquisa lista as correspondências sob o nome de cada separador.

---

## Seguir o navegador

A partir da 7.3.0, **Seguir o navegador** mostra a cada utilizador o tema claro ou escuro que o seu navegador pede, e muda com ele.

É a predefinição quando não se escolhe nenhum tema predefinido, por isso uma instalação nova segue o navegador. Passar o ponteiro por uma das cores de **Cor** pré-visualiza a aplicação nessa cor; o tema que tinha volta quando o ponteiro sai, e nada é guardado até clicar em **Guardar**.
