# 03: Privileged Identity Management (PIM)

Building a Privileged Identity Management policy for a directory role and testing it end to end: make a test user eligible for the role, activate it with MFA and a justification, then repeat with an approver in the loop. The audit log is used at the end to trace the whole sequence.

## Concepts

| Term | Meaning |
|---|---|
| **Active assignment** | The user holds the role now, all the time. Standing access |
| **Eligible assignment** | The user *can* get the role but must activate it first. Just-in-time access |
| **Activation** | A time-limited request for the role that has to satisfy the role's policy (MFA, justification, optionally approval) |
| **Role settings** | The policy for one role: maximum activation duration, MFA, justification, ticket information, approval, notifications |
| **Time-bound** | An assignment (eligible or active) with an end date |

- **Why it matters:** an account that only holds admin rights while they're activated, for a short window, after checks, is a much smaller target. Stolen credentials don't give admin access on their own.
- **Scope of PIM:** Microsoft Entra roles (this topic), Azure resource roles, and PIM for Groups.
- **Licensing:** PIM needs **Microsoft Entra ID P2** (included in Microsoft 365 E5). Users with eligible assignments, approvers and access reviewers need the license too.
- **Role settings apply to the whole role.** Editing the policy for a role affects everyone who uses that role.

## Configuration

**Role used: Helpdesk Administrator.** I did not use Global Administrator. Global Administrator makes a user a local admin on every Entra-joined device (see the Endpoint Privilege Management topic in the Intune lab) and is too powerful for a test. The administrator and break-glass accounts stay as **permanent** Global Administrators, so a PIM, MFA, approval or Conditional Access problem can't lock everyone out.

### 1. Open the role

**Entra admin center > Identity governance > Privileged Identity Management > Manage > Microsoft Entra roles > Roles > Helpdesk Administrator.**

### 2. Set the role policy (Settings > Edit)

| Area | Setting |
|---|---|
| Activation | Maximum duration **1 hour** |
| Activation | Require **Microsoft Entra multifactor authentication** |
| Activation | Require **justification** |
| Activation | Approval **off** (turned on later in step 6) |
| Assignment | Allow permanent eligible assignment: **off**, with eligibility expiring after 3 months |
| Assignment | Allow permanent active assignment: **off** |

### 3. Assign the test user as eligible

**Assignments > Add assignments**: role Helpdesk Administrator, the test user, assignment type **Eligible**, with an end date (time-bound).

### 4. Baseline before activation

Signed in as the test user in a private window: **Entra admin center > Users**, opened a user and clicked **Reset password**. The button is clickable, but the panel reports that the password can't be reset because of an incorrect level of administrative privilege.

### 5. Activate

As the test user: **Privileged Identity Management > My roles > Eligible assignments > Activate**, entered a justification, completed the MFA prompt. The role became active within seconds (no approval was required yet).

Then opened a **user with no assigned roles** and clicked **Reset password**. The panel now offered the reset (a temporary password, with a confirmation button). I did not click it.

### 6. Require approval

As the administrator: **Role settings > Edit**, turned on **Require approval to activate**, selected the administrator as approver, and saved. As the test user, activated again, and the request waited for approval. As the administrator: **PIM > Approve requests**, selected the request, approved it with a justification. The role became active seconds later.

### 7. Review the audit trail

**Entra admin center > Identity governance > Privileged Identity Management > Manage > Microsoft Entra roles > Activity > Resource audit.** (The **My audit** and **My audit history** views are narrower; see Troubleshooting.)

## Verification

| Check | Result |
|---|---|
| Reset password before activation | Blocked: incorrect level of administrative privilege |
| Reset password after activation (user with no roles) | Reset offered |
| Activation without approval | Completed about 8 seconds after the request |
| Activation with approval | Request created, approved by the administrator, role active seconds later |
| Activation window | 1 hour, matching the maximum duration |

### Audit timeline (Resource audit)

| Step | Event |
|---|---|
| 1 | Test user added as eligible (permanent) |
| 2 | Role settings updated (the policy) |
| 3 | Permanent eligible assignment removed, then added again as time-bound |
| 4 | Activation requested and completed (no approval) |
| 5 | Role settings updated (approval turned on) |
| 6 | Two failed role removal requests (deactivation attempts) |
| 7 | Deactivation requested and completed |
| 8 | Activation requested, approval requested |
| 9 | Request approved by the administrator |
| 10 | Activation completed |

The log records changes to the role **settings**, not only to the assignments, so it shows who changed the policy and when.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Reset password was visible but didn't work before activation | The button isn't hidden when the user lacks the permission; the action is blocked | Treat the failed attempt as the baseline result |
| Reset still blocked after activating | The target user held an admin role, and Helpdesk Administrator can't reset passwords for users with admin roles | Test on a user with no assigned roles |
| Deactivation failed twice right after activating | Not stated in the log. The failures were about 4 and 5 minutes after activation and the attempt after 5 minutes worked, which is consistent with PIM not allowing deactivation in the first five minutes | Wait about five minutes, then deactivate |
| Activation missing from **My audit history** | That view is narrower | Use **Resource audit** for the complete record |
| Couldn't find Resource audit | It sits under the Entra roles area, not on the PIM Quick start page | Manage > Microsoft Entra roles > Activity > Resource audit |
| Permanent eligible assignment still existed after changing the policy | The assignment had been created before the policy change | Removed it and added a time-bound one (steps 2 and 3 in the audit timeline) |

## Not covered

- **Access reviews** on role assignments (covered in the identity governance topic).
- PIM for Groups and Azure resource roles.
- Making the administrator account eligible instead of permanent. I kept it permanent on purpose.
- Notification emails for activations and approvals.

## Takeaways

- **Eligible beats active:** no standing access, and every use is checked and logged.
- A visible button doesn't mean the permission exists; test with an action, not the menu.
- Role settings apply to the whole role, so test on a low-privilege role.
- Keep break-glass accounts permanent and outside the activation flow.
- Use **Resource audit** for the full record, and note the path in the runbook.
- Test the policy as a user would experience it: the prompts, the wait for approval, and the time limit.
