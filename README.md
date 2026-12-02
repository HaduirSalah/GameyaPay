# GameyaPay — Project Workspace

This is the single workspace for the GameyaPay product. Keep product decisions, screen flows, source code, database design, tests and deployment notes connected here.

## Product scope
- Egypt-focused Arabic cooperative savings-circle app.
- Mobile clients: Android and iOS.
- Separate admin dashboard.
- MVP transfers are external (e.g. InstaPay / e-wallet); the app records transfer claims and review outcomes. It does not hold user funds or collect wallet credentials/OTPs.
- A submitted receipt is **not** proof that funds arrived. Payment is confirmed only after the authorized reviewer verifies receipt.
- Recipient details are fixed for the active payment period. Changes apply to future periods only.

## Workspace map
| Folder | Purpose |
|---|---|
| `01-Product` | Requirements, screen inventory, user flows and clickable HTML prototype |
| `02-Mobile-App` | Vue 3 + Ionic + Capacitor mobile application |
| `03-Backend` | ASP.NET Core Web API and automated tests |
| `04-Admin-Dashboard` | Vue 3 admin interface |
| `05-Database` | SQL schema, migrations and seed/reference data |
| `06-Documentation` | Architecture, API contracts and decision records |
| `07-Testing` | Test cases and end-to-end scenarios |
| `08-Deployment` | Environment and release/deployment notes |
| `09-Assets` | Brand assets and exported design references |

## Working rules
1. The HTML prototype is a product reference, not the production app.
2. Each screen must map to a user flow, API contract and data entities where applicable.
3. Record decisions before changing business rules.
4. Never store passwords for wallets, OTPs, card data or payment credentials.
5. Do not mark a payment paid merely because a receipt was uploaded.
6. Keep secrets in local environment variables / secret stores; never commit them.
7. Use fake/sample data in development and label it clearly.
8. Update `PROJECT_STATUS.md` whenever a milestone changes.

## Proposed stack
- Mobile: Vue 3 + Ionic Vue + Capacitor
- Admin: Vue 3
- Backend: ASP.NET Core Web API
- Database: SQL Server
- API documentation: OpenAPI/Swagger
- Testing: backend unit/integration tests + mobile/admin flow tests

These are proposed implementation choices and can be adjusted before coding begins.
