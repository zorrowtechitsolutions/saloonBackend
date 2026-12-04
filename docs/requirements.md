# Requirements

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-27

## 1. Purpose

Provide one shared backend platform for many salons. Each salon manages its services, staff, appointments, billing and offers. Customers use a single account to find salons, book, pay, earn rewards and review. Zorrow Tech operates the platform and earns a monthly subscription from each salon.

## 2. Business Model

| Topic | Decision |
|---|---|
| Model | Multi-salon platform (marketplace). One system, many salons |
| Salon owner benefit | No app to build, host, update or back up. Zorrow Tech maintains everything |
| Customer benefit | One account for all salons, reward coins, referral rewards |
| Zorrow income | Monthly subscription – **Basic plan at ₹49/month** per salon. No commission on bookings |
| Reward cost | Booking coins and referral cash are paid by Zorrow |
| Payment collection | Customers pay the salon by **Cash, PhonePe or GPay**. Subscription payments are recorded by the Super Admin |
| Joining – User | Anyone registers as a **User** first. They can book through a stylist or a salon |
| Joining – Admin (Salon) | A User creates a **shop** (salon) to become a Salon Admin |
| Joining – Admin (Freelance) | A User creates a **freelance profile** to operate as an independent stylist |
| Joining – Both | A User may create both a shop and a freelance profile; each switches them to Admin for that entity |
| Role switch | After creating a shop or freelance profile the system automatically upgrades the User's role to **Admin** for that entity. They retain the same account |
| Staff onboarding | Admin searches for a staff member by **phone number** and sends an **invitation notification**. The invited user must accept within **7 days**; expired invitations are cancelled |
| Referral | Old user earns **₹10 cash**, new user earns **₹5 cash**, credited after the new user **completes** their first booking |
| Booking coins | Every completed booking earns **1 coin** (Cash or GPay). **5 coins = ₹1** |
| Advertisements | Super Admin creates platform ads per shop (location-based by km radius). Salons can also create their own ads **after payment** |
| Platform content | Super Admin lists and manages global **Services**, **Categories** and **Amenities** that salons choose from |

## 3. User Roles

| Role | Description |
|---|---|
| Super Admin | Zorrow Tech team. Controls subscription plans and payments, advertisements, inventory, coin and referral rules, platform services/categories/amenities, and role permissions. **Views** everything else |
| Admin | Salon owner or freelance stylist. Created when a User registers a shop or freelance profile. Manages their own entity's profile, services, staff and offers. One Admin per shop/freelance profile in version 1 |
| Staff | Stylists and receptionists of one salon. Accepts an invitation from an Admin. Manages their schedule and appointments |
| User | Customer. One account works at every salon. Registers first, then optionally upgrades to Admin. Books appointments, pays, earns and uses coins, refers friends, leaves reviews |

> **Role promotion:** Every person starts as a **User**. They stay a User if they only book. They become an **Admin** after creating a shop or freelance profile (or both). They become a **Staff** member after accepting an Admin's invitation.

Admin and Staff are tied to exactly one salon/freelance entity and can never see another entity's data.

### Super Admin access

| Full control (create, view, update, deactivate) | View only |
|---|---|
| Subscription plans and salon subscriptions | Salons |
| Advertisements | Users, staff and customers |
| Inventory (categories, products, stock, suppliers, restock orders, salon product orders) | Services, schedules and appointments |
| Coins (settings, adjustments, reimbursements) | Invoices, payments, offers and coupons |
| Referrals (settings, reject fraud) | Reviews, notifications and templates |
| Role permissions (Admin, Staff and User roles) | Reports |

## 4. Functional Requirements

### 4.1 Identity and Users (FR-ID)
- FR-ID-1: Users can register, log in and log out.
- FR-ID-2: The system issues JWT access tokens and refresh tokens. The token carries the user's role and, for Admin and Staff, the entity (salon or freelance).
- FR-ID-3: Access to every endpoint is controlled by role.
- FR-ID-4: **Every person registers as a User first**. A User may later create a shop (salon) or freelance profile, which upgrades their role to Admin for that entity.
- FR-ID-5: A User who creates both a shop and a freelance profile is Admin for both; they switch context in the app.
- FR-ID-6: Admins can **search for a staff member by phone number** and send an invitation notification. The invited user has **7 days** to accept. Expired invitations are cancelled automatically.
- FR-ID-7: Staff profiles hold specializations and working hours.
- FR-ID-8: Customer profiles hold contact details and visit history.
- FR-ID-9: Every customer gets a unique referral code at registration.
- FR-ID-10: A new customer can enter another customer's referral code during registration.
- FR-ID-11: Admins can see the customers who have booked at their salon (name and phone only).
- FR-ID-12: Super Admin accounts are created only by the platform team.

### 4.2 Salon Management (FR-SM)
- FR-SM-1: A logged-in User can register a **shop (salon)** or a **freelance profile** (or both). After creating either, the account becomes that entity's Admin.
- FR-SM-2: A new salon is `awaiting_subscription`. It becomes `active` when its subscription payment is recorded and `expired` when the subscription ends. Both changes are automatic.
- FR-SM-3: No one at Zorrow approves, rejects, suspends, edits or deletes a salon.
- FR-SM-4: An Admin can update their own salon profile (name, address, contact, description, logo).
- FR-SM-5: Customers can list and search active salons by location (km radius), city and name, and view a salon's profile, services, offers and reviews.
- FR-SM-6: The salon owner is notified when the salon is registered (with the next step), activated, about to expire and expired.

### 4.3 Subscription (FR-SB)
- FR-SB-1: The Super Admin can create, update and deactivate subscription plans. Version 1 launches with one plan, **Basic at ₹49/month**.
- FR-SB-2: The Super Admin can record a salon's subscription payment (method and reference). This starts or extends the subscription period.
- FR-SB-3: The system expires a subscription automatically after its end date.
- FR-SB-4: The Super Admin can void a payment recorded by mistake, with a reason.
- FR-SB-5: An Admin can view their salon's current subscription, end date and payment history.
- FR-SB-6: The Super Admin can view all subscriptions and filter by status or by ending soon.
- FR-SB-7: The salon's Admin receives reminders 7 days and 1 day before the subscription ends.

### 4.4 Salon Operations (FR-OP)
- FR-OP-1: Admins can create, update and deactivate their salon's services with price and duration.
- FR-OP-2: Customers can view available time slots by salon, service and stylist.
- FR-OP-3: Customers can book, reschedule and cancel appointments at an active salon.
- FR-OP-4: An appointment can include one or more services of the same salon.
- FR-OP-5: Staff can view their daily schedule and update appointment status.
- FR-OP-6: Admins can manage stylist availability and days off.

### 4.5 Billing and Promotions (FR-BP)
- FR-BP-1: The system generates an invoice when an appointment is completed.
- FR-BP-2: Payments are accepted by **Cash, PhonePe and GPay (UPI)** and record who received them.
- FR-BP-3: Admins can create offers (percentage or fixed discount) with start and end dates for their salon.
- FR-BP-4: Admins can create coupon codes linked to an offer.
- FR-BP-5: Customers can apply a valid coupon at billing.
- FR-BP-6: Every offer redemption is recorded.
- FR-BP-7: The system records each referral between two customers.
- FR-BP-8: When the referred customer **completes** their first booking, the referrer receives **₹10 cash** and the new customer receives **₹5 cash** (configurable). These are real cash credits to the wallet, not coins.
- FR-BP-9: Every completed booking (whether paid by Cash or GPay/PhonePe) earns the customer **1 coin**. **5 coins = ₹1**.
- FR-BP-10: Each customer has one coin wallet with a balance and a full transaction history. Coins work at every salon.
- FR-BP-11: Customers can redeem coins as a discount on an invoice, only after the coins have been credited. Coins earned on an invoice cannot be used on that same invoice.
- FR-BP-12: The value of coins and the maximum share of an invoice payable with coins are configurable (default 5 coins = ₹1, maximum 20%).
- FR-BP-13: Both customers are notified when referral cash is credited.
- FR-BP-14: After each month, the system creates a coin reimbursement statement for each salon, showing the rupee value of coins used at that salon.
- FR-BP-15: The Super Admin can mark a statement paid with a reference.
- FR-BP-16: An Admin can view their salon's reimbursement statements.

### 4.6 Inventory and Analytics (FR-IA)
- FR-IA-1: The Super Admin can manage product categories, products, suppliers and stock levels.
- FR-IA-2: The Super Admin can raise restock orders with suppliers and receive stock.
- FR-IA-3: Admins and Staff can view products and what is in stock.
- FR-IA-4: Admins can place product orders to Zorrow. The Super Admin confirms and delivers them. An Admin can cancel an order that is still requested.
- FR-IA-5: Stock reduces when an order is confirmed.
- FR-IA-6: The system alerts the Super Admin when stock is below the minimum level.
- FR-IA-7: Admins can view their salon's revenue, appointment and stylist performance reports.
- FR-IA-8: The Super Admin can view platform reports.
- FR-IA-9: Reports can be filtered by date range.
- FR-IA-10: **Super Admin manages a global list of Services, Categories and Amenities** that salons choose from when setting up their profiles.

### 4.7 Engagement (FR-EN)
- FR-EN-1: Customers receive SMS/push notification for booking confirmation, reminders and cancellation. Messages include the salon name.
- FR-EN-2: Notification templates are part of the system. The Super Admin can view them.
- FR-EN-3: Customers can rate and review a completed appointment. Reviews are published immediately.
- FR-EN-4: Staff and Admins receive real-time notifications for new bookings of their own salon (Socket.IO).
- FR-EN-5: **Staff invitation notifications:** when an Admin searches a user by phone and sends an invitation, the target user receives a notification. The user must accept within **7 days** or the invitation expires.
- FR-EN-6: The Super Admin can create, update, schedule, pause and end advertisement banners. Banners can target by **km radius** (location-based).
- FR-EN-7: **Salons can also create their own advertisement banners after paying an ad fee**. These target by km radius.
- FR-EN-8: Customers see active banners (platform and salon-created) filtered by their location.

### 4.8 Platform Administration (FR-PA)
- FR-PA-1: The Super Admin can view all salons, users, appointments, invoices, offers and reviews. All of these are read only.
- FR-PA-2: The Super Admin can change coin settings (reward amounts, earn percent, coin value, redeem limit, minimum invoice for referral) and adjust a customer's coins with a reason.
- FR-PA-3: The Super Admin can view all referrals and coin transactions, and reject a suspicious referral.
- FR-PA-4: The Super Admin can view and edit the permissions of the Admin, Staff and User roles.
- FR-PA-5: The Super Admin can view platform reports: new customers, new salons, active salons, revenue, subscription income, coins credited and redeemed, coin reimbursements.
- FR-PA-6: The system must refuse any attempt by a Super Admin to create, edit, approve, reject, suspend or delete a salon.

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Security | Passwords hashed with bcrypt. JWT authentication. Role-based access control. HTTPS only in production |
| Access control | Super Admin write access is an allow-list. Views of salon and customer data are logged |
| Tenant isolation | A user can never read or change another salon's data. Every salon-owned table has `salon_id`. Isolation is covered by automated tests on every salon-scoped endpoint |
| Performance | 95% of API requests respond in under 500 ms. Frequent reads (salon list, services, banners) cached in Redis |
| Availability | Target 99.5% uptime in production |
| Scalability | Each service can be deployed and scaled independently. Adding a salon needs no new deployment |
| Reliability | Events are delivered through RabbitMQ. Failed messages are retried |
| Data | Each service owns its database. Daily automated backups with 30-day retention |
| Maintainability | TypeScript strict mode. Same folder layout in every service. Code review for every pull request |
| Observability | Structured logs and a health endpoint in every service |
| Compatibility | REST APIs returning JSON, versioned under `/api/v1` |

## 6. Constraints and Assumptions

- Stack: Node.js, TypeScript, Express.js, PostgreSQL, Sequelize, RabbitMQ, Redis.
- Hosting: DigitalOcean. Files are stored in DigitalOcean Spaces.
- This project covers the backend only. No frontend is included.
- All salons are in India for version 1: currency is INR and the time zone is Asia/Kolkata.
- One salon is one location. A chain registers each outlet as a separate salon.

## 7. Out of Scope (Version 1)

- Online payment gateway (subscription payments, coin reimbursements and product orders are paid outside the app and recorded)
- More than one subscription plan in use (the system supports more, but only Basic at ₹49/month launches)
- Review moderation
- Salon-branded apps, custom domains or white-labeling
- Multiple Admins or multiple branches under one salon
- Multi-language support
- Coin expiry and tiered loyalty levels (coins do not expire in version 1)