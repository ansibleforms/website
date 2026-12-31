---
layout: default
title: "Tipos de credencial personalizados"
parent: "Credenciais"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# Tipos de credencial personalizados
{: .no_toc }

Definir o que as suas credenciais pedem e o que um job recebe delas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores e criadores de formulários: a partir da 7.15.0, crie um tipo de credencial para um serviço que os [tipos incluídos](types.html) não abrangem.

---

{% raw %}
## Como funciona

Um tipo de credencial diz que campos as suas credenciais pedem e como um job recebe os seus valores. Os tipos são criados no designer e guardados em git, no formato que o AWX usa para os seus próprios tipos personalizados.

1. Marque **Tipos de credencial** no separador **Utilização** de um [repositório](../repositories/config-as-code.html#the-usage-types). Vários repositórios podem tê-lo.
2. Abra **Designer &gt; Tipos de credencial**, escolha **Novo tipo de credencial**, adicione os campos e o que um job recebe, depois guarde e faça push. A pré-visualização mostra ambos.
3. Na [página de credenciais](list.html), o diálogo de adicionar já lista o tipo pelo nome. Preencha os seus campos.
4. Indique a credencial nas `credentials` de um formulário, como qualquer outra:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Definir um tipo

O designer escreve isto por si, e a importação de YAML aceita um tipo exportado do AWX. O ficheiro pode ter qualquer nome, em qualquer pasta do repositório:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Chave | Significado |
|---|---|
| `name`, `description` | O nome que o diálogo de adicionar mostra, e uma descrição opcional |
| `inputs.fields` | O que uma credencial pede. `type` é `string` (predefinido) ou `boolean`; `secret`, `multiline`, `choices`, `default` e `help_text` são opcionais |
| `inputs.required` | Os campos que não podem ficar vazios |
| `injectors` | O que um job recebe além dos valores, consulte [O que um job recebe](#what-a-job-gets) |

---

## O que um job recebe

O playbook recebe sempre os valores com o nome que o formulário dá à credencial: `{{ snow.host }}` no exemplo. O tipo pode acrescentar mais três coisas:

| Parte | O que dá | Runners |
|---|---|---|
| `extra_vars` | Variáveis do playbook | Todos |
| `env` | Variáveis do ambiente do playbook | Só AnsibleForms |
| `file` | Ficheiros, privados do job e removidos quando este termina | Só AnsibleForms |

Nos seus textos, `{{ host }}` é o valor de um campo, e `{{ tower.filename }}` o caminho do ficheiro, ou `{{ tower.filename.ca }}` para o de `template.ca`. Um ficheiro pode indicar o caminho de outro. Num runner AWX, Semaphore, Rundeck ou Jenkins, o job é executado sem as variáveis de ambiente e os ficheiros, e a sua saída di-lo.

---

## Bom saber

Estas regras evitam que um job seja executado com o início de sessão errado:

- **Segredos**: os campos secretos são guardados cifrados, nunca mais mostrados e mascarados na saída do job, seja qual for o seu nome.
- **Um tipo em uso** não pode ser renomeado nem removido, e o seu repositório não pode ser eliminado nem desativado.
- **Um job para** dizendo o motivo quando o tipo já não existe, um campo obrigatório não tem valor ou duas das suas credenciais dão valores diferentes à mesma variável.
- **Variáveis recusadas**: um tipo não pode definir as que mudam a execução do playbook ou da app, como `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` ou as da própria app.
- **Tipos do AWX**: os filtros e `{% if %}` não são suportados; um tipo que os tenha é recusado com uma mensagem.
- **Cofres de segredos**: uma credencial personalizada guarda os seus próprios valores, não os lê de um [cofre de segredos](../secret-stores/).
- **Um runner mais antigo**, anterior à 7.15.0, recusa apenas os jobs que precisam de variáveis de ambiente ou ficheiros.
- **Um runner perdido**: quando retoma um playbook cujo runner se perdeu, os seus ficheiros são criados de novo em caminhos novos. Use sempre a variável do tipo, não uma cópia do caminho guardada com `set_fact`.
{% endraw %}
