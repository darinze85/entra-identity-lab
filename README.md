# Entra Identity Lab

A hands-on Microsoft Entra ID lab I built in a personal Microsoft 365 tenant to learn identity and access management: authentication, privileged access, single sign-on, identity protection, governance and hybrid identity. Each topic has its own notes file covering the concepts, what I configured, how I verified it, and what broke along the way.

Companion repos: 
- [intune-endpoint-lab](https://github.com/darinze85/intune-endpoint-lab) covers device management and Conditional Access with device compliance.
- [iam-engineering-lab](https://github.com/darinze85/iam-engineering-lab) covers core iam engineering concepts within Okta and Entra ID

## Lab environment

| Component | Details |
|---|---|
| Tenant | Personal Microsoft 365 tenant with custom domain `blanny.us` |
| Licensing | Microsoft 365 E5 (trial), including Microsoft Entra ID P2 |
| Website | `blanny.us`, a static site on Cloudflare Pages |
| Hypervisor | Hyper-V on a Windows 11 laptop (`AQABA`), for the on-premises AD domain controller |
| Admin workstation | MacBook Air (M1): Entra admin center and Microsoft Graph PowerShell |

## Topics

| # | Topic | Status |
|---|---|---|
| 1 | [Authentication methods](01-authentication-methods.md) | ✅ |
| 2 | [External identities (B2B guests)](02-external-identities.md) | ✅ |
| 3 | [Privileged Identity Management](03-privileged-identity-management.md) | ✅ 
| 4 | [Website SSO with Cloudflare Access](04-website-sso.md) | ✅ |
| 5 | [SAML SSO for a SaaS app](05-saml-sso-saas-app.md) | ✅ |
| 6 | [Identity Protection (risk-based Conditional Access)](06-identity-protection.md) | ✅ |
| 7 | [Access reviews (group and role recertification)](07-access-reviews.md) | ✅ |

## Skills covered

Microsoft Entra ID · Authentication methods and MFA · B2B collaboration · Privileged Identity Management · SAML and OIDC single sign-on · Identity Protection · Entitlement management · Access reviews · Lifecycle workflows · Microsoft Graph PowerShell

## Notes

- This is a personal lab, not a production environment. Where a setting was deliberately skipped, the topic file says so.
- Every topic file follows the same structure: **Concepts → Configuration → Verification → Troubleshooting → Takeaways**.
