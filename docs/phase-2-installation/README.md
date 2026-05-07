# Phase 2 — Installation

> **Goal**: Get a working IM stack on a Windows VM. Front-end clients, a database, the Job Service, and the Web Application/API Server.

**Audience**: Implementers, architects, anyone responsible for deploying.
**Time**: ~1 week part-time.
**Maps to**: `IM-INS` (Installation), `IM-BDS` (Deployment Structure), `IM-BCO` (Configuration vs Customizing).

## Learning objectives

- Run the **initial installation** end-to-end on a clean lab VM.
- Add a **second Job Server**.
- Install the **Web Application** / **API Server**.
- Distinguish **Configuration** (what you do in Designer/Manager) from **Customizing** (what you do in your CCC module).

## Modules

| # | Module | Topic | Course |
| - | ------ | ----- | ------ |
| 1 | [Installation & Configuration](01-installation-configuration.md) | Initial install, front-ends, Job Service, Web App | `IM-INS` |
| 2 | [Deployment Structure](02-deployment-structure.md) | Front-ends, operational tools, jobserver topology | `IM-BDS` |
| 3 | [Configuration vs Customizing](03-configuration-vs-customizing.md) | The single most important conceptual split | `IM-BCO` |

## Prerequisites

- Phase 1 complete.
- A **Windows Server VM** ready (2019/2022). 8 GB RAM minimum, 16 GB recommended.
- **SQL Server** installed (Developer Edition is free).
- Local admin on the VM.
- The IM installation media (trial available from One Identity).

## Lab in this phase

- **[Lab 01 — Initial Installation](../../labs/lab-01-installation.md)** (full walkthrough)
- **[Lab 02 — Add Permission and Application Role](../../labs/lab-02-add-permission.md)** (also previewed in Phase 3 IM-SEC)

## Exit criteria

- [ ] You can log into Manager against your lab DB.
- [ ] The Job Service is running and idle (no failed jobs).
- [ ] You can reach the Web Portal at `https://<your-vm>/...` and log in.
- [ ] You can articulate why a custom column goes into a CCC table, not into `Person` directly.

## Next

→ [Phase 3 — Implementation](../phase-3-implementation/)
