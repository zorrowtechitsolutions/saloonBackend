# API Documentation

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-25

## 1. General

| Item | Value |
|---|---|
| Base URL (local) | `http://localhost:3000/api/v1` |
| Format | JSON |
| Authentication | `Authorization: Bearer <access_token>` |
| Roles | `super_admin`, `admin`, `staff`, `user` |

All requests go through the API gateway.

**Access column:** `Admin` and `Staff` always mean the Admin or Staff of **their own salon**. The salon is read from the token. Do not send a salon ID for these roles. `Super Admin` is the Zorrow team. `User` is a customer. `Public` needs no login.

**Super Admin rule:** a Super Admin can call `GET` on the `/admin` view routes and the write routes marked **Super Admin** in the tables below. Every other write request from a Super Admin returns `403`. There is no endpoint to approve, reject, suspend, edit or delete a salon.

## 2. Standard Response

Success:

```json
{
  "success": true,
  "message": "Appointment created",
  "data": { }
}
```

Error:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [{ "field": "startTime", "message": "Required" }]
}
```

## 3. Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Invalid input |
| 401 | Not logged in or token expired |
| 403 | Role not allowed (this includes a Super Admin write outside the allow-list) |
| 404 | Not found. Also returned for a record that belongs to another salon |
| 409 | Conflict (for example slot already booked) |
| 500 | Server error |

## 4. Endpoints

### 4.1 Authentication (identity-user-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Register a customer. 
| POST | `/auth/login/phone` | Public | Login, returns otp |
| POST | `/auth/otp` |Public | Verify OTP for login/signup Tokens |
| POST | `/auth/refresh` | Public | Get a new access token |
| POST | `/auth/logout` | Any | Logout |
| POST | `/auth/switch-profile` | Any | Switch active JWT context between `user` mode and `admin` mode (`{ "salonId": 3 }` or `{ "mode": "user" }`). Returns new tokens |
| POST | `/auth/sent-otp` | Public | Send otp |
| POST | `/auth/verify-otp` | Public |  Verify OTP  |
| POST | `/auth/reset-password` | Public | Set a new password |
| POST | `/changereset-password` | Public | change the password |
| POST | `/notification/toggle` | Public | toggle notification |



### 4.2 Salons (identity-user-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/salons` | Active salons with pagination |  |
| GET | `/salons/:id` | Public | Salon profile (active salons only) |
| GET | `/salons/blacklist/:id` |  Salon blacklist only |
| PUT | `/salons/recover/:id` |recover blacklisted salon |  
| PUT | `/salons/:id` | Admin | Update own salon profile |
| DELETE  `/salons/:id`  | Delete salon ||

Example: complete salon registration (the user is already logged in)

```json
{
  "name": "Glow Salon",
  "type": "shop",
  "phone": "9876500000",
  "email": "glow@example.com",
  "address": "12 MG Road",
  "city": "Kochi",
  "state": "Kerala",
  "pincode": "682001"
}
```

Response – 201 Created

```json
{
  "success": true,
  "message": "Salon registered. Subscribe to the Basic plan to go live.",
  "data": {
    "salon": { "id": 3, "name": "Glow Salon", "type": "shop", "status": "awaiting_subscription" },
    "user": { "id": 88, "role": "admin", "salonId": 3, "entityType": "shop" },
    "tokens": { "accessToken": "…", "refreshToken": "…" }
  }
}
```

The salon becomes `active` automatically after its subscription payment is recorded. No approval is needed.

### 4.3 Users (identity-user-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/users` | Any | all user profile |
| GET | `/users/:id` | get a user |
| PUT | `/users/:id` | update a user | 
| DELETE | `/users/:id` | Any | Deactivate / soft-delete own account |


Example: update own profile (`PUT /users/:id`)

```json
{
  "name": "Rahul Nair",
  "email": "rahul@example.com",
  "gender": "male",
  "address": "14 MG Road, Kochi",
  "upi_id": "rahul@okaxis",
  "fcm_token": "fcm_device_token_xyz"
}
```

Response – 200 OK

```json
{
  "success": true,
  "message": "Profile updated",
  "data": {
    "id": 88,
    "name": "Rahul Nair",
    "phone": "9876543210",
    "email": "rahul@example.com",
    "role": "user",
    "referral_id": "RAH8821",
    "is_active": true
  }
}
```

### 4.3.1 Staff (identity-user-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/staff` | Admin | List own salon's staff (`?is_active=`) |
| GET | `/staff/:id` | Admin, Staff (own) | Get staff details |
| POST | `/staff/invite` | Admin | Send staff invitation notification to a user found by phone (expires in 7 days) |
| GET | `/staff/invitations` | Any | List my pending staff invitations |
| POST | `/staff/invitations/:id/respond` | Any | Accept or reject an invitation within 7 days |
| POST | `/staff` | Admin | Create staff for own salon |
| PUT | `/staff/:id` | Admin | Update staff (`working_hours`, `experience`, `service_id`, `current_workplace`, `position`, `employee_type`) |
| DELETE | `/staff/:id` | Admin | Deactivate / soft-delete staff (`is_active = false`) |

Example: invite staff by phone (`POST /staff/invite`)

```json
{
  "phone": "9876501122",
  "position": "Senior Stylist",
  "employee_type": "full_time",
  "service_id": 4,
  "experience": 3,
  "working_hours": {
    "mon": { "start": "09:00", "end": "18:00" },
    "tue": { "start": "09:00", "end": "18:00" }
  }
}
```

Response – 201 Created

```json
{
  "success": true,
  "message": "Staff invitation sent. Valid for 7 days.",
  "data": {
    "invitationId": 12,
    "salonId": 3,
    "invitedUserId": 95,
    "status": "pending",
    "expiresAt": "2026-12-08T15:30:00Z"
  }
}
```

### 4.3.2 Roles, Permissions and Role Permissions (identity-user-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/roles` | Super Admin (view) | List all roles (`?salonId=`) |
| GET | `/roles/:id` | Super Admin (view) | Get role details |
| POST | `/roles` | **Super Admin** | Create a role (`name`, `description`, `salon_id`) |
| PUT | `/roles/:id` | **Super Admin** | Update a role (`name`, `description`, `is_active`) |
| DELETE | `/roles/:id` | **Super Admin** | Soft-delete a role (returns `403` for `super_admin`) |
| GET | `/permissions` | Super Admin (view) | List all permissions (`?module=`) |
| GET | `/permissions/:id` | Super Admin (view) | Get permission details |
| POST | `/permissions` | **Super Admin** | Create a permission (`module`, `action`) |
| PUT | `/permissions/:id` | **Super Admin** | Update a permission |
| DELETE | `/permissions/:id` | **Super Admin** | Delete a permission |
| GET | `/role-permissions/:id` | Super Admin (view) | List permissions assigned to a role |
| POST | `/permissions` | **Super Admin** | Assign permission(s) to a role |
| PUT | `/role-permissions/:id` | **Super Admin** | Replace permissions of `admin`, `staff` or `user` role (returns `403` for `super_admin`) |
| DELETE | `/role-permissions/:id` | **Super Admin** | Remove a permission from a role |

Example: assign permissions to a role (`POST /admin/roles/:id/permissions`)

```json
{
  "permissionIds": [1, 2, 5],
  "salonId": null
}
```

Response – 200 OK

```json
{
  "success": true,
  "message": "Role permissions updated",
  "data": {
    "roleId": 2,
    "roleName": "admin",
    "permissions": [
      { "id": 1, "module": "bookings", "action": "view" },
      { "id": 2, "module": "bookings", "action": "update" },
      { "id": 5, "module": "staff", "action": "invite" }
    ]
  }
}
```

### 4.4 Services (salon-operations-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/services` | Public | List a salon's active services |
| GET | `/services/:id` | Public | Service details |
| POST | `/services` | Admin | Create service for own salon |
| PUT | `/services/:id` | Admin | Update service |
| DELETE | `/services/:id` | Admin | Deactivate service |

### 4.4.1 Categories (salon-operations-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/categories` | Public | List active categories |
| GET | `/categories/:id` | Public | Category details |
| POST | `/categories` | **Super Admin** | Create category |
| PUT | `/categories/:id` | **Super Admin** | Update category |
| DELETE | `/categories/:id` | **Super Admin** | Deactivate category |

### 4.4.2 Amenities (salon-operations-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/amenities` | Public | List active amenities |
| GET | `/amenities/:id` | Public | Amenity details |
| POST | `/amenities` | **Super Admin** | Create amenity |
| PUT | `/amenities/:id` | **Super Admin** | Update amenity |
| DELETE | `/amenities/:id` | **Super Admin** | Deactivate amenity |

### 4.5 Appointments and Schedules (salon-operations-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/appointments` | User, Staff | Book an appointment. User sends `salonId`. Staff books for own salon and sends `customerId` |
| GET | `/appointments` | Any | List appointments (User: own. Staff and Admin: own salon) |
| GET | `/appointments/:id` | Any | Appointment details |
| PUT | `/appointments/:id` | update appoinment |

### 4.6 Billing and Payments (billing-promotions-service)

#### Flow 1: Booking Payments (Customer → Salon)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/payments/booking/create-order` | User | Create Razorpay/UPI order for a booking |
| POST | `/payments/booking/verify` | User | Verify gateway signature & mark booking payment `success` |
| POST | `/payments/booking/cash` | Admin, Staff | Record offline Cash payment at salon |
| GET | `/payments/booking/:bookingId` | User, Admin, Staff | Get payment details for a booking |
| POST | `/payments/booking/refund` | Admin, Super Admin | Refund a booking payment (creates child refund row) |

#### Flow 2: Ads Access Payments (Salon → Platform)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/payments/ads/create-order` | Admin | Create payment order for salon Ads access |
| POST | `/payments/ads/verify` | Admin | Verify payment & activate salon Ads access |
| GET | `/payments/ads/:salonId` | Admin, Super Admin | Get salon Ads payment history |
| POST | `/payments/ads/refund` | **Super Admin** | Refund an Ads access payment |

#### Flow 3: Subscription Payments (Salon → Platform)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/payments/subscription/create-order` | Admin | Create payment order for a subscription plan |
| POST | `/payments/subscription/verify` | Admin | Verify payment & activate subscription (`start_date`, `end_date`) |
| GET | `/payments/subscription/:salonId` | Admin, Super Admin | Get salon subscription payment history |
| POST | `/payments/subscription/cancel` | Admin, Super Admin | Cancel subscription |
| POST | `/payments/subscription/refund` | **Super Admin** | Refund a subscription payment |

#### General, Webhooks & Invoices

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/payments/webhook/:gateway` | Public | Payment gateway webhook (signature-verified, idempotent) |
| GET | `/payments/user` | User | Own payment history |
| GET | `/payments/salon` | Admin | Own salon's payments (received & paid) |
| GET | `/payments/:id` | Any (scoped) | Single payment details |
| GET | `/payments/superadmin` | Super Admin (view) | All payments (`?purpose=&status=&from=&to=`) |
| GET | `/invoices` | Admin, Staff | List own salon's invoices |
| GET | `/invoices/:id` | Any (own) | Invoice details |
| POST | `/invoices/:id/apply-coupon` | Staff, Admin | Apply a coupon |
| GET | `/invoices/superadmin` | Super Admin (view) | All invoices (`?salonId=&status=&from=&to=`) |

### 4.7 Offers (billing-promotions-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/offers` | Public | List a salon's active offers |
| GET | `/offers/:id` | Public | List a salon's active offers |
| POST | `/offers` | Admin | Create offer for own salon |
| PUT | `/offers/:id` | Admin | Update offer |
| DELETE | `/offers/:id` | Admin | Deactivate offer |

### 4.8 Subscription (billing-promotions-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/subscriptions` | Public | List active plans |
| GET | `/subscriptions/:id` | Admin | Own salon's current subscription and payment history |
| PUT | `/subscription-plans/:id` | **Super Admin** | Update price, duration or active flag |
| POST | `/subscriptions` | **Super Admin** | Record a salon's subscription payment. Starts or extends the period |
| DELETE | `/subscription-plans/:id` | **Super Admin** | delete the subscription |



Example: record a payment

```json
{
  "salonId": 3,
  "planId": 1,
  "paymentMethod": "upi",
  "reference": "UPI-884213",
  "amountPaid": 999.0
}
```

Response – 201 Created (example values: a 30-day Basic plan)

```json
{
  "success": true,
  "message": "Subscription recorded",
  "data": {
    "id": 21,
    "salonId": 3,
    "planId": 1,
    "status": "active",
    "startDate": "2026-12-01",
    "endDate": "2026-12-30"
  }
}
```

When the salon is `awaiting_subscription` or `expired`, recording a payment makes it `active` through the `subscription.activated` event. There is no approval endpoint.

### 4.9 Referrals, Wallets and Coins (billing-promotions-service)

#### Referrals

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/referrals/my-code` | User | Get my referral code and link |
| POST | `/referrals/apply` | User | Apply a referral code if not already applied |
| GET | `/referrals/me` | User | View people I referred |
| GET | `/referrals/:id` | User (own), Super Admin | View referral details |
| GET | `/admin/referrals` | Super Admin (view) | View all referrals (`?status=`) |
| POST | `/admin/referrals/:id/reward` | **Super Admin** | Manually issue or correct a reward when necessary |

#### Wallets & Wallet Transactions

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/wallets/me` | User | View my wallet balance |
| GET | `/wallets/:userId` | Super Admin (view) | View a particular user's wallet |
| GET | `/admin/wallets` | Super Admin (view) | View all wallets |
| POST | `/wallets/topup/create-order` | User | Create payment gateway order to add money |
| POST | `/wallets/topup/verify` | User | Verify top-up payment |
| PATCH | `/admin/wallets/:userId/adjust` | **Super Admin** | Make an authorized manual balance adjustment |
| GET | `/wallet-transactions/me` | User | View my wallet transaction history |
| GET | `/wallet-transactions/me/summary` | User | View credit, debit and transaction totals |
| GET | `/wallet-transactions/:id` | User (own), Super Admin | View transaction details |
| GET | `/admin/wallet-transactions` | Super Admin (view) | View all users' wallet transactions |

#### Coin Wallets & Coin Transactions

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/coin-wallets/me` | User | View my coin balance |
| GET | `/coin-wallets/:userId` | Super Admin (view) | View a particular user's coins |
| GET | `/admin/coin-wallets` | Super Admin (view) | View all coin wallets |
| POST | `/coin-wallets/redeem` | User | Redeem coins against an eligible booking |
| POST | `/admin/coin-wallets/:userId/adjust` | **Super Admin** | Manually adjust coins |
| GET | `/coin-transactions/me` | User | View my coin transaction history |
| GET | `/coin-transactions/me/summary` | User | View total earned and redeemed coins |
| GET | `/coin-transactions/:id` | User (own), Super Admin | View transaction details |
| GET | `/admin/coin-transactions` | Super Admin (view) | View all coin transactions |

Example: register with a referral code (phone + OTP)

```json
{
  "name": "Anu",
  "phone": "9876543210",
  "referralCode": "SAF4821"
}
```

Example: redeem coins on a booking (`POST /coin-wallets/redeem`, 5 coins = ₹1)

```json
{ "coins": 25, "bookingId": 501 }
```

Response – 200 OK (booking subtotal ₹800, 25 coins = ₹5.00 discount):

```json
{
  "success": true,
  "message": "Coins redeemed",
  "data": {
    "bookingId": 501,
    "subtotal": 800.0,
    "coinsUsed": 25,
    "coinsDiscount": 5.0,
    "payableAmount": 795.0,
    "totalCoinsRemaining": 5
  }
}
```

Returns `400` if the customer has fewer coins than requested, if the coins exceed the maximum allowed share of the booking subtotal (default 20%), or if coins were already redeemed on this booking.

Example: what the customer sees in `GET /coin-transactions/me` after payment

```json
{
  "success": true,
  "data": [
    { "type": "earn", "coins": 1, "reason": "booking", "referenceId": 501, "balanceBefore": 5, "balanceAfter": 6 },
    { "type": "earn", "coins": 5, "reason": "referral", "referenceId": 12, "balanceBefore": 0, "balanceAfter": 5 }
  ]
}
```


### 4.12 Reports (inventory-analytics-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/reports/revenue` | Admin | Own salon's revenue (`?from=&to=`) |
| GET | `/reports/appointments` | Admin | Own salon's appointment summary (`?from=&to=`) |
| GET | `/reports/stylists` | Admin | Own salon's stylist performance (`?from=&to=`) |
| GET | `/reports/platform/superadmin` | **Super Admin** | Overall platform performance (`?from=&to=`) |
| GET | `/reports/salons/superadmin` | **Super Admin** | Compare salon revenue and activity (`?from=&to=&page=&limit=&sortBy=&order=`) |

### 4.13 Notifications (engagement-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/notification/unread/:role/:id` | Any (`notification:view`) | Get unread notifications for a role & ID (`user`, `salon`, `admin`, `staff`, `super_admin`) |
| GET | `/notification/read/:role/:id` | Any (`notification:view`) | Get read notifications for a role & ID |
| POST | `/notification` | Any (`notification:create`) | Create notification |
| GET | `/notification` | Any | List all notifications |
| GET | `/notification/:id` | Any (`notification:view`) | Get one notification by ID |
| GET | `/notification/:role/:id` | Any (`notification:view`) | Get notifications for a role & ID (e.g. `/notification/user/10`, `/notification/staff/5`) |
| PUT | `/notification/read/:role/:userId/:notificationId` | Any (`notification:edit`) | Mark one notification as read for a role & user |
| PUT | `/notification/:id` | Any (`notification:edit`) | Update notification |
| PUT | `/notification/read-all/:role/:userId` | Any (`notification:edit`) | Mark all notifications as read for a role & user |
| DELETE | `/notification/delete-all/:role/:userId` | Any (`notification:delete`) | Delete all notifications for a role & user |
| DELETE | `/notification/:id/:role/:userId` | Any (`notification:delete`) | Delete one notification for a role & user |
### 4.13.1 Ads (engagement-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/ads` | Public | List active ads (`?lat=&lng=&km=`) |
| GET | `/ads/:id` | Public | Ad details |
| POST | `/ads` | **Super Admin**, Admin | Create ad (Salon Admin after payment) |
| PUT | `/ads/:id` | **Super Admin**, Admin | Update ad |
| DELETE | `/ads/:id` | **Super Admin**, Admin | Deactivate / delete ad |

### 4.13.2 Review and Rating (engagement-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/reviews` | Public | List reviews (`?salonId=&staffId=`) |
| GET | `/reviews/:id` | Public | Review details |
| POST | `/reviews` | User | Create review & rating |
| PUT | `/reviews/:id` | User (own) | Update own review |
| DELETE | `/reviews/:id` | User (own) | Delete own review |

### 4.13.3 Favourite (engagement-service)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/favourites` | User | List own favourites (`?salonId=&staffId=`) |
| GET | `/favourites/:id` | User (own) | Favourite details |
| POST | `/favourites` | User | Add salon or staff to favourites |
| PUT | `/favourites/:id` | User (own) | Update favourite |
| DELETE | `/favourites/:id` | User (own) | Remove from favourites |

## 5. Example: Book an Appointment

**Request**

```http
POST /api/v1/appointments
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "salonId": 3,
  "stylistId": 7,
  "serviceIds": [2, 5],
  "appointmentDate": "2026-12-01",
  "startTime": "11:00"
}
```

**Response – 201 Created**

```json
{
  "success": true,
  "message": "Appointment created",
  "data": {
    "id": 101,
    "salonId": 3,
    "customerId": 55,
    "stylistId": 7,
    "appointmentDate": "2026-12-01",
    "startTime": "11:00",
    "endTime": "12:30",
    "status": "booked",
    "services": [
      { "serviceId": 2, "price": 500.0 },
      { "serviceId": 5, "price": 1200.0 }
    ]
  }
}
```

**Response – 409 Conflict**

```json
{
  "success": false,
  "message": "Selected time slot is not available"
}
```

**Response – 400 Bad Request (salon not active or customer blocked)**

```json
{
  "success": false,
  "message": "This salon is not accepting bookings"
}
```

**Response – 403 Forbidden (Super Admin tries to change a salon)**

```json
{
  "success": false,
  "message": "Super Admin has view-only access to salons"
}
```

## 6. Health Check

Every service exposes `GET /health`, which returns `OK` when the service is running.