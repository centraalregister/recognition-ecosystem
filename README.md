# Introduction

This documentation describes a digital ecosystem for the exchange of recognitions for persons and organisations in the built environment.

### Managementsamenvatting (in Dutch)

In de gebouwde omgeving zijn vakpersonen werkzaam die voor het uitvoeren van werkzaamheden dienen te beschikken over de vereiste kwalificaties en bevoegdheden. De vakpersoon dient duidelijk de eigen identiteit, de organisatie waarvoor wordt opgetreden en de geldende bevoegdheden kenbaar te maken. Een controleur, op bijvoorbeeld een bouwplaats, kan op basis van deze informatie een beslissing nemen of de vakpersoon werkzaamheden kan gaan verrichten. Het digitale ecosysteem is erop gericht om kwalificaties en bevoegdheden op een eenduidige, veilige en betrouwbare wijze uit te geven, te verzamelen, te vereisen, te presenteren en te verifiëren.

Deze documentatie is gericht op partijen die voornemens zijn om technisch te participeren in het digitale ecosysteem om kwalificaties uit te geven, te vereisen of te controleren. Dit betreft onder meer certificerende instellingen en werkgevers die kwalificaties uitgeven of opdrachtgevers die kwalificaties willen controleren. De documentatie bestaat uit functionele en technische specificaties en is gericht op experts in de rol van solution architect, business analist, product owner of ontwikkelaar.

{% hint style="info" %}
**OPMERKING: Technische documentatie in Engelse taal**

Deze technische documentatie is in het Engels opgesteld om aan te sluiten bij de internationale taalstandaard binnen de IT-sector. Dit bevordert de toegankelijkheid voor internationale collega's, leveranciers en partners en zorgt voor eenduidig gebruik van technische terminologie. Daarnaast sluit Engelstalige documentatie beter aan op bestaande documentatie (van onder meer standaarden), tooling en externe kennisbronnen.
{% endhint %}

### Context

In the built environment, skilled workers must be recognised for the required conformity requirements, employment, and designations to carry out tasks. Certain tasks can only be performed by skilled workers who hold the relevant conformity attestations (amongst others: diploma, certificate, qualification, accreditation), which verify compliance with established requirements and guidelines. A conformity attestation (in short: Attestation) is registered and issued by a recognition body (in Dutch: Certificerende Instelling).

{% hint style="success" %}
**EXAMPLE: Generieke Poort Instructie**

The Generieke Poort Instructie (GPI) is mandatory for all persons entering a construction site. Different GPI variants exist, including GPI Infra, GPI B\&U, and GPI Installatie. The GPI is a _schema_ and the specific variant defines the _scope_. An attestation explicitly states which scope from a schema a particular person (as subject) is recognised for.
{% endhint %}

The person must present who they are, who they work for, and what they are qualified and authorised to do. A presentation is based on credentials derived from the formal recognitions declared by the issuing parties. A verifying party, for example on a construction site, can use this presentation to decide whether the worker may begin performing work. The verifying party validates the business requirements from a relying responsible party against the presented credential data.

{% hint style="info" %}
**NOTE: Who acts as the relying responsible party?**

In the example of a construction site, the construction company is accountable. From this responsibility, the construction company sets the presentation policies for entering their construction sites and acts as the relying responsible party. The verifying party is assigned with the task to request a presentation, receive the presentation, verify the credentials, and validate the business requirements from the presentation policy.
{% endhint %}

This digital ecosystem is designed to issue, collect, revoke, request, present, and verify credentials in a consistent, secure, and reliable manner. This documentation uses the concepts and terminology from [Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/). The [Glossary](documentation/glossary.md) describes the exact terms as used within this documentation.

### Table of contents

The documentation consists of the following sections:

1. [Conceptual design](documentation/conceptual-design.md)
2. [Conceptual data model](documentation/conceptual-data-model.md)
3. [Credential types](documentation/credential-types.md)
4. [Interaction flow: register attestation](documentation/interaction-flow-register-attestation.md)
5. [Interaction flow: issue and acquire credential](documentation/interaction-flow-issue-and-acquire-credential.md)
6. [Interaction flow: request and send presentation](documentation/interaction-flow-request-and-send-presentation.md)
7. [Implementation guides](documentation/implementation-guides.md)
8. [Contribution](documentation/contribution.md)
9. [Glossary](documentation/glossary.md)

### Target audience

This documentation is intended for parties that plan to technically participate in the ecosystem. These include, amongst others issuing parties (e.g. recognition bodies and employers) that register recognitions and issue credentials, as well as relying responsible parties (e.g. construction companies, clients) wishing to validate presented credential data against presentation policies. The documentation consists of functional and technical specifications and is aimed at experts working in roles such as solution architect, business analyst, product owner, or developer.
