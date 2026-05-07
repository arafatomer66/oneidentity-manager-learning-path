# Lab 01 — Initial Installation

> Phase 2 · Module `IM-INS`. Mirrors the "Initial Installation" homework demo + "Add Identity Manager Service" + "Install Web Application" labs.

## Goal

A working lab IM stack on a single Windows VM, end-to-end, that you can log into via Manager and Web Portal.

## Prerequisites

- Windows Server 2019 or 2022 VM, **8 GB RAM minimum** (16 GB recommended).
- **SQL Server** Developer Edition installed locally (default instance is fine).
- Local administrator on the VM.
- IM installation package downloaded.
- ~50 GB free disk.

## Steps

### 1. Front-end install

1. Mount the IM ISO. Run `autorun.exe`.
2. Choose **Install One Identity Manager components**.
3. Mode: **Install**. Machine role: **Front-end**.
4. Default install path. Finish.

You now have Manager, Designer, Sync Editor, Object Browser, Launchpad, Crypto Configuration, and Database Compiler installed.

### 2. Create the database

1. Launch **Launchpad** → **Create / Update database** → **Configuration Wizard**.
2. Connect to local SQL with sysadmin creds.
3. Create database: `IdentityManager_Lab`.
4. Modules to install: **QBM**, **QER**, **ADS**, **AAD** (start light).
5. Set the system administrator user (`viadmin`); pick a strong password — **don't lose it**.
6. Let the wizard run. Initial DBQueue burst + compile takes 20–60 minutes.

### 3. Install the Job Service

1. Run installer again, mode: **Install**, machine role: **Job Server**.
2. Connect to your `IdentityManager_Lab` database.
3. Server name (default OK).
4. Wizard registers a row in `QBMServer` and installs `OneIM Job Service`.

Verify:

```powershell
Get-Service "OneIM Job Service"
```

### 4. Install API Server + Web Portal (modern stack)

1. Run installer, machine role: **Web Server**.
2. Install **API Server**. Pick port (8182 default for HTTPS).
3. Install **Web Portal** — point it at `https://localhost:8182/...`.
4. Browse to `https://<vm>:8182/admin` (API Server admin) — log in as `viadmin`.
5. Browse to your portal URL — log in as `viadmin`.

### 5. Smoke test

| Check | Expected |
| ----- | -------- |
| Open **Manager** as `viadmin` | Loads, navigation tree visible |
| Open **Designer** | Loads, schema browser populated |
| **Job Service** running | `Get-Service` shows Running |
| **DBQueue** | Designer → Database → DBQueue Info shows 0 (or quickly draining) |
| **Web Portal** | Loads, login works |

If any of these fail, jump to [Phase 5 — Troubleshooting](../docs/phase-5-troubleshooting/) and trace through.

## Outcome

A functional IM stack. Snapshot the VM. **Snapshot the VM.** From here on every lab is destructive enough that you'll want a clean restore point.

## Time

- First time: 4–6 hours including database compile.
- Once familiar: 1.5–2 hours.

## Common gotchas

| Symptom | Fix |
| ------- | --- |
| DB compile fails on collation | Drop DB; recreate with `Latin1_General_CI_AS`. |
| Wizard hangs on QER install | Insufficient RAM; bump to 16 GB and retry. |
| API Server won't start | Port conflict (often 80/443/8182). Check `netstat -ano`. |
| Can't reach Web Portal externally | Windows Firewall blocking. Add inbound rule for port. |
