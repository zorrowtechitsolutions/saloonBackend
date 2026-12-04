# Business Rules

**Project:** Zorrow Salon – Backend
**Last updated:** 2026-11-27


## 1. Roles and Access

- BR-1: Every user has exactly one active role at any time: Super Admin, Admin, Staff or User.
- BR-2: Super Admin accounts are created only by the platform team with a seed script. No API creates them.
- BR-3: **Every person registers as a User.** A User becomes an Admin by creating a **shop (salon)** or a **freelance profile** (or both). Nobody at Zorrow creates or approves Admin accounts.
- BR-4: A User who creates a shop becomes Admin of that shop. A User who creates a freelance profile becomes Admin of that freelance entity. A User who creates both is Admin of both and can switch context in the app.
- BR-5: **Staff are onboarded by invitation only.** An Admin searches for a user by phone number and sends an invitation notification. The invited user has **7 days** to accept. If they do not accept, the invitation is automatically cancelled. No Admin can directly create a staff account.
- BR-6: A User sees only their own appointments and invoices. Admin and Staff see only their own entity's data.
- BR-7: A deactivated user cannot log in, but their history is kept.

### Super Admin access

| Area | Super Admin can |
|---|---|
| Subscription plans and salon subscriptions | **Full control** (create, view, update, void) |
| Advertisements (platform banners) | **Full control** |
| Inventory (categories, products, stock, suppliers, restock orders, salon product orders) | **Full control** |
| Coins (settings, adjustments, reimbursements) | **Full control** |
| Referrals (settings, reject fraudulent referrals) | **Full control** |
| Role permissions | View and edit the permissions of the Admin, Staff and User roles |
| Salons | **View only** |
| Users, staff, customers | **View only** |
| Services, schedules, appointments | **View only** |
| Invoices, payments, offers, coupons | **View only** |
| Reviews, notifications, notification templates | **View only** |
| Reports (salon and platform) | **View only** |

- BR-7: Super Admin cannot create, edit, approve, reject, suspend, reactivate or delete a salon. Any such request returns `403`.
- BR-8: The same limit applies to every "view only" area. Super Admin write access is an allow-list (see `architecture.md`). Everything not on the list is denied by default.
- BR-9: The Super Admin role itself cannot be edited through the permissions API. Its access is fixed in code, so it cannot be widened by mistake.
- BR-10: Super Admin can view salon and customer data in full, so access to it must be logged (who viewed what, when).

## 2. Salons, Freelance Profiles and Subscription

- BR-11: Zorrow does not approve salons or freelance profiles. Status is controlled by subscription, and the system changes it automatically.
- BR-12: Salon statuses: `awaiting_subscription`, `active`, `expired`.
- BR-13: A logged-in User registers a **shop** by completing the salon form → account becomes that shop's Admin. A logged-in User registers a **freelance profile** to operate independently → account becomes that freelance entity's Admin. A single user may hold both. Each entity has its own subscription.
- BR-14: A new salon/freelance entity starts as `awaiting_subscription`. It is hidden from customers and cannot take bookings.
- BR-15: At launch there is one plan: **Basic, monthly at ₹49**. The price and duration are set by the Super Admin.
- BR-16: Subscription payments are made outside the app (UPI or bank) and recorded by the Super Admin with a payment reference.
- BR-17: When a payment is recorded, the subscription becomes `active` and the entity becomes `active`. A renewal recorded before the end date starts on the day after the current end date, so no days are lost.
- BR-18: A daily job expires subscriptions whose end date has passed, and the entity becomes `expired`. Nobody can do this by hand.
- BR-19: An expired entity is hidden from the public list and cannot take new bookings. Appointments already booked can still be completed and paid. The Admin and Staff can still log in and see their history. The entity becomes `active` again as soon as a new payment is recorded.
- BR-20: The entity's Admin is reminded **7 days** and **1 day** before the subscription ends **(configurable)**.
- BR-21: A recorded payment can be voided by the Super Admin, with a reason, if it was entered by mistake. The entity's status is recalculated.
- BR-22: Only the entity's Admin edits their profile.
- BR-23: Salons and freelance profiles are never deleted. Their history stays.
- BR-24: No commission is taken on bookings. The entity keeps everything it collects from customers.

## 3. Services (controlled by each salon)

- BR-25: Each salon's Admin creates and manages their own services. Every service has a price and a duration in minutes.
- BR-26: A deactivated service cannot be booked, but old appointments keep it.
- BR-27: The service price is copied into the appointment at booking time. Later price changes do not affect existing appointments.

## 4. Appointments

- BR-28: An appointment has one or more services of the same salon. Its length is the total duration of those services.
- BR-29: A stylist cannot have two overlapping appointments.
- BR-30: Appointments can only be booked inside the stylist's working hours and not on their days off.
- BR-31: Bookings are accepted only at `active` salons.
- BR-32: Bookings must be made at least **1 hour** before the start time and up to **30 days** ahead **(configurable)**.
- BR-33: A customer can cancel free of charge up to **2 hours** before the start time **(configurable)**. Later cancellations are marked as late cancellations.
- BR-34: A customer with **3 no-shows at the same salon** cannot book online at that salon until its Admin clears the block **(configurable)**. Other salons are not affected.
- BR-35: Status flow: `booked → confirmed → completed`. An appointment can move to `cancelled` or `no_show` from `booked` or `confirmed`. A completed appointment cannot be changed.
- BR-36: Only the salon's Staff and Admin can mark an appointment as completed.

## 5. Billing and Payments

- BR-37: An invoice is created automatically when an appointment is completed.
- BR-38: Invoice total = subtotal − offer or coupon discount − coin discount. The total cannot be below zero.
- BR-39: Accepted payment methods: **Cash, PhonePe, GPay (UPI)**.
- BR-40: An invoice is `paid` only when payments received equal the total.
- BR-41: A paid invoice cannot be edited. Corrections are made with a new adjustment by the salon's Admin.
- BR-42: Every payment records who received it and when.

## 6. Offers and Coupons (controlled by each salon)

- BR-43: An offer is either a percentage discount or a fixed amount. It belongs to one salon and is created by that salon's Admin.
- BR-44: An offer works only between its start and end dates and while active.
- BR-45: A coupon code is unique within a salon and belongs to one offer.
- BR-46: A coupon cannot be used after its usage limit is reached.
- BR-47: Only **one coupon** can be applied to an invoice. It can be used together with coins.
- BR-48: A "first visit" offer is valid only for customers with no completed appointment at that salon.
- BR-49: Every use of a coupon is recorded in `offer_redemptions`.
- BR-50: The discount cannot exceed the invoice subtotal.
- BR-51: Offer and coupon discounts are paid for by the salon.

## 7. Coins and Referral (controlled by Super Admin)


- BR-52: **5 coins = ₹1** (i.e. coin_value = 0.20 INR per coin). Configurable by Super Admin.
- BR-53: Coins have no cash value. They cannot be withdrawn, sold or transferred.
- BR-54: A customer has one wallet for the whole platform. Coins can be used at any active salon.
- BR-55: **Earning:** a customer earns **1 coin per completed booking**, regardless of whether the payment method is Cash or GPay/PhonePe. The coin is credited when the invoice is marked paid.
- BR-56: No coins are earned for cancelled or no-show appointments. If a paid invoice is cancelled or refunded, the coins earned on it are taken back and the coins used on it are returned.
- BR-57: **Redeeming:** only coins already in the wallet can be used. Coins earned on an invoice cannot be used on that same invoice, so they are available from the next booking.
- BR-58: Coins can pay for at most **20%** of the invoice subtotal **(configurable)**.
- BR-59: Coins do not expire in version 1.
- BR-60: Every customer gets a unique referral code when they register.
- BR-61: A new customer can enter a referral code only at registration. A customer cannot use their own code, can use only one code, and a phone number can register only once.
- BR-62: **Referral reward (cash, not coins):** the user who referred gets **₹10** and the new user gets **₹5**. These are credited as cash to the referral wallet (separate from the coin wallet).
- BR-63: Both cash rewards are credited only after the new customer's **first booking is completed** (whether Cash or GPay). Until then the referral is `pending`.
- BR-64: If that first booking is cancelled or refunded, the referral is marked `rejected` and any reward cash still unspent is reversed.
- BR-65: The Super Admin can reject a suspicious referral with a reason. Any cash already credited and still unspent is reversed. A wallet balance never goes below zero.
- BR-66: Coin reimbursements (for coins used as a payment discount) are paid by Zorrow to the salon.


## 8. Coin Reimbursement

- BR-67: When a customer uses coins, the customer pays less, but the salon still receives the full value. Zorrow reimburses the salon for the rupee value of the coins used.
- BR-68: After each month ends, the system creates a reimbursement statement for each salon. The amount is the total coin discount applied to that salon's paid invoices during the month.
- BR-69: The Super Admin pays the amount by UPI or bank transfer, or offsets it against the salon's next subscription payment, then marks the statement as `paid` with a reference.
- BR-70: The salon's Admin can view their own statements.
- BR-71: A refund or cancellation after a statement is created is adjusted in the next month's statement.

## 9. Advertisements (Super Admin + Salons)

- BR-72: **Platform advertisements** are banners created by the Super Admin. Each has a title, image, link, start date and end date, and can target by **km radius** (location-based).
- BR-73: Customers see a banner only while it is `active` and inside its dates, filtered by their current location.
- BR-74: **Salons (Admins) can also create their own advertisement banners** after paying an ad fee to Zorrow. Salon ads are also location-targeted by km radius.
- BR-75: Salon ad payment is recorded by the Super Admin before the ad goes live.
- BR-76: Ended banners are kept in history.

## 10. Inventory (controlled by Super Admin)

- BR-76: Inventory is Zorrow's own product stock. Only the Super Admin can add or change categories, products, suppliers and stock.
- BR-77: Salon Admin and Staff can view the product list and what is in stock.
- BR-78: A salon's Admin can place a product order for items in stock. Order status flow: `requested → confirmed → delivered`, or `cancelled`. Only the Super Admin moves an order forward. The salon's Admin can cancel it while it is still `requested`.
- BR-79: Stock never goes below zero. Stock is reserved (reduced) when an order is confirmed and returned if a confirmed order is cancelled.
- BR-80: Stock increases when a restock order from a supplier is marked received.
- BR-81: Each product has a minimum stock level. When stock falls to or below it, an alert goes to the Super Admin.
- BR-82: Payment for product orders is arranged outside the app in version 1.

## 11. Notifications

- BR-83: A customer receives a confirmation when a booking is made and a cancellation notice when it is cancelled.
- BR-84: A reminder is sent **24 hours** before the appointment **(configurable)**.
- BR-85: A failed notification is retried up to 3 times, then marked `failed`.
- BR-86: Notification templates are part of the system and are changed by the development team. The Super Admin can view them.

## 12. Reviews

- BR-87: Only a customer with a **completed** appointment can review it, and only once.
- BR-88: Ratings are whole numbers from 1 to 5.
- BR-89: A review is published immediately. There is no moderation in version 1. The Super Admin can view all reviews.
- BR-90: A salon's and a stylist's average rating includes all their reviews.

## 13. Data

- BR-91: Records are deactivated, not deleted, when they have history (users, services, products, offers, salons).
- BR-92: All dates are stored in UTC and shown in the salon's local time zone (Asia/Kolkata).
- BR-93: Money is stored with two decimal places in the salon's local currency (INR).

---

## 14. Staff Invitation Flow

- BR-94: An Admin can search a registered user by their phone number. If the phone number belongs to a registered user, the Admin can send an invitation.
- BR-95: An invitation notification is sent to the target user's device.
- BR-96: The invitation has a **7-day expiry**. If the user does not accept within 7 days, the invitation is automatically set to `expired` and the user is not added to the salon.
- BR-97: A user can hold at most one pending invitation at a time per salon.
- BR-98: Once accepted, the user's role for that salon context becomes `staff`. They retain their `user` role for personal bookings.
- BR-99: An Admin can cancel an outstanding invitation before it is accepted.

---

## 15. Platform Content (Services, Categories, Amenities)

- BR-100: The Super Admin maintains a **global list of service categories** (e.g. Hair, Skin, Nails) that all salons choose from.
- BR-101: The Super Admin maintains a **global list of services** (e.g. Haircut, Facial) under each category.
- BR-102: The Super Admin maintains a **global list of amenities** (e.g. AC, Parking, Wi-Fi) that salons can tag themselves with.
- BR-103: Salons do not create their own categories or amenities; they select from the Super Admin's lists. Salons do create their own service offerings (with price and duration) based on the global service list.
- BR-104: The Super Admin can add, update and deactivate any item in these global lists. A deactivated item is hidden from the selection lists but kept in history.