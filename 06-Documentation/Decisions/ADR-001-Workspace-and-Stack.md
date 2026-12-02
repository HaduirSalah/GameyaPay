# Decision Record 001 — Project workspace and proposed stack

**Status:** Proposed — pending user approval  
**Date:** 2026-12-02

## Context
The project needs one organized workspace connecting the product prototype, mobile app, backend, admin dashboard, database, documentation and tests.

## Proposal
- Vue 3 + Ionic + Capacitor for Android/iOS.
- ASP.NET Core Web API for backend.
- SQL Server for persistence.
- Vue 3 for admin dashboard.

## Consequences
- Shared TypeScript/Vue skills can be reused across mobile and admin.
- Backend and database remain separate deployable components.
- The HTML prototype remains a reference artifact, not production code.

## Security / compliance notes
The MVP records external transfer details and evidence; it does not hold customer funds. Regulatory, legal and payment-provider requirements must be reviewed before any public financial launch.
