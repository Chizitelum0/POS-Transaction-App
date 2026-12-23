# POS Transaction App Improvement Plan

This document records improvements needed in the current implementation. Priority means:

- **P0 — Release blocker:** required before exposing the app to real transactions or sensitive data.
- **P1 — High:** required for a dependable, supportable POS.
- **P2 — Medium:** improves maintainability, operations, or product completeness.
- **P3 — Low:** polish and future expansion.

## P0 — Security and data integrity

| Area | Improvement | Evidence and required outcome |
|---|---|---|
| Bootstrap administrator | Remove the hard-coded `CHIZITELUM` account and `pass123` password. Require a documented one-time bootstrap flow with environment variables or a CLI command, and force password change or setup before normal use. | `pos-backend/server.js` creates/promotes this account automatically. Rotate the credentials if any deployment has used them. |
| Authentication secret | Enforce startup validation for `JWT_SECRET` and provide an environment template. Generate unique secrets per environment and document rotation. | The backend already fails when `JWT_SECRET` is missing, but there is no `.env.example` and no secret policy or rotation process. |
| Cashier passwords | Raise the password minimum to a secure policy, reject weak passwords, support password reset, and prevent password values from appearing in logs or UI state longer than necessary. | The API currently accepts passwords of only four characters. |
| Authorization | Stop trusting a mutable `cashierName` supplied by the checkout client; derive the cashier identity from the authenticated user ID and snapshot it with the transaction. | `POST /api/transactions` accepts `cashierName` from the request body. |
| JWT storage | Replace browser `localStorage` token storage with a secure, short-lived HTTP-only cookie plus CSRF protection, or document and mitigate the XSS tradeoff if bearer tokens remain. | `client/pos/src/App.jsx` stores both the JWT and user object in `localStorage`. |
| CORS and HTTP hardening | Restrict CORS origins, add Helmet/security headers, limit JSON body size, disable verbose errors, and enforce HTTPS at the deployed edge. | The backend currently allows all origins with `cors()` and has no security-header middleware. |
| Brute-force protection | Add login rate limiting, account lockout or progressive delay, and generic authentication errors; include audit events for failures. | Login has no throttling or lockout. |
| Destructive seed endpoint | Remove `/api/items/seed` from normal builds or require explicit environment opt-in and confirmation. Never allow it to delete inventory silently. | The route deletes every item before inserting samples. |
| Checkout authority | Recalculate line prices and totals from server inventory for each sale. Ignore or reject client-submitted prices and totals. | The API accepts `totalAmount` and item prices from the browser. |
| Checkout atomicity | Use a MongoDB replica-set/Atlas transaction to reserve stock and save the transaction together. Replace manual decrement-and-rollback logic. | Stock can be decremented while another failure or process crash prevents a complete rollback. |
| Stock and product concurrency | Add stock guards, product IDs, and item snapshots. Prevent duplicate names from representing the wrong product. | Checkout identifies and decrements inventory by item name; duplicate names are possible. |
| Model constraints | Add uniqueness and constraints for product names, positive integer stock, positive prices, valid quantities, and non-negative totals. Store currency in a transaction-safe format or integer minor units. | Mongoose schemas currently allow duplicate names and weakly constrain transaction fields. |
| Dependency vulnerabilities | Upgrade affected backend dependencies and regenerate lockfiles. Rerun `npm audit` in CI. | Backend `npm audit --omit=dev` currently reports vulnerabilities, including critical findings in direct/transitive MongoDB/Mongoose dependencies. |

## P1 — Correctness and POS operations

| Area | Improvement | Evidence and required outcome |
|---|---|---|
| Transaction lifecycle | Reject duplicate submissions, add idempotency keys, and return the persisted server-calculated receipt. | A retry or browser duplicate request can create repeated sales or leave receipt state uncertain. |
| Inventory management | Add edit, delete/retire, SKU/barcode, category, cost price, supplier, and low-stock fields and APIs. Deletion should preserve historical transaction line integrity. | The current app only lists and creates products. |
| Stock adjustments | Add stock-in, stock-out, write-off, count, and adjustment APIs with reasons and audit trails. | There is no way to reconcile stock after damage, correction, return, or supplier receipt. |
| Returns and voids | Implement return, refund, and void workflows that restore stock and preserve original transaction references and authorization records. | Transactions are currently append-only with no reversal model. |
| Payment handling | Support cash tendered, change due, split payments, payment methods, and server-calculated change. | The checkout stores only a total amount. |
| Discounts and taxes | Support line/cart discounts, tax rules, rounding, and accounting totals; determine NGN rounding and tax behavior explicitly. | The current receipt and total calculation have no discount or tax model. |
| Date and timezone reporting | Accept validated date ranges and explicit timezone/business-day settings. Prevent invalid dates and DST or server-local-time bugs. | Transaction/report endpoints parse browser-independent dates and use server-local day boundaries. |
| Transaction history | Add pagination, server-side date/cashier filters, stable sorting, export, and large-dataset protections. | History loads every matching transaction into one response. |
| Daily reports | Aggregate with MongoDB pipelines, include net sales, refunds, discounts, tax, and cashier breakdown. | Reports currently fetch full documents and sum a JavaScript field. |
| Receipt printing | Fix the popup flow, so the existing popup is the one populated and printed. Persist business configuration securely in the backend and include legal/tax details. | `printReceipt()` opens a separate window from the one opened in `Dashboard.jsx`, leaving possible popup problems. |
| Offline behavior | Add explicit offline detection and queue or block checkout while unavailable. Never imply a sale succeeded before server confirmation. | Network failures are shown as generic errors; no offline state or durable queue exists. |
| Decimal arithmetic | Use integer minor units or a decimal library throughout client, API, and database calculations. | Floating-point JavaScript and MongoDB `Number` values can introduce rounding problems. |
| Accounting integrity | Add immutable sales lines and IDs for inventory products, user IDs, sequence numbers, and audit events. | Transactions contain item names/prices but no user IDs or complete immutable product references. |

## P1 — Reliability and operations

| Area | Improvement | Evidence and required outcome |
|---|---|---|
| Automated testing | Add unit, integration, and end-to-end tests for login, RBAC, stock guards, checkout rollback/atomicity, reports, receipt data, and unauthorized access. | No test script or test suite exists. |
| CI/CD | Add GitHub Actions for install, lint, build, tests, dependency audit, secret scanning, migration checks, and deploy gating. | No workflow configuration exists in the repository. |
| API validation | Adopt a schema validator for every request and centralize consistent error/status responses. Validate ObjectIds, dates, numeric types, lengths, and unknown fields. | Validation is implemented ad hoc in route handlers. |
| Error handling | Add centralized error middleware and structured logging with correlation/request IDs. Remove stack details from public responses. | Errors are handled in each route and some responses contain only generic messages. |
| Health and lifecycle | Add `/health` or `/ready` endpoints, graceful shutdown, and startup dependency checks. | There is no health endpoint or graceful shutdown handling. |
| Configuration | Split environment configuration by environment, validate required variables at startup, and add `.env.example`. | Configuration is direct `process.env` access. |
| Database operations | Add indexes for users, item names/SKUs, timestamps, cashier IDs, and report queries. Add migration tooling and seed safeguards. | Models do not define indexes or a migration strategy. |
| Backups and recovery | Define backup, restore, retention, recovery-point objectives, and disaster-recovery tests. | No operational data protection process is documented in the repository. |
| Monitoring | Add metrics, application logs, database/host alerts, receipt failure tracking, and uptime monitoring. | No telemetry or alerting is implemented. |

## P2 — Maintainability and UX

| Area | Improvement | Evidence and required outcome |
|---|---|---|
| Component quality | Remove unused imports/parameters and add focused hooks/context/state selectors; keep feature modules small and testable. | Oxlint currently reports unused imports/parameters and one purity warning. |
| Session and routing | Add protected route state, session expiry UI, activity timeout, refresh behavior, and a single logout/session recovery path. | Login state is based only on localStorage and navigation is a local string state. |
| Accessibility | Add keyboard workflows, modal focus trapping/restoration, live alerts, accessible table labels, and complete color contrast checks. | Modal and cart controls have limited accessibility semantics. |
| Responsive UI | Test and improve portrait, mobile, tablet, and small terminal layouts; prevent horizontal overflow. | The layout is custom CSS and has not been documented or tested across viewport sizes. |
| Loading and stale state | Centralize loading/error state and stale inventory refresh. Add optimistic locking or refetch after checkout. | Dashboard and App manage state independently. |
| Currency and localization | Centralize NGN formatting and locale/timezone settings. Add configurable currency metadata and locale-aware inputs. | Currency formatting is currently a small utility plus hard-coded UI assumptions. |
| Permissions | Add server/UI role definitions and an authorization matrix. Enforce permission checks on every route, not just frontend visibility. | Roles are currently only `Admin` or `Cashier`; the server checks a subset of routes. |
| API documentation | Document exact validation, error schemas, idempotency behavior, status codes, and versioning. Generate OpenAPI/Swagger documentation. | Existing Markdown API docs do not describe a machine-readable contract or every validation edge case. |
| Developer setup | Rename and standardize directories/scripts, add root workspace scripts or Docker Compose, and add setup/troubleshooting automation. | Current docs contain `pos-app` references although the directory is `pos-backend`; setup requires manual dependency installs. |
| Build and deployment | Add Docker images, release configuration, database migration startup policy, environment-specific builds, and rollback procedures. | No container or deployment automation is present. |
| Code cleanup | Remove or clearly separate demo seed data, unused imports, ineffective dynamic imports, and incomplete placeholders. | Oxlint/build output identifies cleanup items. |

## P2 — Product and reporting completeness

| Area | Improvement | Evidence and required outcome |
|---|---|---|
| Cashier administration | Add list, disable, password reset, role edit, and audit actions for accounts. | The only account action is cashier creation. |
| Sales reporting | Add shift/day/month/export views, cashier and payment breakdowns, canceled/returned sales, top products, and low-stock reports. | Only a server-local today's sales total and count are shown. |
| Inventory alerts | Add reorder points and low/out-of-stock notifications. | The UI only marks or prevents sale of out-of-stock items. |
| Data retention | Define retention, export, archival, deletion, and audit policies for sales and personal data. | No retention or privacy policy is implemented. |

## P3 — Future capabilities

| Area | Improvement |
|---|---|
| Multi-store | Add tenant/store/location models, scoped inventory, users, reports, and printers. |
| Hardware | Integrate barcode scanners, serial POS printers, cash drawers, scales, and card terminals through explicit hardware adapters. |
| Integrations | Add optional accounting, e-commerce, supplier, tax, and payment-provider integrations. |
| Multi-device | Reconcile carts and inventory across terminals, with server-authoritative state and conflict handling. |
| Notifications | Add configurable WhatsApp/SMS/email receipts and operational alerts only through approved integrations. |
| Internationalization | Add localized labels, number formats, currencies, and accessible right-to-left layouts where needed. |

## Suggested implementation order

1. Remove and rotate the bootstrap administrator credentials.
2. Upgrade dependencies and establish automated security/dependency checks.
3. Make checkout server-authoritative and use MongoDB transactions.
4. Add RBAC, secure sessions, request validation, rate limiting, and audit logs.
5. Add test coverage and CI before further feature work.
6. Add pagination, reports, payments, returns, and inventory administration.
7. Implement deployment, backups, monitoring, and hardware/offline operations.
