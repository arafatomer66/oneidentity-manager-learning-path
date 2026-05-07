# 6.3 — Web Portal Advanced (`IM-APD`)

> Course module **IM-APD — Web Portal Development Advanced** (4 lessons).
> Topics: Karma testing • Angular CI/CD • Custom-API theory • IM API samples • Role-Based Display • CDR theory & integration • QBM/QER libraries • Working with queries • Custom API SQL queries.

## Lesson 1 — Testing & CI/CD

### Karma + Jasmine unit tests

Every Angular component should have at least:

- A render test (`it('should create')`).
- A behavior test for each user interaction.

```ts
describe('CcCancelledRequestsComponent', () => {
  let component: CcCancelledRequestsComponent;
  let fixture: ComponentFixture<CcCancelledRequestsComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [CcCancelledRequestsComponent],
      providers: [{ provide: ApiService, useClass: ApiServiceMock }],
    }).compileComponents();
  });

  it('should render the cancelled list', () => {
    fixture = TestBed.createComponent(CcCancelledRequestsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelectorAll('.row').length).toBeGreaterThan(0);
  });
});
```

`ng test` runs them.

### CI/CD

```mermaid
flowchart LR
    Push[git push] --> CI[CI: lint + ng test + ng build]
    CI -->|on green| Artifact[Artifact: dist/]
    Artifact --> CD[CD: copy to API Server / web host]
    CD --> Smoke[Smoke test against deployed]
```

GitHub Actions, Azure DevOps, GitLab CI all work. The key disciplines:

- Lint + unit tests must pass before build.
- Build artifacts must include the version string from `package.json`.
- Deployment flips a symlink / blue-green to avoid mid-deploy outage.

## Lesson 2 — Custom-API theory + IM API samples

> Lab: Custom API with access to a custom table.

Already covered architecturally in [API Server](02-api-server.md). Here, the focus is **patterns**:

| Pattern | When |
| ------- | ---- |
| **Read-only DTO endpoint** | Aggregations, reports, dashboard tiles |
| **Entity CRUD endpoint** | Standard create/update/delete on a CCC table |
| **Action endpoint** (`POST /.../start-attestation`) | Wrap a multi-step IM operation |
| **Streaming endpoint** | Large exports (CSV) — chunk responses |

The IM SDK exposes "samples" — reference projects you copy and adapt. Look for samples named `CustomApiSample` and `EntityProvider*`.

## Lesson 3 — Role-Based Display + CDR

### Role-Based Display of Components

Show / hide / disable UI elements based on the logged-in user's application roles.

```ts
@Component({...})
export class AdminOnlyTabComponent {
  isAdmin$ = this.session.userRoles$.pipe(
    map(roles => roles.includes('Identity Management|Identity Administrators'))
  );
}
```

```html
<ng-container *ngIf="isAdmin$ | async">
  <admin-stuff></admin-stuff>
</ng-container>
```

For more sophisticated cases, use the IM-supplied **policy guard** rather than rolling your own.

### CDR — Column Dependent Reference

> The most "IM-specific" concept in the portal.

A **CDR** binds a UI control to a column on an entity, **and** carries metadata about the column (caption, validators, foreign-key target, format script). The portal's standard form components are CDR-driven — that's how a single component can render any IM column reasonably.

```mermaid
flowchart LR
    Entity[Entity<br/>e.g. Person] --> Col[Column<br/>'CCC_DietaryPreference']
    Col --> CDR[CDR object<br/>caption, validators, FK info]
    CDR --> Comp[CdrEditorComponent<br/>renders the right control]
```

Custom CDR is what you build when:

- Your column needs a non-standard control (a slider, a map picker, a multi-select tree).
- You want consistent validation across forms that show that column.

> Lab `IM-APD` Lesson 3: Create Custom CDR.

### QBM & QER libraries

Two of the IM-supplied Angular libraries:

- **QBM** — base components, services, theming, infrastructure.
- **QER** — entitlement-domain components (Person form, IT Shop, attestation widgets).

Other libs exist for specific modules (e.g. **APC** for application governance). You import what you need; tree-shaking drops the rest.

## Lesson 4 — Working with Queries / SQL Custom APIs

> Labs: Custom API: get cancelled Requests using SQL • Component: get cancelled Requests using SQL.

### When SQL beats entity API

Entity-by-entity calls are slow when you need bulk aggregations. Drop to SQL via a custom endpoint when:

- Counts, joins, or window functions are needed.
- You're hitting a `vi_*` view that already pre-joins.
- Reporting / dashboards.

### Build pattern

1. Identify the question ("show me the last 100 cancelled requests").
2. Write the SQL against `vi_*` views.
3. Wrap it in a custom endpoint (`GET /portal/ccc/cancelled-requests`).
4. Generate the TypeScript client (CI step).
5. Build an Angular component that calls the typed client and renders.
6. Karma-test the component.
7. Wire it into the portal as a tile / page / route.

Round trip: ~1 day for a competent dev.

## Wrap-up

By the end of `IM-APD` you should be able to ship:

- An Angular component that calls a typed client.
- A custom REST endpoint backed by SQL or the entity API.
- Karma tests for the above.
- A CI pipeline that builds and deploys both.

These four skills cover ~90% of real-world IM portal customization work.

## Next

→ [6.4 — Standalone Apps](04-standalone-apps.md)
