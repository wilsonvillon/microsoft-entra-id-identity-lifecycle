![Wilson Villon IAM Portfolio](assets/portfolio-header.png)

# Microsoft Entra ID | Employee Identity Lifecycle Management

**Independent hands-on IAM lab · October–December 2026**  
**Technology:** Microsoft Entra ID Free, Microsoft Entra admin center, directory audit logs  
**Environment:** Personally controlled cloud lab; fictional organization and employee  
**Status:** Completed

## Project summary

I created a Microsoft Entra ID test environment and carried out a common identity lifecycle workflow: provision an employee account, establish group membership, verify and audit the change, then remove the membership and update the employee's profile when their job responsibilities changed.

The work was performed in the **actual Microsoft Entra admin center**. Harbor Point Services, Daniel Rivera, and the associated business tickets are simulated for training purposes.

## Business scenario

A fictional company, **Harbor Point Services**, onboards **Daniel Rivera** as a Financial Analyst. His approved request calls for an internal account and membership in a Finance security group, without administrator privileges. Later, Daniel transfers to Customer Success; he no longer needs the Finance group membership, but his identity must remain enabled.

## Technical implementation and evidence

| Step | Hands-on task | Verification / evidence |
|---|---|---|
| 1 | Created Daniel as a **Member** user; populated company, department, and job title. No administrative roles were selected during provisioning. | [User in directory](evidence/01-user-provisioned.png) |
| 2 | Created `Finance-Reports-Readers` as a **Security** group with **Assigned** membership and one selected owner. | [Configuration](evidence/02-group-configuration.png) · [Created group](evidence/03-group-created.png) |
| 3 | Added Daniel as a direct group member. | [Group → Members](evidence/04-membership-added.png) · [User → Groups](evidence/05-user-membership-verified.png) |
| 4 | Investigated the directory audit event for the addition, including the initiating identity, target objects, and group property. | [Add member to group — Success](evidence/06-add-audit-success.png) |
| 5 | Removed Daniel's membership after a **simulated approved transfer**; verified the group had zero direct members and the user remained enabled with zero group memberships. | [Group after removal](evidence/07-membership-removed.png) · [Account retained](evidence/08-account-retained.png) |
| 6 | Located the successful directory audit event for removal. | [Remove member from group — Success](evidence/09-remove-audit-success.png) |
| 7 | Updated Daniel's department to **Customer Success** and job title to **Customer Success Specialist**. Reopened the saved profile to verify both values. | [Saved profile](evidence/10-transfer-profile.png) |

### Selected evidence

**Group membership added**

![Daniel listed as a direct group member](evidence/04-membership-added.png)

**Group membership removed**

![No direct group members remaining](evidence/07-membership-removed.png)

**Employee transfer completed**

![Saved job title, department and account-enabled fields](evidence/10-transfer-profile.png)

## Security and verification practices

- Followed the **principle of least privilege**: no administrator role was assigned to the employee, and the obsolete Finance membership was removed without disabling the account.
- Verified membership **from both the group and user perspectives**.
- Checked **successful add and remove events** in Microsoft Entra audit logs.
- Kept **business approval** separate from **technical success**: the simulated scenario supplied approval; the directory audit records do not establish that approval independently.
- Prepared the shared images as cropped, **pixel-redacted copies** to avoid exposing personal email addresses, tenant/object identifiers, or other sensitive account data.

## Outcome and scope

**Verified:** An internal identity was provisioned; a Security group was created; membership was added, audited, removed and audited; the employee account remained enabled; and the saved profile reflected the departmental transfer.

**Not claimed:** The group was **not** connected to a working Finance Reports application. This exercise demonstrates **directory group membership administration**, not end-to-end application authorization or verified access to any real financial report.

**Evidence gap:** The saved profile shows the new department and job title, but the corresponding `Update user` audit event was not captured. No claim of audit verification is made for that last attribute edit.

## Skills demonstrated

Microsoft Entra ID · Identity provisioning · Security groups · Group membership administration · Joiner/mover workflow · Access removal · Directory audit investigation · Least privilege · Evidence-based troubleshooting

---

*Independent training project, not an employment engagement, production deployment, or Microsoft certification. All example employees, departments, approval tickets, and company names are fictional.*
