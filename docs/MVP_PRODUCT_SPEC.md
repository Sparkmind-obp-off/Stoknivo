# Stoknivo — MVP Product Specification

## 1. Customer and problem
Target customers are Indonesian distributors, wholesalers, warehouse operators, and businesses with many SKUs or multiple storage locations. The MVP addresses unreliable stock counts, unclear item movement history, spreadsheet fragmentation, and weak accountability for adjustments.

## 2. Primary users
- Owner / administrator: configures the workspace, warehouses, users, and controls.
- Inventory manager: maintains catalogue and monitors stock.
- Warehouse operator: records receiving, issuing, transfers, and counted adjustments.
- Read-only auditor: reviews balances, movement history, and reports.

## 3. Core workflows
1. Create a workspace and its first warehouse.
2. Register products with SKU, name, unit, and reorder threshold.
3. Receive goods into a warehouse, recording quantity, date, reference, and operator.
4. Issue goods from a warehouse with a reason/reference.
5. Transfer goods between warehouses with paired source and destination movements.
6. Record a counted adjustment with a mandatory reason and audit identity.
7. Inspect current balances and the complete movement ledger.
8. Export filtered movement and stock reports.

## 4. Data integrity rules
- Stock movements are append-only; corrections use compensating movements, never silent edits.
- A transfer is atomic: source decrement and destination increment either both commit or neither commits.
- Quantity must be positive at input; direction is represented by movement type.
- Prevent negative stock by default; any future override must be explicit, permissioned, and audited.
- All queries and mutations are scoped to the authenticated workspace.
- Every mutation records actor, timestamp, reason, and external reference where provided.
- Balance totals must reconcile to the sum of posted movements.

## 5. MVP acceptance criteria
- A user can create, view, update, and archive products without deleting movement history.
- A user can create and manage warehouses.
- Receiving and issuing create immutable ledger entries and update balances consistently.
- Transfers preserve total stock across the workspace and cannot partially apply.
- Adjustments require a reason and create auditable entries.
- Users can filter stock and movement history by warehouse, SKU, date, and movement type.
- Cross-workspace reads and writes are denied server-side.
- Automated tests cover ledger arithmetic, transfer atomicity, negative-stock prevention, and tenant isolation.

## 6. Explicitly deferred
Barcode/QR scanning, purchase orders, sales orders, serial/lot/expiry tracking, advanced unit conversion, accounting integrations, and AI-driven stock changes are not part of the first MVP.

## 7. Open decisions before production
Authentication provider and tenant onboarding flow; exact role matrix; tax/accounting export requirements; hosting resource limits; backup and retention policy.