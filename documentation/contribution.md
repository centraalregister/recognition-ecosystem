# Contribution

This section describes the documentation guidelines and the contribution guidelines.

### Documentation guidelines

* **Write in English:** the documentation is written in English, as the target audience includes international software developers.
* **Be precise:** state requirements, definitions, conditions, and exceptions explicitly.
* **Use normative language consistently:** use key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY to indicate requirement levels as described in [RFC2119](https://www.rfc-editor.org/info/rfc2119/).
* **One concept, one term:** use a single preferred term of each concept. Each concept is defined in the [Glossary](glossary.md).
* **Separate meaning from obligation:** definitions explain what something is; requirements explain what someone must do.
* **Write atomic requirements:** prefer one principle obligation per sentence or requirement.
* **Specify conditions explicitly:** state when, where and under which circumstances a requirement applies.
* **Make exceptions explicit:** never hide exceptions in vague wording or assumptions.
* **Use consistent structure:** apply the same hierarchy, section structure, requirement format and ordering throughout the document.
  * **Requirement structure:** \[Entity] + \[normative verb] + \[action] + \[object] + \[conditions] + \[exceptions]. An example is: A Vendor MUST provide the identifier in UTF-8 encoding.
  * **Use capitals for parties:** the SoR includes requirements for different parties. Each parties is referenced with a capital, such as Vendor and Educator.
* **Distinguish normative from informative content:** clearly differentiate requirements from rationale, guidance, notes and examples.

This is a normal text.

[This is a text with a link to a source.](contribution.md#documentation-guidelines)

> Use a > to indicate the text has been copied from another source. The source is always referenced on the first line.

{% hint style="info" %}
A grey box with an i explains is used to further elaborate on a topic described in the text above.
{% endhint %}

{% hint style="success" %}
A green box with a check mark is used to give an example.
{% endhint %}

{% hint style="warning" icon="person-digging" %}
A yellow box with a worker is used to indicate how CRT implemented or will implement the requirements.
{% endhint %}

* **Standardise technical notation:** adhere to the [NLgov REST API Design Rules](https://logius-standaarden.github.io/API-Design-Rules/).
* **Use a consistent tone:** professional, neutral, direct, impersonal and unambiguous; avoid marketing language, idioms and unnecessary verbosity.
* **Avoid subjective language:** avoid undefined terms such as _reasonable, appropriate, adequate, timely, normally,_ or _where possible_.
* **Review systematically:** every change should be checked for semantic, terminological, normative, technical and editorial consistency.
* **Apply modelling techniques consistently:** use the following modelling techniques and their notations:
  * [Archimate](https://www.opengroup.org/archimate-forum/archimate-overview) to model architectural conceptual and detailed designs.
  * [Mermaid sequence diagrams](https://mermaid.ai/open-source/syntax/sequenceDiagram.html) to model interaction flows.
  * Entity relationship diagrams to model data models.
* **Log changes:** record all changes in a change log with a date and short description.
