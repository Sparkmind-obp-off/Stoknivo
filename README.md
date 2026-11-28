# Stoknivo

**Business Operations · Inventory & Warehouse Control**

Stoknivo is an independent business operations product for Indonesian distributors, wholesalers, warehouses, and SKU-heavy businesses. It helps teams maintain reliable stock records and trace the movement of goods across locations.

## Product direction

Deliver a practical inventory and warehouse control system before expanding into broader operations.

### MVP scope
- Product and SKU catalogue
- Warehouses and storage locations
- Stock receiving and issuing
- Stock transfers between locations
- Stock adjustments with reason and audit trail
- Current stock balances and movement ledger
- Low-stock thresholds and alerts
- Searchable operational reports and CSV export
- Role-aware workspace structure and tenant data isolation

### Later, after the core ledger is reliable
- Barcode / QR label generation and scanning
- Purchase receiving and sales fulfilment workflows
- Batch, serial, expiry-date and unit-conversion support
- Integrations and API/webhooks
- Multi-warehouse analytics and operational intelligence

## Engineering principles
- Cloudflare-first deployment target: Workers, D1, R2 and Pages where appropriate.
- TypeScript-first, modular application boundaries.
- Keep the core inventory ledger deterministic and auditable; never let AI silently alter stock.
- Tenant isolation and authorization must be enforced server-side.
- Record who performed each stock-changing action, when, why, and its source reference.
- No paid services, paid actors, prepaid credits, or external commitments without explicit owner approval.
- No GitHub Actions / CI-CD by default. Prefer documented manual Wrangler deployment.
- Production database migrations and production deployment require explicit owner approval.
- Secrets are supplied through environment bindings / Wrangler secrets; never commit credentials.

## Initial delivery sequence
1. Product specification, domain model, threat model, and acceptance criteria.
2. Minimal working application shell and tenant-aware data layer.
3. Inventory catalogue, warehouse, and immutable stock movement ledger.
4. Receiving, issuing, transfers, adjustments, and reports.
5. Automated tests, migration review, and deployment runbook.
6. Production readiness review; deploy only after owner approval.

## Status
Repository initialized. No application functionality or production deployment is claimed yet.