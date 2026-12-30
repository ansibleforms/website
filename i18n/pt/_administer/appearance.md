---
layout: default
title: "Aparência"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Aparência
{: .no_toc }

As predefinições, o nome, o logótipo, o ícone do navegador, as ligações do cabeçalho e as etiquetas ao lado do logótipo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: dê à instância o aspeto da sua organização, em **Definições > Aparência**, com a opção de função `showSettings`. A opção de função `showAppearanceSettings` sozinha também abre estas páginas, anúncios incluídos, sem o resto das definições.

As páginas deste grupo são **Predefinições**, **Marca**, **Ligações**, **Etiquetas** e **Anúncios**; os anúncios têm uma página própria, [Anúncios](announcements.html). A partir da 7.12.0, **Marca** reúne o nome, o logótipo e o ícone em três separadores, **Nome**, **Logótipo** e **Ícone**; antes, cada um tinha uma página própria. Uma predefinição, um nome, uma ligação ou uma etiqueta guardados aparecem de imediato em todos os navegadores abertos.

Estas definições também podem ser guardadas no [config seed](seed/) ou num repositório, como [Configuração como código](repositories/config-as-code.html). Um campo que o seed declara é só de leitura na sua página.

---

## Predefinições

**Predefinições** define o aspeto da aplicação para um utilizador que não fez uma escolha própria nas suas [preferências](profile/preferences.html); a escolha do próprio utilizador prevalece sempre:

| Campo | Opções | Sem escolha |
|---|---|---|
| **Tema predefinido** | Seguir o navegador, Claro, Escuro ou Cor, com uma de 12 cores para Cor | Seguir o navegador (Claro até à 7.2) |
| **Idioma predefinido** | Os idiomas da aplicação, guardado em [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Inglês |
| **Vista de formulários predefinida** | Mosaicos ou Lista, para a página de formulários | Mosaicos |
| **Largura predefinida do menu** | De 16 a 32 rem, para os menus da esquerda | 21 rem |
| **Fuso horário predefinido** | UTC, o navegador de cada utilizador, ou qualquer fuso pelo nome | UTC |
| **Formato de data predefinido** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`, mostrado com a data de hoje | `YYYY-MM-DD` |

O idioma é uma variável de ambiente e aplica-se sem reiniciar. Com [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) a `0`, a página mostra-o só de leitura.

A largura do menu é a dos menus da esquerda dos utilizadores que não fixaram a sua, arrastando a borda ou nas suas [preferências](profile/preferences.html).

A partir da 7.11.0, a página está organizada nos separadores das preferências do perfil: primeiro **Tema**, depois os outros por ordem alfabética do seu título no idioma do utilizador, em português **Data e hora** (fuso horário e formato de data, com uma pré-visualização da hora atual), **Disposição** (vista de formulários e largura do menu) e **Idioma**. A sua caixa de pesquisa lista as correspondências sob o nome de cada separador.

### Seguir o navegador

A partir da 7.3.0, **Seguir o navegador** mostra a cada utilizador o tema claro ou escuro que o seu navegador pede, e muda com ele.

É a predefinição quando não se escolhe nenhum tema predefinido, por isso uma instalação nova segue o navegador. Passar o ponteiro por uma das cores de **Cor** pré-visualiza a aplicação nessa cor; o tema que tinha volta quando o ponteiro sai, e nada é guardado até clicar em **Guardar**.

---

## Nome

**Marca > Nome** guarda o **Nome da aplicação**, mostrado no separador do navegador e na página de início de sessão. Vazio, o separador do navegador mostra `AnsibleForms` e a página de início de sessão não mostra nenhum nome.

---

## Logótipo

**Marca > Logótipo** substitui o logótipo do AnsibleForms no cabeçalho por uma imagem sua, mostrada em todos os temas:

| Regra | Valor |
|---|---|
| Tipos | PNG, JPEG, WEBP, GIF e SVG |
| Tamanho máximo do ficheiro | 900 KB |
| Tamanho no cabeçalho | No máximo 200 × 33 px, mantendo as proporções |

Escolha um ficheiro, veja a sua pré-visualização em **Novo logótipo** e clique em **Carregar**. **Logótipo atual** mostra o logótipo em uso e o tamanho com que o cabeçalho o apresenta. **Remover logótipo personalizado** repõe o logótipo predefinido, que acompanha o tema.

---

## Ícone

**Marca > Ícone** substitui o ícone do AnsibleForms no separador do navegador e nos marcadores:

| Regra | Valor |
|---|---|
| Tipos | PNG, ICO, SVG, WEBP, GIF e JPEG |
| Tamanho máximo do ficheiro | 256 KB |
| Melhor resultado | Uma imagem quadrada de pelo menos 64 × 64 px, ou um SVG |

Escolha um ficheiro, veja a sua pré-visualização em **Novo ícone** e clique em **Carregar**; **Remover o ícone personalizado** repõe o ícone predefinido.

---

## Ligações

**Ligações** define as ligações do cabeçalho, para todos os utilizadores com sessão iniciada, em dois separadores.

**Integradas** tem o interruptor **Designer**, guardado em [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) e aplicado sem reiniciar. Desligado, o designer desaparece para todos: a sua ligação, a sua página e a sua API.

A partir da 7.14.0 tem também o interruptor **Observabilidade**, guardado em [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), ligado por predefinição e também aplicado sem reiniciar. Desligado:

- As [páginas de observabilidade](observability/) desaparecem para todos, administradores incluídos, e os seus endereços não são encontrados.
- O [registo de auditoria](observability/audit-log.html) e o [registo do servidor](production/logs.html) continuam para quem os pode ler, e a ligação do cabeçalho chama-se **Registos**.
- Nada é acrescentado ao histórico que estas páginas guardam. O que foi guardado antes é removido ao fim de 90 dias.
- A API continua a responder a quem tem a opção de função.

**Personalizadas** guarda as suas próprias ligações, como uma wiki, um runbook ou um portal de suporte. **Adicionar ligação** adiciona uma linha com estes campos:

| Campo | Significado |
|---|---|
| **Ícone** | O ícone antes da etiqueta, escolhido de uma lista |
| **Etiqueta** | O texto da ligação, com 30 caracteres no máximo |
| **Endereço** | Um site (`https://…`) ou uma página da aplicação (`/forms/all`) |
| **Novo separador** | Abre a ligação num novo separador do navegador |

Os botões de uma linha movem-na: **→** coloca a ligação dentro da ligação acima dela, que passa a abrir como um menu no cabeçalho, **←** volta a tirá-la para o cabeçalho, e as setas para cima e para baixo movem-na (um menu com as ligações que tem dentro). Um menu não precisa de endereço próprio.

O cabeçalho comporta no máximo 5 das suas ligações depois das integradas, e no máximo 10 dentro de cada menu.

---

## Etiquetas

As etiquetas ao lado do logótipo dizem que instância é esta, como PRODUCTION ou EU.

### A lista de etiquetas

A partir da 7.3.0, **Definições > Aparência > Etiquetas** guarda várias etiquetas ao lado do logótipo do cabeçalho, como PRODUCTION e EU:

| Coluna | Significado |
|---|---|
| **Ativado** | Se a etiqueta aparece ao lado do logótipo e na página de início de sessão |
| **Etiqueta** | O seu texto, mostrado como a pílula colorida que o cabeçalho apresenta |

As linhas estão pela ordem do cabeçalho. Um clique numa linha, ou **Editar** no menu da sua linha, abre a página da etiqueta; o menu da linha tem também **Ativar** ou **Desativar**, conforme o caso, **Mover para cima** e **Mover para baixo** para alterar a ordem, e **Eliminar**.

O cabeçalho e a página de início de sessão mostram as etiquetas ativadas pela sua ordem. A partir de três, um **+N** cinzento guarda as restantes na sua dica, e um telemóvel mostra a primeira etiqueta e o **+N**. Uma etiqueta guardada aparece de imediato em todos os navegadores abertos.

### Adicionar uma etiqueta

**Adicionar etiqueta** abre uma caixa de diálogo com os dois campos da etiqueta, ambos obrigatórios:

| Campo | Significado |
|---|---|
| **Etiqueta** | O texto da etiqueta, como PRODUCTION, com 40 caracteres no máximo |
| **Cor** | Azul, verde, âmbar, laranja, vermelho ou cinzento, como amostras redondas; vermelho de início |

Uma pré-visualização mostra o cabeçalho com todas as etiquetas ativadas e a nova à medida que é escrita. Uma etiqueta nova fica ativada e vem depois das outras. A sua página tem um separador, **Detalhes**, com os mesmos campos, a sua **Ordem** entre as etiquetas (a mais baixa primeiro), o interruptor **Ativada** e a pré-visualização, todos gravados com **Guardar**.

### A etiqueta de ambiente da 7.2

Até à 7.2, **Definições > Aparência > Ambiente** definia uma única etiqueta ao lado do logótipo.

Com uma só etiqueta, PRODUCTION EU e PRODUCTION US ficavam ambas como PRODUCTION quando várias instâncias estavam abertas lado a lado. A partir da 7.3.0, a atualização faz dessa etiqueta a primeira da lista, com o seu texto, a sua cor e se aparecia ou não, e até à 7.13 o antigo endereço **Ambiente** abria a lista.

### Etiquetas no config seed

A partir da 7.3.0, o [config seed](seed/) declara etiquetas na sua secção `labels`, cada uma com o seu texto e, opcionalmente, a sua cor:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` é um de `blue`, `green`, `amber`, `orange`, `red` ou `grey`, e `position` ordena-as, a mais baixa primeiro. Uma etiqueta declarada no seed fica só de leitura na sua página, como qualquer [objeto gerido](seed/managed-objects.html).
