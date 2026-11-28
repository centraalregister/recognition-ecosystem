# Interaction flow: register attestation

The diagram below shows the interaction flow for registering attestations as a Recognition body. The Recognition body is authorised to register attestations for a specific schema and scope.

The interaction flow includes more detailed application services for the AttestationRegistry application functions. The following application services are introduced:

* **OAuth 2.0 Authorization server:** responsible for authentication and creating access tokens.
* **Registration API:** the resource server from the AttestationRegistry exposing the registrations to Recognition bodies. Responsible for resource protection, access token validation and API policy enforcement.
* **Attestation registration:** a backend service registering attestations for Issuing parties.
* **Client:** a service to consume the Registration API on behalf of a Recognition body.

```mermaid
sequenceDiagram
    autonumber

    box rgb(235,248,235) Recognition body
        participant Client
    end

    box rgb(235,242,255) Application function: AttestationRegistry
        participant Authz as OAuth 2.0<br/>Authorization Server
        participant API as Registration API<br/>(Resource Server)
        participant Registration as Attestation<br/>registration
    end

    %% 1. Authenticate as Client
    Client->>Authz: 1. Request Access token
    Authz->>Authz: 2. Validate request
    Authz->>Authz: 3. Generate Access Token
    Authz-->>Client: 4. Access token

    %% 2. Register attestation
    Client->>Client: 5. Retrieve<br/>attestation
    Client->>API: 6. POST /registration<br>Header: Access token
    API->>API: 7. Validate Access Token
    API->>API: 8. Validate if Recognition body<br/>is authorised to<br/>register attestation for<br/>schema and scope
    API->>Registration: 9. Register attestation
    Registration->>Registration: 10. Create AttestationRegistration
    Registration-->>API: 11. Registration complete
    API-->>Client: 12. AttestationRegistration created<br/>201 Created

    %% 3. Request AttestationRegistration
    opt Request attestation
        Client->>API: 13. GET /registration/{id}<br>Header: Access token
        API->>API: 14. Validate Access Token
        API->>Registration: 15. request AttestationRegistration
        Registration-->>API: 16. AttestationRegistration
        API-->>Client: 17. AttestationRegistration<br/>200 OK
    end
```

The flow consists of the following global steps:

1. Recognition body uses a Client to acquire an Access Token from the AttestationRegistry (steps 1-4).
2. Recognition body uses the Access Token to consume the `/registration` data service from the AttestationRegistry to register a new attestation (steps 5-6).
3. The AttestationRegistry processes the request and creates a new registration for the attestation (steps 6-12).

{% hint style="info" %}
**OPTION: Request AttestationRegistration**

4. Recognition body uses the Access Token to consume the `/registration` data service from the AttestationRegistry to request the AttestationRegistration of the attestation (steps 13-17).
{% endhint %}

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT Registration Registry**

The current implementation of the CRT Registration Registry supports CRUD endpoints to manage person and organisation registrations of attestations. Follow this link for [technical documentation](https://api.registerservice.nl/external/docs/).
{% endhint %}

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: DSGO authentication using electronic seals**

The current implementation of the CRT Registration Registry [authentication](https://api.registerservice.nl/external/docs/#section/Authentication) mechanism uses a client-secret pair to authenticate clients from Recognition bodies. In a future release the authentication mechanism based on DSGO using electronic seals is implemented.
{% endhint %}
