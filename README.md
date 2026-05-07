# One Identity Manager — Full Phase Learning Path

> A community-curated, phase-by-phase roadmap to learning **One Identity Manager** (IGA / IAM platform) — from "what is identity governance" to building custom Angular portals against the API Server.

This repository expands the official [One Identity Manager Learning Paths handout](https://support.oneidentity.com/pdf/one-Identity-Manager-Learning-Paths.pdf) and the official course outlines (`#IM-IC`, `#IM-WD`) into a free, structured study plan with diagrams, labs, and resource links.

It is **not** affiliated with One Identity / Quest Software. Trademarks belong to their owners.

---

## Who is this for?

| Path                       | Audience                                           | Outcome                                                          |
| -------------------------- | -------------------------------------------------- | ---------------------------------------------------------------- |
| **Basic Bundle**           | Executives, decision makers, IT generalists        | Understand what IM does and how it fits into IAM/IGA.            |
| **Professional Bundle**    | Architects, consultants, ops admins                | Run, troubleshoot, and operate an Identity Manager deployment.   |
| **Advanced Bundle**        | Architects/consultants doing heavy customization   | Customize processes, scripts, schema, and the Angular Web Portal.|

---

## The 6-Phase Roadmap

```mermaid
flowchart LR
    P1[Phase 1<br/>Foundations<br/><i>IGA, Architecture</i>]:::basic
    P2[Phase 2<br/>Installation<br/><i>Setup, Deployment</i>]:::basic
    P3[Phase 3<br/>Implementation<br/><i>Sync, Targets, Roles, IT Shop</i>]:::pro
    P4[Phase 4<br/>Customization<br/><i>Scripts, Schema, DBQueue</i>]:::pro
    P5[Phase 5<br/>Troubleshooting<br/><i>Logs, Sync debug, Tuning</i>]:::pro
    P6[Phase 6<br/>Web Development<br/><i>Angular, API Server, CDR</i>]:::adv

    P1 --> P2 --> P3 --> P4 --> P5 --> P6

    classDef basic fill:#d4edda,stroke:#155724,color:#000
    classDef pro fill:#cce5ff,stroke:#004085,color:#000
    classDef adv fill:#f8d7da,stroke:#721c24,color:#000
```

| Phase | Focus | Bundle | Time (self-paced) |
| ----- | ----- | ------ | ----------------- |
| [1 — Foundations](docs/phase-1-foundations/) | What is IGA? Product overview & architecture | Basic | ~1 week |
| [2 — Installation](docs/phase-2-installation/) | Install front-ends, Job service, Web Application | Basic / Pro | ~1 week |
| [3 — Implementation](docs/phase-3-implementation/) | Sync, target systems, roles, IT Shop, attestation | Pro / Advanced | ~3–4 weeks |
| [4 — Customization](docs/phase-4-customization/) | Templates, scripts, schema, DBQueue, transport | Advanced | ~2–3 weeks |
| [5 — Troubleshooting](docs/phase-5-troubleshooting/) | Job queue, sync debug, performance | All | ~1 week |
| [6 — Web Development](docs/phase-6-web-development/) | Angular, API Server, CDR, custom APIs | Advanced | ~3–4 weeks |

---

## Quick Start

1. **Map your role** to a bundle in the table above.
2. **Read [`docs/00-getting-started.md`](docs/00-getting-started.md)** — the orientation doc.
3. **Open [Phase 1](docs/phase-1-foundations/)** and follow the modules in order.
4. **Do the [labs](labs/)** — hands-on is the only way to actually learn IM.
5. **Aim for the [`#IM-IC` certification](resources/certification.md)** if you're an implementer.

---

## Repository Map

```
.
├── README.md                          ← you are here
├── docs/
│   ├── 00-getting-started.md
│   ├── 01-glossary.md
│   └── phase-{1..6}-*/                ← phase guides
├── diagrams/                          ← mermaid: architecture, sync flow, roadmap
├── labs/                              ← hands-on exercises (mirror the IM-IC labs)
├── resources/                         ← certification, books, community
└── CONTRIBUTING.md
```

---

## Source Material

Built from publicly available One Identity course outlines:

- *One Identity Manager Learning Paths* (handout, Quest Software 2017)
- *Course Outline — Identity Manager Implementation Certification (#IM-IC)* (One Identity 2024)
- *Course Outline — Identity Manager Web Portal Development (#IM-WD)* (One Identity 2024)
- One Identity public technical documentation: <https://support.oneidentity.com/identity-manager/technical-documents>

This repo paraphrases topic structure and provides original explanations, diagrams, and lab guidance. Course names (e.g. `IM-BOA`, `IM-WPD`) are referenced for cross-mapping with official training.

---

## Contributing

PRs welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). Especially valuable: corrections from people who've shipped IM in production, additional lab walkthroughs, and version-specific notes (8.x vs 9.x).

## License

MIT — see [`LICENSE`](LICENSE).
