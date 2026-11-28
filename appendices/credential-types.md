# Credential types

This section describes all credentials currently supported within this ecosystem.

<table><thead><tr><th width="225.23046875">CredentialType</th><th width="105.28125">Subject<select multiple><option value="hwbqDl8JTfRO" label="Person" color="blue"></option><option value="6hK6BitkqBrJ" label="Organisation" color="blue"></option></select></th><th width="116.53125">Issuer</th><th width="173.3203125">Claim</th><th>CredentialShema</th></tr></thead><tbody><tr><td><code>AttestationCredential</code></td><td><span data-option="hwbqDl8JTfRO">Person</span></td><td>Recognition Body</td><td>A Person is recognised by the Recognition Body for specific scopes within a scheme.</td><td>url</td></tr><tr><td><code>EmploymentCredential</code></td><td><span data-option="hwbqDl8JTfRO">Person</span></td><td>Employer</td><td>A Person works at this company</td><td>url</td></tr><tr><td><code>DesignationCredential</code></td><td><span data-option="hwbqDl8JTfRO">Person</span></td><td>Employer</td><td>A Person has been designated by their Employer to perform specific tasks in accordance with applicable standards (e.g., NEN 3840).</td><td>url</td></tr></tbody></table>

{% hint style="danger" %}
**TODO: Add urls**

Add the urls which describe the CredentialSchema's.
{% endhint %}

If the Subject of the recognition is a Person, the Holder should ideally be the same Person. A verifying party is responsible for verifying that the Person presenting the Credential is the same Person named as Subject in the Credential.

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: RegistrationCredential and EmployeeCredential**

The current implementation uses the CredentialTypes `RegistrationCredential` and `EmployeeCredential`. In a future release of the CRT Credential Registry these types will be renamed to `AttestationCredential` and `EmploymentCredential` .
{% endhint %}

{% hint style="warning" icon="person-digging" %}
**IMPLEMENTATION: CRT IdentityCredential**

The current implementation also include the CredentialType `IdentityCredential` issued by CRT. A Person's identity is verified through iDIN or a manual identity check, such as verification of an identity card or passport.

Although, this is a credential, it is not a credential associated with a recognition. Other ecosystems exist to issue and acquire identity credentials.
{% endhint %}
