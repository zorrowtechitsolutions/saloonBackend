# Architecture

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-25

## 1. Overview

The backend is a set of **5 microservices** behind a single **API gateway**. It is one platform shared by many salons. Each service owns its own PostgreSQL database and exposes a REST API. Services talk to each other through RabbitMQ events (asynchronous) or, when a direct answer is needed, through the other service's API (synchronous).

```text
                 Client apps (web / mobile)
                            │
                            ▼
                ┌──────────────────────┐
                │ API Gateway (Nginx)  │
                └──────────┬───────────┘
      ┌──────────┬─────────┼──────────┬──────────────┐
      ▼          ▼         ▼          ▼              ▼
 identity-   salon-     billing-   inventory-    engagement-
 user        operations promotions analytics     service
 service     service    service    service
      │          │         │          │              │
      ▼          ▼         ▼          ▼              ▼
   DB (PG)    DB (PG)   DB (PG)    DB (PG)        DB (PG)

        All services publish and consume events through RabbitMQ
        Redis is used for caching and sessions
```

## 2. Services

| Service | Responsibility |
|---|---|
| `api-gateway` | Single entry point. Routes requests, terminates HTTPS |
| `identity-user-service` | Authentication, users, roles and role permissions, salons (status set automatically from subscription events), staff and customer profiles, salon-customer links |
| `salon-operations-service` | Services (controlled by salons), appointments,categories |
| `billing-promotions-service` | Invoices, payments, offers, coupons, referrals, coin wallets and settings, **subscription plans and salon subscriptions**, **coin reimbursements** |
| `inventory-analytics-service` | **Platform inventory** (,products, stock, suppliers, restock orders, salon product orders), salon and platform reports |
| `engagement-service` | Notifications, templates, reviews, **advertisement banners** |

## 3. Technology

| Concern | Choice |
|---|---|
| Runtime / language | Node.js, TypeScript, Express.js |
| Database / ORM | PostgreSQL, Sequelize |
| Messaging | RabbitMQ |
| Cache / sessions | Redis |
| Real-time | Socket.IO |
| Authentication | JWT, bcrypt |
| File storage | DigitalOcean Spaces |
| Hosting / containers | DigitalOcean, Docker, Docker Compose |
<!-- 
## 4. Multi-Salon Design (Tenancy)

| Topic | Decision |
|---|---|
| Model | Shared database and shared tables per service. Every salon-owned table has a `salon_id` column |
| Why | Cheapest and simplest for a startup: one deployment, one migration, one backup for all salons |
| Trade-off | Isolation depends on code discipline and tests. A very large salon can be moved to its own database later if needed |
| Tenant source | Admin and Staff: `salonId` in the JWT. Customers: `salonId` in the URL or body, checked against an active salon. Super Admin: no salon, uses `/admin` routes |
| Enforcement | A `tenant` middleware in every service sets `req.salonId`. Models apply a default `salon_id` filter. For Admin and Staff, any `salonId` in the request body is ignored |
| Other salon's data | Returns `404 Not Found`, never `403`, so the record's existence is not revealed |
| Salon status | Before a booking, `salon-operations-service` confirms the salon is `active` through `identity-user-service`. The answer is cached in Redis and cleared when a `salon.status_changed` event arrives |
| Stylist check | Before a schedule or booking is saved, `salon-operations-service` confirms the stylist belongs to the salon through `identity-user-service` (cached) |
| Indexes | `salon_id` is the first column in composite indexes on salon-owned tables |
| Cache keys | Per-salon cache keys are prefixed with the salon ID |
| Testing | Every salon-scoped endpoint has a Postman test showing that salon A cannot read or change salon B |

Global (not tied to a salon): customers and Super Admins, roles and permissions, referrals, coin wallets and settings, subscription plans, advertisements, inventory, notification templates. -->




## 4. Multi-Salon Design (Tenancy)

This section explains how the system keeps data separate when many salons use the same app.

| Topic | Simple meaning |
|---|---|
| **Model** | All services use the **same database and same tables**. Every table that belongs to a salon has a `salon_id` column. |
| **Why** | This is the cheapest and simplest choice for a startup: one deployment, one migration, and one backup for all salons. |
| **Trade-off** | Data separation depends on careful coding and good tests. A very large salon can later be moved to its own database if needed. |
| **Where the salon ID comes from** | **Admin and Staff:** from the JWT (`salonId`). **Customers:** from the URL or request body, and the system checks that the salon is active. **Super Admin:** not tied to a salon; uses `/admin` routes. |
| **How it is enforced** | Every service has a `tenant` middleware that sets `req.salonId`. Models automatically filter by `salon_id`. For Admin and Staff, any `salonId` in the request body is ignored. |
| **Other salon’s data** | The system returns `404 Not Found`, never `403`, so it does not reveal whether the record exists. |
| **Salon status check** | Before a booking, `salon-operations-service` checks with `identity-user-service` that the salon is `active`. The answer is cached in Redis and cleared when a `salon.status_changed` event arrives. |
| **Stylist check** | Before saving a schedule or booking, `salon-operations-service` checks with `identity-user-service` that the stylist belongs to that salon. This is cached. |
| **Indexes** | `salon_id` is the first column in composite indexes on salon-owned tables. |
| **Cache keys** | Cache keys for each salon start with the salon ID. |
| **Testing** | Every salon-scoped endpoint has a Postman test proving that salon A cannot read or change salon B’s data. |

**Global things (not tied to one salon):** customers, Super Admins, roles and permissions, referrals, coin wallets and settings, subscription plans, advertisements, inventory, and notification templates.



## 5. Super Admin Access Control

The Super Admin is a platform operator with **limited write access**. A `superAdminPolicy` middleware in every service enforces this with a default-deny rule:

1. For a `super_admin` token, `GET` requests are allowed on the view routes under `/admin`.
2. Any `POST`, `PUT` or `DELETE` from a `super_admin` is allowed **only** if the route is on the allow-list below.
3. Everything else returns `403 Forbidden`, including every create, edit, approve, reject, suspend or delete action on salons.
4. New Super Admin write routes must be added to this list and to `business-rules.md` in the same pull request.

| Service | Super Admin write routes (allow-list) |
|---|---|
| identity-user-service | Role permissions (Admin, Staff and User roles only) |
| billing-promotions-service | Subscription plans, salon subscription payments (record, update, void), coin settings, coin adjustments, referral rejection, coin reimbursement payment |
| inventory-analytics-service | Product categories, products, stock adjustments, suppliers, restock orders, salon product order status |
| engagement-service | Advertisement banners |

Views by the Super Admin of salon and customer data are written to an audit log (who, what, when).

## 6. Service Internal Structure

Every service uses the same layout:

```text
services/<domain-service>/
├── config/  models/  migration/
├── src/
│   ├── config/  controllers/  models/  routes/  middleware/
│   ├── validations/  services/  events/  utils/
│   ├── app.ts
│   └── server.ts
├── Dockerfile  package.json  tsconfig.json  .sequelizerc
```

Request flow: `routes → middleware (auth, role, superAdminPolicy, tenant) → controllers → services → models → database`

## 7. Communication Rules

1. A service never reads another service's database.
2. Use an **API call** when the caller needs an immediate answer (for example, billing asks operations for appointment details).
3. Use an **event** when something happened and other services react (for example, `payment.received`).
4. Tables reference other services' records by ID only, with no database foreign key.
5. Each service keeps its own copy of the event fields it needs. There is no shared code folder.
6. Every event about a salon-owned record carries `salonId`.

## 8. Events

| Event | Published by | Consumed by | Purpose |
|---|---|---|---|
| `user.created` | identity-user | engagement, billing-promotions | Welcome message. Create referral record and coin wallet (includes `referredByUserId` when a referral code was used) |
| `salon.registered` | identity-user | engagement, inventory-analytics | Tell the owner to subscribe. Platform metrics |
| `subscription.activated` | billing-promotions | identity-user, engagement | Set the salon `active`. Notify the owner |
| `subscription.expiring` | billing-promotions | engagement | Reminders 7 days and 1 day before the end date |
| `subscription.expired` | billing-promotions | identity-user, engagement | Set the salon `expired`. Notify the owner |
| `salon.status_changed` | identity-user | salon-operations, engagement, inventory-analytics | Clear cached salon status. Platform metrics |
| `appointment.booked` | salon-operations | engagement, inventory-analytics | Confirmation, metrics |
| `appointment.cancelled` | salon-operations | engagement, inventory-analytics | Cancellation notice, metrics |
| `appointment.completed` | salon-operations | billing-promotions, inventory-analytics, identity-user | Create invoice, metrics, update the salon's customer list and visit history |
| `payment.received` | billing-promotions | engagement, inventory-analytics | Receipt, revenue report |
| `offer.redeemed` | billing-promotions | inventory-analytics | Offer reporting |
| `coins.credited` | billing-promotions | engagement, inventory-analytics | Notify customers (referral and booking coins), coin reporting |
| `coins.redeemed` | billing-promotions | inventory-analytics | Coin usage reporting |
| `coin_reimbursement.generated` | billing-promotions | engagement, inventory-analytics | Tell the salon's Admin a statement is ready |
| `coin_reimbursement.paid` | billing-promotions | engagement, inventory-analytics | Tell the salon's Admin it was paid |
| `stock.low` | inventory-analytics | engagement | Alert the Super Admin |
| `product_order.placed` | inventory-analytics | engagement | Alert the Super Admin |
| `product_order.status_changed` | inventory-analytics | engagement | Tell the salon's Admin |
| `review.submitted` | engagement | inventory-analytics | Salon and stylist rating metrics |

### Event message shape

```json
{
  "event": "appointment.completed",
  "id": "uuid",
  "occurredAt": "2026-11-24T10:30:00Z",
  "data": { "salonId": 3, "appointmentId": 101, "customerId": 55, "stylistId": 7 }
}
```

## 9. Salon Lifecycle (no approval)

1. A person registers as a normal user and logs in.
2. They complete the salon registration. `identity-user-service` creates the salon with status `awaiting_subscription`, changes the user's role to `admin`, links the user to the salon and returns new tokens. It publishes `salon.registered`.
3. The Super Admin records the salon's Basic plan payment in `billing-promotions-service`. Billing creates an `active` subscription and publishes `subscription.activated`.
4. `identity-user-service` sets the salon `active` and publishes `salon.status_changed`. The salon is now visible to customers and can take bookings.
5. A daily job in billing finds subscriptions whose end date has passed, marks them `expired` and publishes `subscription.expired`. It also publishes `subscription.expiring` 7 days and 1 day before the end date.
6. `identity-user-service` sets the salon `expired`. A new recorded payment moves it back to `active`.


## 10. Referral and Coin Flow

1. A new customer registers with a referral code. `identity-user-service` saves `referred_by_user_id` and publishes `user.created`.
2. `billing-promotions-service` creates a `referrals` record with status `pending` and a coin wallet for the new customer.
3. The customer books and the salon completes the appointment. `appointment.completed` arrives and billing creates the invoice (status `pending`).
4. Before payment, the customer may apply coins from their wallet (up to the redeem limit). Coins are deducted and the invoice total is reduced.
5. Payment is recorded. When payments equal the total, the invoice becomes `paid` and billing does these things in one transaction:
   - credits booking coins to the customer ;
   - if the referral is `pending` and the invoice subtotal meets the minimum, credits **10 coins to the referrer** and **5 coins to the referred customer** and sets the referral to `rewarded`.
6. Billing publishes `coins.credited` and `payment.received`. Engagement notifies the customers.
7. The new coins can be used from the customer's next booking.

## 11. Coin Reimbursement Flow

1. A scheduled job runs after each month ends and creates one reimbursement statement per salon. The amount is the sum of `coins_discount` on that salon's paid invoices in the month. Billing publishes `coin_reimbursement.generated`.
2. The Super Admin pays the salon by UPI or bank, or offsets the amount against the salon's next subscription payment.
3. The Super Admin marks the statement `paid` with a reference. Billing publishes `coin_reimbursement.paid`.

## 12. Authentication and Authorization

1. The user logs in through `identity-user-service` and receives a JWT.
2. The client sends `Authorization: Bearer <token>` on every request.
3. Each service verifies the token in its `middleware/`, checks the role (RBAC), applies the Super Admin policy and sets the tenant.
4. The token carries `userId`, `role` and `salonId`. `salonId` is set for Admin and Staff, and empty for Super Admin and User. Refresh tokens are stored in Redis.
5. An Admin and Staff of an `expired` salon can still log in and see their history, but the salon cannot take new bookings.
6. Role permissions are stored in `identity-user-service` and cached in Redis. A change clears the cache.

## 13. Environments

| Environment | Branch | Compose file |
|---|---|---|
| Local | feature branches | `docker-compose.yml` |
| Demo | `demo` | `docker-compose.demo.yml` |
| Production | `production` | `docker-compose.prod.yml` |

Release flow: `feature/*` → `main` → `demo` → `production`. CI/CD pipelines live in `.github/workflows/`.

## 14. Backups

Scripts in `scripts/backup/` back up each database daily and upload the files to DigitalOcean Spaces. Backups are kept for 30 days. One backup covers every salon, which is part of the service Zorrow provides to salon owners.