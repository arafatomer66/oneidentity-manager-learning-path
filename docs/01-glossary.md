# Glossary

Terms you'll meet repeatedly. Skim now, come back as needed.

| Term | Meaning |
| ---- | ------- |
| **IGA** | Identity Governance & Administration. The product category IM lives in. |
| **IAM** | Identity & Access Management — IGA + SSO + PAM + directory. |
| **Identity / Person** | A human (or sometimes service) record. Stored in the `Person` table. |
| **Account** | A target-system login owned by an Identity (e.g. an AD user object). |
| **Entitlement** | A permission inside a target — AD group membership, SAP role, etc. |
| **Target system** | An external system IM connects to (AD, Azure AD, SAP, LDAP, custom). |
| **Connector** | The component that talks the target's protocol (LDAP, REST, SCIM, etc.). |
| **Synchronization** | Pulling current state from a target into IM's database. |
| **Provisioning** | Pushing IM's desired state out to a target. |
| **Synchronization Editor** | The desktop tool used to design sync projects. |
| **Manager** | The primary admin desktop client — most config happens here. |
| **Designer** | Power-user client for schema, processes, scripts, security. |
| **Object Browser** | Low-level viewer for any object in the DB. |
| **Web Portal** | Angular front-end where end users request access, approve, attest. |
| **API Server** | RESTful service that the Web Portal (and your custom apps) call. |
| **Job Server / Job Service** | Windows service that executes background jobs (provisioning, sync). |
| **DBQueue** | Internal queue of work items the DB calculates. The heart of IM. |
| **DBQueue Processor** | The component that drains the DBQueue. |
| **Process** | A workflow chain — e.g. "create user in AD" — composed of process steps. |
| **Process Step** | A single unit of work (run a script, call a connector, send mail). |
| **Template** | A formula that auto-derives a column value (e.g. CN from given+sur name). |
| **Format Script** | A script that validates or formats a value before it's saved. |
| **VB.NET Script** | Code stored in the DB that templates, processes, and policies can call. |
| **Role** | A grouping of entitlements. Three flavors: Business, System (Department/Cost Center/Location), Application. |
| **Application Role** | Permission set inside IM itself — who can do what in the tools. |
| **IT Shop** | The "shopping cart" for access requests in the Web Portal. |
| **Approval Workflow / Policy** | Rules for who must approve a shop request. |
| **Attestation** | Periodic re-certification of access ("does Bob still need this?"). |
| **Compliance Rule** | A condition that flags risky access combinations (SoD violations). |
| **Mitigating Control** | Documented justification for a compliance violation. |
| **Schema Extension** | Adding custom columns/tables to IM's DB via the Schema Editor. |
| **UNS / Unified Namespace** | Generic tables (`UNSAccountB`, `UNSGroupB`…) for ad-hoc target systems. |
| **CDR** | Column Dependent Reference — how the Web Portal renders a column dynamically. |
| **QBM / QER** | Two of the core schema modules (QBM = base, QER = entitlements). |
| **Change Label** | Bundles DB changes for promotion between environments. |
| **Transport Package** | The artifact you carry from Dev → Test → Prod. |
| **Staging** | The process of moving transports through environments. |
| **CCC** | Customer-specific custom module (your customizations live here). |

## Acronyms in course module IDs

| ID | Course |
| -- | ------ |
| `IM-FND` | Identity Manager Foundations |
| `IM-IC` | Implementation Certification |
| `IM-WD` | Web Portal Development |
| `IM-BOA` | Identity Manager Overview & Architecture |
| `IM-INS` | Installation |
| `IM-BDS` | Deployment Structure |
| `IM-BCO` | Configuration vs Customizing |
| `IM-BSC` | Basic Synchronization Configuration |
| `IM-CBS` | Connecting Basic Target Systems |
| `IM-SEC` | Framework Security |
| `IM-DBQ` | Database Calculation & Processing |
| `IM-ROL` | Roles |
| `IM-BIT` | IT Shop & Approval |
| `IM-BCA` | Compliance & Attestation |
| `IM-BRP` | Basic Reporting |
| `IM-BTS` | Basic Templates & Scripts |
| `IM-DSE` | Data Schema Extensions |
| `IM-BFP` | Fulfillment Processes |
| `IM-TRP` | Transport & Staging |
| `IM-DPL` | Deployment Planning |
| `IM-WPD` | Web Portal Dev — Basics |
| `IM-APD` | Web Portal Dev — Advanced |
