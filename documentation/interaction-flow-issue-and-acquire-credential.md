# Interaction flow: issue and acquire credential

The diagram below shows the interaction flow for issuing and acquiring a credential. The flow is inspired by the [OpenID Verifiable Credentials Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) (OpenID4VCI) standard. The flow follows the principles of:

* Issuer initiated flow where the Issuing party initiates the flow from the Issuer.
* Cross-device flow where the credential offer is send to the Holder via e-mail.

The interaction flow includes more detailed application services for the Issuer and Wallet application functions. The following application services are introduced:

* **Wallet UI:** a user interface for the Holder.
* **Wallet:** the application acting as a backend for the Wallet UI and as a client to the Issuer.
* **OAuth 2.0 Authorization server:** responsible for Holder and Wallet authentication and creating access tokens.
* **Issuer API:** the resource server from the Issuer exposing the credentials and credential offers to Wallets. Responsible for resource protection, access token validation consent verification, and API policy enforcement.
* **Credential Issuer:** a backend service registering and issuing credential offers and credentials.
* **Consent registration:** a supporting service registering consents by Holders to share credentials with a wallet.

```mermaid
sequenceDiagram
    autonumber

    actor Subject
    actor Holder as Holder<br>(redeems<br>on behalf of<br>or is Subject)

    box rgb(235,248,235) Application function Wallet
        participant WalletUI as Wallet UI
        participant Wallet as Wallet
    end

    box rgb(235,242,255) Application function Issuer
        participant Authz as OAuth 2.0<br/>Authorization Server
        participant IssuerAPI as Issuer API<br/>(Resource Server)
        participant Consent as Consent registration
        participant Issuer as Credential Issuer
    end

    participant Registry

    %% 1. Issuer-initiated credential offer
    Registry ->> Issuer: 1. Share registration
    Issuer ->> Issuer: 2. Create Credential offer
    Issuer ->> Subject: 3. Send Credential offer
    
    %% 2. Redeem credential offer
    Subject ->> Holder: 4. Credential offer
    Holder ->> WalletUI: 5. Open Wallet
    Holder ->> WalletUI: 6. Scan QR code<br/>in Credential offer
    WalletUI ->> Wallet: 7. Redeem Credential offer
    Wallet ->> IssuerAPI: 8. GET Credential offer<br/>(public)
    IssuerAPI ->> Issuer: 9. Credential offer request
    Issuer -->> IssuerAPI: 10. Credential offer
    IssuerAPI -->> Wallet: 11. Credential offer
    Wallet ->> Wallet: 12. Prepare credential acquisition
    Wallet ->> Authz: 13. Authorization request

    %% 3. Holder authentication
    opt A. Holder authentication
        Authz ->> Holder: 14. Request authentication
        Holder ->> Authz: 15. Enter authentication details
        Authz ->> Registry: 16. Request identity
        Registry -->> Authz: 17. Identity
        Authz ->> Authz: 18. Validate identity and<br/>authenticate Holder
    end

    %% 4. Holder Consent
    opt B. Holder consent
        Authz ->> Holder: 19. Request consent
        Holder ->> Authz: 20. Give consent
        Authz ->> Consent: 21. Register consent
        Consent -->> Authz: 22. Consent registered
    end

    %% 5. Access token
    Authz ->> Wallet: 23. Authorization code
    Wallet ->> Authz: 24. Token request<br/>authorization code
    Authz -->> Wallet: 25. Access token

    %% 6. Protected credential endpoint
    Wallet ->> IssuerAPI: 26. Credential request<br/>Access Token + proof
    IssuerAPI ->> IssuerAPI: 27. Validate access token
    IssuerAPI ->> IssuerAPI: 28. Validate proof
    IssuerAPI ->> Consent: 29. Verify consent
    Consent -->> IssuerAPI: 30. Consent valid

    %% 7. Credential issuance
    IssuerAPI ->> Issuer: 31. Credential request
    Issuer ->> Issuer: 32. Create and sign credential
    Issuer -->> IssuerAPI: 33. Credential

    %% 8. Return credential
    IssuerAPI -->> Wallet: 34. Credential response
    Wallet ->> Wallet: 35. Validate and store credential
    Wallet ->> WalletUI: 36. Display credential
    WalletUI ->> Holder: 37. Credential added
```

The flow consists of the following global steps:

1. Issuing party initiates and sends (triggered from the Registry) a Credential offer to the Subject (steps 1-3).
2. Holder redeems the credential offer with the Wallet (steps 4-12).
3. Wallet request authorization from the issuer (steps 13 and 23)

{% hint style="info" %}
**OPTION: Holder authentication**

4. Holder authenticates at the Issuer (steps 13-18).
{% endhint %}

{% hint style="info" %}
**OPTION: Holder consent**

5. Holder consents to share credential with the Wallet (steps 19-22).
{% endhint %}

6. Wallet authenticates with the Issuer and receives access token (steps 24 and 25).
7. Wallet request the credential. Issuer verifies access token and consent (steps 26-31).
8. Issuer creates the credential and shares it with the Wallet (steps 32-34).
9. Wallet stores the credential and shows the Holder the credential is added (steps 35-37).

The steps of Holder authentication and Holder consent are shown in the diagram as optional steps. In the current implementation of the CRT Credential Registry and Vakpaspoort these steps are not implemented.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: Proposal to use OTP flow as first pragmatic step towards Holder authentication and consent**

Currently, registrations are made for persons based on an email address. We could use this e-mail address as an identifier for the Subject and use a One-Time-Password flow to verify if the Holder is also associated with the Subject.\
\
This requires a somewhat different authentication mechanism between the Vakpaspoort and the Credential Registry to acquire a credential:

* OAuth2.0 Authorization grant flow must be implemented.
* Holder authentication is done by sending a OTP e-mail to the email address associated with the credential offer
* The Holder gets the OTP from the e-mail and enters it in the screen.
* The Holder is authenticated and could now be shown with a screen for Holder consent.
* Holder confirms the collection of the credential to the specific Wallet.
* Now the Issuer is able to issue a credential which can be bound to the Wallet of the Holder.

The above sequence is a pragmatic first version of Holder authentication without the need for shared identifiers for persons. The level of assurance is not very high, but it is a start towards the more robust implementation of OpenID4CVI.
{% endhint %}
