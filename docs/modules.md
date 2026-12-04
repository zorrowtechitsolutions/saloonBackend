# Modules

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-25

A module is a feature area. Each module lives inside one service. Salon-owned data in every module is separated by `salon_id` (see [architecture.md](./architecture.md), section 4). The Super Admin's limited write access is described in architecture.md, section 5.

## Module Map

| # | Module | Service | Super Admin access |
|---|---|---|---|
| 1 | Authentication | identity-user-service | None |
| 2 | Users and Roles | identity-user-service | View users. Edit role permissions |
| 3 | Staff Management | identity-user-service | View |
| 4 | Customer Management | identity-user-service | View |
| 5 | Service Management | salon-operations-service | View |
| 6 | Appointment Management | salon-operations-service | View |
| 7 | Schedule Management | salon-operations-service | View |
| 8 | Billing and Payments | billing-promotions-service | View |
| 9 | Offer Management | billing-promotions-service | View |
| 10 | Inventory Management | inventory-analytics-service | **Full control** |
| 11 | Reports and Metrics | inventory-analytics-service | View |
| 12 | Notification Management | engagement-service | View |
| 13 | Review and Rating | engagement-service | View |
| 14 | Referral and Coins | billing-promotions-service | **Full control** |
| 15 | Salon Management | identity-user-service | View |
| 16 | Subscription | billing-promotions-service | **Full control** |
| 17 | Advertisement | engagement-service | **Full control** |

---

## 1. Authentication
- **Purpose:** Verify who the user is.
- **Features:** Register (customer, optional referral code), login, logout, refresh token, change and reset password. The token carries role and salon.
- **Depends on:** Redis (refresh tokens), engagement-service (reset emails).
- **Publishes:** `user.created`.

## 2. Users and Roles
- **Purpose:** Control what each user may do.
- **Features:** Roles (Super Admin, Admin, Staff, User). Permissions per role, which the Super Admin can edit for the Admin, Staff and User roles. The Super Admin role is locked. Super Admin accounts are created by a seed script.
- **Depends on:** None.

## 3. Staff Management
- **Purpose:** Manage the employees of a salon.
- **Features:** Create and update staff for the Admin's own salon, specializations, working hours, activate or deactivate.
- **Depends on:** Users and Roles, Salon Management.

## 4. Customer Management
- **Purpose:** Keep customer records.
- **Features:** Customer profile (one account for all salons), contact details, unique referral code, referred-by link, and a per-salon customer list (visits and last visit) shown to that salon's Admin and Staff.
- **Depends on:** Users and Roles. The per-salon list comes from `appointment.completed` events.

## 5. Service Management
- **Purpose:** Let each salon define what it offers.
- **Features:** The salon's Admin creates, updates and deactivates services with price, duration and category. Public list of a salon's services.
- **Depends on:** Salon Management (salon must be active).

## 6. Appointment Management
- **Purpose:** Handle bookings.
- **Features:** Check available slots, book, reschedule, cancel, update status (booked, confirmed, completed, cancelled, no-show), late-cancellation flag, per-salon no-show block and Admin unblock.
- **Depends on:** Service Management, Schedule Management, identity-user-service (customer and stylist IDs, salon status).
- **Publishes:** `appointment.booked`, `appointment.cancelled`, `appointment.completed`.

## 7. Schedule Management
- **Purpose:** Track when stylists are available.
- **Features:** Weekly working hours, days off, blocked time slots.
- **Depends on:** Staff Management (stylist IDs, checked against the salon).

## 8. Billing and Payments
- **Purpose:** Charge customers and record money received.
- **Features:** Generate invoice, apply offer or coupon, apply coins, record payment (Cash, Card, UPI) with who received it, invoice PDF stored in Spaces.
- **Depends on:** Offer Management, Referral and Coins. Listens to `appointment.completed`.
- **Publishes:** `payment.received`.

## 9. Offer Management
- **Purpose:** Let each salon run discounts and promotions.
- **Features:** Create offers and coupon codes for the Admin's own salon, validate coupons, track redemptions.
- **Depends on:** None.
- **Publishes:** `offer.redeemed`.

## 10. Inventory Management
- **Purpose:** Manage Zorrow's product stock that salons can order from.
- **Features:** Super Admin: categories, products, stock levels and adjustments, suppliers, restock orders, processing salon product orders, low-stock alerts. Salon Admin: view products and stock, place and cancel product orders. Salon Staff: view products and stock.
- **Depends on:** None.
- **Publishes:** `stock.low`, `product_order.placed`, `product_order.status_changed`.

## 11. Reports and Metrics
- **Purpose:** Business insight for each salon and for Zorrow.
- **Features:** Salon reports (revenue, appointment counts, stylist performance) for the Admin. Platform reports (new customers, new salons, active salons, revenue, subscription income, coins credited and redeemed, coin reimbursements) for the Super Admin. Built from events and stored as read-only data.
- **Depends on:** Events from all other services.

## 12. Notification Management
- **Purpose:** Contact customers, salon owners, staff and the Zorrow team.
- **Features:** SMS and email sending, shared templates with the salon name inserted (templates are part of the system), delivery logs, real-time alerts to the booked salon's team (Socket.IO).
- **Depends on:** Events from other services.

## 13. Review and Rating
- **Purpose:** Collect customer feedback.
- **Features:** Submit a review after a completed appointment, star rating, reviews published immediately, public reviews per salon, average rating per salon and stylist. No moderation in version 1.
- **Depends on:** `appointment.completed` (to allow a review).
- **Publishes:** `review.submitted`.

## 14. Referral and Coins
- **Purpose:** Reward customers for bringing in new customers and for booking. Controlled by the Super Admin.
- **Features:**
  - Referral tracking (`pending`, `rewarded`, `rejected`) and rejection of suspicious referrals.
  - One coin wallet per customer, usable at any salon.
  - Referral reward: referrer 10 coins, new customer 5 coins, after the new customer's first qualifying paid booking.
  - Booking reward: 2% of the amount paid, credited when the invoice is paid.
  - Coin redemption on invoices (limited share of the bill, never on the invoice that earned them).
  - Full coin transaction history.
  - Super Admin settings for reward amounts, earn percent, coin value, redeem limit and minimum invoice, and manual coin adjustments with a reason.
  - Monthly coin reimbursement statements: Zorrow repays each salon the rupee value of coins used there.
- **Depends on:** Customer Management (referral code and referred-by link), Billing and Payments (invoice discount). Listens to `user.created` and `appointment.completed`.
- **Publishes:** `coins.credited`, `coins.redeemed`, `coin_reimbursement.generated`, `coin_reimbursement.paid`.

## 15. Salon Management
- **Purpose:** Run the multi-salon platform without manual approval.
- **Features:** A logged-in user registers a salon and becomes its Admin. Status is set automatically from subscription events (`awaiting_subscription`, `active`, `expired`). Salon profile (name, address, contact, logo) edited by its Admin. Public salon list and search for active salons. The Super Admin can only view.
- **Depends on:** Users and Roles, Subscription (events).
- **Publishes:** `salon.registered`, `salon.status_changed`.

## 16. Subscription
- **Purpose:** Zorrow's income. Each salon pays a monthly fee to stay active.
- **Features:** Super Admin manages plans (Basic at launch) and records a salon's payment, which starts or extends the period. A payment can be corrected or voided with a reason. Daily job expires finished subscriptions. Reminders 7 days and 1 day before the end. The salon's Admin views their current subscription and history.
- **Depends on:** Salon Management (events).
- **Publishes:** `subscription.activated`, `subscription.expiring`, `subscription.expired`.

## 17. Advertisement
- **Purpose:** Let Zorrow promote offers and news inside the app.
- **Features:** Super Admin creates, edits, schedules, pauses and ends banners (title, image in Spaces, link, dates, optional city). Customers see active banners. Salons cannot create ads.
- **Depends on:** None.