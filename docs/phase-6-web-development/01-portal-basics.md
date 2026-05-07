# 6.1 — Web Portal Basics (`IM-WPD`)

> Course module **IM-WPD — Web Portal Development Basics** (5 lessons).
> Topics: General • Angular install/config • Angular in OI context • Basic customizations • Additional tab • API usage • Service integration • Debugging • Standalone app • Swagger • UI modifications • Staging • Creating a user via Angular • Custom attributes • GitHub.

## Lesson 1 — General + Angular setup

### What you're customizing

The standard portal is an Angular monorepo published by One Identity. Your customizations are **separate plugins** that the standard portal loads at runtime via `imx-plugin-config.json`.

```mermaid
flowchart LR
    Std[Standard Portal<br/>vendor-shipped] -->|loads| Plugins[Your plugin packages]
    Plugins --> Comp[Custom components]
    Plugins --> Hooks[Hooks into existing pages]
    Plugins --> Routes[New routes]
```

### Toolchain

- Node.js LTS.
- Angular CLI matching the IM 9.x portal version (check release notes).
- The `imx-modules` workspace (provided by One Identity).
- Git.

### Setup

```bash
git clone <imx-modules-repo>
cd imx-modules
npm install
ng serve  # serves a dev portal at localhost:4200, talking to your dev API Server
```

You'll point it at your **dev API Server** via `environment.ts`.

### Lab — Changing the Optic

> **Lab (`IM-WPD` Lesson 1)**: Changing the Optic.

Goal: change colors, logo, branding to match your company.

- Edit theme SCSS variables in your branding plugin.
- Drop your logo PNG/SVG into `assets/`.
- Rebuild → reload the portal.

## Lesson 2 — Adding a tab + API usage

### Adding a tab to the Person form

1. Generate a new component: `ng g c custom-person-tab`.
2. Register it in your plugin manifest as a tab on the Person identity form.
3. Inject the API service for `Person` via the generated TypeScript client.
4. Render whatever — a list of recent attestations, a custom widget, a chart.

### Generated API clients

The IM build pipeline auto-generates **TypeScript API clients** from the API Server's Swagger:

```ts
constructor(private api: ApiService) {}

ngOnInit() {
  this.api.client.portal_person_get(this.uid).subscribe(person => {
    this.person = person;
  });
}
```

You don't write HTTP calls by hand. Use the typed client.

### Lab — Running in Debug Mode

> **Lab (`IM-WPD` Lesson 2)**.

`ng serve --source-map` against a remote dev API Server. Use Chrome DevTools, set breakpoints in your TypeScript, step through component lifecycle.

### Lab — Showing outstanding users / by country

> Two practical labs. Build a tile listing identities matching a query (filter set in TypeScript), then a grouping by country variant.

## Lesson 3 — Standalone app + Swagger

Already covered briefly in [`04-standalone-apps.md`](04-standalone-apps.md). Highlights:

- Run `ng new my-im-app`.
- Install the IM TypeScript client packages.
- Configure OAuth/OpenID against the API Server.
- Build a UI from scratch consuming the same API the portal does.

### Swagger

The API Server serves Swagger at `https://<host>/<api-server-base>/swagger`. Use it to:

- Browse every endpoint.
- See request/response shapes.
- "Try it out" interactively.

```mermaid
flowchart LR
    Dev[Developer<br/>browser] --> Swagger
    Swagger --> APIDocs[Endpoint catalog<br/>+ schemas]
    Swagger -->|test endpoint| API[API Server]
```

### Lab — Access APIs with Swagger / Postman

> Two parallel labs (`IM-WPD` Lessons 3 and 4). Auth via the API Server's OAuth flow, get a bearer token, hit endpoints, inspect JSON.

## Lesson 4 — Creating a user + custom attributes

### Creating a Person via Angular

```ts
const newPerson = await this.api.client.portal_person_create({
  FirstName: 'Asha',
  LastName: 'Khan',
  Department: 'Marketing',
  CCC_DietaryPreference: 'vegetarian'  // your custom column from Phase 4!
}).toPromise();
```

### Wiring a custom attribute into the portal UI

The schema column `CCC_DietaryPreference` (from `IM-DSE`) is reachable through the API automatically. To make it appear on the portal form:

1. Add it to the form metadata in your portal plugin.
2. Provide a label, input control type (text, dropdown, etc.).
3. Bind to validation if needed.
4. Rebuild & redeploy.

### Lab — Custom attributes

> **Lab (`IM-WPD` Lesson 4)**: implementation of custom attributes. End-to-end: schema column (Phase 4) → API exposure → portal form.

## Lesson 5 — Wrap-up + GitHub

### Saving in GitHub

- Each plugin lives in its own Git repo (or monorepo).
- Branch per feature, PR-reviewed.
- Tags align with portal release versions.

### Build & deploy

The default deployment flow:

1. CI runs `ng build --configuration=production`.
2. Output goes to a known artifact location.
3. The API Server / web hosting picks up the new bundle on next request (or restart, depending on hosting choice).

We cover this in detail in `IM-APD` Lesson 1 (CI/CD with Angular).

### Lab — Import of authoritative resources

> Officially listed under `IM-WPD` Lesson 5. Combines portal work with a sync project, demonstrating how the portal surfaces what sync brought in.

## Lookahead

`IM-WPD` ends here. `IM-APD` continues with testing, CI/CD, custom APIs, CDR, role-based display, and SQL-driven endpoints — see [Web Portal Advanced](03-portal-advanced.md).

## Next

→ [6.2 — API Server](02-api-server.md)
