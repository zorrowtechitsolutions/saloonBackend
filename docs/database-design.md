# Database Design

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-30

> All **21 tables** from the notebook design plus the **`auth`** table, organized by their respective microservices.

---

## Service Overview

| # | Service | Tables |
|---|---|---|
| 1 | `identity-user-service` | `auths`, `users`, `roles`, `permissions`, `role_permissions`, `salon`, `staff`, `staff_invitations` |
| 2 | `salon-operations-service` | `categories`, `amenities`, `services`, `booking` |
| 3 | `billing-promotions-service` | `subscription`, `ads_subscription`, `offer`, `payment`, `invoice`, `referrals`, `wallets`, `wallet_transaction`, `coin_wallets`, `coin_transactions` |
| 4 | `engagement-service` | `ads`, `review_rating`, `favourite`, `notifications` |
| 5 | `inventory-analytics-service` | `daily_salon_metrics`, `daily_stylist_metrics`, `daily_platform_metrics`, `salon_report_snapshots` *(optional)* |

---

## 1. identity-user-service

### 1.1 auths

> Follows the `Auth` Sequelize model (`tableName: 'auths'`, `timestamps: true`, phone + OTP login, `defaultScope` excluding `otp`, `otpExpiry`).

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | INTEGER PK AUTO_INCREMENT | |
| 2 | phone | VARCHAR(255) NOT NULL | Phone-based OTP authentication |
| 3 | role | VARCHAR(50) NOT NULL | `super_admin`, `admin`, `staff`, `user` |
| 4 | roleId | INTEGER NULL FK → roles.id | |
| 5 | superadminId | INTEGER NULL | |
| 6 | userId | INTEGER NULL FK → users.id | Customer user ID |
| 7 | adminId | INTEGER NULL | Salon/Freelance owner user ID |
| 8 | staffId | INTEGER NULL FK → staff.id | |
| 9 | salonId | INTEGER NULL FK → salon.id | Active shop or freelance `salon.id` |
| 10 | salonName | VARCHAR(255) NULL | |
| 11 | userName | VARCHAR(255) NULL | |
| 12 | staffName | VARCHAR(255) NULL | |
| 13 | user_fcmtoken | JSONB[] DEFAULT `[]` | `[{ deviceId, fcmToken, platform }]` |
| 14 | staff_fcmtoken | JSONB[] DEFAULT `[]` | `[{ deviceId, fcmToken, platform }]` |
| 15 | admin_fcmtoken | JSONB[] DEFAULT `[]` | `[{ deviceId, fcmToken, platform }]` |
| 16 | superadmin_fcmtoken | JSONB[] DEFAULT `[]` | `[{ deviceId, fcmToken, platform }]` |
| 17 | notificationEnabled | BOOLEAN DEFAULT true | |
| 18 | otp | VARCHAR(255) NULL | |
| 19 | otpExpiry | TIMESTAMP NULL | |
| 20 | isActive | BOOLEAN DEFAULT true | |
| 21 | isDelete | BOOLEAN DEFAULT false | |
| 22 | deleteDate | TIMESTAMP NULL | |
| 23 | createdAt | TIMESTAMP | |
| 24 | updatedAt | TIMESTAMP | |

### 1.2 users

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | name | VARCHAR(100) | (last name) |
| 3 | phone | VARCHAR(20) UNIQUE | |
| 4 | email | VARCHAR(150) NULL | (optional) |
| 5 | updated_at | TIMESTAMP | |
| 6 | created_at | TIMESTAMP | |
| 7 | deleted_at | TIMESTAMP NULL | |
| 8 | is_active | BOOLEAN DEFAULT true | |
| 9 | image | VARCHAR(255) NULL | |
| 10 | fcm_token | VARCHAR(255) NULL | |
| 11 | experience_certificate | VARCHAR(255) NULL | |
| 12 | is_delete | BOOLEAN DEFAULT false | |
| 13 | otp | VARCHAR(10) NULL | |
| 14 | role_id | BIGINT FK → roles.id | |
| 15 | upi_id | VARCHAR(80) NULL | |
| 16 | referral_id | VARCHAR(20) UNIQUE NULL | |
| 17 | gender | ENUM('male','female','other') NULL | |
| 18 | address | VARCHAR(255) NULL | |
| 19 | referred_by | BIGINT NULL FK → users.id | |

### 1.2 roles

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | name | VARCHAR(50) |
| 3 | description | VARCHAR(150) NULL |
| 4 | salon_id | BIGINT NULL |
| 5 | is_active | BOOLEAN DEFAULT true |
| 6 | created_at | TIMESTAMP |
| 7 | updated_at | TIMESTAMP |
| 8 | deleted_at | TIMESTAMP NULL |

### 1.3 permissions

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | module | VARCHAR(50) |
| 3 | action | VARCHAR(50) |

### 1.4 role_permissions

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | role_id | BIGINT FK → roles.id |
| 3 | permission_id | BIGINT FK → permissions.id |
| 4 | salon_id | BIGINT NULL |

### 1.5 salon

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | user_id | BIGINT FK → users.id |
| 3 | category_id | BIGINT |
| 4 | amenities | JSON NULL |
| 5 | gender | ENUM('male','female','unisex') |
| 6 | address | VARCHAR(255) |
| 7 | working_days | JSON |
| 8 | upi_id | VARCHAR(80) NULL |
| 9 | shop_license_image | VARCHAR(255) NULL |
| 10 | is_active | BOOLEAN DEFAULT false |
| 11 | created_at | TIMESTAMP |
| 12 | updated_at | TIMESTAMP |
| 13 | deleted_at | TIMESTAMP NULL |
| 14 | logo | VARCHAR(255) NULL |
| 15 | working_hours | JSON NULL |
| 16 | subscription_plan_id | BIGINT NULL |
| 17 | is_active_subscription | BOOLEAN DEFAULT false |
| 18 | type | ENUM('shop','freelance') DEFAULT 'shop' |

### 1.6 staff

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | salon_id | BIGINT FK → salon.id |
| 3 | user_id | BIGINT FK → users.id |
| 4 | working_hours | JSON NULL |
| 5 | experience | INT NULL |
| 6 | service_id | BIGINT NULL |
| 7 | current_workplace | VARCHAR(150) NULL |
| 8 | position | VARCHAR(100) NULL |
| 9 | employee_type | VARCHAR(50) NULL |
| 10 | is_active | BOOLEAN DEFAULT true |
| 11 | created_at | TIMESTAMP |
| 12 | deleted_at | TIMESTAMP NULL |
| 13 | updated_at | TIMESTAMP |

### 1.7 staff_invitations

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | salon_id | BIGINT NOT NULL FK → salon.id | |
| 3 | invited_by | BIGINT NOT NULL FK → users.id | Admin who sent invitation |
| 4 | invited_user_id | BIGINT NOT NULL FK → users.id | User found by phone |
| 5 | position | VARCHAR(100) NULL | |
| 6 | employee_type | VARCHAR(50) NULL | |
| 7 | service_id | BIGINT NULL | |
| 8 | experience | INT NULL | |
| 9 | working_hours | JSON NULL | |
| 10 | status | ENUM('pending','accepted','rejected','expired','cancelled') DEFAULT 'pending' | |
| 11 | expires_at | TIMESTAMP NOT NULL | 7 days after sent |
| 12 | responded_at | TIMESTAMP NULL | |
| 13 | created_at | TIMESTAMP | |
| 14 | updated_at | TIMESTAMP | |

> **Indexes:** `idx_invite_salon_user (salon_id, invited_user_id, status)`, `idx_invite_expires (expires_at)`

---

## 2. salon-operations-service

### 2.1 categories

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | name | VARCHAR(100) |
| 3 | image | VARCHAR(255) NULL |
| 4 | is_active | BOOLEAN DEFAULT true |
| 5 | created_at | TIMESTAMP |
| 6 | updated_at | TIMESTAMP |
| 7 | deleted_at | TIMESTAMP NULL |

### 2.2 amenities

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | name | VARCHAR(100) |
| 3 | icon | VARCHAR(255) NULL |
| 4 | is_active | BOOLEAN DEFAULT true |
| 5 | created_at | TIMESTAMP |
| 6 | updated_at | TIMESTAMP |
| 7 | deleted_at | TIMESTAMP NULL |

### 2.3 services

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | salon_id | BIGINT NULL |
| 3 | service_name | VARCHAR(100) |
| 4 | description | TEXT NULL |
| 5 | category_id | BIGINT FK → categories.id |
| 6 | price | DECIMAL(10,2) |
| 7 | status | BOOLEAN DEFAULT true |
| 8 | image | VARCHAR(255) NULL |
| 9 | created_at | TIMESTAMP |
| 10 | updated_at | TIMESTAMP |
| 11 | deleted_at | TIMESTAMP NULL |
| 12 | gender_target | ENUM('male','female','unisex') |
| 13 | time_duration | INT |

### 2.4 booking

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | staff_id | BIGINT NULL |
| 3 | user_id | BIGINT |
| 4 | salon_id | BIGINT |
| 5 | date_time | TIMESTAMP |
| 6 | status | ENUM('decline','approved','pending','complete','cancelled') |
| 7 | payment_method | ENUM('cash','gpay','card') |
| 8 | gender | ENUM('male','female','other') NULL |
| 9 | age | INT NULL |
| 10 | is_active | BOOLEAN DEFAULT true |
| 11 | created_at | TIMESTAMP |
| 12 | updated_at | TIMESTAMP |
| 13 | instructions | TEXT NULL |

---

## 3. billing-promotions-service

### 3.1 subscription

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | salon_id | BIGINT |
| 3 | start_date | DATE |
| 4 | end_date | DATE |
| 5 | amount | DECIMAL(10,2) |

### 3.2 offer

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | salon_id | BIGINT |
| 3 | name | VARCHAR(100) |
| 4 | original_price | DECIMAL(10,2) |
| 5 | offer_price | DECIMAL(10,2) |
| 6 | image | VARCHAR(255) NULL |
| 7 | start_date | DATE |
| 8 | end_date | DATE |

### 3.3 payment

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | payer_type | ENUM('user','salon','platform','staff') NOT NULL | WHO pays |
| 3 | payer_id | BIGINT NOT NULL | `users.id` / `salon.id` / `0` (platform) |
| 4 | payee_type | ENUM('user','salon','platform','staff') NOT NULL | WHOM |
| 5 | payee_id | BIGINT NOT NULL | |
| 6 | purpose | ENUM('booking','subscription','ads_access','refund','settlement','wallet_topup','manual') NOT NULL | |
| 7 | reference_type | ENUM('booking','subscription','ads_subscription','wallet_transaction','referral') NULL | Polymorphic reference |
| 8 | reference_id | BIGINT NULL | |
| 9 | amount | DECIMAL(10,2) NOT NULL | |
| 10 | currency | VARCHAR(10) DEFAULT 'INR' | |
| 11 | status | ENUM('initiated','pending','success','failed','refunded','partially_refunded') NOT NULL | |
| 12 | payment_method | ENUM('cash','gpay','phonepe','card','wallet','upi','razorpay','bank_transfer','coin') NOT NULL | |
| 13 | gateway | VARCHAR(50) NULL | `razorpay` / `phonepe` / `offline` |
| 14 | gateway_order_id | VARCHAR(150) NULL | |
| 15 | transaction_id | VARCHAR(150) NULL UNIQUE | Gateway txn |
| 16 | gateway_payment_id | VARCHAR(150) NULL | Gateway payment ID |
| 17 | gateway_response | JSON NULL | Raw response for audit |
| 18 | invoice_id | BIGINT NULL FK → invoice.id | Linked invoice |
| 19 | refunded_amount | DECIMAL(10,2) DEFAULT 0.00 | |
| 20 | parent_payment_id | BIGINT NULL FK → payment.id | Refund ↔ original link |
| 21 | notes | TEXT NULL | |
| 22 | created_by | BIGINT NULL | Admin/staff/user who initiated |
| 23 | is_active | BOOLEAN DEFAULT true | |
| 24 | created_at | TIMESTAMP | |
| 25 | updated_at | TIMESTAMP | |
| 26 | deleted_at | TIMESTAMP NULL | |

> **Indexes:** `idx_payer (payer_type, payer_id)`, `idx_payee (payee_type, payee_id)`, `idx_reference (reference_type, reference_id)`, `idx_status (status)`, `idx_created (created_at)`

### 3.4 invoice

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | Primary key |
| 2 | invoice_number | VARCHAR(100) UNIQUE NOT NULL | Unique invoice number |
| 3 | salon_id | BIGINT NOT NULL | Salon associated with invoice |
| 4 | customer_id | BIGINT NULL | Customer ID; NULL for salon purchases if not applicable |
| 5 | reference_type | ENUM('booking','subscription','ads_subscription') NOT NULL | Type of purchase |
| 6 | reference_id | BIGINT NOT NULL | Booking/subscription/Ads purchase ID |
| 7 | subtotal | DECIMAL(10,2) NOT NULL | Original amount |
| 8 | discount_amount | DECIMAL(10,2) DEFAULT 0.00 | Coupon or discount |
| 9 | tax_amount | DECIMAL(10,2) DEFAULT 0.00 | Applicable tax |
| 10 | total_amount | DECIMAL(10,2) NOT NULL | Final payable amount |
| 11 | currency | VARCHAR(10) DEFAULT 'INR' | Currency |
| 12 | status | ENUM('draft','issued','paid','cancelled','refunded','partially_refunded') | Invoice status |
| 13 | billing_name | VARCHAR(150) NOT NULL | Customer or salon billing name |
| 14 | billing_phone | VARCHAR(20) NULL | Billing phone |
| 15 | billing_email | VARCHAR(150) NULL | Billing email |
| 16 | billing_address | TEXT NULL | Billing address |
| 17 | tax_number | VARCHAR(50) NULL | GSTIN, if applicable |
| 18 | issued_at | TIMESTAMP NULL | Invoice issue date |
| 19 | due_date | TIMESTAMP NULL | Payment due date, if applicable |
| 20 | notes | TEXT NULL | Additional information |
| 21 | created_at | TIMESTAMP | |
| 22 | updated_at | TIMESTAMP | |
| 23 | deleted_at | TIMESTAMP NULL | |

> **Indexes:** `UNIQUE(invoice_number)`, `idx_invoice_salon (salon_id)`, `idx_invoice_customer (customer_id)`, `idx_invoice_reference (reference_type, reference_id)`, `idx_invoice_status (status)`, `idx_invoice_created (created_at)`

### 3.5 referrals

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | referrer_id | BIGINT NOT NULL | User who invited someone |
| 3 | referred_id | BIGINT UNIQUE NOT NULL | User who joined using the code (one referrer per user) |
| 4 | status | ENUM('pending','completed','rewarded','cancelled') DEFAULT 'pending' | |
| 5 | reward_given | BOOLEAN DEFAULT false | |
| 6 | created_at | TIMESTAMP | |
| 7 | completed_at | TIMESTAMP NULL | When qualifying booking was completed |
| 8 | rewarded_at | TIMESTAMP NULL | When rewards were issued |

> **Indexes:** `idx_referrals_referrer (referrer_id)`, `UNIQUE(referred_id)`, `idx_referrals_status (status)`

### 3.6 wallets

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | user_id | BIGINT UNIQUE NOT NULL | Wallet owner |
| 3 | balance_amount | DECIMAL(10,2) DEFAULT 0.00 | Available money |
| 4 | created_at | TIMESTAMP | |
| 5 | updated_at | TIMESTAMP | |

### 3.7 wallet_transaction

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | wallet_id | BIGINT NOT NULL FK → wallets.id | |
| 3 | type | ENUM('credit','debit') NOT NULL | |
| 4 | amount | DECIMAL(10,2) NOT NULL | |
| 5 | source | ENUM('referral','recharge','booking_payment','refund','cashback') NOT NULL | |
| 6 | booking_id | BIGINT NULL | Direct booking link |
| 7 | reference_type | VARCHAR(50) NULL | Related record type (`referral`, `booking`, etc.) |
| 8 | reference_id | BIGINT NULL | Related record ID |
| 9 | balance_before | DECIMAL(10,2) NOT NULL | Balance before transaction |
| 10 | balance_after | DECIMAL(10,2) NOT NULL | Balance after transaction |
| 11 | description | VARCHAR(255) NULL | Transaction explanation |
| 12 | created_at | TIMESTAMP | |

> **Indexes:** `idx_wallet_tx_wallet (wallet_id)`, `idx_wallet_tx_ref (reference_type, reference_id)`, `idx_wallet_tx_created (created_at)`

### 3.8 coin_wallets

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | user_id | BIGINT UNIQUE NOT NULL | Wallet owner |
| 3 | total_coins | BIGINT DEFAULT 0 | Current coin balance |
| 4 | created_at | TIMESTAMP | |
| 5 | updated_at | TIMESTAMP | |

### 3.9 coin_transactions

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | user_id | BIGINT NOT NULL | Coin owner |
| 3 | type | ENUM('earn','redeem') NOT NULL | |
| 4 | coins | BIGINT NOT NULL | Number of coins |
| 5 | reason | ENUM('booking','referral','signup') NOT NULL | |
| 6 | reference_id | BIGINT NULL | Related referral or booking ID |
| 7 | balance_before | BIGINT NOT NULL | Coins before transaction |
| 8 | balance_after | BIGINT NOT NULL | Coins after transaction |
| 9 | description | VARCHAR(255) NULL | Explanation |
| 10 | created_at | TIMESTAMP | |

> **Indexes:** `idx_coin_tx_user (user_id)`, `idx_coin_tx_ref (reason, reference_id)`, `idx_coin_tx_created (created_at)`

### 3.10 ads_subscription

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | |
| 2 | salon_id | BIGINT NOT NULL | Salon purchasing Ads access |
| 3 | start_date | DATE NOT NULL | |
| 4 | end_date | DATE NOT NULL | |
| 5 | amount | DECIMAL(10,2) NOT NULL | Ads access fee paid |
| 6 | status | ENUM('pending','active','expired','cancelled') DEFAULT 'pending' | |
| 7 | created_at | TIMESTAMP | |
| 8 | updated_at | TIMESTAMP | |

> **Indexes:** `idx_ads_sub_salon (salon_id, status)`, `idx_ads_sub_dates (start_date, end_date)`

---

## 4. engagement-service

### 4.1 ads

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | image | VARCHAR(255) NULL |
| 3 | start_date | DATE |
| 4 | end_date | DATE |
| 5 | salon_id | BIGINT NULL |
| 6 | km | DECIMAL(6,2) NULL |
| 7 | latitude | DECIMAL(9,6) NULL |
| 8 | longitude | DECIMAL(9,6) NULL |
| 9 | is_active | BOOLEAN DEFAULT true |
| 10 | created_at | TIMESTAMP |
| 11 | deleted_at | TIMESTAMP NULL |
| 12 | updated_at | TIMESTAMP |

### 4.2 review_rating

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | user_id | BIGINT |
| 3 | name | VARCHAR(100) NULL |
| 4 | image | VARCHAR(255) NULL |
| 5 | salon_id | BIGINT |
| 6 | staff_id | BIGINT NULL |
| 7 | comment | TEXT NULL |
| 8 | rating | SMALLINT |
| 9 | created_at | TIMESTAMP |
| 10 | updated_at | TIMESTAMP |
| 11 | deleted_at | TIMESTAMP NULL |

### 4.3 favourite

| # | Column | Type |
|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT |
| 2 | user_id | BIGINT |
| 3 | salon_id | BIGINT NULL |
| 4 | staff_id | BIGINT NULL |

### 4.4 notifications

> Follows the `Notification` Sequelize model (`tableName: 'notifications'`, `timestamps: true`, per-role receiver arrays and JSONB read-status maps).

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | INTEGER PK AUTO_INCREMENT | |
| 2 | bookingId | INTEGER NULL | Optional booking reference |
| 3 | userIds | INTEGER[] DEFAULT `[]` | Target customer user IDs |
| 4 | salonIds | INTEGER[] DEFAULT `[]` | Target salon IDs |
| 5 | adminIds | INTEGER[] DEFAULT `[]` | Target salon/freelance admin user IDs |
| 6 | staffIds | INTEGER[] DEFAULT `[]` | Target staff IDs |
| 7 | superAdminIds | INTEGER[] DEFAULT `[]` | Target Super Admin IDs |
| 8 | message | TEXT NOT NULL | Notification text |
| 9 | metadata | JSONB NULL | Extra payload (e.g. invitationId, type) |
| 10 | userReadStatus | JSONB DEFAULT `{}` | `{ [userId]: boolean }` |
| 11 | salonReadStatus | JSONB DEFAULT `{}` | `{ [salonId]: boolean }` |
| 12 | adminReadStatus | JSONB DEFAULT `{}` | `{ [adminId]: boolean }` |
| 13 | staffReadStatus | JSONB DEFAULT `{}` | `{ [staffId]: boolean }` |
| 14 | superAdminReadStatus | JSONB DEFAULT `{}` | `{ [superAdminId]: boolean }` |
| 15 | createdAt | TIMESTAMP | |
| 16 | updatedAt | TIMESTAMP | |

---

## 5. inventory-analytics-service

### 5.1 daily_salon_metrics

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | Unique record |
| 2 | salon_id | BIGINT NOT NULL | Salon being measured |
| 3 | metric_date | DATE NOT NULL | Date of the summary |
| 4 | total_appointments | INT DEFAULT 0 | Total appointments |
| 5 | completed_appointments | INT DEFAULT 0 | Completed appointments |
| 6 | cancelled_appointments | INT DEFAULT 0 | Cancelled appointments |
| 7 | pending_appointments | INT DEFAULT 0 | Pending appointments |
| 8 | total_revenue | DECIMAL(12,2) DEFAULT 0.00 | Gross eligible booking revenue |
| 9 | net_revenue | DECIMAL(12,2) DEFAULT 0.00 | Revenue after defined deductions |
| 10 | total_refunds | DECIMAL(12,2) DEFAULT 0.00 | Refund amount |
| 11 | created_at | TIMESTAMP | |
| 12 | updated_at | TIMESTAMP | |

> **Indexes:** `UNIQUE(salon_id, metric_date)`

### 5.2 daily_stylist_metrics

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | Unique record |
| 2 | salon_id | BIGINT NOT NULL | Salon ID |
| 3 | staff_id | BIGINT NOT NULL | Stylist/staff ID |
| 4 | metric_date | DATE NOT NULL | Summary date |
| 5 | total_appointments | INT DEFAULT 0 | Assigned appointments |
| 6 | completed_appointments | INT DEFAULT 0 | Completed appointments |
| 7 | cancelled_appointments | INT DEFAULT 0 | Cancelled appointments |
| 8 | total_revenue | DECIMAL(12,2) DEFAULT 0.00 | Revenue from eligible appointments |
| 9 | average_rating | DECIMAL(3,2) NULL | Average rating, if available |
| 10 | total_reviews | INT DEFAULT 0 | Number of reviews |
| 11 | created_at | TIMESTAMP | |
| 12 | updated_at | TIMESTAMP | |

> **Indexes:** `UNIQUE(salon_id, staff_id, metric_date)`

### 5.3 daily_platform_metrics

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | Unique record |
| 2 | metric_date | DATE UNIQUE NOT NULL | Summary date |
| 3 | total_customers | INT DEFAULT 0 | Total registered customers as of date |
| 4 | new_customers | INT DEFAULT 0 | Customers registered on that date |
| 5 | total_salons | INT DEFAULT 0 | Total registered salons as of date |
| 6 | new_salons | INT DEFAULT 0 | Newly registered salons |
| 7 | total_appointments | INT DEFAULT 0 | Total appointments |
| 8 | completed_appointments | INT DEFAULT 0 | Completed appointments |
| 9 | booking_revenue | DECIMAL(14,2) DEFAULT 0.00 | Booking revenue |
| 10 | subscription_income | DECIMAL(14,2) DEFAULT 0.00 | Subscription income |
| 11 | ads_income | DECIMAL(14,2) DEFAULT 0.00 | Ads income |
| 12 | total_refunds | DECIMAL(14,2) DEFAULT 0.00 | Refunds |
| 13 | coins_issued | BIGINT DEFAULT 0 | Coins issued |
| 14 | coins_redeemed | BIGINT DEFAULT 0 | Coins redeemed |
| 15 | reimbursement_amount | DECIMAL(14,2) DEFAULT 0.00 | Reimbursement amount generated |
| 16 | created_at | TIMESTAMP | |
| 17 | updated_at | TIMESTAMP | |

> **Indexes:** `UNIQUE(metric_date)`

### 5.4 salon_report_snapshots *(Optional)*

| # | Column | Type | Notes |
|---|---|---|---|
| 1 | id | BIGINT PK AUTO_INCREMENT | Report ID |
| 2 | salon_id | BIGINT NULL | Salon ID; NULL for platform reports |
| 3 | report_type | VARCHAR(50) NOT NULL | `revenue`, `appointments`, `stylists`, `platform` |
| 4 | from_date | DATE NOT NULL | Report start |
| 5 | to_date | DATE NOT NULL | Report end |
| 6 | report_data | JSONB NOT NULL | Generated report data |
| 7 | generated_by | BIGINT NOT NULL | User who generated it |
| 8 | generated_at | TIMESTAMP | Generation date |
