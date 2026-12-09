# Privileged Access Remediation
**Outcome:** Proposed reduction from 11 Global Admin accounts to 3: two **permanent emergency accounts** and one **JIT-eligible administrator.**<BR><BR>
**IAM skills demonstrated:** `Least Privilege for Admins` ⋅ `JIT Access`   `Emergency (break-glass) accounts`  `Senior Leader hard conversation`

<br>

## 🎫 The Ticket



> Our cyber insurer’s renewal form asks: “How many accounts hold the highest administrator role in your identity system, and how is that access protected?” I counted eleven, and I don’t want to write that down. Tell me who should keep it, what everyone else gets instead, and how we handle emergencies. The form is due on 18 December.

<BR>

**Supporting information:** [Global Admin Account List](Documents/01.Global-Admin-Account-List.md)

<BR>

<table>
<tr>
<td>

**🛡️ Decision**

Reserve permanent Global Administrator access for emergency recovery only. Assign narrower roles based on operational needs, separate administrative identities from everyday accounts and migrate the backup service to a least-privilege workload identity.

**JIT:** Eligible roles are activated only for the duration of the task, with MFA and a documented reason. Global Admin elevation requires approval from a separate authorised administrator.

</td>
</tr>
</table>
<BR><BR>




<BR>

## 01. Privileged Access Review

| # | Account | Decision | Target Role & Access Type | Reasoning |
|---|---|---|---|---|
| 01 | `admin.rlopez` | Keep | Global Admin (Eligible / JIT) | The IT Manager may require occasional full administrative access. JIT elevation with MFA and justification removes permanent Global Admin privileges. |
| 02 | `j.huang` | Remove | Standard user; separate admin account with task-specific roles (JIT) | Combining everyday activities with Global Admin access increases exposure to phishing and credential compromise. Separate accounts and time-limited privileges reduce this risk. |
| 03 | `p.adeyemi` | Move to narrower role | Helpdesk Admin (Permanent) | Password resets require limited privileges. Preserves daily helpdesk efficiency while removing full administrative control. Upgrade MFA from SMS to phishing-resistant MFA. |
| 04 | `s.kim` | Move to narrower role | Helpdesk Admin (Permanent) | Restricts privileges to non-admin password resets, removing unnecessary tenant-wide administrative control. Upgrade MFA from SMS to phishing-resistant MFA. |
| 05 | `t.brennan` | Remove | Standard User (No admin role) | No recorded administrative activity or current business need. Global Admin privileges unnecessarily increase the impact of account compromise. |
| 06 | `m.okafor-ext` | Remove |Disable immediately; delete after investigation and evidence preservation| Project finished, no MFA, external |
| 07 | `svc-backup365` | Move to narrower role | Scoped app-only mailbox permissions (Permanent) | Nightly backups require mailbox access, not control over identity policies or billing. Use a dedicated application identity with only the permissions required for backups. |
| 08 | `breakglass01` | Keep | Global Admin (Permanent) | Emergency access is necessary for business continuity. Replace MFA tied to Lopez's personal phone with a securely stored, organisation controlled FIDO2 security key. |
| 09 | `breakglass02` | Keep | Global Admin (Permanent) | Emergency access is necessary. Rotate the exposed password, remove it from the shared spreadsheet and secure the account with an organisation controlled FIDO2 security key. |
| 10 | `admin.cwong` | Move to narrower role | Global Reader (Permanent) + Security Admin (JIT) | Permanent read-only access supports routine monitoring and investigation, while JIT Security Admin access allows policy changes only when required. |
| 11 | `f.diaz` | Move to narrower role | Billing Admin (Eligible / JIT) | Licence billing is infrequent and does not require Global Admin privileges. JIT elevation provides access only when needed. |

<BR>

## 02. Break-Glass Account Design

- **Accounts:** Two cloud-only accounts, `breakglass01` and `breakglass02`.
- **Role:** Global Administrator (permanent).
- **Purpose:** Emergency access only.
- **Authentication:** Organisation-controlled FIDO2 security keys, independent of personal devices.
- **Credential storage:** Each account has its own security key and long, randomly generated password, stored in secure, fireproof safes at separate physical locations. No credentials stored in shared digital files.
- **Authorised personnel:** R. Lopez (IT Manager) and C. Wong (Security Engineer), with a designated deputy documented in the incident response runbook.
- **Authorisation:** A documented reason and agreement from a second authorised person where available. Emergency recovery must not be delayed if approval cannot be obtained.
- **Conditional Access:** Exclude both accounts from policies that could block or restrict emergency sign-in.
- **Monitoring and alerting:** Alert on every successful or failed sign-in attempt. Notify the IT Manager, Security Engineer and incident response contact via email and SMS.
- **Incident response:** Verify the reason for use, review audit logs, escalate unauthorised activity, inform the CEO and rotate passwords after emergency use or suspected exposure.

### Testing

At least every 90 days:

- Test sign-in and FIDO2 authentication for both accounts, one at a time.
- Verify that administrative recovery actions can be performed.
- Confirm alerts reach designated personnel within five minutes.
- Review authorised personnel and credential accessibility.
- Document results and obtain sign-off from the Security Engineer.

Reference: [Microsoft Entra emergency access account guidance](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)

<BR>

### Emergency Account Remediation 

| Account | Remediation |
|---|---|
| `breakglass01` | Remove authentication tied to Lopez's personal phone. Register an organisation-controlled FIDO2 security key and verify successful access. |
| `breakglass02` | Rotate the exposed password immediately, revoke existing sessions, remove credentials from the shared spreadsheet, review sign-in and audit logs for misuse, and register an organisation-controlled FIDO2 security key. |

Verify that `breakglass01` is accessible before securing `breakglass02`. Prioritise the exposed credentials and make changes to one account at a time to preserve emergency access.

Exclude both accounts from Conditional Access policies that could prevent emergency sign-in.

<BR>

## 03. Backup service account (#7)

**Questions Before Changing Access**

1. What are the minimum permissions required for `svc-backup365` to perform nightly mailbox backups and restore data without Global Admin privileges?

2. Who owns and manages the backup application, and does the tool support application-based authentication using a certificate or managed identity instead of a username and never-expiring password?

<BR>
   

**Proposed Remediation**

Replace `svc-backup365` with a dedicated service principal or managed identity, using certificate based authentication where a managed identity is not supported.

Restrict application permissions to the required mailboxes using [Exchange Online Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac).
Validate backup and restoration functionality before removing Global Admin privileges and decommissioning the original account.

If application based authentication is unsupported, temporarily restrict the existing service account to the minimum required permissions, rotate its password, restrict sign in to the approved backup server and establish a migration deadline.

<BR>

## 04. Order of Work and CEO Message

**Target remediation window:** 30 November to 4 December 2026. The week of 7–11 December is contingency only.

| Priority | Action | Reasoning |
|---|---|---|
| 1 | Immediately offboard `m.okafor-ext`: disable the account, revoke sessions, remove Global Admin privileges, preserve audit logs and review activity since 14 August. | Critical external access with no MFA and no remaining business justification. |
| 2 | Export current role assignments and verify working administrative and emergency access. Secure `breakglass02` followed by `breakglass01`. Rotate the exposed password before removing it from `Passwords.xlsx`, register FIDO2 keys, store them securely and separately, and test sign-in and alerting. | Address exposed credentials and establish reliable emergency access before further administrative role changes. |
| 3 | Initiate the workload identity assessment for `svc-backup365` with the application owner and vendor (Section 03). Monitor its sign-in activity pending migration. Brief the CEO on the same day. | Start resolving third-party dependencies early and manage stakeholder expectations. |
| 4 | Create and test Huang's dedicated JIT admin account, then remove administrative privileges from `j.huang`. | Separate everyday activities from privileged administration while maintaining operational access. |
| 5 | Remove the CEO's Global Admin role. Reassign Helpdesk accounts to Helpdesk Admin (Permanent) and Finance to Billing Admin (JIT). Replace SMS with stronger MFA. | Remove unjustified privileges with minimal business disruption. |
| 6 | Assign Wong Security Admin (JIT) and Global Reader (Permanent). Validate replacement access and remove his Global Admin assignment. Configure Lopez's Global Admin eligibility and approval workflow, remove his permanent assignment and verify successful JIT activation. | Reduce standing privileges while preserving administrative and emergency access. |
| 7 | Migrate `svc-backup365` to a least-privilege application identity. Validate backup and restoration functionality, remove its Global Admin assignment and retire the original account. | Reduce non-human identity risk while maintaining business continuity. |
| 8 | Verify final role assignments, JIT activation and emergency alerts. Document outstanding risks and prepare the insurer's response. | Confirm remediation effectiveness before the 18 December deadline. |

**Contingency:** If vendor dependencies or restoration testing delay the backup migration, move the cutover to 7–11 December. Maintain interim controls, including sign-in alerts, approved source IP restrictions where supported and secure credential storage. Document the exception, its owner, remaining risk and completion deadline.

**Accepted risk:** Lopez is the only administrator eligible to activate Global Admin for routine operations. Two independently protected emergency accounts provide recovery access if JIT activation is unavailable.

### Communication to the CEO

Hi T. Brennan,

As part of our cyber insurance renewal on 18 December, we're removing unnecessary Global Administrator access, including yours, which was granted in 2024 for a single purchase approval.

Your position as CEO makes you a potential phishing target, and this level of privilege could allow an attacker to take control of our identity environment and gain access to sensitive data.

Your ability to approve purchases will remain unaffected, but please confirm by Wednesday whether any other business activities rely on this access so IT can manage the transition without disruption.

<BR>

## 05. Cyber Insurance Renewal

**After Work Is Complete**

Northwind Health has two permanent Global Administrator assignments, reserved exclusively for cloud-only emergency access accounts, and one eligible assignment held by the IT Manager.

Emergency accounts are protected by organisation-controlled FIDO2 security keys, credentials secured at separate physical locations, alerts on successful and failed sign-ins and testing every 90 days; the IT Manager's access requires MFA, documented justification, independent approval and activation limited to the duration of the task.

<BR>

## 06. Privileged Account Risk

Both Huang and Lopez hold the same level of privilege, but their exposure to attack differs.

Huang uses his everyday account for email, browsing and messaging, increasing his exposure to phishing, malicious attachments and session theft. If compromised, an attacker could gain Global Administrator access even when Huang is not performing administrative work.

Lopez's dedicated administrator account reduces that exposure, although the impact of compromise remains equally serious.

Separating administrative identities reduces the likelihood of compromise, while narrower roles and JIT activation limit the privileges available to an attacker.
