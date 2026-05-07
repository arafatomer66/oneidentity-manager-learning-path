# Getting Started

Welcome. Read this once before you dive into Phase 1.

## What is One Identity Manager?

One Identity Manager (often shortened to **IM** or **OneIM**) is an **Identity Governance and Administration (IGA)** product — a category of software that answers four questions for an enterprise:

1. **Who** has access to **what**?
2. Should they?
3. Who approved it?
4. When was it last reviewed?

It does this by:

- Pulling identities and entitlements from **target systems** (Active Directory, Azure AD, SAP, LDAP, custom apps…)
- Storing them in a central **SQL Server database** with a unified schema.
- Applying **policies, roles, attestations, and approval workflows** on top.
- Pushing changes back out to those target systems (provisioning).

It is part of the broader **Identity and Access Management (IAM)** portfolio. IGA ≠ Single Sign-On (SSO) ≠ Privileged Access Management (PAM) — they're complementary.

## Prerequisites for this learning path

| Skill | Why you need it |
| ----- | --------------- |
| Windows Server admin (basic) | IM runs on Windows; Job Service is a Windows service. |
| SQL Server (T-SQL basics) | The DB is the source of truth — you'll read & extend its schema. |
| Active Directory concepts | AD is the most common target system; everything is explained against it. |
| PowerShell (basic) | Useful for installation and scripting around IM. |
| C# / VB.NET (helpful, not required) | Templates and scripts inside IM use VB.NET. |
| Angular + Git (Phase 6 only) | The Web Portal is an Angular app; you customize it via Git workflows. |

If you're missing any of these, that's fine — the phase guides will flag where to backfill.

## How to use this repo

- **Sequential**: Phase 1 → Phase 6. Don't skip.
- Each phase has a `README.md` with the topic list and learning objectives.
- Each phase points to **labs** in `/labs/` — do them. IM is a tool you learn by clicking, not by reading.
- The `diagrams/` folder has the visuals you'll come back to often.
- The `resources/` folder has links to official docs, certification info, and community.

## Setting up a personal lab

To do most labs you need:

- A **Windows Server VM** (2019 or 2022) — at least 8 GB RAM, 4 vCPU, 100 GB disk.
- **SQL Server** (Developer Edition is free) on the same VM or another.
- An **Active Directory** target — easiest is to install AD DS on the same VM as a single-domain lab.
- A **One Identity Manager installation package**. Trial copies are available from One Identity sales — see [resources/certification.md](../resources/certification.md).

A typical lab footprint is one Windows VM with everything co-located. Production deployments split the database, Job Server(s), Web Application, and API Server across multiple machines (Phase 2 covers this).

## How long will this take?

If you're studying part-time (~8 hrs/week):

- Phases 1–2: 2 weeks
- Phases 3–4: 5–7 weeks
- Phase 5: 1 week
- Phase 6 (web dev): 3–4 weeks (only if you're going down the Angular path)

**Total**: ~3 months for full Advanced track. Basic track is doable in 2–3 weeks.

## Next

Open [Phase 1 — Foundations](phase-1-foundations/).
