<p align="center">
<img src="images/okta-logo-banner.jpg" width="400px">

</p>

<h1>Okta OIDC Application Integration and Authentication Policy Troubleshooting</h1>

In this lab, we configured and tested an OpenID Connect (OIDC) application integration in Okta using the OAuth 2.0 Authorization Code flow. We assigned application access, validated successful token issuance, implemented a high-assurance authentication policy, intentionally observed an authentication failure, and used the Okta System Log to identify and remediate the issue with Okta Verify and FastPass. This lab demonstrates practical Okta application integration, authentication policy enforcement, OIDC troubleshooting, and auditing. <br />


<h2>Environments and Technologies Used</h2>

<p align="left">
<img src="images/okta-icon.jpeg" width="50px">
</p>

- Okta Identity Cloud
- OpenID Connect (OIDC)
- OAuth 2.0 Authorization Code Flow
- Okta Application Integrations
- Authentication Policies
- Multi-Factor Authentication (MFA)
- Okta Verify
- Okta FastPass
- Phishing-Resistant Authentication
- Okta System Log
- Postman





<h2>High-Level Steps</h2>

- Step 1. Create and Assign the OIDC Application
- Step 2. Validate OIDC Token Issuance
- Step 3. Apply a High-Assurance Authentication Policy
- Step 4. Troubleshoot Authentication Policy Denial
- Step 5. Remediate Authentication with Okta Verify / FastPass
- Step 6. Verify Successful OIDC Token Issuance in the System Log

> [!IMPORTANT]
> This lab uses Postman as an OIDC test client to validate the Authorization Code flow and token issuance. Sensitive values such as client secrets and access token strings are not included in the screenshots.


<h2>Actions and Observations</h2>


<b>1. CREATE AND ASSIGN THE OIDC APPLICATION</b>

Created a new Okta application integration named **Employee Benefits Portal** using OpenID Connect.

The application was configured as a Web Application using the **Authorization Code** grant type.

Configured OIDC scopes included:

- `openid`
- `profile`
- `email`

Krista Scott was assigned directly to the Employee Benefits Portal application for testing.

> [!NOTE]
> The registered redirect URI must exactly match the URI used by the OIDC client. During testing, an incorrect Okta domain and redirect URI caused authorization errors until the configuration values were corrected.


<b>2. VALIDATE OIDC TOKEN ISSUANCE</b>

Postman was configured as the OIDC client and used to request authorization from Okta.

After successful authentication, Okta completed the Authorization Code flow and issued a Bearer access token.

The returned token was configured with a 3600-second expiration and the requested `openid`, `profile`, and `email` scopes.

<details open><summary>See screenshot</summary>

<img src="images/step2.png" width="60%">

</details>

> [!NOTE]
> The access token value and client secret are intentionally not displayed. Only non-sensitive token metadata is shown.


<b>3. APPLY HIGH-ASSURANCE AUTHENTICATION POLICY</b>

Created and assigned a dedicated authentication policy named **Employee Benefits - High Assurance** to the Employee Benefits Portal.

The policy was configured to require:

- Any two factor types
- Phishing-resistant possession factor
- User interaction
- Authentication methods capable of satisfying the configured requirements

This allowed the OIDC application to enforce stronger authentication requirements without modifying authentication policies used by other applications.

<details open><summary>See screenshot</summary>
<p align="center">
<img src="images/step3.png" width="45%"> <img src="images/step3a.png" width="48%">
</p>
</details>

> [!IMPORTANT]
> Application-specific authentication policies provide more granular control than applying the same authentication requirement across every application in the Okta organization.


<b>4. AUTHENTICATION POLICY FAILURE AND TROUBLESHOOTING</b>

After assigning the high-assurance authentication policy, another OIDC authorization request was attempted using Krista Scott.

The request was denied because the user's existing authenticator configuration could not satisfy the new phishing-resistant authentication requirements.

The Okta System Log was reviewed to identify the cause of the failure.

The event recorded:

`
application.policy.sign_on.deny_access
`

The System Log reported that access was denied because the policy requirements could not be satisfied by the user's available authenticator enrollments.

<details open><summary>See screenshot</summary>

<img src="images/step4.png" width="70%">

</details>

> [!NOTE]
> The System Log allowed us to distinguish an authentication policy failure from an OIDC application configuration failure.


<b>5. REMEDIATE AUTHENTICATION WITH OKTA VERIFY / FASTPASS</b>

To satisfy the high-assurance authentication policy, Okta Verify was configured on the Windows device and FastPass was used as the phishing-resistant authentication method.

The OIDC Authorization Code flow was tested again after the remediation.

Krista successfully authenticated and Okta issued another Bearer access token.

<details open><summary>See screenshot</summary>

<img src="images/step5.png" width="60%">

</details>

> [!IMPORTANT]
> The authentication policy itself was not weakened to restore access. Instead, the user's authenticator configuration was remediated so the original security requirements could be satisfied.


<b>6. VERIFY SUCCESSFUL OIDC TOKEN ISSUANCE</b>

Returned to the Okta System Log to verify the successful authentication and token issuance.

The successful event recorded:

`
app.oauth2.token.grant.access_token
`

The Employee Benefits Portal successfully received authorization to issue an access token for Krista Scott.

<details open><summary>See screenshot</summary>

<img src="images/step6.png" width="70%">

</details>

> [!NOTE]
> Reviewing both the denied and successful System Log events provided a clear audit trail of the authentication failure, remediation, and final successful OIDC authorization.


<h2>Skills Demonstrated</h2>

- Okta Application Integration
- OpenID Connect (OIDC)
- OAuth 2.0 Authorization Code Flow
- Application Assignment
- Authentication Policies
- Multi-Factor Authentication
- Okta Verify
- Okta FastPass
- Phishing-Resistant Authentication
- Access Policy Enforcement
- OIDC Troubleshooting
- Okta System Log
- Authentication Auditing
- Identity and Access Management (IAM)
