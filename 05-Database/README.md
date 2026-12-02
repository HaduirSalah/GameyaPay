# Database Design

Start with an ERD and data dictionary before creating migrations.

Proposed domains:
- Users, UserProfiles, UserSessions
- KycSubmissions, KycDocuments, KycReviews
- Circles, CircleSettings, CircleMembers, Invitations
- PaymentPeriods, TurnAssignments
- PaymentInstructions, PaymentProofs, PaymentReviews
- Payouts, PayoutConfirmations
- Notifications, Complaints, Disputes
- AdminRoles, AdminPermissions, AuditLogs

Do not store wallet passwords, OTPs, card credentials or other payment secrets.
