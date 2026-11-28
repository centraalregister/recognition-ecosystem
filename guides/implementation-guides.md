# Implementation guides

This section describes the implementation guides for the different application functions within the ecosystem:

1. [Registry and Issuer – for a Recognition body](implementation-guides.md#id-1.-registry-and-issuer-for-a-recognition-body)
2. [Issuer – for all Issuing parties](implementation-guides.md#id-2.-issuer-for-all-issuing-parties)
3. [Verifier – for all Relying responsible parties](implementation-guides.md#id-3.-verifier-for-all-relying-responsible-parties)
4. [Wallet – for software companies offering wallet applications (in future versions)](implementation-guides.md#id-4.-wallet-for-software-companies-offering-wallet-applications)

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Vakpaspoort limitations**

Currently, the CRT Vakpaspoort only supports a basic flow for acquiring a credential from an Issuer. In future versions more advanced flows will be considered, including:

* Request and process Credential Offers. The current version uses the CredentialShare object as specified in the [CRT Credential Registry API](https://api.registerservice.nl/public/docs/#tag/credential-shares).
* Authorization code flow to authenticate the holder and register consent.
* Storing credentials as verifiable credentials.
* Process Requests
* Create Presentations
* Send Presentations

Due to these limitations, the below guides have multiple **MAY** normative keywords to ensure a fit with the current CRT Vakpaspoort implementation.
{% endhint %}

### 1. Registry and Issuer – for a Recognition body

CRT offers the Registry and Issuer application functions as part of their Registration Suite. This enables Recognition bodies to join the ecosystem without the need for implementing applications themselves. CRT serves the Recognition body as a SAAS provider and registers Attestations and issues Credentials.

The responsibilities for the Recognition body are:

1. **\[MUST]** For each Attestation: define the CredentialType and its schema to issue Credentials.
2. **\[MUST]** Authorise CRT to issue Credentials on behalf of the Recognition body.
3. **\[MAY]** Use the CRT Registration Registry API [to register subjects (persons or organisations) and AttestationRegistrations](interaction-flow-register-attestation.md).
4. **\[MAY]** Register as a participant of DSGO and use electronic seals to consume the CRT Registration Registry API.

Technically, CRT acts within the ecosystem as Issuer on behalf of the Recognition body. The Recognition body acquires, configures, and uses the Registration Suite from CRT to issue Credentials.

### 2. Issuer – for all Issuing parties

As an Issuing party it is also possible to implement and act as an Issuer yourself. In that case, you implement the Issuer application function. The Issuer is able to send a Credential offer to the Subject of the Recognition (recorded as Registration) and enables Subjects to acquire and collect the Credentials and store them in their Wallet.

The responsibilities for the Issuing party are:

1. **\[MUST]** For each Recognition: define the CredentialType and its schema to issue Credentials.
2. Implement the Issuer application function, including its application services:
   1. **\[MUST] OAuth 2.0 Authorization server:** responsible for Holder and Wallet authentication and creating access tokens.
   2. **\[MUST] Issuer API:** the resource server from the Issuer exposing the Credentials and Credential offers to Wallets. Responsible for resource protection, access token validation consent verification, and API policy enforcement.
   3. **\[MUST] Credential Issuer:** a backend service registering and sending Credential offers and issuing Credentials.
   4. **\[SHOULD] Consent registration:** a supporting service registering consents by Holders to acquire and store Credentials in a Wallet.
3. The Issuer API acts as a resource server and offers the following data services:

<table><thead><tr><th width="201.98828125">Data service</th><th width="98.796875">Normative</th><th>Description</th></tr></thead><tbody><tr><td><code>/credential</code></td><td><strong>MUST</strong></td><td>Issues one or more Credentials of the same Credential Configuration and Credential Dataset (as approved by the End-User) upon presentation of a valid Access Token representing this approval. See, <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-endpoint">Credential Endpoint of the OpenID4VCI</a>.</td></tr><tr><td><code>.well-known/openid-credential-issuer</code></td><td><strong>SHOULD</strong></td><td>The Metadata endpoint contains information on the Issuer's technical capabilities, supported Credentials, and (internationalised) display information. See, <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-metadata">Metadata of the OpenID4VCI</a>.</td></tr><tr><td><code>/credential_offer</code></td><td><strong>SHOULD</strong></td><td>Retrieve a Credential Offer object from this <code>credential_offer_uri</code>, as described in the <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-offer-endpoint">Credential Offer Endpoint of the OpenID4VCI</a>.</td></tr></tbody></table>

4. The Issuer API is protected by an Access Token issued by the OAuth2.0 Authorization server.

<table><thead><tr><th width="204.06640625">Endpoint</th><th width="98.41015625">Normative</th><th></th></tr></thead><tbody><tr><td><code>/authorize</code></td><td><strong>SHOULD</strong></td><td>Endpoint for the <code>authorization_code</code> flow as described in the <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-authorization-endpoint">Authorization Endpoint of the OpenID4VCI</a>.</td></tr><tr><td><code>/token</code></td><td><strong>MUST</strong></td><td>Endpoint to obtain an Access Token, as described in the <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-token-endpoint">Token Endpoint of the OpenID4VCI</a>.</td></tr></tbody></table>

5. The Credential Issuer creates, signs, issues, and revokes Credentials.
   1. A Credential **MUST** be formatted as a Credential data object, see [Data model](../fundamentals/conceptual-data-model.md).
   2. A Credential **MUST** be revoked by the Issuing party when it deems appropriate, e.g. if it detects fraudulent behaviour. [see Credential lifecycle management](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html#name-credential-lifecycle-manage).
   3. A Credential **SHOULD** include a credentialSchema within the Credential allowing Verifiers to establish that its structure and contents conform to a published schema.
   4. A Credential **MAY** be issued as a Verifiable Credential and as such SHOULD be secured with one of the recommended [securing mechanisms](https://www.w3.org/TR/vc-data-model-2.0/#securing-mechanisms).
6. The Issuer **SHOULD** authenticate the Holder and register its consent before issuing and sharing a Credential with a Wallet.
   1. The Issuer **MAY** use a One-Time-Password flow to authenticate the subject and with a low level of assurance determine if the Holder requesting a Credential with its Wallet is indeed the subject.
   2. The Issuer **SHOULD** ask the Holder to confirm the issuing of the Credential to the Wallet and register its consent.

{% hint style="info" %}
**NOTE: Identity management**

In acquiring a credentials into a wallet, a Holder should authenticate with the Issuer. Each Issuer is responsible for its own user management and for implementing an identity provider to identify and authenticate Holders (as or associated with Subjects).

The protocol as described in the interaction flow issue and acquire credential is using the OAuth2.0 Authorization grant flow. This flow is also implemented with [iSHARE](https://dev.ishare.eu/identity-provider/getting-started) and therefore DSGO for accessing data services as a person.
{% endhint %}

7. The Issuer **MAY** offer a Credential Offer to the Subject.
   1. A Credential Offer **MAY** be send by e-mail to the Subject.
   2. A Credential Offer **SHOULD** include a `credential_offer_uri` with a unique `id` for the Credential Offer data object allowing the Wallet of the Holder redeeming the Credential offer to initiate the acquiring of the Credential.
   3. An Issuer **MAY** offer a metadata endpoint where a Wallet is able te retrieve technical capabilities, supported credentials, and display information.

### 3. Verifier – for all Relying responsible parties

As a Relying responsible party (or Verifying party) it is possible to implement the Verifier application function. The Verifier is able to request Presentations from the CRT Vakpaspoort, enabling Verifying parties to validate presentation policies.

The responsibilities of a Relying party are:

1. Implement the Verifier application function, including its application services:
   1. **Verifier UI:** a user interface for the Verifying party.
   2. **Verifier API:** the resource server from the Verifier exposing the presentation request and the direct post endpoint to receive the presentation. Responsible for resource protection, access token validation consent verification, and API policy enforcement.
   3. **Verifier service:** a backend service registering presentation requests and processing the verification of presentations.
2. The Verifier application function **SHOULD** require Verifying parties as users of the application to identify and authenticate before using the application.

{% hint style="info" %}
**NOTE: Identity management**

Each verifier is responsible for its own user management and for implementing an identity provider to identify and authenticate users.
{% endhint %}

3. The Verifier API acts as a resource server and offers the following data services:

<table><thead><tr><th width="201.98828125">Data service</th><th width="98.796875">Normative</th><th>Description</th></tr></thead><tbody><tr><td><code>/post</code></td><td><strong>MUST</strong></td><td>Endpoint to post a Presentation object as a Wallet, using the <a href="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-mode-direct_post">Response Mode "direct_post" of OpenID4VCP</a>.</td></tr><tr><td><code>/request</code></td><td><strong>SHOULD</strong></td><td>Endpoint to retrieve a Request object as a Wallet, recommended pattern for a <a href="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-cross-device-flow">Cross Device Flow in OpenID4VCP</a> and described in the <a href="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request-uri-method-post">Request URI Method post</a>.</td></tr></tbody></table>

3. The Verifier API **MAY** be protected by Access Tokens issued by an OAuth2.0 Authorization server using `client_credentials`.

{% hint style="info" %}
**NOTE: The security comes from the OpenID4VP protocol itself**

The interaction between the Wallet and the Verifier does not necessarily require OAuth2.0 based M2M identification, authentication, and authorisation between both services. The Wallet can access the Verifier API without an Access Token.

* The `request_uri` is itself a capability-like, unguessable reference to the presentation request. The Wallet gets it from the QR code and uses HTTPS to retrieve the request. OpenID4VP is designed so that the Wallet can retrieve the request without first having an access token for the Verifier.
* The presentation response is bound to the transaction/request, including things such as the nonce and verifier/client identity, and the Verifier validates the cryptographic presentation and its binding.
{% endhint %}

3. The Verifier service is responsible for creating Request objects that match the requirements within Presentation policies.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Beheerportaal**

Currently, the CRT Beheerportaal implemented basic verifier functionaliteit based on a custom integration with the CRT Vakpaspoort and CRT Registration Registry.
{% endhint %}

### 4. Wallet – for software companies offering wallet applications

In the current version of this documentation, the Wallet application function is implemented by the CRT Vakpaspoort. Future versions of the documentation considers interoperability with other Wallet providers.

{% hint style="info" %}
**NOTE: Identity management**

Each wallet is responsible for its own user management and for implementing an identity provider to identify and authenticate users.
{% endhint %}
