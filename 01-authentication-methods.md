# 01: Authentication methods

How users prove who they are: which sign-in methods are allowed in the tenant, who can use them, how users are nudged to register a strong method, and self-service password reset (SSPR) for a pilot group.

## Concepts

- **Authentication methods policy:** the central place to turn sign-in methods on or off and choose who they apply to. A method has to be enabled here before a user can register it for MFA or password reset.
- **Phishable vs phishing-resistant:** SMS and voice calls can be intercepted or SIM-swapped. Authenticator with number matching is stronger. Passkeys (FIDO2) are phishing-resistant, because they're tied to the real sign-in site.
- **Temporary Access Pass (TAP):** a time-limited passcode an admin issues so a user can sign in and set up their methods. It's used for onboarding new hires or recovering a user who lost their phone.
- **Registration campaign:** when a user without Microsoft Authenticator signs in, Entra prompts them to set it up. They can snooze it a limited number of times before it becomes required.
- **SSPR:** users reset their own forgotten passwords after proving their identity with a registered method, which cuts help desk tickets. **Admin accounts always follow Microsoft's separate admin reset policy** (two methods), whatever the user SSPR settings are.
- **System-preferred MFA:** prompts the user with their strongest registered method, instead of whatever they registered first.

## Configuration

### 1. Authentication methods policy

**Entra > Protection > Authentication methods > Policies**

| Method | Enabled | Target | Why |
|---|---|---|---|
| Microsoft Authenticator | Yes | All users | Primary MFA method |
| Temporary Access Pass | Yes | All users | Onboarding and recovery |
| Software OATH tokens | Yes | All users | Code-based fallback |
| Password | Yes | All users | Default |
| Email OTP | Yes | All users | Sign-in codes for B2B guests (topic 2). Not usable as MFA by members |
| SMS / Voice call | No | | Phishable, so left off |
| Passkey (FIDO2) | No | | Turned off when switching to Authenticator (see troubleshooting) |
| Hardware OATH, certificate-based authentication, Verified ID, QR code | No | | Not needed in this lab |

### 2. Settings

| Setting | Value |
|---|---|
| Report suspicious activity | Microsoft managed, all users. A user who reports an MFA prompt they didn't start is marked high risk |
| System-preferred authentication | Disabled |

### 3. Registration campaign

| Setting | Value |
|---|---|
| State | Microsoft managed (changed from Enabled) |
| Target | All users, **excluding `UG-BreakGlass`** |

The break-glass account is excluded so it's never tied to one person's Authenticator app.

### 4. Self-service password reset

**Entra > Protection > Password reset**

| Setting | Value |
|---|---|
| SSPR enabled | **Selected**: `UG-Dept-IT` (pilot group) |
| Number of methods required | 1 |
| Methods available | Mobile app notification, mobile app code, email |
| Require registration at sign-in | Yes |

## Verification

- **SSPR:** in a private browser window, went to `https://aka.ms/sspr`, entered a UG-Dept-IT test user, verified with an **Authenticator code**, and set a new password. Success.
- **Authenticator:** the admin and test accounts both sign in with Authenticator after re-registering (see troubleshooting).

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| After switching the preferred method from passkey to Authenticator, **both the admin and test accounts were locked out of every sign-in** | Both accounts' only registered MFA method was a passkey (Touch ID on Mac, a Windows Hello PIN on Windows). Disabling the Passkey (FIDO2) method left them with no working way to sign in. No break-glass account existed yet | Used an admin session still open in another window to **reset MFA** (require re-registration) for both accounts, then registered Authenticator on the next sign-in |

## Takeaways

- Turn on methods centrally, and leave phishable ones (SMS, voice) off unless you need them.
- **Add the new method and get users registered before you disable the old one.** Never turn off a method that admins depend on.
- Keep an admin session open while changing authentication policy. That's what saved the tenant here.
- This is exactly the scenario a **break-glass account** exists for. One was created later, in the Intune lab ([topic 7](https://github.com/darinze85/intune-endpoint-lab/blob/main/07-conditional-access.md)).
- TAP solves the "new user has no MFA method yet" problem without weakening policy.
- Pilot SSPR with one group before rolling it out to everyone.
- Next steps: enable passkeys (a FIDO2 security key is the recommended method for the break-glass account), and consider turning on system-preferred MFA.
