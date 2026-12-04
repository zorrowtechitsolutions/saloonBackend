# Development Plan

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-25

This plan lists the phases in build order. Phases 1 to 3 reflect the project status in the README. Phases 4 to 12 are a proposed order: set dates and owners with the team.

## Overview

| Phase | Name | Status |
|---|---|---|
| 1 | Planning and scope | Done |
| 2 | Architecture and design | Done |
| 3 | Documentation (this set) | In progress |
| 4 | Platform foundation | Planned |
| 5 | Identity, roles and salons | Planned |
| 6 | Salon operations | Planned |
| 7 | Billing, payments, offers and subscription | Planned |
| 8 | Referral, coins and reimbursement | Planned |
| 9 | Engagement and advertisements | Planned |
| 10 | Inventory and reports | Planned |
| 11 | Testing and hardening | Planned |
| 12 | Demo, launch and salon onboarding | Planned |

## Phase 3 – Documentation
- [ ] Confirm business values with Zorrow management (see Open Decisions below)
- [ ] Review and approve the seven docs and the README
- [ ] Create the Postman collection folder `docs/postman/`

## Phase 4 – Platform foundation
- [ ] Repository structure, Docker Compose files, `.env.example`
- [ ] API gateway (Nginx) with routing to the five services and `/health`
- [ ] Shared service template: folder layout, TypeScript strict mode, error format, logging
- [ ] Auth middleware, role middleware, **`superAdminPolicy` middleware (default-deny allow-list)** and **tenant middleware** (`req.salonId` from the token)
- [ ] Audit log helper for Super Admin views of salon and customer data
- [ ] RabbitMQ and Redis wiring, event publisher and consumer helpers with retry
- [ ] CI pipeline in `.github/workflows/`
- [ ] Backup scripts in `scripts/backup/`

## Phase 5 – Identity, roles and salons
- [ ] Roles, permissions, users (with `salon_id`), seed script for the Super Admin account
- [ ] Register, login, refresh, logout, password reset
- [ ] Role permissions APIs for the Super Admin (Super Admin role locked)
- [ ] Salon registration by a logged-in user: create salon, change role to Admin, return new tokens
- [ ] Salon status driven by `subscription.activated` and `subscription.expired` events
- [ ] Salon profile, public salon list and search (active salons only)
- [ ] Super Admin view-only salon and user endpoints
- [ ] Staff management for the Admin's salon
- [ ] Customer profile, referral code generation, referred-by link, salon-customer list
- [ ] Events: `user.created`, `salon.registered`, `salon.status_changed`
- [ ] Tests: tenant isolation, and the Super Admin gets `403` on every salon write

## Phase 6 – Salon operations
- [ ] Services per salon (controlled by the Admin)
- [ ] Schedules and days off per stylist
- [ ] Slot search, booking, reschedule, cancel, status flow
- [ ] Booking limits, late cancellation flag, no-show block and unblock
- [ ] Salon status and stylist checks through identity-user-service (cached)
- [ ] Events: `appointment.booked`, `appointment.cancelled`, `appointment.completed`

## Phase 7 – Billing, payments, offers and subscription
- [ ] Invoice creation from `appointment.completed`
- [ ] Payments (Cash, Card, UPI) with `received_by`
- [ ] Offers, coupons, validation, redemption records per salon
- [ ] Invoice PDF stored in Spaces
- [ ] Subscription plans (Super Admin CRUD) and the Basic plan seed
- [ ] Record, update and void a salon's subscription payment
- [ ] Daily job: expire subscriptions and send expiring events (7 days and 1 day)
- [ ] Admin view of own subscription and history
- [ ] Events: `payment.received`, `offer.redeemed`, `subscription.activated`, `subscription.expiring`, `subscription.expired`

## Phase 8 – Referral, coins and reimbursement
- [ ] Coin wallet created from `user.created`, `referrals` record created as `pending`
- [ ] Coin settings (Super Admin) with defaults: 10 / 5 coins, 2% earn, 1 coin = ₹1, 20% redeem limit, ₹200 minimum
- [ ] Apply coins to an invoice with all limits (balance, 20% cap, not on the earning invoice)
- [ ] On invoice `paid`: booking coins and referral rewards in one database transaction
- [ ] Referral fraud checks: own code, existing customer, same phone, minimum invoice
- [ ] Super Admin referral rejection and coin adjustment with reason
- [ ] Coin reversal and refund when an invoice is cancelled
- [ ] Monthly job: create coin reimbursement statements per salon
- [ ] Super Admin marks a statement paid. Admin views own statements
- [ ] Events: `coins.credited`, `coins.redeemed`, `coin_reimbursement.generated`, `coin_reimbursement.paid`
- [ ] Tests for every coin rule, including concurrent redemptions

## Phase 9 – Engagement and advertisements
- [ ] Notification templates with `{{salon_name}}`, SMS and email sending, retries
- [ ] Event-driven notifications (bookings, coins, subscription, reimbursement, product orders, low stock)
- [ ] Real-time alerts per salon (Socket.IO rooms by `salonId`)
- [ ] Reviews published immediately, public salon reviews, Super Admin view
- [ ] Advertisement banners: Super Admin CRUD, scheduling and status, public active banners (cached in Redis)

## Phase 10 – Inventory and reports
- [ ] Super Admin: categories, products, stock and movements, suppliers, restock orders
- [ ] Salon product orders: place, cancel, confirm, deliver (stock reserved on confirm)
- [ ] Low-stock alert to the Super Admin
- [ ] Event consumers for report tables and `platform_metrics`
- [ ] Salon reports for the Admin and platform reports for the Super Admin (view only)

## Phase 11 – Testing and hardening
- [ ] Full Postman collection passing in the demo environment
- [ ] Cross-salon access tests (salon A cannot read or change salon B)
- [ ] Super Admin policy tests: every write route outside the allow-list returns `403`
- [ ] Load test against the 500 ms target
- [ ] Security review: JWT, rate limits on login and registration, input validation
- [ ] Backup restore test

## Phase 12 – Demo, launch and salon onboarding
- [ ] Deploy to demo (`demo` branch) and review with Zorrow management
- [ ] Deploy to production (`production` branch)
- [ ] Onboard the first pilot salons and watch subscriptions and coin numbers
- [ ] Generate the first monthly coin reimbursement statements

## Open Decisions to Confirm

| Decision | Proposed value | Who confirms |
|---|---|---|
| Basic plan price and duration | [price], 30 days | Zorrow management |
| Subscription reminders | 7 days and 1 day before the end | Zorrow management |
| Referral reward | Referrer 10 coins, new customer 5 coins | Zorrow management |
| Booking reward | 2% of amount paid | Zorrow management |
| Coin value | 1 coin = ₹1 | Zorrow management |
| Redeem limit | 20% of invoice subtotal | Zorrow management |
| Minimum invoice for referral | ₹200 | Zorrow management |
| Coin reimbursement | Monthly, paid by Super Admin or offset against the subscription | Zorrow management |
| Inventory model | Zorrow's own stock that salons order from. Payment outside the app | Zorrow management |
| Booking limits | 1 hour minimum notice, 30 days ahead | Salon owners |
| Cancellation window | Free up to 2 hours before | Salon owners |
| No-show block | 3 no-shows at the same salon | Salon owners |

## Risks

| Risk | Mitigation |
|---|---|
| Data leaks between salons | Tenant middleware, default `salon_id` filter, mandatory cross-salon tests |
| Super Admin gains write access by mistake | Default-deny `superAdminPolicy`, allow-list in one place, tests for every write route |
| Fake referrals to farm coins | Same-phone check, minimum invoice, paid invoice required, Super Admin can reject and reverse |
| Coin cost grows too fast | Redeem cap, earn percent and rewards are settings that can be lowered at any time |
| Fake or low-quality salons go live with no approval | A salon appears only after it pays the subscription. Customers' reviews and ratings show quality. Revisit approval later if needed |
| Abusive reviews with no moderation | Reviews need a completed appointment. Add report-and-hide in a later version |
| Subscription payments recorded by hand can be late or wrong | Record with a reference, allow void with reason, plan a payment gateway later |