---
layout: default
title: "Conceitos"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Conceitos
{: .no_toc }

Os termos usados ao longo desta documentação, cada um com ligação para a sua página
{: .fs-6 .fw-300 }

---

## Glossário

Os termos por ordem alfabética:

| Termo | Significado |
|---|---|
| **[Runner AnsibleForms](rte/runner/)** | O runner que executa os playbooks e os workflows, do tipo **AnsibleForms** na aplicação; executa cada tarefa num contentor ou pod próprio |
| **[Ponto de aprovação](forms/approval.html)** | Uma pausa numa tarefa até que um número suficiente dos seus aprovadores a aprove, ou um deles a rejeite |
| **[Builder](rte/builder.html)** | Um serviço que compila os ambientes de execução definidos no Designer e envia as suas imagens para um registo; não corre tarefas |
| **[Categoria](repositories/categories.html)** | Um grupo na árvore de formulários mostrada na página Formulários, guardado em `controller_categories:` |
| **[Config seed](seed/)** | Um ficheiro YAML (`CONFIG_SEED_PATH`) que declara os objetos de administração, como runners e credenciais |
| **[Configuração em git](repositories/config-as-code.html)** | Configuração como código: as definições, os acessos e as ligações guardados num repositório git, lidos e escritos nos dois sentidos |
| **[Constante](repositories/constants.html)** | Um valor que qualquer formulário pode indicar num marcador, `$(NAME)`, guardado em `controller_constants:` |
| **[Controlador](how-it-works.html#architecture)** | O servidor do AnsibleForms: a interface web, a API e a base de dados por trás delas; entrega cada tarefa a um runner e não executa ele próprio nenhum playbook |
| **[Credencial](credentials.html)** | Um início de sessão guardado, cifrado com `ENCRYPTION_SECRET`: um utilizador e uma palavra-passe (e host, porta, base de dados), ou desde a 7.3.0 o endereço e os segredos de um serviço, como um diretório LDAP, um fornecedor de SSO, um runner ou um HashiCorp Vault |
| **[Designer](designer/)** | O editor no navegador para categorias, constantes, formulários, playbooks, inventários, ficheiros de variáveis, workflows e ambientes de execução, usado por uma pessoa de cada vez |
| **[Ambiente de execução](runtime-environments.html)** | EE, abreviado: a imagem em que uma tarefa corre, com python, ansible-core e as coleções (`ansibleforms-rte-full` ou uma sua) |
| **[Expressão](expressions/)** | JavaScript que calcula o valor de um campo, no navegador (`runLocal: true`) ou no servidor |
| **[Extravars](formfields/)** | As variáveis enviadas ao playbook ou ao template, construídas a partir dos valores dos campos |
| **[Formulário](forms/)** | Uma definição YAML que recolhe dados e executa um playbook, um template ou um workflow |
| **[Campo de formulário](formfields/)** | Uma entrada de um formulário, como `text`, `enum` ou `checkbox`; o seu valor torna-se uma extravar |
| **[Tarefa](jobs/)** | Uma execução de um formulário, com o seu estado, extravars e saída, guardada no histórico de tarefas |
| **[Token de adesão](runners/list.html#join-tokens)** | Um token (`afj_...`) que aprova de imediato um novo runner ou builder, sem esperar por um administrador |
| **[Validação no lançamento](launch-validation/)** | A verificação que o próprio servidor faz de um lançamento, das suas regras e das suas extravars, seja quem for que o envie |
| **[Runner Node](rte/run.html)** | O primeiro runner AnsibleForms, o servidor iniciado com `AF_ROLE=rte`, que executa cada playbook no seu próprio contentor; obsoleto, removido na 8.0 |
| **[Canal de notificação](notification-channels.html)** | Um servidor de email, um canal do Slack ou do Teams, um chat do Telegram ou um webhook para onde vão as notificações e os pedidos de aprovação |
| **[Pasta persistente](customization/paths.html)** | A pasta que contém os ficheiros que o AnsibleForms tem de manter entre reinícios e atualizações |
| **[Marcador](expressions/placeholders.html)** | Uma referência escrita `$(name)`, substituída pelo valor de outro campo, de uma constante ou do utilizador atual |
| **[Registo](registries.html)** | O registo de contentores para onde se enviam as imagens dos ambientes de execução, e de onde se obtêm |
| **[Repositório](repositories/)** | Um remoto git que o AnsibleForms clona e mantém atualizado, para os formulários, os playbooks ou as definições que os seus tipos de utilização indicam |
| **[Função](repositories/roles.html)** | Um conjunto de utilizadores e grupos; um formulário lista as funções que o podem ver e executar, `default` para toda a gente |
| **[Opção de função](repositories/role-options.html)** | Um interruptor de uma função que permite aos seus membros uma funcionalidade, como `showDesigner` ou `allowJobRelaunch` |
| **[Runner](runners.html)** | Onde uma tarefa é executada, adicionado em **Ligações > Runners**: um runner AnsibleForms para playbooks, ou AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins para templates e jobs. Um formulário escolhe um com `runner:`, ou é executado no runner predefinido do seu tipo |
| **[Agendamento](jobs/schedules.html)** | Um formulário marcado para correr mais tarde, uma vez a uma hora escolhida ou repetidamente |
| **[Cofre de segredos](secret-stores/)** | Uma ligação ao HashiCorp Vault ou ao CyberArk que fornece o utilizador e a palavra-passe de uma credencial |
| **[Subform](forms/subform.html)** | Um conjunto reutilizável de campos que descreve as linhas de um campo `list` ou o objeto de um campo `yaml` |
| **[Worker](production/scaling.html#roles)** | O trabalho em segundo plano do controlador, como os agendamentos, as cópias de segurança e as sincronizações de repositórios; um processo próprio quando há vários nós do controlador |
| **[Workflow](workflows/)** | Um grafo de playbooks, aprovações e outros workflows ligados em caso de sucesso, de falha ou sempre, com a sintaxe do AWX |
{: .terms }
