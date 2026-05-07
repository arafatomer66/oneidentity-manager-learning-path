# 6.2 — API Server

> Spans `IM-WPD` Lessons 3–4 (Swagger, Postman, custom APIs basics) and `IM-APD` Lesson 2 (Theory for creating Custom-API + IM API Samples).

## What is the API Server?

A Kestrel-hosted .NET service that exposes IM through a RESTful, OAuth-secured API. The Web Portal is just one client; you can build many.

```mermaid
flowchart LR
    subgraph Clients
      Portal[Web Portal]
      Mobile[Mobile App]
      Bot[Slack Bot]
      Custom[Custom Angular App]
    end

    Clients -->|HTTPS + OAuth| API[API Server]
    API --> DB[(IM DB)]
    API --> Plugins[Custom plug-in DLLs<br/>your endpoints]
```

## Auth

- **OAuth2 / OpenID Connect** by default.
- Tokens are session-bound, short-lived, refreshable.
- Authorization is enforced via the same **Application Roles** & **Permission Groups** as the rest of IM.

```mermaid
sequenceDiagram
    participant App as Client App
    participant API as API Server
    participant DB as IM DB

    App->>API: POST /auth/token (creds)
    API->>DB: validate, look up app roles
    API-->>App: bearer token + refresh
    App->>API: GET /portal/persons   (Authorization: Bearer ...)
    API->>API: validate token, check perms
    API->>DB: SELECT respecting permission groups
    API-->>App: JSON
```

## Endpoint conventions

- `/portal/...` — endpoints used by the Web Portal.
- `/admin/...` — admin-only.
- `/imx/...` — IMX framework endpoints.
- Custom plug-ins typically expose `/portal/ccc/...` so they sit alongside.

## Swagger / OpenAPI

- Live: `https://<host>/<api>/swagger`.
- The same OpenAPI spec drives **TypeScript client generation** for the Angular portal.
- Use it for exploration, contract design, and integration testing.

## Custom API endpoints — when?

You write a custom endpoint when:

- You need data that requires a join across tables not naturally exposed.
- You need to wrap a multi-step IM operation as a single API call.
- A standalone app needs a tailored response shape (instead of N portal calls).
- You want to expose a custom CCC table.

## Building a custom API plug-in

Conceptually:

```mermaid
flowchart LR
    Code[CCC.Plugin.csproj<br/>C# class library] --> Build[dotnet build]
    Build --> DLL[CCC.Plugin.dll]
    DLL --> Drop[drop into API Server's plugins folder]
    Drop --> Reload[restart / reload API Server]
    Reload --> Avail[New endpoint live<br/>+ in Swagger]
```

The DLL contains a class extending the IM API plug-in base, declaring routes:

```csharp
public class CcCancelledRequestsApi : ApiProvider
{
    public override void Build(IApiBuilder builder)
    {
        builder.AddMethod(
            new Method("portal/ccc/cancelled-requests", HttpMethod.Get)
                .HandleGet(handler: async (context) => {
                    var rows = await context.Db.SqlAsync(
                        "SELECT TOP 100 * FROM vi_4_PersonWantsOrg WHERE State = 'Cancelled' ORDER BY XDateInserted DESC");
                    return rows;
                })
                .RequireAuthorization()
                .Tags("CCC")
        );
    }
}
```

(Exact API surface is per-version — consult the developer guide for your IM release.)

## Custom API with custom-table access

> Lab `IM-APD` Lesson 2.

If you added `CCC_BDCompliance` in Phase 4, expose it via:

```
GET  /portal/ccc/bd-compliance
GET  /portal/ccc/bd-compliance/{uid}
POST /portal/ccc/bd-compliance
```

Each endpoint reads/writes through the IMX entity layer (so security and audit are honored), not raw SQL.

## SQL-driven endpoints

> Lab `IM-APD` Lesson 4.

For aggregation / reporting queries that don't fit entity model:

- Read from `vi_*` views (security-aware).
- Return DTOs, not entities.
- Cache aggressively if the data isn't real-time.

```csharp
// Pseudocode pattern
var data = await db.QueryAsync<CancelledRequestDto>(
    "SELECT t.UID_PersonWantsOrg, p.CentralAccount, t.XDateInserted, t.OrderState FROM PersonWantsOrg t " +
    "JOIN Person p ON p.UID_Person = t.UID_Person " +
    "WHERE t.OrderState = 'Cancelled' AND t.XDateInserted > @since",
    new { since = DateTime.UtcNow.AddDays(-30) });
```

## Testing endpoints

| Tool | Use |
| ---- | --- |
| **Swagger UI** | Quick interactive exploration |
| **Postman / Insomnia / Thunder Client** | Repeatable test collections, share with team |
| **Karma / Jest** (TS) | Unit-test client code |
| **xUnit / NUnit** (C#) | Unit-test custom plug-ins |

## Deployment

1. Build the plug-in DLL.
2. Copy to the API Server's plug-in folder (`%ProgramFiles%\One Identity\...\API Server\Plugins\`).
3. Recycle the service: `Restart-Service "OneIM API Server"`.
4. Re-pull Swagger; new routes appear.

For prod: do this through CI/CD and not by RDPing onto the box.

## Versioning & breaking changes

- Once a custom endpoint is in use, treat it as a contract. Version it (`/portal/ccc/v2/...`) before changing shape.
- Coordinate releases of API Server plug-ins and Angular plug-ins together — schema changes ripple.

## Next

→ [6.3 — Web Portal Advanced](03-portal-advanced.md)
