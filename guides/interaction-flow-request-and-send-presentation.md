# Interaction flow: request and send presentation

The diagram below shows the interaction flow for requesting, sending, and verifying a presentation. The flow is inspired by the [OpenID for Verifiable Presentations 1.0 - Cross device flow](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-cross-device-flow) (OpenID4VCP) standard.

The interaction flow includes more detailed application services for the issuer and wallet application functions. The following application services are introduced:

* **Wallet UI:** a user interface for the Holder.
* **Wallet:** the application acting as a backend for the Wallet UI and as a client to the Verifier.
* **Verifier UI:** a user interfase for the Verifying party.
* **Verifier API:** the resource server from the Verifier exposing the presentation request and the direct post endpoint to receive the presentation. Responsible for resource protection, access token validation consent verification, and API policy enforcement.
* **Verifier service:** a backend service registering presentation requests and processing the verification of presentations.

```mermaid
sequenceDiagram
    autonumber

    actor Inspector as Verifying party

    box rgb(235,242,255) Application function Verifier
        participant VerifierUI
        participant Verifier as Verifier service
        participant VerifierAPI
    end

    box rgb(235,248,235) Application function Wallet
        participant Wallet
        participant WalletUI
    end

    actor Holder

    box rgb(235,242,255) Application function Issuer
        participant IssuerAPI
    end

    %% 1. Verification initiation
    Inspector ->> VerifierUI: 1. Start validation<br/>(e.g. prove Generieke Poortinstructie)
    VerifierUI ->> Verifier: 2. Create presentation request
    Verifier ->> Verifier: 3. Create Request object<br/>nonce, DCQL query, response_uri, client_id
    Verifier ->> VerifierUI: 4. Display QR code<br/>(contains request_uri)
    VerifierUI ->> Inspector: 5. Display QR code

    %% 2. Holder scans QR
    Inspector ->> Holder: 6. Show QR code
    Holder ->> WalletUI: 7. Open Wallet
    Holder ->> WalletUI: 8. Scan QR code
    WalletUI ->>VerifierUI: 9. Scan QR code
    VerifierUI -->> WalletUI: 10. QR code (contains request_uri)
    WalletUI ->> Wallet: 11. Retrieve Request object<br/>at request_uri

    %% 3. Wallet retrieves request object
    Wallet ->> VerifierAPI: 12. GET Request object at request_uri
    VerifierAPI ->> Verifier: 13. Retrieve Request object
    Verifier -->> VerifierAPI: 14. Request object
    VerifierAPI -->> Wallet: 15. Request object<br/>DCQL query, client_id, nonce, response_uri, etc.

    %% 4. Holder consent
    Wallet ->> WalletUI: 16. Present Request<br/>Show requested credentials / claims
    WalletUI ->> Holder: 17. Request consent
    Holder ->> WalletUI: 18. Select Credentials<br/>and give consent
    WalletUI ->> Wallet: 19. Consent granted
    Wallet ->> Wallet: 20. Register consent

    %% 5. Create presentation
    Wallet ->> Wallet: 21. Create Presentation<br/>Selective disclosure, proof of possession,<br/>bind to nonce and audience

    %% 6. Return presentation
    Wallet ->> VerifierAPI: 22. POST response_uri (direct_post)<br/>vp_token, presentation_submission, state

    %% 7. Verify
    VerifierAPI ->> Verifier: 23. Send Presentation
    Verifier ->> Verifier: 24. Verify Presentation<br/>Issuer signature, nonce, audience,<br/>holder binding, status, policies

    opt Revocation list
        Verifier ->> IssuerAPI: 25. Request Revocation list
        IssuerAPI -->> Verifier: 26: Revocation list
        Verifier ->> Verifier: 27: Verify credentials are not revoked
    end

    %% 8. Result
    Verifier ->> VerifierUI: 28. Verification result<br/>(success / failure)
    VerifierUI -->> Inspector: 29. Display result

    opt Holder identification
        Inspector ->> Holder: 30. Request identification
        Holder ->> Inspector: Show identification
        Inspector ->> Inspector: Check identification<br/>with Subject on Presentation<br/>and verification result
    end
    Inspector ->> Inspector: 30. Interprets result<br/>and validate business requirements
```

The flow consists of the following global steps:

1. Verifying party starts the verification and creates a presentation Request object. Verifying party shows the Request via a QR code to the Holder (steps 1-6).
2. Holder scans the QR code and retrieves the Request object with the Wallet (steps 7-16).
3. Holder consents to share information required in the presentation with the Verifying party (steps 17-20).
4. Wallet creates a Presentation and sends it to the verifier (steps 21 and 22).
5. Verifier receives the Presentation and verifies the Presentation (steps 23 and 24).

{% hint style="info" %}
**OPTION: Revocation list**

6. Verifier checks if the Credentials used for creating the Presentation are not on the Revocation list of the Issuing party (steps 25-27).
{% endhint %}

7. Verifier shows the verification result to the Verifying party (steps 28 and 29)

{% hint style="info" %}
**OPTION: Holder identification**

8. Verifying party may request identification from the Holder and verify if the Holder is also the Subject in the Presentation (steps 30-32).
{% endhint %}

8 Verifying party interprets the verification result and validates the business requirements (step 33).
