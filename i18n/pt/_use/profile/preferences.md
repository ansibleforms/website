---
layout: default
title: Preferências
parent: O seu perfil
nav_order: 2
translated_from: 17916f54fec0bfa438b7a208e394668bcc08b141
---

# Preferências
{: .no_toc }

Idioma, tema, datas, largura do menu e notificações
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## As preferências

A vista Preferências muda o aspeto do AnsibleForms para si. Cada escolha é guardada no navegador onde a faz, pelo que outro navegador ou computador começa com as predefinições.

| Definição | Opções | Também definida a partir de |
|---|---|---|
| Idioma | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (japonês), 简体中文 (chinês simplificado) | a bandeira no cabeçalho |
| Tema | Seguir o navegador, Claro, Escuro, ou Cor (um cabeçalho numa cor que escolher) | o ícone do sol no cabeçalho |
| Vista de formulários | Mosaicos ou Lista | o botão na página Formulários |
| Largura do menu | De 16 a 32 rem | arrastar a borda de um menu |
| Fuso horário | UTC, o fuso deste navegador, ou qualquer fuso pelo nome | só aqui |
| Formato de data | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY` | só aqui |
| Notificações no ambiente de trabalho | Ligadas ou desligadas | só aqui |

A partir da 7.11.0, a vista está em separadores, cada um no seu próprio endereço (`/profile/preferences/<tab>`): primeiro **Tema**, depois os outros por ordem alfabética do seu título no seu idioma, em português **Data e hora** (fuso horário e formato de data), **Disposição** (vista de formulários e largura do menu, em `/profile/preferences/appearance`), **Idioma** e **Notificações**. A caixa de pesquisa por cima deles lista as definições que correspondem sob o nome do seu separador. Uma escolha é um rascunho até **Guardar**, e sair da vista com uma alteração por guardar pede confirmação primeiro.

**Seguir o navegador** passa a claro ou escuro como o navegador, e muda com ele. É o tema predefinido a partir da 7.3.0, a menos que o seu administrador escolha outro. Passar o rato sobre uma cor do tema **Cor**, aqui ou no menu de temas do cabeçalho, pré-visualiza a aplicação nessa cor, e o tema anterior volta quando o ponteiro sai da paleta; nada muda até um clique.

---

## Os menus da esquerda

A partir da 7.11.0, os menus da esquerda do Designer, das Definições, das Tarefas e do seu perfil, e a lista de categorias da página de formulários, podem ser redimensionados e ocultados.

Arraste a borda direita de um menu da esquerda para lhe dar entre 16 e 32 rem de largura, 21 rem por predefinição: todos os menus da esquerda ficam com a nova largura. Um duplo clique na borda repõe a largura predefinida.

O botão do menu, três linhas antes do logótipo no cabeçalho, oculta o menu da esquerda e volta a mostrá-lo. Ao passar o rato, as linhas tornam-se uma seta que aponta para onde um clique leva o menu: para a esquerda enquanto está visível, para a direita enquanto está oculto. O botão só aparece nas páginas com um menu da esquerda, e a partir da largura de um tablet, pois num telemóvel o menu fica por cima da página.

A largura, e se o menu está oculto, ficam guardados neste navegador como as outras preferências.

---

## Notificações no ambiente de trabalho

O separador **Notificações**, e o que diz uma notificação de ambiente de trabalho, estão descritos em [Na aplicação](../notifications/in-the-app.html#desktop-notifications).

---

## Fuso horário

As datas e horas em todo o AnsibleForms são mostradas no fuso horário que selecionar. Isto inclui as horas de início e de fim das tarefas, o registo de auditoria, a página de estado, as cópias de segurança, as tarefas guardadas e a expiração de um token de API. Mudar o fuso horário atualiza de imediato todas as páginas, sem recarregar.

Até escolher um, aplica-se o fuso horário que o seu administrador definiu para todos (**Definições > Aparência > Predefinições**, ver [Aparência](../appearance.html)), **UTC** se não tiver sido alterado. **Este navegador** segue o fuso horário do seu computador, e a lista contém todos os fusos pelo nome, como `Europe/Madrid`. O cartão mostra a hora atual no fuso e formato selecionados.

---

## Formato de data

O formato de data define como se lê a parte da data de cada data, com cada opção mostrada com a data de hoje: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`. Até escolher um, aplica-se o formato de data predefinido do seu administrador, `YYYY-MM-DD` se não tiver sido alterado. Tal como as outras escolhas, fica guardado neste navegador.

---

## O que mantém as horas do servidor

Há duas exceções que mantêm as horas do próprio servidor:

- **O registo do servidor e o resultado das tarefas** são texto que contém as horas que o servidor lá escreveu.
- **As horas que introduz**, como quando uma tarefa planeada deve correr, e os agendamentos cron, funcionam como antes.
