# 05 - SAML SSO for a SaaS App

Single sign-on to an external app over SAML 2.0, with Microsoft Entra ID as the identity provider. This lab builds a custom (non-gallery) enterprise application, connects it to a third-party SAML test service, signs in as an assigned standard user, reads the sign-in log, and breaks access on purpose by removing the user's assignment.

## Concepts

**How SAML SSO works.** The user starts at the app (the service provider, SP). The app redirects them to Entra (the identity provider, IdP) with a SAML request. Entra authenticates the user and posts a signed XML **assertion** back to the app. The app trusts the assertion because it holds Entra's signing certificate (via metadata).

**Terms**

| Term | Meaning |
|---|---|
| Identifier (Entity ID) | The unique name the app uses for itself. Entra must be configured with the same value |
| Reply URL (ACS, Assertion Consumer Service) | Where Entra posts the assertion. A mismatch is a common cause of failed setups |
| Signing certificate | Entra signs the assertion with it, the app verifies it. Entra's certificate expires (by default after about three years, verify in your own tenant), and an expired certificate breaks SSO for the whole app |
| Metadata | An XML file carrying URLs and the certificate, so values do not have to be typed by hand |
| NameID | The identifier for the user in the assertion. Entra defaulted to the user principal name in `emailAddress` format |
| Attributes (claims) | Extra data in the assertion: given name, surname, email, name |
| SP-initiated vs IdP-initiated | Sign-in starts at the app, or starts from Entra (My Apps). This lab used SP-initiated |
| Assignment required | When on, only users or groups assigned to the enterprise app can sign in |

**SAML vs OIDC.** SAML is XML-based and common for enterprise SaaS. OIDC is JSON-based and common for modern and mobile apps. Both are federation protocols.

**Authentication vs authorization.** Entra can authenticate a user correctly and still deny access to the app. The failure test below shows this directly.

## Configuration

### 1. Gallery app attempt (did not complete)

I first added Microsoft's **Entra SAML Toolkit** from the gallery. Its hosted test site returned `Error 403 - This web app is stopped`, so the app side could not be set up. See Troubleshooting. I switched to a custom app.

### 2. Create a custom enterprise application

Entra admin center > Enterprise applications > New application > Create your own application. Name: `Lab-SAML-TestApp`, non-gallery. Assigned a standard test user under Users and groups.

### 3. Basic SAML configuration

Single sign-on > SAML > Basic SAML Configuration:

| Field | Value |
|---|---|
| Identifier (Entity ID) | `IAMShowcase` |
| Reply URL (ACS) | `https://sptest.iamshowcase.com/acs` |
| Sign on URL, Relay State, Logout URL | left blank (optional) |

![Basic SAML configuration](screenshots/05-saml-config.png)

The default attributes and claims were kept:

| Claim | Source attribute |
|---|---|
| givenname | user.givenname |
| surname | user.surname |
| emailaddress | user.mail |
| name | user.userprincipalname |
| Unique User Identifier | user.userprincipalname |

### 4. Give Entra's metadata to the app

Downloaded the **Federation Metadata XML** from the SAML Certificates section. At the test site (a third-party service, so only lab data was used), opened Instructions > SP Initiated SSO, and uploaded the XML.

### 5. Test the sign-in

Enterprise applications > the app > Test this application. First signed in as an admin account (worked). Then repeated from a private window as the assigned standard test user, starting at the test site.

## Verification

**Successful SSO as the assigned user.** The test site reported that the user had federated in and displayed the assertion contents. The NameID was the user's sign-in name in `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` format.

![Successful federated sign-in](screenshots/05-sso-success.png)

**Sign-in log.** Entra admin center > Monitoring > Sign-in logs, filtered on the app, showed the attempt as **Success** for the test user.

![Sign-in log](screenshots/05-signin-log.png)

**Break test: remove the assignment.** I removed the user from the app's Users and groups and signed in again.

- Result: `AADSTS50105`. The message says the administrator has configured the app to block users unless they are assigned, and that the user is neither a direct member of a group with access nor directly assigned.
- The sign-in log recorded this as a **Failure** on the same app and user.
- **Authentication details** for the failed attempt showed the password step succeeded ("Correct password"). The user was authenticated and then denied by the assignment check, which is authorization.

![AADSTS50105 error](screenshots/05-not-assigned-error.png)

The user was re-added afterwards.

**Conditional Access.** The Conditional Access tab on both the success and failure entries listed `CA-Require-Compliant-Device` and `CA-Require-MFA-Admins` as **Not applied**. I did not determine why. Possible causes include policy scope, exclusions, or policy state, but I did not check the policy assignments, so I am not claiming one. The earlier Intune lab showed `CA-Require-Compliant-Device` blocking an unmanaged Mac at the time.

## Troubleshooting

**`AADSTS750054` when opening the Entra login URL directly.** The message says a SAML request or response must be present in the HTTP request for SAML Redirect binding. The Login URL (`.../saml2`) is an endpoint the app calls with a SAML request attached. Opening it in a browser sends none. Start from the app, not from the IdP endpoint.

![AADSTS750054 error](screenshots/05-saml-error.png)

**Basic SAML configuration was empty.** For the Toolkit gallery app, the Identifier, Reply URL, and Sign on URL showed as Required and blank. Those values come from the app, not from Entra, so the app side has to be configured first and its values copied into Entra.

**Entra SAML Toolkit returned 403, "This web app is stopped."** The hosted test site was not running, so the gallery app could not be configured. This is a problem with the test service, not the Entra setup. I switched to a custom app pointed at a different test service.

![Toolkit 403](screenshots/05-toolkit-403.png)

**First sign-in worked as the admin account, not the intended test user.** I repeated the test as the assigned standard user. When testing assignment, check that the account being used is the one you removed.

## Not covered

- Customizing attributes and claims, or group claims
- Certificate rotation and the expiry notification email
- IdP-initiated sign-in from My Apps
- Single logout
- A real SaaS app from the gallery (the Toolkit was unavailable)
- Why Conditional Access showed "Not applied" for this app
- Audience and assertion validity window values (not captured)

## Takeaways

- SAML SSO is configured on both sides: the app has to know Entra's metadata and certificate, and Entra has to know the app's Identifier and Reply URL. A mismatch on either side breaks sign-in.
- Assignment is the access control for an enterprise app. `AADSTS50105` means the user was authenticated but is not assigned.
- Never open the IdP's SAML endpoint directly. Start from the app.
- The sign-in log shows authentication steps and Conditional Access results separately, which is where to look when a sign-in fails.
- A hosted test service can be down, and when it is, switch to another one and record it.
