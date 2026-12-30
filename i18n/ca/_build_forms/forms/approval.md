---
layout: default
title: "Punts d'aprovació"
parent: "Fitxers de formulari"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# Punts d'aprovació
{: .no_toc }

Atura una tasca fins que algú l'aprovi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Com funciona

Un punt d'aprovació atura la tasca en el lloc que ocupa al formulari fins que un aprovador hi respon:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Aprovar la teva pròpia tasca

A partir de la 7.3.0, l'usuari que ha llançat una tasca no la pot aprovar, encara que tingui un dels rols de l'aprovació, de manera que cal una segona persona; un administrador sempre pot aprovar, també les seves pròpies tasques. Qui l'ha llançada i n'és un dels aprovadors encara pot rebutjar la seva pròpia tasca, per retirar-la. Posa `allowSelf: true` quan també la pugui aprovar, per exemple en un formulari de proves:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Aprovadors i etapes

Des de la 7.12.0 una aprovació anomena els seus aprovadors per `roles`, `groups` (`<type>/<group>`) i `users` (`<type>/<username>`), qualsevol dels tres. El tipus és `local`, `ldap`, `entraid` o `oidc`, i un nom sol és local. Una aprovació que no n'anomena cap espera un administrador. Amb `stages`, l'aprovació avança en ordre: cada etapa té els seus aprovadors, `required`, `timeout` i `onTimeout`, i opcionalment un `title`, `notifications` i `channels` propis. La següent etapa comença quan una s'aprova; un rebuig a qualsevol etapa acaba la tasca. Un cap d'equip, després 2 de 3 DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Qui ha aprovat una etapa no pot aprovar-ne una de posterior, així que cada etapa demana una altra persona; posa `allowSameApprover: true` per permetre-ho. Un administrador sempre pot. La pàgina de la tasca mostra les etapes en cadena, amb els vots de l'etapa en curs i qui ha de decidir encara. Un formulari amb una sola aprovació i sense `stages` funciona com abans, com una etapa.

Al dissenyador, la secció **Demanar aprovació** de la pestanya **Visual** d'un formulari edita les etapes: **Afegir etapa** n'afegeix una, i cadascuna té el seu títol, rols, grups, usuaris, quòrum i temps límit.

---

## Diversos aprovadors

Des de la 7.12.0 `required` diu quantes persones diferents han d'aprovar abans que la tasca s'executi, 1 per defecte. Aquí s'hi han d'avenir dos dels DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- La tasca continua esperant fins llavors, i la seva sortida compta els vots: `approved by alice, 1 of 2`.
- Cada persona vota una vegada. El vot d'un delegat compta per a la persona que substitueix.
- Un sol rebuig la rebutja, per moltes persones que l'hagin aprovada abans.
- Un administrador compta com un aprovador.
- Un `required` més gran que el nombre de `users`, sense rols ni grups, es rebutja en desar el formulari: no es podria complir mai.

Amb `stages`, cada etapa té el seu propi `required`.

---

## Un temps límit

Des de la 7.12.0 `timeout` diu quants segons espera la tasca la seva aprovació, i `onTimeout` què passa llavors: `reject`, el valor per defecte, o `approve`. Aquesta es rebutja al cap d'un dia:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Sense un `timeout`, o amb `0`, la tasca espera fins que algú decideixi o, des de la 7.14.0, fins al límit de temps de la instància, quan en té un.
- Amb un `required` superior a 1, `onTimeout` decideix sigui quin sigui el nombre d'aprovacions fins llavors.
- Amb `stages`, cada etapa té el seu; una etapa aprovada pel seu temps límit inicia la següent.
- La sortida de la tasca ho diu, `expired after 86400 seconds` o `automatically approved after 86400 seconds`. No és un vot.
- Una [notificació](../notifications/jobs.html) amb `onEvent: [timeout]` te n'informa.

Des de la 7.14.0 un admin pot definir un límit de temps en hores per a totes les aprovacions sense un `timeout` propi: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), a **Configuració > Sistema > Tasques**, a la pestanya **Límits**. És `0` per defecte, que no posa cap límit.

- Una tasca que espera tant de temps es rebutja, i la seva sortida diu `expired after 48 h (APPROVAL_MAX_HOURS)`. També s'envia l'esdeveniment `timeout`.
- Una aprovació amb un `timeout` el manté, sigui més curt o més llarg, amb el seu `onTimeout`.
- Amb `stages`, cada etapa sense un `timeout` compta des del seu propi inici.
- Un canvi s'aplica sense reiniciar, també a les tasques que ja esperen.

El [procés del sistema](../jobs/system-tasks.html) **Acabar aprovacions caducades** comprova tots dos límits cada minut.

---

## Qui ha votat

Des de la 7.12.0 es conserva cada vot: qui ha aprovat o rebutjat, quan, en nom de qui, i un comentari opcional. La pàgina de la tasca els mostra a **Vots**, i es conserven després de netejar la tasca. Vegeu [Qui ha votat](../profile/approvals/answering.html#who-voted).

---

## En un workflow

Un [workflow](../workflows/running.html#approvals) demana una aprovació als seus nodes d'aprovació, amb els aprovadors, les etapes i els canals de l'`approval` del seu formulari. Un node pot definir el seu propi quòrum i temps límit.

---

## Demanar-la per Slack, Teams, Telegram o correu

Una aprovació envia la seva sol·licitud a les adreces de correu de `notifications` i als [canals de notificació](../notification-channels.html) de `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

Des de la 7.12.0 el missatge té **Aprova** i **Rebutja**. Voten des del mateix Slack quan el canal fa servir una [aplicació de Slack](../notification-channels/slack.html#voting-from-slack), i obren la revisió de la tasca a AnsibleForms des d'un webhook de Slack, Microsoft Teams, Telegram i el correu. Vegeu [Sol·licituds d'aprovació](../notifications/approvals.html).

---

## Delegació

Des de la 7.12.0 un usuari absent cedeix les seves aprovacions a un altre usuari, un grup o un rol durant un temps, des de **Perfil > Aprovacions** (vegeu [Aprovacions](../profile/approvals.html)). Del primer a l'últim dia, el delegat aprova o rebutja per ell a cada etapa que l'anomena, i els vots de la tasca ho diuen: `approved by john, for ldap/maria`.

- A un grup o un rol, pot votar qualsevol membre del grup o qui tingui el rol, comprovat en votar.
- El seu vot diu quin: `approved by john (ldap/DBAs), for ldap/maria`.
- Un usuari compta una vegada al `required` d'una etapa, voti ell o el seu delegat.
- El delegat mai aprova per l'usuari que va llançar la tasca, tret que es defineixi `allowSelf`, però la pot rebutjar en nom seu.
- Un delegat no pot passar a un altre el que li han delegat, i un usuari bloquejat ni delega ni és delegat.

---

## Atributs

Els atributs d'un punt d'aprovació:

<table>
  <thead>
    <tr>
      <th>Atribut</th>
      <th>Comentaris</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Exemples

Exemples de punts d'aprovació, en YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
