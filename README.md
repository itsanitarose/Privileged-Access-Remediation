# Privileged Access Remediation
**Outcome:** <BR>

**IAM skills demonstrated:** `Least Privilege for Admins` ⋅ `JIT Access`   `Emergency (break-glass) accounts`  `Hard conversation with a Senior Leader`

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


</td>
</tr>
</table>
<BR><BR>




<BR>

## 1. Decisions for All Eleven Global Admin Accounts

| # | Account | Decision | Target Role & Access Type | Reasoning |
|---|---|---|---|---|
| 01 | `admin.rlopez` | Keep | Global Admin (Eligible / JIT) | The IT Manager may require occasional full administrative access. JIT elevation with MFA and justification removes permanent Global Admin privileges. |
| 02 | `j.huang` | Remove | Standard user; separate admin account with task-specific roles (JIT) | Combining everyday activities with Global Admin access increases exposure to phishing and credential compromise. Separate accounts and time-limited privileges reduce this risk. |
| 03 | `p.adeyemi` | Move to narrower role | Helpdesk Admin (Permanent) | Password resets require limited privileges. Preserves daily helpdesk efficiency while removing full administrative control. Upgrade MFA from SMS to phishing-resistant MFA. |
| 04 | `s.kim` | Move to narrower role | Helpdesk Admin (Permanent) | Restricts privileges to non-admin password resets, removing unnecessary tenant-wide administrative control. Upgrade MFA from SMS to Authenticator app. |
| 05 | `t.brennan` | Remove | Standard User (No admin role) | No recorded administrative activity or current business need. Global Admin privileges unnecessarily increase the impact of account compromise. |
| 06 | `m.okafor-ext` | Remove | Disable and delete account immediately| Project finished, no MFA, external |
| 07 | `svc-backup365` | Move to narrower role | Scoped app-only mailbox permissions (Permanent) | Nightly backups require mailbox access, not control over identity policies or billing. Use a dedicated application identity with only the permissions required for backups. |
| 08 | `breakglass01` | Keep | Global Admin (Permanent) | Emergency access is necessary for business continuity. Replace MFA tied to Lopez's personal phone with a securely stored, organisation controlled FIDO2 security key. |
| 09 | `breakglass02` | Keep | Global Admin (Permanent) | Emergency access is necessary. Rotate the exposed password, remove it from the shared spreadsheet and secure the account with an organisation controlled FIDO2 security key. |
| 10 | `admin.cwong` | Move to narrower role | Global Reader (Permanent) + Security Admin (JIT) | Permanent read-only access supports routine monitoring and investigation, while JIT Security Admin access allows policy changes only when required. |
| 11 | `f.diaz` | Move to narrower role | Billing Admin (Eligible / JIT) | Licence billing is infrequent and does not require Global Admin privileges. JIT elevation provides access only when needed. |

<BR>

## 02. Break-Glass Account Design and Remediation

Two dedicated emergency access accounts will be retained to ensure administrative access can be recovered if normal authentication or access controls fail.

- **Accounts:** Exactly **two** cloud only accounts  `breakglass01` and `breakglass02`.
- **Role:** Global Admin (Permanent).
- **Purpose:** Emergency access only.
- **Authentication:** Organisation-controlled FIDO2 security keys, independent of personal devices.
- **Credential storage:** Separate, secure, fireproof safes accessible only to authorised personnel.
- **Authorised personnel:** R. Lopez (IT Manager) and C. Wong (Security Engineer), documented in the incident response runbook.
- **Monitoring and alerting:** Trigger an immediate alert on any sign-in attempt to either emergency account. Notify the IT Manager, Security Engineer and designated incident response contact.
- **Incident response:** Verify the reason for use, review audit logs and escalate any unauthorised activity.
- **Testing frequency:** At least every 90 days.
  - Test sign-in and FIDO2 authentication for both emergency accounts.
  - Verify that administrative recovery actions can be performed.
  - Confirm alerts reach designated personnel within five minutes.
  - Rotate passwords after emergency use or suspected exposure.
  - Document test results and resolve any identified issues.

<BR>

### Emergency Account Remediation 

| Account | Remediation |
|---|---|
| `breakglass01` | Remove authentication tied to Lopez's personal phone. Register an organisation-controlled FIDO2 security key and verify successful access. |
| `breakglass02` | Rotate the exposed password immediately, revoke existing sessions, remove credentials from the shared spreadsheet, review sign-in and audit logs for misuse, and register an organisation-controlled FIDO2 security key. |

Verify that `breakglass01` is accessible before securing `breakglass02`. Prioritise the exposed credentials and make changes to one account at a time to preserve emergency access.

Exclude both accounts from Conditional Access policies that could prevent emergency sign-in.

<BR>

### Questions Before Changing Access

1. What are the minimum permissions required for `svc-backup365` to perform nightly mailbox backups and restore data without Global Admin privileges?

2. Who owns and manages the backup application, and does the tool support application-based authentication using a certificate or managed identity instead of a username and never-expiring password?

<BR>
   

### Proposed Remediation

Replace `svc-backup365` with a dedicated service principal or managed identity, using certificate based authentication where a managed identity is not supported.

Restrict application permissions to the required mailboxes using [Exchange Online Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac).
Validate backup and restoration functionality before removing Global Admin privileges and decommissioning the original account.

If application based authentication is unsupported, temporarily restrict the existing service account to the minimum required permissions, rotate its password, restrict sign in to the approved backup server and establish a migration deadline.

<BR>

## 04. Order of Work

| Priority | Action | Reasoning |
|---|---|---|
| 1 | Verify working administrative and emergency access. Export current role assignments and relevant audit logs. | Prevent administrative lockout and preserve evidence. |
| 2 | Immediately offboard `m.okafor-ext`. Secure `breakglass02` and then `breakglass01`, validating authentication and alerting for each account before proceeding. | Address the highest-risk exposures while preserving emergency recovery. |
| 3 | Contact the backup service owner and vendor. Confirm permission and authentication requirements. Monitor existing account activity until migration. | Address service account risk without interrupting nightly backups. |
| 4 | Inform the CEO and remove his Global Admin role. Reassign Helpdesk and Finance accounts and strengthen MFA. | Remove unjustified privileges with minimal operational disruption. |
| 5 | Create Huang's dedicated admin account, reassign Wong's privileges and configure JIT access. Remove Lopez's permanent Global Admin assignment last, once replacement access and emergency recovery have been verified. | Reduce standing privileges without losing administrative access. |
| 6 | Migrate the backup service and validate backup and restoration. If testing fails, retain temporarily restricted access under an approved, time-limited exception. | Maintain business continuity without accepting excessive privileges indefinitely. |
| 7 | Re-export role assignments, verify JIT activation and emergency alerts, document outstanding risks and prepare the insurer's response. | Confirm the effectiveness of remediation before reporting the outcome. |
