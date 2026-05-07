# 3.2 — Connecting Target Systems (`IM-CBS`)

> Course module **IM-CBS**.
> Topics: Connection and Reconciliation • Provisioning Processes.
> Labs: Connecting Basic Target Systems • New Hire Provisioning in Active Directory.

## What's a "target system" in IM?

Anything you connect to. IM ships with **out-of-box connectors** for the heavy hitters and a generic mechanism for the rest.

| Target | Connector | Module |
| ------ | --------- | ------ |
| Active Directory | Native + LDAPS | ADS |
| Azure AD / Entra ID | Microsoft Graph | AAD |
| Exchange | Remote PowerShell | EX0 |
| LDAP (OpenLDAP, eDirectory…) | LDAP | LDP |
| SAP R/3 | SAP .NET Connector | SAP, SAP HCM |
| Notes / Domino | Notes API | NDO |
| Lotus / Sharepoint | Custom + REST | SPS |
| Generic via SCIM | SCIM | CSM |
| Generic via REST/CSV | UNS (Unified Namespace) | QER (UNS tables) |

## The "Connect" wizard (Sync Editor)

```mermaid
flowchart LR
    A[Sync Editor] --> B[New Project Wizard]
    B --> C[Pick connector<br/>e.g. Active Directory]
    C --> D[Enter connection params<br/>host, base DN, creds]
    D --> E[Wizard auto-detects schema]
    E --> F[Wizard generates sync project<br/>with default mappings]
    F --> G[You review & customize]
    G --> H[Save & test]
```

For AD specifically the wizard knows the standard mappings already (sAMAccountName ↔ ADSAccount.SAMAccountName, memberOf ↔ ADSAccountInADSGroup, etc).

## Reconciliation

After initial sync you have a parallel world: target objects on one side, IM accounts on the other. **Reconciliation** matches them up.

- AD user `bob.smith` already exists.
- Person `Bob Smith` synced from HR.
- Reconciliation sees `bob.smith.objectGUID` and matches it against the Person's user code (or some other rule).

After this, the AD account is "owned" by Bob's Identity in IM. Now when Bob leaves HR, IM knows to disable `bob.smith` in AD.

## Provisioning processes

Out-of-box, IM ships processes for every target it connects to. They live in **Designer → Process Editor**.

```mermaid
flowchart LR
    Trigger[Trigger<br/>'ADSAccount.NeedsProvisioning = 1'] --> P[Process: ADS_Provision_User]
    P --> Step1[Step 1: Connect to AD]
    Step1 --> Step2[Step 2: Create user]
    Step2 --> Step3[Step 3: Add to default groups]
    Step3 --> Step4[Step 4: Set password / email]
    Step4 --> Done[Mark Provisioned]
```

You don't usually write these from scratch. But for a **custom target** (no connector) you might compose one yourself in Process Editor — covered later in `IM-BFP`.

## Worked example — New Hire Provisioning in AD

> **Lab (`IM-CBS`)**: New Hire Provisioning in Active Directory.

End-to-end flow:

1. **HR sync** imports a new `Person` row.
2. IM's templates derive `centralaccount`, `firstname`, `lastname`, etc.
3. The `Person` matches an **Account Definition** that says "users in dept X get AD accounts."
4. IM creates a new `ADSAccount` in the DB, marked for provisioning.
5. The DBQueue Processor sees this and queues a Job.
6. The AD Job Server runs `ADS_Provision_User`, creates the AD user.
7. Default groups (from the Account Definition) get added.
8. A welcome email goes out (configurable).

If you watch this happen in the Job Queue Info window in Designer, every step is visible.

## Generic targets — Unified Namespace (UNS)

If you don't have a connector for some random app, IM gives you the **Unified Namespace** schema:

| UNS table | Holds |
| --------- | ----- |
| `UNSRoot[B]` | The "system" itself |
| `UNSContainer[B]` | OU-equivalents |
| `UNSAccount[B]` | Accounts |
| `UNSGroup[B]` | Entitlement groups |
| `UNSAccountInUNSGroup[B]` | Memberships |

You sync into these via CSV / REST / custom connector and treat them like any other target — assign roles, attest, etc.

## Tips

- For AD: install the **AD Service Pack** matching your AD functional level.
- Sync project credentials: use a dedicated **service account**, not a personal admin.
- For high-volume targets (50k+ users), tune **read-batch-size** and **write-batch-size** in Sync Editor's connection settings.
- Always **simulate** before pushing changes back.

## Next

→ [3.3 — Framework Security](03-framework-security.md)
