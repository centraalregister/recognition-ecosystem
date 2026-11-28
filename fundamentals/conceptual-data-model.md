# Conceptual data model

In the digital ecosystem we use the term _recognition_. The issuing party acknowledges a fact, status, relationship, qualification, or authority concerning a subject (person or organisation). We distinguish different types of recognitions, including:

* Attestations declared by Recognition bodies;
* Employments declared by Employers;
* Designations declared by Employers (e.g. Voldoende Onderricht Persoon); and,
* Delegations authorised by one party to another (e.g. from contractor to subcontractor).

### Credentials: generic conceptual data model

Recognitions themselves are exchanged within the digital ecosystem as credentials. The four core data objects are:

1. **Credential:** a set of one or more claims made by an Issuer. The claim is based upon a registration for a recognition of a subject.
   * The [Credential](https://www.w3.org/TR/vc-data-model-2.0/#credentials) object is based on the specification in [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/).
2. **Presentation:** information derived from one or multiple credentials issued by one or multiple Issuers that is shared as a response to a presentation request by a Verifier.
   * The [Presentation](https://www.w3.org/TR/vc-data-model-2.0/#presentations) object is based on specification in [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/).
3. **Credential Offer:** an offer from an Issuing party to a subject which can be used to acquire a Credential.
   * The [Credential Offer](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-offer-endpoint) object is based on the specification in [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html).
4. **Request:** a request from the Verifier to the Wallet to send a presentation (based on one or more Credentials).
   * The Authorization [Request](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-authorization-request) object is based on the specification in [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html).

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Credential Registry**

The current implementation of the CRT Credential Registry does not support Credential Offers but has a [CredentialShare](https://api.registerservice.nl/public/docs/#tag/credential-shares) object serving the same need. In a future release of the CRT Credential Registry the CredentialShare object will be replaced by the Credential Offer.
{% endhint %}

The conceptual datamodel below shows the cardinalities between these four data objects and the other entities mentioned within the [conceptual design](conceptual-design.md).

<figure><img src="../.gitbook/assets/datamodel.png" alt=""><figcaption><p>Figure 1. Conceptual data model</p></figcaption></figure>

The conceptual data model clarifies all relationships between the relevant entities within the digital ecosystem. The _Issuing party_ declares a _Recognition_ for a _Subject._ The _Subject_ can be for example a person or an organisation. The Recognition itself is a conceptual term within the digital ecosystem. The Issuing party records the Recognition as a _Registration_. The Registration forms record of reference for an Issuing party to issue _Credentials_ from.

As an Issuing party, it is possible to offer a _Credential_ _offer_ to the Subject of the Registration. This Credential offer can be redeemed by a _Holder_, holding a _Wallet_. The _Holder_ redeems the Credential offer on behalf of the Subject, collects the _Credential_, and stores it in the _Wallet_. The Holder now possesses the Credential and can use it to generate _Presentations_.

{% hint style="info" %}
**NOTE: Holder and Subject are different entities**

This digital ecosystem does not necessarily require Subject and Holder being the same person or organisation. This loosely coupled connection allows for more flexiblity within the digital ecosystem and supports more use cases. Examples are:

* An organisation might want to collect a credential recognising attestations of its employee;
* An employee might want to collect a credential recognising a delegation of a contractor to a subcontracting organisastion.

It is up to the Issuing party to decide what level of assurance it wants to apply to ensure Holder is entitled to redeem the credential offer for a certain subject.

It is also the responsibility of the Verifying Party to verify that the Holder presenting a credential, is indeed the Subject to whom the credential relates.
{% endhint %}

As a _Verifying party_, it is possible to use a _Verifier_ and _Request_ a _Presentation_ claiming the required Recognitions for a _Presentation Policy_. The Request states all the required _Requirements_ from the Presentation Policy. These Requirements are required to perform a certain _Task_ as a Holder. Only Holders meeting the requirements are allowed to perform the Task. The Presentation Policy is set by the _Relying responsible party_ and prescribes the requirements a Relying responsible party requires from a Holder.

The Request is targeted at a Holder. The Holder is able to use the Wallet to create a Presentation based on the Credentials it possesses. The Wallet presents this Presentation as an answer to the Request from the Verifier. This enables the Verifier to verify the Presentation and communicate the verification result to the Verifying Party, who can then perform any additional checks as necessary and complete the validation.

{% hint style="info" %}
**NOTE: Holder and Subject are different entities**

It is the responsibility of the Verifying Party to verify that the Holder presenting a credential, is indeed the Subject to whom the credential relates. This can be an additional checks before completing the validation.
{% endhint %}

### Attestation: conformity of a subject to a Schema

The (conformity) attestation declares a Subject conforms to a Schema. A Schema is a set of rules and procedures that describes the objects of conformity assessment, identifies the specified requirements and provides the methodology for performing conformity assessment. A Schema can consists of multiple Scopes allowing Subjects to conform to a part of the schema. The AttestationRegistration registers the Attestation (a specialisation of a Recognition), declaring the conformity of the Subject to a Scope.

<figure><img src="../.gitbook/assets/datamodel_attestation.png" alt=""><figcaption><p>Figure 2. Conceptual data model attestations</p></figcaption></figure>

The above conceptual data model includes these new entities and show their relationship with the other objects:

* The **Attestation** is a specialisation of a Recognition.
* The Attestation is a conformity to a **Scope** within a **Schema**.
* A **Schema** (and its **Scopes**) identifies and specifies the Requirements.
* The **AttestationRegistration** is a specialisation of a Registration.
* The **Recognition body** is a specialisation of an Issuing party.

The changes within the conceptual data model are highlighted in the grey box.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Registration Registry**\
The CRT Registration Registry implements an AttestationRegistry in which Recognition bodies are able to [register attestations](../guides/interaction-flow-register-attestation.md). The attributes shown within the datamodel are derived from the Registration object within the CRT Registration Registry.
{% endhint %}
