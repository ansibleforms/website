---
layout: default
title: "Lançar um formulário"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Lançar um formulário
{: .no_toc }

Encontrar um formulário, preenchê-lo, e iniciar a sua tarefa agora ou mais tarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos os que usam formulários: da página de formulários até uma tarefa em execução.

---

## Encontrar o formulário

**Formulários**, no cabeçalho, mostra todos os formulários que pode executar. O que vê depende das suas [funções](profile/permissions.html), por isso um colega pode ver outros formulários.

![A página de formulários](assets/screenshots/dashboard.jpg)

- **Categorias**: o menu à esquerda agrupa os formulários; **Todos os formulários** mostra-os todos.
- **Pesquisar**: a caixa acima dos formulários filtra-os por nome.
- **Favoritos**: a partir da 7.11.0 a estrela num formulário, ou **Favorito** na sua página, adiciona-o aos seus favoritos, e **Favoritos** mostra então só esses. Acompanham-no em todos os navegadores.
- **Mosaicos** ou **Lista**: muda a forma como os formulários são mostrados.

Um formulário que esperava e não vê é quase sempre uma questão de funções: consulte [Falta um formulário no painel](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Preenchê-lo

Abra o formulário e preencha os seus campos. Um campo pode depender de outro: uma lista pode preencher-se sozinha depois de escolher um valor acima dela, e um campo pode aparecer ou desaparecer à medida que avança.

![Um formulário](assets/screenshots/form.jpg)

- Os **campos obrigatórios** têm de ter um valor, e um valor que viola uma regra é marcado com o motivo.
- **Páginas**: um [assistente](forms/wizard.html) pede os seus campos um passo de cada vez.
- **Pesquisar**, acima dos campos, destaca os campos cujo nome tem o texto que escrever; **Enter** passa ao seguinte.
- **Carregar dos guardados**, acima dos campos quando a sua função o tem, preenche o formulário com valores que [guardou](jobs/stored-jobs.html) antes.
- **Histórico** mostra quanto costuma demorar o formulário, com que frequência tem sucesso e as suas últimas execuções, a partir da 7.14.0 (ver [Histórico do formulário](jobs/actions.html#form-history)).
- **Extravars**, quando a sua função o tem, mostra previamente o que a tarefa vai receber.
- **Uma ligação com valores**: `/form/<name>?field=value` abre o formulário com esse campo preenchido, em vez da sua predefinição. Junte vários com `&`, e repita um campo que aceita vários valores: `?env=dev&env=test`.
- **O painel de avisos**: um triângulo laranja acima dos campos mostra que o formulário tem um problema, como uma consulta que falha ou uma referência a um campo desconhecido; clique nele para os ler.
- **Os botões de depuração**, com a [opção de função](repositories/role-options.html) `showDebugButtons`: a lupa acima dos campos mostra os campos ocultos, a que está ao lado de um campo a sua expressão, e o olho o seu valor em bruto.

---

## Lançá-lo

**Submeter** inicia a tarefa. A seta ao lado contém as outras escolhas, cada uma visível quando a sua função a permite:

| Escolha | O que acontece |
|---|---|
| **Submeter** | A tarefa começa agora |
| **Executar mais tarde (única)** | A tarefa corre uma vez, na data e hora que escolher |
| **Agendar (recorrente)** | O formulário corre repetidamente, segundo um agendamento |
| **Guardar** | Nada corre: os valores são guardados, para os carregar de novo mais tarde |

A segunda e a terceira estão descritas em [Agendamentos](jobs/schedules.html), a última em [Tarefas guardadas](jobs/stored-jobs.html).

---

## Depois do lançamento

A saída da tarefa aparece por baixo do formulário e acompanha a tarefa até ela terminar. Pode sair da página: a tarefa continua, e volta a encontrá-la em **Tarefas**.

- **Aguarda uma aprovação**: alguém tem de concordar primeiro, consulte [Aprovações](profile/approvals.html).
- **Está em execução**: acompanhe a sua saída, ou pare-a com **Interromper**, consulte [Acompanhar uma tarefa](jobs/following.html).
- **Terminou**: **Fechar resultado** volta ao formulário com os seus valores. A partir da 7.10.0, a seta ao lado do estado tem um menu para agendar esses valores, executá-los mais tarde ou guardá-los.
- **Falhou**: leia a saída, e depois [relance-a](jobs/actions.html#relaunch-a-job) quando a sua função o permitir.

O que o servidor verifica num lançamento, e as outras formas de iniciar uma tarefa, estão descritos em [Lançar uma tarefa](jobs/actions.html#launch-a-job).
