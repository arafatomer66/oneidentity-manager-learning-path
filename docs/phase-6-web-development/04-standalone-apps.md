# 6.4 — Standalone Angular Apps

> Maps to `IM-WPD` Lessons 3 & 4 — *Setting-up a Standalone App*, *Creating a Standalone Application #1 & #2*.

## When to build standalone vs plug-in

| Scenario | Choose |
| -------- | ------ |
| New tab / column / form on the standard portal | Plugin into Web Portal |
| Bespoke UX for a specific user community (e.g. external partner portal) | Standalone app |
| Different auth model (e.g. only certificate-based) | Standalone app |
| Different branding / domain | Standalone app |
| Mobile / kiosk | Standalone app |

Standalone apps share the **API Server** with the standard portal. They don't share UI code (mostly) or routing.

## Architecture

```mermaid
flowchart LR
    Std[Standard Web Portal<br/>portal.corp.local]
    Vendor[Vendor Self-Service<br/>vendors.corp.local]
    Mobile[Mobile App<br/>iOS/Android]

    API[API Server<br/>api.corp.local]
    DB[(IM DB)]

    Std --> API
    Vendor --> API
    Mobile --> API
    API --> DB
```

All three apps authenticate against the same OAuth, hit the same endpoints (with different scopes), and back the same data.

## Bootstrapping a standalone app

```bash
ng new im-vendor-portal --routing --style=scss
cd im-vendor-portal
npm install @angular/material  # or your design system
# Install the IM TypeScript client packages (per IM release notes):
npm install <one-identity-im-typescript-client-packages>
```

Configure `environment.ts`:

```ts
export const environment = {
  production: false,
  apiUrl: 'https://api.corp.local',
  oauthClientId: 'vendor-portal',
  oauthAuthority: 'https://api.corp.local/auth',
};
```

## OAuth flow in your app

```mermaid
sequenceDiagram
    participant User
    participant App as Angular App
    participant API as API Server

    User->>App: open app
    App->>API: redirect to /auth/authorize
    API->>User: login + consent
    User->>API: creds
    API->>App: callback with code
    App->>API: POST /auth/token (code)
    API-->>App: access_token + refresh_token
    App->>API: GET /portal/...   (Bearer ...)
```

Use `oidc-client-ts` or `angular-oauth2-oidc` — both work. Wire an HTTP interceptor that attaches the bearer to outgoing API calls.

## Calling the API

The TypeScript client is generated from Swagger. Use it directly:

```ts
constructor(private api: ApiService) {}

async loadVendors() {
  this.vendors = await this.api.client.portal_ccc_vendor_get().toPromise();
}
```

## What you should NOT reimplement

- **Authentication / authorization logic** — the API enforces it; trust the 401/403.
- **Compliance / approval logic** — submit a shop request via API, let IM handle.
- **Schema** — never hardcode column names that differ from the canonical IM schema.

## Deployment

Build, then host wherever you host static SPAs:

- IIS (alongside API Server) — convenient.
- Azure Static Web Apps / S3+CloudFront — modern.
- Behind your existing reverse proxy on a subdomain.

CORS: configure the API Server to allow your standalone app's origin.

## Lab — End-to-end standalone app

> **Lab (`IM-WPD` Lessons 3–4)**: Create a sole-standing application #1 + #2.

Goal: a small "My Access" app for end users on a tablet kiosk.

1. `ng new my-access`.
2. OAuth set-up against API Server.
3. One page: list of the logged-in user's accounts and entitlements.
4. Action button: "Request to remove this access" → POST to IT Shop unsubscribe endpoint.
5. Build, host, share URL with stakeholders.

End-to-end this is a 1–2 day exercise once the OAuth dance works.

## Versioning concerns

- Standalone apps consume the API Server's API. **Keep their generated client refreshed** when API Server upgrades — old types may compile but break at runtime.
- Pin the API Server URL via env vars; never check in URLs.
- For prod, pin to a specific API contract (`v1`, `v2`) so an API Server upgrade doesn't ship breaking changes implicitly.

## Wrap-up

You've finished Phase 6. From here, the next moves are:

- Pursue the [Implementation Certification](../../resources/certification.md).
- Specialize: PAM integration, SAP HCM connector, application governance, etc.
- Contribute back to this learning path with your production stories.

→ Back to [README](../../README.md)
