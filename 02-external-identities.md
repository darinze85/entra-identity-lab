# 02: External identities (B2B guests)

Letting someone outside the organization (a contractor, vendor or partner) into specific resources with their own account, so they don't need a company account or license.

## Concepts

- **B2B collaboration:** the guest signs in with their own identity (Gmail, a Microsoft account, or another company's Entra). Your tenant gets a **guest user object** that you can put in groups, apply Conditional Access to, and remove at any time.
- **Guest UPN format:** `user_gmail.com#EXT#@<tenant>.onmicrosoft.com`. User type = **Guest**.
- **Invitation redemption:** the guest accepts the invite and consents to the tenant reading basic profile info. The state goes from *Pending acceptance* to **Accepted**. Guests whose email isn't tied to a Microsoft or Entra account sign in with an **email one-time passcode**.
- **External collaboration settings:** who can invite guests, what guests can see in the directory, and which domains are allowed.
- **Cross-tenant access settings:** inbound and outbound trust with *other Entra tenants*, for example trusting a partner company's MFA. They don't affect Gmail guests.
- **Conditional Access applies to guests too:** an "all users" policy includes them, which can block access by surprise.

## Configuration

### 1. External collaboration settings

**Entra > External Identities > External collaboration settings**

| Setting | Value | Why |
|---|---|---|
| Guest user access | Limited access to properties and memberships of directory objects (default) | Guests can't browse the full directory |
| Guest invite restrictions | **Only users assigned to specific admin roles** (changed from "Anyone, including guests") | Controls who brings outsiders in |
| Guest self-service sign-up via user flows | No | Guests only get in by invitation |
| Allow external users to remove themselves | Yes | Recommended |
| Collaboration restrictions | Allow invitations to any domain | Lab setting. Production would allow-list partner domains |

### 2. Cross-tenant access settings

Defaults unchanged, and no organization-specific settings. They aren't needed for a Gmail guest.

### 3. Guest user

- Invited from **Entra > Users > New user > Invite external user**: display name **Carinze Daniels**, a personal Gmail account.
- The guest redeemed the invite with a **one-time passcode emailed by Microsoft**.
- User type: Guest. Invitation state: **Accepted**.

### 4. Access: `UG-Guests-Partners`

- A Microsoft 365 group with a SharePoint site, created in the Microsoft 365 admin center (**Teams & groups > Add a Microsoft 365 group**).
- The guest was added as a member.

### 5. Conditional Access change

`CA-Require-Compliant-Device` ([Intune lab, topic 7](https://github.com/darinze85/intune-endpoint-lab/blob/main/07-conditional-access.md)) was updated: **Users > Exclude > Guest or external users**. A guest's personal device will never be enrolled in this tenant's Intune, so a compliant-device requirement would always block them.

## Verification

- Signed in as the guest in a private browser window, opened the `UG-Guests-Partners` SharePoint site, and **uploaded a test file**. Success.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| *Known issue, handled ahead of time:* guests would be blocked from every resource | `CA-Require-Compliant-Device` targets all users, which includes guests, and a guest's device can't be compliant in this tenant | Excluded **Guest or external users** from the policy before testing. If a guest is blocked, the sign-in logs show the policy name under the **Conditional Access** tab |

## Takeaways

- Guests get access through groups, the same way employees do, and removing the guest removes everything.
- Lock down who can invite guests. The default lets almost anyone invite.
- "All users" in Conditional Access includes guests. Plan exclusions or separate guest policies.
- Next step: `CA-Require-MFA-Guests`. Right now guests are excluded from the device policy, and **no policy requires them to use MFA**. A guest access review is covered in topic 7 (governance).
