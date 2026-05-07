# 2.1 — Installation & Configuration (`IM-INS`)

> Course module **IM-INS**.
> Topics: Initial and Front-end Installation • Adding an Identity Manager Service • Web Application Installation.
> Labs: Add Identity Manager Service • Install Web Application • Initial Installation (homework).

## What you'll install

```mermaid
flowchart LR
    Step1[Step 1<br/>Front-end Install<br/><i>installs all clients</i>] --> Step2[Step 2<br/>Configure DB<br/><i>Configuration Wizard</i>]
    Step2 --> Step3[Step 3<br/>Install Job Service<br/><i>at least one server</i>]
    Step3 --> Step4[Step 4<br/>Install Web App / API Server]
    Step4 --> Step5[Step 5<br/>Smoke test<br/><i>log into Manager + Portal</i>]
```

## Step 1 — Front-end installation

1. Mount the IM ISO / unzip the install package on your admin workstation.
2. Run **autorun.exe** → choose **Install One Identity Manager components**.
3. Select **Install** mode and pick the **Front-end** machine role. This installs:
   - Manager
   - Designer
   - Synchronization Editor
   - Object Browser
   - Launchpad
   - Database Compiler
   - Crypto Configuration tool
4. Choose an install path (default `C:\Program Files\One Identity\One Identity Manager`).
5. Finish. Don't launch anything yet.

## Step 2 — Configure the database

1. Open **Launchpad** → **Create / Update database** → **Configuration Wizard**.
2. Connect to your SQL Server with sysadmin credentials.
3. Create a new database (lab name: `IdentityManager_Lab`).
4. The wizard will:
   - Create the schema (~600 tables).
   - Install **modules** you select (start with QBM + QER + ADS + AAD).
   - Set up the **administrative system user** (`viadmin` historically; pick a strong password).
   - Create the encrypted .key / .config files.
5. The wizard runs the initial **DBQueue** burst and compiles the DB. This can take 20–60 minutes on a modest VM.

> Watch the log. If it fails, fix and re-run — the wizard is restartable.

## Step 3 — Add the Job Service (`IM-INS` lab)

The Job Service is a Windows service that executes background work. You install it on every server that needs to run jobs.

1. On the Job Server VM (lab: same VM is fine), run the installer in **Server** mode.
2. Choose machine role **Job Server**.
3. The wizard registers a new entry in `QBMServer` for this machine.
4. Configure connection to the IM DB.
5. The service installs as `OneIM Job Service` and starts automatically.

Verify:

```powershell
Get-Service "OneIM Job Service"
```

In Manager → **Base Data → Installation → Job Servers**, you should see your server listed and "alive."

### Adding a *second* Job Server

Two reasons you'd add a second:

1. **Scale** — split sync vs provisioning vs reporting.
2. **Reach** — a Job Server inside a DMZ or remote network that can reach a target the central server can't.

Process is identical: install on the new VM, register, assign **server functions** (e.g. "Active Directory Connector", "Synchronization", "SMTP host") in Manager.

## Step 4 — Install the Web Application / API Server

Two flavors:

- **Classic Web Application** — IIS-hosted, used by older 8.x portals.
- **API Server + Angular Web Portal** — the modern stack (9.x default).

### Modern stack (recommended)

1. Run installer in **Server** mode → role **Web Server**.
2. Install **API Server** — sets up Kestrel listening on a chosen port (often 8182 / 443 behind IIS reverse proxy).
3. Install the **Angular Web Portal** — copies built artifacts and points them at the API Server URL.
4. Browse to `https://<your-host>/admin` (API Server admin) and `https://<your-host>/` (portal).

### Classic stack (legacy)

1. Install **Web Designer** front-end (separate installer).
2. Compile the web project from Web Designer.
3. Publish to IIS via Web Installer.

> If you're learning today on 9.x, skip the classic path. It's still in PDFs but the future is API Server.

## Step 5 — Smoke test

- **Manager** opens, you see your domain (empty).
- **Designer** opens, you see the schema tree.
- **Web Portal** loads, the `viadmin` user (or your equivalent) can log in.
- The DBQueue is **empty** (or quickly draining) — Designer → Database → DBQueue Info.

If all four pass: installation is done. Move to deployment structure.

## Common installation pitfalls

| Symptom | Likely cause |
| ------- | ------------ |
| DB compile fails on `QER` module install | SQL collation mismatch — IM requires `Latin1_General_CI_AS`. |
| Job Service starts then stops | Connection string can't reach DB or wrong creds. Check `OneIM Job Service` event log. |
| Web Portal returns 500 | API Server URL in portal config wrong, or API Server not started. |
| "Server is not yet known" | The Jobserver was never registered, or its row in `QBMServer` is missing. |

## Lab

→ [Lab 01 — Initial Installation](../../labs/lab-01-installation.md)

## Next

→ [2.2 — Deployment Structure](02-deployment-structure.md)
