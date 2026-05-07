# Lab 05 — IT Shop Configuration

> Phase 3 · Module `IM-BIT`.

## Goal

Stand up a one-shelf IT Shop with one product (an AD group) and a manager-approval workflow. Submit & approve a request end-to-end.

## Steps

### 1. Build the shop structure

1. **Manager → IT Shop → IT Shop**.
2. Create new **Shop**: `CCC Demo Shop`.
3. Add **Customer node**: `All employees`.
4. Add **Shelf**: `AD Groups`.

### 2. Make an AD group requestable

1. Pick an existing AD group in IM (e.g. `VPN-Users` from Lab 04).
2. **Service item**: name `VPN Access`, description, image (optional).
3. **Add to shelf** `AD Groups`.

### 3. Approval policy

1. **Manager → IT Shop → Approval policies → New**.
2. Name: `Manager approval`.
3. One approval step:
   - Approver: **Manager of requester**.
   - Decision: single approver, approve.
4. Bind to shelf `AD Groups`.

### 4. Customer assignments

- Customer node `All employees` → membership rule: `Person.IsInActive = 0` (all active).
- This makes all active employees eligible to request from this shelf.

### 5. Test as a user

1. Open the **Web Portal** as a non-admin Person (e.g. Alice from Lab 03).
2. **Request** → browse → `VPN Access` → add to cart → submit.
3. Confirm — see the pending request.

### 6. Approve as the manager

1. Log out, log in as Alice's manager (or the admin if Alice has no manager set).
2. Web Portal → Pending approvals → see VPN Access request.
3. Approve.

### 7. Watch provisioning

- IM enqueues the entitlement.
- Job Service pushes to AD.
- Verify Alice is now a member of `VPN-Users` in AD.

## Variations

- Add a second approval step requiring a Compliance Officer for a "high-risk" shelf.
- Set a validity period (90 days). Confirm IM auto-revokes after expiry.
- Disable a shop product. Confirm it disappears from the catalog.

## Time

1.5–2 hours.

## What you've learned

- Shop / Shelf / Product modeling.
- Approval policies and step ordering.
- The end-to-end shop-to-target flow.
