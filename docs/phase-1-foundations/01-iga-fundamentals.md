# 1.1 — IGA Fundamentals

## Why does IGA exist?

Pretend you run a 5,000-person company. On any given Monday:

- 30 people start.
- 25 people leave.
- 200 people change roles, departments, or managers.

Each of those changes implies dozens of access decisions across **AD groups, SAP roles, mailbox permissions, file-share ACLs, SaaS apps, custom internal tools.** No human can do it manually, no spreadsheet survives the audit, and "just give them everything" gets you a regulatory fine.

**Identity Governance and Administration (IGA)** is software that:

1. **Centralizes** identity data from every system.
2. **Automates** provisioning ("when Bob joins Marketing, give him these 14 things").
3. **Governs** access ("nobody gets a finance role unless their VP approves").
4. **Reviews** access on a schedule ("every 90 days, managers re-certify their team").
5. **Audits** every decision ("show me everyone with access to the SOX system on March 1").

## IGA vs IAM vs SSO vs PAM

These four acronyms get conflated constantly. They're complementary, not substitutes.

```mermaid
flowchart LR
    IAM[IAM<br/>umbrella]
    IAM --> IGA[IGA<br/>governance &<br/>lifecycle]
    IAM --> SSO[SSO / Federation<br/>'log me in once']
    IAM --> PAM[PAM<br/>'protect admin accounts']
    IAM --> DIR[Directory<br/>'where identities live']
```

| Acronym | One-line | Example tool |
| ------- | -------- | ------------ |
| **IAM** | Umbrella term for all of it. | (the whole portfolio) |
| **IGA** | Who has what, who approved it, when was it reviewed. | One Identity Manager, SailPoint, Saviynt |
| **SSO** | Log in once, get into many apps. | Okta, Azure AD, ADFS, Auth0 |
| **PAM** | Vault & monitor admin / privileged credentials. | One Identity Safeguard, CyberArk, BeyondTrust |
| **Directory** | The system that stores user records. | Active Directory, Entra ID, LDAP |

One Identity Manager is squarely **IGA**. The same vendor sells **Safeguard** (PAM) and **OneLogin** (SSO) — together they form the One Identity portfolio.

## Vocabulary you must internalize

- **Identity** — a person (or service) that needs access.
- **Account** — a login that an identity owns in a target system.
- **Entitlement** — a permission held by an account (e.g. group membership).
- **Role** — a bundle of entitlements assigned to identities by some rule.

```mermaid
flowchart LR
    P[Identity<br/>'Bob Smith'] -->|owns| A1[Account<br/>bob@corp.local]
    P -->|owns| A2[Account<br/>bsmith@sap]
    A1 -->|member of| E1[Entitlement<br/>AD group<br/>Finance-RW]
    A1 -->|member of| E2[Entitlement<br/>AD group<br/>VPN-Users]
    A2 -->|has| E3[Entitlement<br/>SAP role<br/>FI_VIEWER]

    R[Role<br/>'Finance Analyst'] -.assigns.-> E1
    R -.assigns.-> E3
    P -.holds.-> R
```

When somebody says "Bob has access to Finance," they really mean: Bob's identity holds the *Finance Analyst role*, which assigns the *Finance-RW AD group entitlement* and the *FI_VIEWER SAP role entitlement*.

## The four governance questions IM answers

| Question | Where IM answers it |
| -------- | ------------------- |
| Who has access to what? | Manager client, Web Portal reports |
| Should they? | Compliance rules, attestation campaigns |
| Who approved it? | IT Shop request history, audit log |
| When was it last reviewed? | Attestation history |

Every feature you'll learn — sync, IT Shop, attestation, compliance, reporting — is in service of one of these.

## Reading

- One Identity, "Identity Governance: A Foundational Discipline" — vendor whitepaper.
- Gartner Magic Quadrant for Identity Governance & Administration (any recent year).
- NIST SP 800-63 for identity assurance fundamentals.

## Next

→ [1.2 — Product Overview](02-product-overview.md)
