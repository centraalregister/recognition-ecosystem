# Conceptual design

This section describes the use cases and the conceptual design of the digital ecosystem.

### Use cases

The following use cases are in scope of this digital ecosystem:

* **UC1: Register recognition:** as an Issuing party, I can register a recognition about a subject (e.g. a person or an organisation).
* **UC2: Issue credential:** as an Issuing party, I can issue a credential that makes a claim about a subject.
* **UC3: Acquire credential:** as a Holder, I can redeem a recognition for a subject and collect and store it as a credential in my wallet.
* **UC4: Request presentation:** as a Verifying party, I can request a presentation of credentials from a Holder.
* **UC5: Send presentation:** as a Holder, I can respond to a presentation request, construct the presentation from my credentials, and send the presentation to the Verifying party.
* **UC6: Validate presentation:** as a Verifying party, I can receive a presentation, verify the credentials, and validate the business requirements from a presentation policy for the Holder being validated.
* **UC7: Set presentation policy:** as a Relying responsible party, I can set a presentation policy including the business requirements (e.g. qualification and competence) which must be validated.

The use cases are highly dependent on the means, application and the practice in which they are used. It is not feasible to prescribe the documentation for all of these applications. This specification ensures a secure and reliable digital ecosystem to issue, collect, revoke, request, present, and verify credentials. Relying responsible parties trust certain issuing parties for certain recognitions and apply their own rules to determine which recognition in which credentials are suitable for validation by their verifying parties.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: UC8: Request registration data and statistics**

Currently, the CRT Registration Registry API supports organisations with a data service serving statistics and data about registrations. This API is an alternative way to share information about recognitions with relying responsible parties. This digital ecosystem uses credentials as the means of transporting recognitions. Consequently, the Registry API and its associated statistics fall outside the scope of this digital ecosystem.
{% endhint %}

### Conceptual design

The diagram below describes the conceptual design as an Archimate architecture diagram. In the diagram the business roles are responsible for business processes. Each business proces maps to one of the above use cases. The business processes are served by application functions. The application functions are realised by application components offered by Centraal Register Techniek.

<figure><img src="../.gitbook/assets/conceptual_design.png" alt=""><figcaption><p>Figure 1. Conceptual model</p></figcaption></figure>

The _Issuing party_ is responsible for the business process of registering recognitions (UC1) and issuing credentials (UC2). The process of registering recognitions consists of two subprocesses: register person (or organisation) and register recognition. The Issuing party is served by an application function _Registry_ to register the subject (person or organisation) and the recognition for the subject. The Registry serves the Issuer.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Registration Registry**

The CRT Registration Registry software implements an _AttestationRegistry_ being a specialisation of the Registry registering attestations. The CRT Registration Registry can be used by Recognition bodies who act as Issuing parties to manage and register attestations.
{% endhint %}

The _Issuer_ application function serves the Issuing party in issuing credentials for the persons or organisations acquiring them. The Issuing party has the possibility to initiate the issuing process by sending a credential offer to the person or organisation.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Credential Registry**

The CRT Credential Registry implements the Issuer application function and can be used by Recognition bodies who act as Issuing parties to issue credentials for their attestations.
{% endhint %}

The credential offer can be used by the person or organisation in the role of _Holder_ to acquire the credential (UC3). The Holder redeems the credential offer to a subject. This process of acquiring a credential consists of several steps:

1. Credential offer is send to the Subject (person or organisation).
2. Holder authenticates with the Issuer to redeem the credential offer on behalf of the Subject.
3. Holder gives consent for collection of credential into the Wallet.
4. The Issuer constructs a _Credential_ based on the registration of the recognition.
5. Wallet collects the credential from the Issuer and stores it.

{% hint style="info" %}
**NOTE: Authentication Assurance Level**

Authentication by the Holder should be understood in a broad sense, with the required level of trust depending on the Issuing party specific needs and risk profile. In some cases, the Issuing party may consider it sufficient that the Holder has received a unique link via email. Access to the relevant email account can then provide an adequate level of authentication.

A higher level of assurance can be achieved by requiring a one-time password (OTP) or similar verification mechanism, confirming that the Holder has access to the relevant account or device at the time of authentication.

For use cases requiring an even higher level of assurance, the Holder may be required to authenticate using credentials such as a username and password, multi-factor authentication, or another stronger authentication method.
{% endhint %}

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Vakpaspoort**

The CRT Vakpaspoort is an implementation of a Wallet application function and can be used by Holders to acquire credentials.
{% endhint %}

The _Verifying party_ requests a (credential based) presentation from the Holder (UC4) in order to validate if the Holder meets the business requirements from a presentation policy set by the _Relying responsible party_. The _Verifier_ serves the Verifying party in selecting the relevant presentation policy and creating a presentation request for the Holder. The presentation request can be shown to the Holder in the Verifier (e.g. as a QR code).

The Holder responds to the request and sends a presentation to the Verifying party (UC5). Therefore, the Holder uses the Wallet to retrieve the presentation request from the Verifier (e.g. by scanning the QR code), to construct a presentation from all relevant credentials stored in the wallet, gives consent to share this presentation, and finally sends the presentation to the Verifier of the Verifying party

Alternatively, the Verifying party can also ask the Holder in person to send a presentation. The Holder selects all relevant credentials and constructs a presentation. The presentation is send to the Verifier of the Verifying party.

The Verifying party validates the presentation (UC6). The Verifier serves this process by receiving and verifying the validity of the presentation. Optionally the Verifier could verify the validity of the credentials used within the presentation at the corresponding issuer(s). Based on the verification of the presentation and the credentials, the Verifying party is able to validate if the Holder meets the requirements from the presentation policy. The Verifying party takes a decision and logs the validation.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Beheerportaal**

CRT currently has implemented the Verifier application function in the CRT Beheerportaal.
{% endhint %}

Relying responsible parties are responsible for setting the presentation policies (UC7). This documentation does not describe how this business process is performed.

{% hint style="info" %}
**NOTE: Presentation policy service out of scope**

For illustrative reasons, a Presentation policy service is added to the conceptual design to serve the Verifier. A Verifier could optionally retrieve a presentation policy from this presentation policy service. The boundary of the digital ecosystem lies up until the Verifier application function. A connection between an optional presentation policy service is considered an implementation choice of the Verifier.
{% endhint %}
