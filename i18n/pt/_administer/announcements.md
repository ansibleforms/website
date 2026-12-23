---
layout: default
title: "Anúncios"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Anúncios
{: .no_toc }

Mensagens sob o cabeçalho para todos, como uma janela de manutenção, cada uma visível do seu início ao seu fim
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: informe todos os utilizadores de uma janela de manutenção ou de um incidente, em **Definições > Aparência > Anúncios**.

A página precisa da opção de função `showSettings` ou `showAppearanceSettings`. A partir da 7.3.0 é uma só lista, e cada anúncio tem a sua própria página e o seu interruptor Ativado.

---

## Onde aparecem

Os anúncios aparecem como uma linha sob o cabeçalho de todas as páginas, para todos os utilizadores com sessão iniciada, cada um na cor do seu tipo.

Podem aparecer vários ativados ao mesmo tempo, o mais recente primeiro. A página de início de sessão e um formulário incorporado noutro site não mostram nenhum.

Cada um tem um botão de fechar. Um anúncio fechado continua fechado nesse separador do navegador até o separador ser fechado, ou até a sua mensagem ou a sua data de fim mudarem. Um anúncio guardado chega de imediato a todos os navegadores abertos; um que atinge a sua data de início ou de fim aparece ou desaparece neles em menos de um minuto.

---

## Adicionar um

**Adicionar anúncio** abre um assistente de dois passos. **Mensagem** pergunta o que diz:

| Campo | Significado |
|---|---|
| **Mensagem** | O texto, no máximo 500 caracteres. Obrigatório. |
| **Tipo** | A sua cor e o seu ícone: azul para Informação (o predefinido), âmbar para Aviso, vermelho para Perigo |

**Quando** pergunta quando aparece:

| Campo | Significado |
|---|---|
| **Data de início** | Aparece a partir deste momento. Deixe-a vazia para o mostrar de imediato. |
| **Data de fim** | Neste momento é ocultado e eliminado. Deixe-a vazia para o manter até o eliminar. |

A data de fim tem de ser posterior à data de início e estar no futuro.

---

## A lista

**Definições > Aparência > Anúncios** lista todos os anúncios que ainda não terminaram, com estas colunas:

| Coluna | Significado |
|---|---|
| **Ativado** | Se aparece sob o cabeçalho desde o seu início até ao seu fim (a partir da 7.3.0) |
| **Mensagem** | O texto sob o cabeçalho |
| **Tipo** | Informação, Aviso ou Perigo |
| **Data de início** | Quando começa a aparecer; `–` quando aparece de imediato |
| **Data de fim** | Quando termina; `–` quando aparece até ser eliminado |
| **Criado por** | Quem o adicionou |

Um clique numa linha, ou **Editar** no menu da sua linha, abre a página do anúncio. O menu tem também **Ativar** ou **Desativar**, e **Eliminar**.

Quando a sua data de fim passa, o anúncio é eliminado: a lista só guarda os que estão para vir e os que estão a aparecer.

---

## A página de um anúncio

A partir da 7.3.0, cada anúncio abre na sua própria página, em `/settings/announcements/<id>`, com um separador, **Detalhes**.

Contém a mensagem, o tipo, as datas de início e de fim e o interruptor **Ativado**, todos gravados com **Guardar**. **Eliminar** remove o anúncio. O título da página identifica-o pelos primeiros caracteres da sua mensagem.

---

## Ativar ou desativar um anúncio

A partir da 7.3.0, cada anúncio é ativado ou desativado individualmente, com o seu interruptor **Ativado**.

Um anúncio novo fica ativado. **Desativar** no menu da sua linha oculta-o de imediato sob o cabeçalho e mantém-no na lista, e **Ativar** volta a mostrá-lo desde a sua data de início até à sua data de fim. O interruptor **Ativado** na sua página faz o mesmo depois de gravado com **Guardar**.

---

## Anúncios como código

A partir da 7.8.0, o [config seed](seed/) pode declarar anúncios na sua secção `announcements`, e um repositório pode guardá-los para a [Configuração como código](repositories/config-as-code.html).

Aí, um anúncio também tem um nome, pelo qual é encontrado. Consulte [Etiquetas e anúncios](repositories/config-types.html#labels-and-announcements) para o formato. Um anúncio declarado no seed continua editável na aplicação, e a próxima vez que o seed é aplicado volta a escrever os seus valores onde diferem.

---

## O interruptor Mostrar anúncios da 7.2

Até à 7.2, um separador **Geral** tinha um interruptor **Mostrar anúncios** que os ativava ou desativava todos de uma vez.

A partir da 7.3.0 esse interruptor deixou de existir. Se estava desligado, a atualização desativa todos os anúncios, para que nenhum comece a aparecer: volte a ativar os que pretender.
