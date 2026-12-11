# 07 - Access Reviews

Periodic recertification of who has access to what, using Microsoft Entra ID Governance access reviews. This lab reviews group membership (with a guest). A role assignment review was configured for the PIM test role but did not start (see the role review section).

## Concepts

**Why access reviews exist.** Access accumulates. People change teams, projects end, contractors and guests stay in groups long after the work is done. Access reviews make a named person periodically confirm that each user still needs each access, and they leave an audit record. That record is the evidence auditors ask for under SOX, SOC 2, and ISO 27001 ("recertification" or "attestation").

**What can be reviewed**

| Target | Notes |
|---|---|
| Group membership (including Teams) | Created from Identity governance > Access reviews |
| Application access | Same wizard, "Applications" |
| Entra role assignments | Created from Privileged Identity Management, not the main wizard |
| Guest users | A scope option on group and app reviews |
| Access packages | Entitlement management, not covered here |

**Reviewer types.** Group owners, the user's manager, selected users or groups, or the users themselves (self-review). Self-review is the weakest option because the person being reviewed makes the decision.

**Settings that matter**

- **Scope:** all users, or guest users only. This cannot be changed after the review is created.
- **Recurrence and duration:** one-time or recurring (quarterly is common), and how many days reviewers have to respond.
- **Auto apply results:** whether denied users are removed automatically when the review ends.
- **If reviewers don't respond:** no change, remove access, approve access, or take recommendations.
- **Decision helpers:** a "no sign-in within 30 days" recommendation based on user activity.
- **Justification required:** forces a reason on each decision, which becomes part of the audit trail.
- **Multi-stage review:** sequential stages with different reviewers (for example manager first, then security). Not built in this lab.

**Licensing.** Access reviews require Entra ID P2 or Entra ID Governance. P2 is included in the Microsoft 365 E5 trial used here. Reviewers also need a license. Microsoft's portal also shows a notice that since January 15, 2026 guest governance features require a linked Azure subscription, billed per unique guest per month. I did not link a subscription (see Troubleshooting).

## Configuration

### 1. Create a group to review

Entra admin center > Groups > New group.

- Name: `SG-Lab-Finance-Data`, type Security, membership type Assigned.
- Owner: the admin account.
- Members: three internal test users and one guest account (an external email invited as a guest).

![Group members before the review](screenshots/07-group-members.png)

### 2. Create the group access review

Identity governance > Access reviews > New access review > Resource review > Teams + Groups.

- Scope: the group, **All users**.
- Reviewer: selected user (the admin account, not the guest).
- One time, 3-day duration, starting today. Multi-stage off.
- Settings:
  - Auto apply results: **on**
  - If reviewers don't respond: **Remove access**
  - Justification required: on
  - "No sign-in within 30 days" decision helper: on
- Name: `Review - Finance Data Group`.

![Review settings](screenshots/07-review-settings.png)

The portal shows a warning when "Remove access" is combined with auto apply: if reviewers never respond, all access to the resource can be revoked. That tradeoff is the point of this lab.

### 3. Review as the reviewer

Sign in as the reviewer at myaccess.microsoft.com > Access reviews. The review took a few minutes to leave "Initializing" and become available.

The decision helper recommended Deny for two internal users tagged "Inactive user" and Approve for the other two (including the guest).

Decisions entered, each with a justification:

| User | Recommended | Decision |
|---|---|---|
| Chloe | Deny (inactive) | Deny |
| Guest account | Approve | Approve |
| Elena | Deny (inactive) | **Approve (override)** |
| Ava | Approve | **No decision** |

![Reviewer view with decisions](screenshots/07-reviewer-view.png)

### 4. Stop the review and apply results

In the admin center, open the review and click **Stop**. Ending the review early triggers the "if reviewers don't respond" action without waiting out the 3 days. Results applied automatically because auto apply was on.

## Verification

**Review results**

| User | Recommended | Outcome | Decided by |
|---|---|---|---|
| Elena | Deny | Approved | Reviewer (override) |
| Guest account | Approve | Approved | Reviewer |
| Chloe | Deny | Denied | Reviewer |
| Ava | Approve | **Denied** | System (no response) |

Ava is the useful row. The recommendation was Approve, but with no decision from the reviewer the "Remove access" setting denied her anyway.

![Review results](screenshots/07-review-results.png)

**Group membership after the review.** The group went from four members to two: Elena and the guest remained, Chloe and Ava were removed.

![Group after the review](screenshots/07-group-after.png)

## Role assignment review (configured, did not run)

Role reviews are created from Privileged Identity Management > Microsoft Entra roles > Access reviews > New, not from the main Access reviews wizard (the main wizard only offered Teams + Groups and Applications in this tenant).

I configured a review for the Helpdesk Administrator role from the PIM lab:

- Role: Helpdesk Administrator only. Global Administrator was deliberately excluded because the admin and break-glass accounts hold it.
- Scope: all users and groups, inactive users only set to False.
- Reviewer: the admin account. One time.
- Settings: auto apply **off**, if reviewers don't respond **No change**, justification required. This was deliberate so a test review could not remove the PIM assignments from the earlier lab.

**Result: the review stayed on "Not started" for about an hour and never became active**, so no reviewer decisions were made and there are no results to show. I did not find the cause. I did not confirm whether the start or end date was the problem. I stopped there rather than keep recreating it, because the group review above already demonstrates the full workflow. Role reviews remain untested in this lab.

## Troubleshooting

**Only the guest appeared for the reviewer.** The review had been created with scope set to **Guest users only**. The Essentials page of the review shows the scope. Scope cannot be edited after creation, so the review had to be deleted and recreated with **All users**.

**Azure subscription banner for guests.** The portal banner says guest governance features require a linked Azure subscription as of January 15, 2026. In this tenant the guest still appeared in the review and decisions on the guest were recorded, so the review was not blocked. I did not link a subscription because that sets up billing. I have not verified how this behaves after longer use or in production tenants.

**Role reviews missing from the wizard.** The "Select what to review" dropdown listed only Teams + Groups and Applications. Entra role reviews are created from PIM.

**Role review stayed on "Not started."** The status is normally a queued state, but it did not change after about an hour. Cause not determined (see the role review section).

**Remove access combined with auto apply is risky.** The portal warns about it. If reviewers do not respond to a review with both settings on, access can be revoked for everyone left undecided, including users the system recommended approving. For production, this combination suits low-risk resources with reliable reviewers. For privileged roles, no change on no response is safer.

## Not covered

- Running a role assignment review to completion
- Multi-stage reviews
- Recurring reviews (only one-time was run)
- Application access reviews
- Access package reviews (entitlement management)
- Guest-only recurring reviews, and the billing side of guest governance
- Self-review and manager review

## Takeaways

- An access review answers "does this person still need this access?" with a named decision-maker and a recorded reason.
- Recommendations help, but the reviewer can override them. Both the override and the justification are recorded.
- The **no-response action** is the most important setting. It decides what happens when nobody acts.
- Scope cannot be changed after creation. Check it before you create the review.
- Privileged role reviews live in PIM, and they should default to a cautious no-response action. (I configured one but it never started in this tenant, so I have not run one end to end.)
