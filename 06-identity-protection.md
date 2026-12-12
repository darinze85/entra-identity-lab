# 06 - Identity Protection (risk-based Conditional Access)

**IdP: Microsoft Entra ID.**

Microsoft Entra ID Protection scores sign-ins and users for risk. This lab builds two risk-based Conditional Access policies in **report-only** mode, triggers a real sign-in risk detection with the Tor Browser, raises a user's risk by hand, and reads what each policy would have done. Nothing was enforced.

## Concepts

**Two kinds of risk**

| | Sign-in risk | User risk |
|---|---|---|
| Question it answers | Is this sign-in attempt probably not the real user? | Is this account probably compromised? |
| Example detections | Anonymous IP address (Tor), atypical travel, unfamiliar sign-in properties | Leaked credentials, risky activity tied to the user |
| Typical response | Require MFA | Require a password change |
| Lifetime | Belongs to one sign-in | Stays on the user until remediated or dismissed |
| Levels | Low, Medium, High | Low, Medium, High |

**Detections.** Microsoft describes some detections as real-time and others as offline (calculated later). I did not measure timing across detection types in this tenant (see Troubleshooting for what I saw with one).

**Where the policies live.** Microsoft steers risk policies to Conditional Access, with a **Sign-in risk** or **User risk** condition. This lab uses Conditional Access.

**Admin actions on a risky user**

| Action | Meaning |
|---|---|
| Confirm user(s) compromised | Sets the user's risk to High |
| Confirm user(s) safe | Marks the risk as a false positive |
| Dismiss user(s) risk | Clears the risk without a verdict |
| Reset password | The normal remediation for a really compromised account |

**Licensing.** Identity Protection needs Entra ID P2, which the Microsoft 365 E5 trial includes.

## Configuration

### 1. Baseline

Entra admin center > Protection > ID Protection > Dashboard. The tenant had 20 users, all at "No Risk", and no new risky users on any day from 12/05 to 12/11.

![Baseline dashboard](screenshots/06-baseline.png)

### 2. Sign-in risk policy (report-only)

Protection > Conditional Access > New policy.

- Name: `CA-Risk-SignIn-MFA-ReportOnly`
- Users: one test user (Ava Carter). Excluded: the break-glass group.
- Target resources: all resources.
- Condition, sign-in risk: **High and Medium**.
- Grant: Require multifactor authentication.
- State: **Report-only**.

![Sign-in risk policy details](screenshots/06-signin-risk-policy.png)

### 3. User risk policy (report-only)

- Name: `CA-Risk-User-PwdChange-ReportOnly`
- Users: the same test user. Excluded: the break-glass group.
- Target resources: **all resources**. The portal required this for the password change grant.
- Condition, user risk: **High**.
- Grant: Require password change. When I selected it, the portal enabled "Require authentication strength" automatically and did not enable "Require multifactor authentication." The sign-in log later named the grant `MfaAndChangePassword`, and the policy details page lists only "Require password change." I am recording each as I saw it and have not reconciled them.
- State: **Report-only**.

![User risk policy details](screenshots/06-user-risk-policy.png)

### 4. Trigger a sign-in risk detection

I installed the Tor Browser on the Mac and signed in as the test user at `myapps.microsoft.com`. The sign-in succeeded.

![Sign-in through Tor reaching My Apps](screenshots/06-tor-myapps.png)

## Verification

### Sign-in risk

**Risk detections.** The Risk detections report listed five **Anonymous IP address** detections for the test user, all **At risk** and **High**, between 12:45:42 and 12:45:47, from a German location. The five Request IDs matched sign-in entries from the Tor session. (IP addresses and Request IDs are blurred.)

![Risk detections](screenshots/06-risk-detections.png)

**Report-only result.** On the sign-in entry, the Report-only tab showed `CA-Risk-SignIn-MFA-ReportOnly` as "Report-only: User action required." That means the policy matched and its MFA requirement was not already satisfied, which fits a High sign-in risk against a Medium-and-High threshold. The portal view truncates the text in this screenshot ("User acti…"). I read the full text before recording it. The user risk policy and `CA-Require-APP-Mobile` both showed "Not applied", as expected, since no user risk existed yet.

![Report-only results for the Tor sign-in](screenshots/06-report-only-tor.png)

**Risky users.** The test user appeared in Risky users with state At risk and status Active. I did not capture her risk level (the column was cut off).

![Risky users](screenshots/06-risky-users.png)

### User risk

An anonymous IP detection is a sign-in risk, so I raised user risk by hand. In Risky users I selected the user and clicked **Confirm user(s) compromised**. The portal first only said the process was initiating. Refreshing later showed the state as **Confirmed compromised**, and I did not record when it changed.

I then signed in as the user again from a normal browser. The sign-in succeeded, because nothing was enforced. On the Report-only tab:

| Policy | Result |
|---|---|
| `CA-Risk-User-PwdChange-ReportOnly` | Report-only: **User action required** (grant `MfaAndChangePassword`) |
| `CA-Risk-SignIn-MFA-ReportOnly` | Report-only: Not applied (not on Tor this time) |
| `CA-Require-APP-Mobile` | Report-only: Not applied |

![Report-only results after confirming the user compromised](screenshots/06-report-only-user-risk.png)

I did not record the timestamp of this entry. I made it after the state showed Confirmed compromised, and an earlier sign-in that day (before the refresh) was not the one read.

### Why the compliant-device policy did not apply

The enforced policy `CA-Require-Compliant-Device` was enabled and its user and resource conditions matched, but the **Device platform** condition did not match: the policy excludes macOS ("Platform excluded"), and the Tor Browser on the Mac reports macOS. So the Tor sign-in was never evaluated against the compliant-device requirement. That test says nothing about whether the policy works for a standard user on another platform. I did not test a non-macOS device. The other enforced policy, `CA-Require-MFA-Admins`, also showed Not applied. I did not open its details.

![Compliant-device policy details: platform excluded](screenshots/06-compliant-device-platform.png)

### Cleanup

I dismissed the test user's risk (I did not reset her password; she was not actually compromised), set both new policies to **Off**, and kept the Tor Browser installed.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| The Tor sign-in was not blocked by `CA-Require-Compliant-Device`. | The policy's Device platform condition excludes macOS and the Tor Browser reports macOS. Confirmed in the sign-in's policy details. | Left the policy unchanged. A real test needs a non-macOS device. |
| The risk detections page looked empty at about 12:58. | Not determined. It may have been a different view or a delay. | The detections were listed when I checked at about 12:59, roughly 14 minutes after the Tor sign-in. I did not measure latency further. |
| Clicking the policy name opened a read-only settings page with no grant or condition values. | The blue name opens the policy settings, not the evaluation. | Used the **View policy information** page for the policy summary and the Risk detections page for the proof. |
| The rows on the sign-in Report-only tab would not open a details page. | Portal behavior in this view. | Read the result text on the Report-only tab and checked the detections and risky users reports. |
| "Confirm user(s) compromised" only said it was initiating the process. | The request is applied asynchronously. | Refreshed Risky users until the state read Confirmed compromised. |
| The user could sign in despite High user risk. | Both policies were report-only. | Expected. The evidence is the Report-only result, not a block. |
| The Conditional Access tab showed none of the risk policies. | The portal states that tab lists only Conditional Access policies. | Used the Report-only tab and the risk reports. |

## Not covered

- Enforcing either policy (On), including the user actually completing a forced password change or MFA
- Self-remediation (the user fixing their own risk with SSPR or MFA)
- Detections other than Anonymous IP address. Leaked credentials and similar detections cannot be simulated in a lab.
- The user risk being raised by a real detection. I raised it by hand.
- The Risky sign-ins report, the weekly digest and risk notifications, risky workload identities and risky agents
- Testing the compliant-device policy from a non-macOS device
- The details of why `CA-Require-MFA-Admins` showed Not applied
- Whether the Tor sign-in was challenged for MFA in a real, enforced run
- Pulling risk data through the Microsoft Graph API

## Takeaways

- Sign-in risk and user risk are different signals with different remediations. A Tor sign-in raised sign-in risk. User risk had to be raised by hand in a lab.
- Report-only mode is how you test a risk policy safely. It records what would have happened, and the sign-in still succeeds.
- A Not applied result does not mean the policy is broken. Read the policy details to see which condition did not match. Here, a macOS platform exclusion was the reason.
- The sign-in log's Conditional Access tab shows only Conditional Access policies. Read the Report-only tab and the risk reports for risk evidence.
- Keep the break-glass account excluded from every risk policy, so a risk event cannot lock out the last way in.
