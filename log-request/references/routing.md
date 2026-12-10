# Routing reference

Source: read-only scan of nir-frontoffice (`src/routes/**`), nir-backoffice
(`navConfig.tsx`) and nir-api-service. Scanned on feature branches; routes on
`main` may differ slightly.

FO = NiR Frontoffice list. BO = NiR Backoffice list.

| Area | FO screens | BO screens |
|---|---|---|
| Orders | /cart, /checkout, /checkout/success, /checkout/failed, /order/:code, /find-order, /account | /orders, /orders/checkout (staff checkout), /orders/resend, /refunds/pending |
| Packing & shipping | /tracking/:trackingNo | /packing (+ station, dispatch), /shipment-dashboard, /manual-shipments, /manual-labels |
| Roasting | none | /production/* (roast plan, roaster control, logger, queue, sorting), /inventory/roasted/order, /cupping |
| Inventory & green beans | "sold out" on products, /stock-alerts/unsubscribe | /green/inventory, /green/transactions, /inventory/roasted/*, /inventory/storage, /inventory/materials, /inventory/audit, /inventory/cycle-audits |
| Procurement | none | /procurement/* (POs, intake, suppliers, bag types, outstanding), /green-coffee-orders, /green/profiles |
| Products & pricing | /shop, /shop/:id, past-releases, byob, blend, recommend, calculator, /coffee-card/:code | /products/*, /preorders, /pricing-approvals, /settings/pricing, /settings/pricing-components, /settings/wholesale-minimums |
| Customers & staff | /signin, /signup, /onboarding, /forgot, /account/privacy, /wholesale/apply | /customer, /organizations, /wholesale (applications), /settings/staff, /settings/my-devices |
| Finance & insights | /verify/invoice/:token | /insights/*, /reports/*, /payroll, /approvals, /expenses, /accounting/journal, /payments/webhooks, /payments/reconciliation, /banking/* |
| Mail & events | /events, /events/:id/register, /events/registrations/:id/pay, /events/anniversary, /nbc-draw | /mail, /mail/settings, /support (Order Support), /events |
| Garage sale | /garage-sale, /garage-sale/:code (local storefront only) | /garage-sale, /garage-sale/new |
| Storefront | /home, /about, /sourcing, /brewguide, /blog, /wholesale, /rubasse, /fermentation-project, /impact (ROW), /legal/* | /settings/storefront, /settings/announcements, /settings/international-market, /settings/in-store-terminal, /settings/business-calendar |
| Platform | 404 page, boot splash, error boundary, market/locale switch | /signin, /settings/business-config (+ feature-flags), /settings/service-gating/*, /settings/logs, /settings/errors |

## Backend-only work (no screen in either app)

- Scheduled jobs (`src/jobs/`): payments (accounting sync, expiry sweep, Flip pending sweep, refund recovery, settlement sync), shipping sweeps, order reconciliation, stock and staff notifications, inventory audit sweep, harvest rollover, product cost, support ingestion, webmail, geoip refresh, print retention.
- Webhooks (`src/routes/internal/`): Xendit, Stripe, Flip, DOKU, DANA, Ship, GoSend, Sentral, BCA / BTN QR callbacks.
- Migrations (`drizzle/migrations`) and the separate `909-ship-api` service.

## Ambiguous: ask Rifti

- Brew and Coffee pages (/brew/* studio, live, history; /coffee/you, /coffee/passport/:code)
- Order Support (/support): sits under the BO Mail menu but is about orders
- Stock alerts: BO menu puts them under Products, path is /inventory/stock-alerts
- Wholesale: spread across FO apply page, BO applications and BO minimums
- Operations insights: /insights/fulfillment, /insights/inventory
- Refunds: /refunds/pending, /approvals
- Pre-orders: BO /preorders, no FO route found
- Emails customers receive (order confirmations, stock alerts)

## Decided cases

(Rifti adds one line per decision: screen or request -> list, Area.)
