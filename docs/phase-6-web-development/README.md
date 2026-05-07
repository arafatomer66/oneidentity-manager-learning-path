# Phase 6 — Web Portal Development

> **Goal**: Customize the Angular Web Portal and the API Server. Add components, custom APIs, role-based displays, and standalone apps.

**Audience**: Web developers (Angular) joining an IM project.
**Time**: 3–4 weeks part-time. The official course is **10 days**, full-time.
**Maps to**: `IM-WD` (Web Portal Development), composed of `IM-WPD` (Basics) and `IM-APD` (Advanced).

## Prerequisites

This phase assumes more than the others:

| Skill | Why |
| ----- | --- |
| Angular (v15+) — components, services, routing | The portal *is* an Angular app. |
| RxJS basics | API calls are observable streams. |
| Git | Project lives in Git, deploys via CI. |
| TypeScript | Strict mode is on. |
| Phase 1–4 of this learning path | You need to know schema, processes, security. |

If you're just starting Angular, do an Angular fundamentals course first. The official course mandates "strong Angular and Git skills."

## Modules

| # | Module | Topic | Course |
| - | ------ | ----- | ------ |
| 1 | [Web Portal Basics](01-portal-basics.md) | Angular setup, OI context, basic customization, debug, additional tab, API usage, custom attributes | `IM-WPD` (5 lessons) |
| 2 | [API Server](02-api-server.md) | Swagger, REST, Postman, custom endpoints | `IM-WPD` + `IM-APD` |
| 3 | [Web Portal Advanced](03-portal-advanced.md) | Karma testing, CI/CD, Custom APIs, role-based display, CDR, QBM/QER libs, queries | `IM-APD` (4 lessons) |
| 4 | [Standalone Apps](04-standalone-apps.md) | Building separate Angular apps that consume the API Server | `IM-WPD` lessons 3–4 |

## Architecture

```mermaid
flowchart TB
    subgraph Browser
      Portal[Standard Web Portal<br/>Angular]
      Custom[Your Custom App<br/>Angular]
    end

    subgraph Server
      API[API Server<br/>Kestrel]
      DB[(IM DB)]
    end

    Portal -->|REST/JSON| API
    Custom -->|REST/JSON| API
    API --> DB

    Customizations[Your Angular plugin<br/>imx-plugin-config.json] -.registers in.-> Portal
    CustomDLL[Your custom API DLL<br/>plugin] -.loads in.-> API
```

The two extension points:

1. **Angular plugins** to the standard Web Portal (custom components, tabs, columns).
2. **API Server plug-ins** (.NET DLLs) that add custom REST endpoints.

## Lab matrix (mirrors `IM-WPD` / `IM-APD`)

| Lab | Module | Source course |
| --- | ------ | ------------- |
| Changing the Optic | 6.1 Lesson 1 | `IM-WPD` |
| Running in Debug Mode | 6.1 Lesson 2 | `IM-WPD` |
| Showing outstanding users / by country | 6.1 Lesson 2 | `IM-WPD` |
| Access existing APIs with Swagger / Postman | 6.2 | `IM-WPD` |
| Create standalone application | 6.4 | `IM-WPD` |
| Global display modifications | 6.1 Lesson 3 | `IM-WPD` |
| Staging & deployment | 6.1 Lesson 3 | `IM-WPD` |
| Creating a user via Angular | 6.1 Lesson 4 | `IM-WPD` |
| Custom attributes | 6.1 Lesson 4 | `IM-WPD` |
| Role-based display of components | 6.3 | `IM-APD` |
| Create Custom CDR | 6.3 | `IM-APD` |
| Custom API with custom-table access | 6.3 | `IM-APD` |
| Custom API: get canceled requests via SQL | 6.3 Lesson 4 | `IM-APD` |

## Exit criteria

- [ ] You have a Web Portal customized with a new tab on the Person form.
- [ ] You have a standalone Angular app calling the API Server with OAuth.
- [ ] You shipped a custom REST endpoint (`GET /portal/cancelled-requests`) backed by a SQL view.
- [ ] You wrote a Karma unit test for your component.
- [ ] You can describe **CDR** without looking it up.

## Next

→ [Resources & Certification](../../resources/)
