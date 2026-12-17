# 04 - Website SSO (Cloudflare Access with Entra ID)

**IdP: Microsoft Entra ID (OIDC). Relying party: Cloudflare Access.**

Cloudflare Access can sit in front of a website path and send visitors to an identity provider to sign in. This lab uses Microsoft Entra ID as that identity provider, protects one path (`/private/*`) on my personal website, and tests an allowed user, a user who signs in fine but is not allowed, and the token Access issues.

## Concepts

**Two decisions, two systems.** Entra decides *who you are* (authentication). The Access policy decides *whether that identity may enter* (authorization). A user can pass the first and fail the second. Step 7 shows exactly that.

**The flow.** A visitor requests the protected path. Cloudflare redirects them to Entra (authorization code flow). Entra sends them back to Cloudflare's callback URL on my team domain. Access checks the identity against the policy, and if it is allowed, sets its own signed JWT in a `CF_Authorization` cookie.

| | Topic 5 (SAML) | This topic (OIDC) |
|---|---|---|
| Protocol | SAML 2.0 assertion | OIDC, authorization code flow |
| Entra's role | IdP | IdP |
| Other side | SaaS test app | Cloudflare Access |
| What the app receives | Assertion posted to the ACS URL | Cloudflare-signed JWT in a cookie |

**Where the site runs.** The site is a Cloudflare Worker named `blanny-us`, and the `blanny.us` record is proxied (orange cloud), so traffic goes through Cloudflare and Access can protect a path on it. Access only works on hostnames that go through Cloudflare.

![DNS records showing the blanny.us Worker record proxied](screenshots/04-dns-worker.png)

(The IP address and a verification token in other rows are blurred.)

## Configuration

### 1. Zero Trust team

Created a Zero Trust organization (team name) in the Cloudflare dashboard on the free plan. The signup asked for a payment method and went to a checkout screen; I completed it at $0 with the card already on file from buying the domain. The team name forms the redirect URI host, so it is written below as `<team-name>`.

### 2. Entra app registration

Entra admin center > App registrations > New registration, named `Cloudflare Access - blanny.us`, single tenant.

- Redirect URI: platform **Web**, `https://<team-name>.cloudflareaccess.com/cdn-cgi/access/callback`.
- API permissions: Microsoft Graph, **delegated** only. I added Cloudflare's documented set of seven: `email`, `offline_access`, `openid`, `profile`, `User.Read`, `Directory.Read.All` and `GroupMember.Read.All`, then selected **Grant admin consent** (all seven show "Granted"). Cloudflare's docs say narrower sets may work. I did not test a narrower set, so I can't say the two directory and group permissions were necessary.
- Created a client secret and copied its value straight into Cloudflare. It never went into chat or into any file.

![Entra API permissions, all seven granted](screenshots/04-entra-api-permissions.png)

(The tenant name on the consent button and in the Status column is blurred.)

### 3. Entra as a login method

Zero Trust > Integrations > Identity providers > Add new identity provider > Azure AD. Entered the application (client) ID, directory (tenant) ID and client secret, saved, and clicked **Test**.

The test returned "Your connection works" with the identity Cloudflare received: name, email, and an `amr` list of `pwd` and `mfa`. This test was run signed in as my admin account.

![Cloudflare identity provider test: connection works](screenshots/04-cloudflare-idp-test.png)

(The admin email is blurred.)

### 4. A test page, and the "before" state

The site's GitHub repo is private and held a single `index.html` with no wrangler config file. I added `private/index.html` (a heading and one line of text) in the GitHub web editor and waited for the Worker to deploy. In a private window, `blanny.us/private/` loaded with no login. That is the "before" state.

![The private page loading with no login, before Access](screenshots/04-before-public-page.png)

(Caption: `blanny.us/private/`, public and unauthenticated, before Access was enabled. Safari shows only the domain in the address bar.)

### 5. The Access application

Zero Trust > Access controls > Applications > Add an application > Self-hosted.

- Name `blanny.us - private`, session duration 24 hours.
- Public hostname: domain `blanny.us`, path `private/*`. The path matters: with the path blank, the application would cover the whole hostname.
- Policy `Allow Ava`: action Allow, include rule Emails = the test user's address. Nobody else is included.
- Login methods: "Accept all available identity providers" off, only Microsoft Entra ID selected, so there is no one-time PIN or other way in. "Apply instant authentication" on, which skips the provider picker when only one method is available.

![Access application hostname and path](screenshots/04-access-app-hostname.png)

![Allow policy](screenshots/04-access-policy.png)

![Login method restricted to Entra](screenshots/04-access-login-method.png)

## Verification

### Allowed path

- `blanny.us/` still loaded normally with no login.
- `blanny.us/private` (without a trailing slash) redirected to a Microsoft sign-in.
- Signing in as the allowed test user (Ava Carter) loaded the page.
- Entra did **not** prompt Ava for MFA. I did not look into why (for example, whether a Conditional Access policy applied to this app or an existing Microsoft session was reused), so the cause is unresolved. The admin connection test in step 3 did show `mfa` in `amr`, so the two sign-ins differed.

### Denied path

Signing in as a different test user (the Entra user Daniel, not in the policy) went through Microsoft sign-in and then ended on a Cloudflare Access page reading "That account does not have access."

![Access denied page](screenshots/04-denied-page.png)

(The team domain is blurred.)

### The Access log

Zero Trust > Insights > Logs > Access authentication logs showed two rows for `blanny.us - private`: the allowed user with **Allowed**, and the test user with **Blocked**.

![Access authentication log: one Allowed, one Blocked](screenshots/04-access-logs.png)

(The test user's address is blurred.)

Opening the blocked row showed "Access denied", "1 policy evaluated for blanny.us - private", the identity provider as Azuread, and IdP groups as None. It does not state a reason. The explanation that fits is that the test user's email is not in the `Allow Ava` include rule, but that is my inference from how the policy is built, and the log does not say it. The detail page also lists Device Posture rows for Gateway and WARP as "Failed". The policy has no device posture rule, so I read those as the Cloudflare client not being present, not as the cause of the denial.

![Blocked row detail (email and IP blurred, right-hand columns cropped)](screenshots/04-denied-log-detail.png)

### The token

With the allowed user signed in, I copied the `CF_Authorization` cookie value from the browser's developer tools and decoded only its payload locally in the terminal (no website). The claims present were `aud`, `email`, `exp`, `iat`, `nbf`, `iss`, `type`, `identity_nonce`, `sub`, an internal hostname field, `country`, `policy_id` and `policy_ids`. Values worth recording:

| Claim | What I saw |
|---|---|
| `iss` | My team's `cloudflareaccess.com` host |
| `email` | The allowed test user's address |
| `type` | `app` |
| `exp` minus `iat` | 86400 seconds, exactly 24 hours, matching the session duration |
| `aud` | A single application identifier (redacted) |
| `sub`, `identity_nonce`, `policy_id` | Present (redacted) |

There was no `amr` claim and no group claims in the token. `aud` is the value an origin would check, along with the signature, to confirm a token was issued for its application. I did not build an origin that validates the signature.

### Cleanup

Deleted the Access application. `blanny.us/private` then loaded with no login prompt. I then deleted `private/index.html` from the repo; I did not check afterwards that the path returns a 404.

## Troubleshooting

| What happened | What I found |
|---|---|
| Zero Trust signup asked for a payment method | The plan is free; it went to a checkout screen and I paid $0 with the card on file from the domain purchase. |
| The OpenID permissions (`email`, `offline_access`, `openid`, `profile`) were not visible when adding permissions | They are under **Delegated permissions** in the Microsoft Graph picker, in a collapsible **OpenId permissions** group. Searching for `openid` also finds them. |
| First attempt to read the cookie with `read -s TOKEN` hung after pasting | Terminal line input appears to stop accepting around 1,024 characters, and the token was 1,076 characters. I did not confirm the limit; I switched to `TOKEN=$(pbpaste)`, which worked. |
| `echo ${#TOKEN}` printed 31 | The clipboard held the command text I had copied from these notes, not the cookie. Copying a command overwrites the cookie, so the order matters: type the `pbpaste` line by hand, copy the cookie, then run it. |

## Not covered

- An origin that validates the Access JWT signature (against the team's public keys) and checks `aud`.
- Group-based policies and Entra group claims (Support Groups was off).
- Device posture, the Cloudflare One Client, and service tokens.
- Conditional Access applied to the Cloudflare app, and why MFA was not prompted for the allowed user.
- Whether a narrower Graph permission set would have passed the connection test.
- Policy sync, SCIM, and session revocation.

## Takeaways

- Authentication and authorization are separate steps: Entra said who the user was, and the Access policy said no.
- The path on the Access application is the scope. `private/*` protected one folder and left the homepage open.
- Restricting the application to the Entra login method is what makes the policy test meaningful; with "accept all" on, a one-time PIN could have been offered.
- The Access token is a signed JWT whose lifetime is the session duration, and it carries a different set of claims from the identity shown in the connection test.
- The Access log shows the decision and the identity, but not the reason for a denial.
