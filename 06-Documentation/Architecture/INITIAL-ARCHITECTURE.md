# Initial Architecture

```text
                  +-------------------------+
                  |       Admin Vue 3       |
                  +------------+------------+
                               |
                               | HTTPS / JSON
+----------------------+       v       +----------------------+
| Vue 3 + Ionic Mobile | <-----------> | ASP.NET Core Web API |
|      Capacitor      |               +----------+-----------+
+----------------------+                          |
                                                  | EF Core / SQL
                                                  v
                                       +----------------------+
                                       |     SQL Server       |
                                       +----------------------+
```

## Main backend modules (proposed)
- Identity & Access
- User Profiles
- KYC
- Circles
- Memberships & Invitations
- Turns / Schedules
- Payment Instructions
- Payment Proofs & Reviews
- Payouts
- Notifications
- Complaints & Disputes
- Admin & Audit Log

## Important business invariants
- Payment recipient is determined by the circle's configuration and locked for the current period once it begins.
- A payment proof is a claim awaiting review, not a confirmed payment.
- Payment status transitions must be validated server-side and audited.
- A user can only access circles and records permitted by their membership and role.
- KYC images and personal data require restricted access and a retention policy.
