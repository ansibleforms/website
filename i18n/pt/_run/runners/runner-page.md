---
layout: default
title: "Definições de um runner"
parent: "Ligar um runner"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Definições de um runner
{: .no_toc }

Os separadores, as definições de um runner AnsibleForms, e Testar ligação
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Separadores

A página de um runner mostra os seus campos em separadores, mais o que corre nele:

| Separador | O que contém |
|---|---|
| Detalhes | O nome, a descrição, o **Tipo** e a **Versão**, e depois os interruptores **É predefinido** e **Ativado**. Num runner AnsibleForms também o seu **Modo**, o `RTE_MODE` com que corre (consulte [Modos](../rte/modes.html)), e num modo socket a sua **Ligação** |
| Definições | Só num runner AnsibleForms: a sua **Imagem predefinida**, a sua **Imagem** e as suas definições (consulte [O separador Definições](#the-settings-tab)) |
| Credenciais | A **Credencial** com que inicia sessão, uma credencial de Ligações > Credenciais do tipo do runner, que contém o seu token ou acesso e o endereço do seu servidor. A de um runner AnsibleForms contém o seu `RTE_TOKEN`, e o seu endereço a menos que seja de saída. **Projeto** para Semaphore, Rundeck e Jenkins |
| Formulários | Os formulários que correm nele, e como: **Nomeia-o** ou **Como runner predefinido**. Uma linha abre o formulário |
| Trabalhos | As últimas 100 tarefas que correram nele, com o seu estado, início, fim e duração. Uma linha abre a tarefa |

Cada separador tem o seu próprio endereço, como `/settings/runners/<id>/rte` para Definições, por isso uma ligação ou um marcador abre-o. Um runner sem esse separador abre em Detalhes.

**Nome** é o nome com que o runner inicia sessão, o seu `RTE_NAME`. Depois de o mudar aqui, defina `RTE_NAME` com o novo nome onde o runner corre e reinicie-o, senão um runner com um `CONTROLLER_URL` pede para aderir como um novo com o nome antigo. Altere também o `runner:` dos formulários que o nomeiam. A partir da 7.14.0 as tarefas que executou seguem o novo nome; até à 7.13 mantêm o antigo.

**Tipo** e **Modo** são só de leitura: um runner mantém o seu tipo, e o seu modo é aquele com que aderiu. **Versão** é a versão de um runner AnsibleForms, um traço até ele se ligar; para outro produto, a versão que o seu último teste de ligação leu.

**Ligação** é um distintivo, **Ligado** ou **Não ligado**. Ao passar o ponteiro, **Ligado** mostra o nó do controlador que tem o seu socket, a versão do runner, e quantas das suas tarefas estão a correr. **Não ligado** significa que nenhum nó do controlador tem um socket para ele: verifique se o runner está a correr, o seu endereço ou `CONTROLLER_URL`, e o seu token.

Os dois interruptores do separador Detalhes são campos como os outros, escritos por **Guardar**. **É predefinido** torna o runner o predefinido do seu tipo; é desligado tornando outro runner o predefinido. **Ativado** ativa ou desativa o runner: desativado, nenhuma tarefa vai para ele, nem como predefinido do seu tipo (consulte [Predefinido e Ativado](list.html#default-and-enabled)).

Um runner que pediu para aderir abre com uma caixa amarela, **Este runner pediu para aderir**, com a sua impressão digital e o que disse de si próprio, e **Aprovar** e **Rejeitar** (consulte [Aprovar um runner](list.html#approving-a-runner)). Um runner do [config seed](../seed/) indica-o no topo da sua página, e é só de leitura. Sem a função **admin**, a página de qualquer runner é só de leitura.

---

## O separador Definições

O separador Definições gere um runner AnsibleForms a partir do controlador, sem editar o seu ambiente no sítio onde corre.

**Definições.** Um runner em modo de saída ou de entrada tem quatro definições, cada uma vazia por predefinição:

| Definição | Equivale a | O que faz |
|---|---|---|
| Máximo de tarefas em simultâneo | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Quantos playbooks corre ao mesmo tempo, `10` por predefinição e `10000` no máximo; `0` significa sem limite |
| Cache de ficheiros | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Quanto dos ficheiros de tarefas que o controlador lhe enviou guarda, em MB, `1024` por predefinição e `1048576` no máximo; `0` não guarda nada |
| Tempo de espera ao parar | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Quanto tempo um [runner Node](../rte/run.html) que está a parar espera pelos seus playbooks em execução, `25` segundos por predefinição e `86400` no máximo. O runner AnsibleForms não a usa: os contentores das suas tarefas continuam enquanto ele reinicia |
| Ficheiros de tarefas | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transferência**: o controlador envia os ficheiros de uma tarefa com a tarefa. **Local**: corre a partir das suas próprias pastas montadas |

**Que valor prevalece.** Um valor na página prevalece sobre a mesma variável definida no runner. Um campo deixado vazio usa a variável própria do runner, senão a predefinição. Por baixo de cada campo a página diz qual: **Substitui RTE_MAX_JOBS definida no runner (3).**, ou **Vazio: o runner usa a sua própria RTE_MAX_JOBS, 3.**; o texto de exemplo mostra o valor que um campo vazio representa.

**Como chegam ao runner.** As definições são guardadas com o runner na base de dados do controlador. O controlador envia-as pelo socket do runner quando ele se liga e sempre que são guardadas, e o runner aplica-as de imediato: uma cache mais pequena é reduzida, um novo limite conta a partir da tarefa seguinte. O runner guarda-as só em memória e não escreve nenhum ficheiro: depois de um reinício recebe-as de novo ao ligar-se, antes da sua primeira tarefa.

Um runner Node em modo base de dados (obsoleto) não tem socket: lê estas definições das suas próprias variáveis, e o separador indica-o.

**Imagem predefinida.** A partir da 7.9.0 um [runner](../rte/runner/) ligado, que executa cada tarefa num contentor próprio, tem uma **Imagem predefinida** neste separador: a imagem em que correm as suas tarefas quando o formulário não indica nenhuma. Oferece `rte-full`, `rte-core` e os ambientes de execução do Designer com uma compilação bem-sucedida. Deixada em **A sua própria imagem (RTE_IMAGE)**, as tarefas correm no `RTE_IMAGE` do runner. Um formulário indica a sua com `executionEnvironment` (consulte [O seu ambiente de execução](../forms/ansible.html#its-execution-environment)). Um runner Node executa cada tarefa na sua própria imagem, por isso o seu separador não tem esse campo.

**Imagem.** A imagem escolhida quando o runner foi adicionado na interface, para arrancar o seu contentor a partir dela, com um botão para a copiar. É uma nota: o que o runner executa altera-se onde ele corre.

---

## Testar ligação

Os botões no canto superior direito atuam sobre o runner tal como está guardado. Ao lado de **Guardar** estão **Testar ligação** e **Eliminar**, e no separador Credenciais **Adicionar credencial**, que cria uma credencial do tipo do runner e a escolhe. Um token ou uma palavra-passe nunca voltam a ser mostrados depois de guardados: altere-os na credencial.

**Testar ligação** verifica que o runner responde e aceita o seu token ou acesso, e indica-o numa mensagem: **A ligação ao runner está OK**, ou porque falhou. Para um runner AnsibleForms, a mensagem acrescenta a sua versão e o nó do controlador que tem o seu socket, e para um runner Node a sua versão do ansible-core. Não corre nenhuma tarefa. Para um runner AnsibleForms verifica também o contrato que o runner fala (consulte [O contrato](../rte/images.html#the-contract)):

| Modo | O que o teste lê | Quando falha |
|---|---|---|
| Saída ou Entrada | Quem tem o seu socket, tal como cada nó do controlador o regista, e o que o runner disse quando se ligou. Não chama nada | Nenhum nó do controlador tem um socket para ele: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, ou para um de entrada, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Ou o runner fala outro contrato que não o 3 |
| Base de dados (obsoleto) | O `/rte/v1/health` do runner, chamado com o seu token | O runner não responde no seu endereço, recusa o token, ou fala outro contrato que não o 2 |

A partir da 7.14.0 o teste também falha para um runner que está ligado mas não consegue usar o seu motor (Docker, Podman ou Kubernetes), por exemplo com um `ENGINE_SOCKET_GID` errado, e indica o motivo: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. A página **Estado** diz então **cannot run jobs** para ele. O próprio runner tem de ser da 7.14.0 ou posterior: um mais antigo não o diz, e o seu teste diz que está OK.

O distintivo **Ligação** do separador Detalhes mostra o estado do socket sem um teste: um runner que não consegue usar o seu motor está ali **Ligado**.
