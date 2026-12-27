# PRD: Restaurant QR Ordering and Billing Platform

| | |
|---|---|
| Status | Ready for founder approval. Reviewed by seven panel roles, then by a critic (two passes) and a builder. |
| Date | 2026-12-27, updated 2026-12-28 with founder answers |
| Market | India, prices in INR, times in IST |
| Source | [original-brief.md](original-brief.md) (founder's words, verbatim) |

**How to read this document.** Requirements have IDs such as `ORD-4`. Each is written so that a developer can build it and a tester can check it. Tags show where a rule came from:

- **[Brief]**: stated by the founder.
- **[Decided]**: chosen by the founder on 2026-12-27 or 2026-12-28 (section 3).
- No tag: a proposal from the review panel. It becomes a decision when the founder approves this document.

---

## 1. Summary

A restaurant registers, adds its menu and tables, and prints one QR code per table. Diners scan the code, see the menu, and order from their own phones without logging in. Orders appear instantly in the restaurant's CRM, where staff accept, prepare and serve them. Several phones at one table share one running order. At the end the table generates a bill, and staff take payment by UPI QR, cash or card. Staff confirm that the money arrived and free the table for the next guests.

Restaurants get a 14-day free trial, then pay ₹499 a month or ₹4,990 a year. For an optional one-time ₹999, we build their menu from photos and give them a landing page on their own subdomain.

### Problem

In small dine-in restaurants, orders travel by voice and paper from table to waiter to kitchen to counter. Items get missed, bills are added up by hand, and guests wait both to order and to pay.

### Target customer

Owner-run, single-outlet cafes and casual restaurants with about 5 to 25 tables that already accept UPI and have no billing system, or barely use one. This is an assumption to test (section 17).

### Who gains what

| User | Value |
|---|---|
| Owner | Fewer missed items, correct totals, a daily sales view, reviews |
| Staff | Fewer trips to take orders, one live list of running orders |
| Kitchen | One clear screen showing what to cook |
| Diner | Order without waiting, see everything the table ordered, know the exact amount |

---

## 2. Scope

### In release 1

Everything in the brief is in release 1. Section 18 maps each line of the brief to a requirement.

### Added because the product cannot launch without it

| Addition | Why |
|---|---|
| Separate staff logins with roles | With one shared login, anyone could redirect payments by changing the UPI ID |
| Cash and card recording | Otherwise tables that pay by cash can never be closed honestly |
| Reject or cancel a single item | Otherwise one unavailable dish rejects a whole family's order |
| Staff can generate a bill and close an empty or unpaid table | Otherwise a dead phone or a walkout leaves a table stuck |
| Move a session to another table | Otherwise a bill stays on the wrong table when guests change seats |
| New-order sound and "disconnected" warning | A silently missed order destroys trust |
| Platform admin console | Someone must handle setup requests, subdomains and support |
| Audit trail and exceptions report | Money and permissions need accountability |
| Payment reversal and refunds | Mistakes after payment need a recorded correction |
| Test mode before go-live | Staff can practise without creating real bills |
| "Accepting orders" switch | Stops diner orders at closing time |
| Veg / non-veg / egg mark | Indian diners look for it first |

### Not in release 1

- Automatic confirmation of diner payments, or handling diners' money
- **GST or any other tax**, and any accounting service. A restaurant that must issue GST invoices needs a separate billing system (D2).
- Delivery, aggregator integration, reservations, loyalty, marketing messages
- Item variants and add-ons (enter "Dal (Half)" and "Dal (Full)" as two products)
- Stock counts, inventory, payroll
- Service charge, packing charge, tips on the bill, free-form discounts
- Merging tables, and a calculator that splits the bill per person
- Silent printing to kitchen or receipt printers (normal browser printing is included)
- Several outlets under one account, custom domains, public reviews, native apps
- Offline ordering, SMS or WhatsApp, languages other than English
- Businesses other than restaurants. Section 21 proposes how to add them later.

---

## 3. Key decisions

### Decided by the founder

| # | Decision | Alternatives considered | Why it matters |
|---|---|---|---|
| D1 | **Staff take every payment.** They show the bill's UPI QR on a counter screen, a waiter's phone or the printed bill. The customer can also use the restaurant's own QR stand or soundbox, cash or card. The diner's phone shows no payment button, QR or UPI ID. (Changed 2026-12-28) | "Pay by UPI app" button; saved QR; payment gateway | Free, works at any amount with one phone, and avoids NPCI's limits on app links and saved QRs. |
| D2 | **GST is completely out of scope.** Bills show items, coupon, round-off and total. (Changed 2026-12-28) | GST invoices for registered restaurants | Much smaller build. It limits the market to restaurants that do not need GST invoices from this product. |
| D3 | **Restaurants pay us through a gateway with auto-debit.** | Manual payment confirmed by admin; pay online each period | Renewal without chasing, in exchange for handling mandates and failed debits. |
| D4 | **₹999 is collected before setup work starts.** The trial begins at handover. | After the trial, as the brief reads | We do not do unpaid work, and our working time does not use up the trial. |
| D5 | **We provide no accounting service.** | Tax reports and exports | The restaurant handles its own accounts. |
| D6 | **The founder runs this alone, without a registered business.** ₹499, ₹4,990 and ₹999 are final prices with no GST added. | Register first | Keep the build and the running effort small. Gateway approval must be checked early (O1). |

### Proposed interpretations of the brief

| # | Brief | Interpretation |
|---|---|---|
| P1 | "One time setup fee" and "one time setup is optional" | Only restaurants that opt in pay ₹999 |
| P2 | Amount in QR "in future"; later "given Upi and final billing amount" | Every bill QR contains the exact amount from day one. Staff show it; the diner's phone does not (D1). Table QRs never contain a UPI ID. |
| P3 | "New scan on that table will start a new session" | The session is created by the first **order** after a scan, so people who only look at the menu do not occupy a table |
| P4 | "Each products go inside the section (not only one necessariry)" | A section holds many products, and a product may appear in several sections |
| P5 | "Per food if less than 5 items" | Counts different dishes on the bill, not quantity. 1 to 4 dishes: rate each. 5 or more: overall rating only. |
| P6 | "Regardless if previous order is accepted or rejected" | A table can order again at any time until a bill is generated |
| P7 | Subdomain comes with paid setup, but every restaurant needs table QRs | Table QRs use a permanent shared address and work for everyone. The subdomain hosts the landing page. |
| P8 | Kitchen "just to show a summary" | The kitchen screen is read-only. Counter staff mark food ready. |

---

## 4. Users and permissions

**Diner:** no login. **Restaurant roles:** Owner, Manager, Staff (waiter or counter), Kitchen. **Platform admin:** the founder.

`Y` allowed. `R` allowed with a recorded reason. `-` not allowed. The server enforces every rule, and every restaurant role is limited to its own restaurant.

| Action | Owner | Manager | Staff | Kitchen | Platform admin |
|---|---|---|---|---|---|
| View running orders and tables | Y | Y | Y | Kitchen screen only | - |
| Accept orders, add orders, mark ready or served | Y | Y | Y | - | - |
| Reject an order or item | R | R | R | - | - |
| Cancel an item that has never been ready | R | R | R | - | - |
| Cancel an item that is or was ready or served | R | R | - | - | - |
| Undo a mistaken Ready or Served tap | Y | Y | Y | - | - |
| Mark a product sold out or available | Y | Y | Y | - | - |
| Generate bill, record payment, free table, move table | Y | Y | Y | - | - |
| Reopen an unpaid bill (add items, apply a coupon, fix a mistake) | R | R | R | - | - |
| Close a table unpaid | R | R | R | - | - |
| Write off, reverse a payment, record a refund | R | R | - | - | - |
| Edit menu and prices | Y | Y | - | - | During paid setup only |
| Manage tables, QRs, coupons, reject reasons | Y | Y | - | - | - |
| Sales, reviews, diner contacts, audit trail | Y | Y | - | - | - |
| Manage staff logins | Y | - | - | - | - |
| Change UPI ID | Y | - | - | - | **Never** |
| Subscription and setup purchase | Y | - | - | - | View, extend trial (R) |
| Block a restaurant, set subdomain live | - | - | - | - | R |
| Recover a lost Owner email | - | - | - | - | R |

- **ROLE-1** The Owner signs in with an email OTP. The Owner creates other users with a login ID and password, which need no email address, and can reset or disable them. Each restaurant has a short code. Staff sign in with restaurant code, login ID and password.
- **ROLE-2** Disabling a user ends that user's open sessions and live streams within 60 seconds.
- **ROLE-3** Kitchen screens never show prices, diner names or phone numbers. Staff never see diner phone numbers.
- **ROLE-4** Platform admins need a second sign-in factor. With a recorded reason, visible to the Owner in the audit trail, an admin can view a restaurant's settings and menu. Admins cannot open its orders, bills, sales, reviews or diner contacts.

---

## 5. Main journeys

### 5.1 Restaurant: sign-up to first order

1. Enter restaurant name, owner name, email and phone, then verify the email with an OTP. **[Brief]**
2. Choose **"I will add my menu"** or **"Set it up for me, ₹999"**. **[Brief]**
3. Work through a checklist: UPI ID, address, menu, tables.
4. Place a test order, then print the QR codes and go live.

### 5.2 Dine-in: a father and daughter at Table 4

```mermaid
sequenceDiagram
    participant F as Father's phone
    participant D as Daughter's phone
    participant S as Server
    participant C as CRM (staff)
    F->>S: Scan Table 4 QR
    D->>S: Scan Table 4 QR
    F->>S: Place order (2 naan)
    S-->>C: New order, sound plays
    S-->>D: 1st Iteration appears
    C->>S: Accept
    D->>S: Place order (1 pasta)
    S-->>F: 2nd Iteration appears
    C->>S: Accept, Ready, Served (both)
    F->>S: Generate bill, apply coupon, confirm
    S-->>D: Bill shown, ordering paused
    F->>S: Optional: name, number, review
    C->>F: Show UPI QR, or take cash or card
    C->>S: Check own UPI app, confirm payment, free table
    S-->>F: Receipt
```

### 5.3 Takeaway

The customer scans the counter's takeaway QR or opens the takeaway link, orders, and gets a token number. Staff accept. The customer generates the bill and pays. Staff hand over the food after recording the payment. Any number of takeaway orders can run at once, and none of them touches a table.

---

## 6. Lifecycles

These rules are the core of the product. Every status change happens on the server. An action on an outdated status is refused, and the user is shown the current one.

### 6.1 Table session

A session is one party's visit. A table has **at most one** session that is not Closed.

```mermaid
stateDiagram-v2
    [*] --> Open: first order (diner or staff)
    Open --> Billing: bill generated
    Billing --> Open: staff reopen (no payment recorded)
    Billing --> Closed: payment confirmed, or closed unpaid
    Open --> Closed: nothing chargeable
    Closed --> [*]
```

| Change | Who | Conditions and effects |
|---|---|---|
| Start, Open | Diner or Staff | First order. If two first orders arrive together, both join one session. |
| Open to Billing | Diner or Staff | No item is Placed, Accepted or Ready, and at least one is Served. Ordering pauses on every phone. |
| Billing to Open | Staff | Only if no payment is recorded. The bill is cancelled, its number is kept, and its coupon is released. |
| Billing to Closed | Staff | Balance is zero, or the table is closed unpaid with a reason. |
| Open to Closed | Staff | Only if every item is rejected or cancelled. No bill is made. |

Sessions never close automatically. The Tables screen highlights sessions that need attention (`TBL-6`).

### 6.2 Order item and iteration

Each submitted order is one **iteration**, numbered 1, 2, 3 within the session. Status is held per item, but staff normally use one button for the whole order.

```mermaid
stateDiagram-v2
    [*] --> Placed: diner submits
    [*] --> Accepted: staff adds
    Placed --> Accepted: staff accept
    Placed --> Rejected: staff reject, reason
    Placed --> Cancelled: diner cancels
    Accepted --> Ready: food is ready
    Ready --> Served
    Accepted --> Cancelled: staff, reason (manager if ever Ready)
    Ready --> Cancelled: manager, reason
    Served --> Cancelled: manager, reason
```

- While the session is Open, staff can undo a mistaken tap: Served back to Ready, or Ready back to Accepted. Once an item has been Ready, only a Manager or Owner can cancel it, even after an undo. Every undo is audited and listed in `SALE-5`.
- Rejecting or cancelling part of a quantity splits the line in two, each with its own status.
- **Order status is derived.** Placed until staff decide. After that, ignore rejected and cancelled items: all served means Served; all ready or served means Ready; otherwise Accepted. If no items remain, the order is Rejected when all were rejected, and Cancelled in any other case.
- Rejected and cancelled items are never charged, and they do not block the bill.

### 6.3 Bill

| Status | Meaning | Next |
|---|---|---|
| Issued | Number assigned, contents frozen, ready for payment | Paid, Cancelled, Due |
| Paid | Payments less reversals cover the total | Final, unless a payment is reversed. A refund does not change the status. |
| Cancelled | Reopened before payment, or replaced (takeaway, 6.4). The number is never reused. | Final |
| Due | Table freed without full payment | Paid (collected later) or Written off |
| Written off | Manager or Owner gave up the balance, with a reason | Final, unless a payment is reversed. The bill then becomes Due for the reversed amount, and the earlier write-off stays. |

Only staff can mark a bill Paid.

**Correcting payments:**

- A **reversal** corrects a payment recorded by mistake, such as a faked UPI payment. If it leaves a balance, the bill becomes Due when the table is already closed or the takeaway collected. Otherwise it returns to Issued.
- A **refund** is money given back to the guest after payment. A Manager or Owner records the amount, method and reason (`INV-4`). Returning excess, for example when two people both paid, is recorded separately and does not change sales.
- Money that arrives for a cancelled bill with no replacement is recorded on that bill as excess to be refunded.
- Wherever this document says "no payment recorded", it means no payment that is still in force. Reversed payments do not count.

### 6.4 Takeaway order

Placed, Accepted, Ready, **Collected**, using the item rules above. There are three differences:

- A bill can be generated as soon as the order is Accepted.
- Collected requires a Paid bill.
- An uncollected order, or one item of it, can be cancelled. Staff can do this if the item has never been ready and no payment is recorded. Otherwise a Manager or Owner must do it.
  - **One item:** the bill is replaced at once by a new one for the remaining items. The coupon stays if its minimum is still met. Payments already recorded move to the new bill, and any excess is shown as "Refund due".
  - **Whole order:** the bill is cancelled, and payments already recorded are shown as "Refund due". The customer sees "Order cancelled. Do not pay this bill."
  - Before cancelling, staff check whether money has arrived that is not recorded yet.
- Staff can reopen an unpaid takeaway bill in the same way as a table's bill.

### 6.5 Subscription

| Status | Ordering | Next |
|---|---|---|
| Unverified | No access | Trial, when the email OTP is correct |
| Trial (14 days) | Full | Active when the trial ends with a successful payment; otherwise Grace |
| Active | Full | Grace if a renewal is not paid. Suspended, without Grace, if the Owner cancelled and the paid period ends. |
| Grace (7 days) | Full, with a banner in the CRM | Active on payment; Suspended after 7 days |
| Suspended | No **new** sessions or takeaways. Open tables can order, bill and close as usual. | Active on payment |

**Blocked** is a separate switch, set and lifted by a platform admin with a reason. It has the same effect as Suspended, and it does not change the subscription status or its dates.

---

## 7. Restaurant onboarding

### 7.1 Registration

- **REG-1 [Brief]** Collect restaurant name, owner name, email and phone. Email is verified by OTP. Phone is stored but not verified.
- **REG-2** OTPs have 6 digits, last 10 minutes and allow 5 attempts. Resend is possible after 60 seconds and replaces the old code. Limit requests per email and per IP address.
- **REG-3** Registration and sign-in show the same "We sent a code" screen, whether or not the email has an account. An existing Owner is then signed in.
- **REG-4** One free trial per email. A repeated phone number or UPI ID is flagged to admins and blocks nothing, because one owner may run two cafes.
- **REG-5** Sign-up states clearly: "Bills from this product are simple bills, not GST invoices." The address is required before go-live. A 14-digit FSSAI number can be entered and is then printed on every bill.

### 7.2 Go-live checklist

- **GO-1** The CRM shows a checklist. Diner ordering stays off until the email is verified, the UPI ID is confirmed, the restaurant's address is entered, at least one product is available, and either a table exists or takeaway is on. The Owner then taps **Go live**. Until then a scan shows "This restaurant is not taking orders here yet."
- **GO-2 [Brief]** The UPI ID is required. The Owner types it twice. Someone then pays ₹1 to a test QR **from a different bank account**, such as a partner's or staff member's phone, because apps may refuse a payment to oneself. The Owner confirms that the name shown was correct and that the money arrived.
- **GO-3** To change the UPI ID, the Owner needs a fresh email OTP. We email the old and new IDs to the Owner. Bills already issued keep their old ID.
- **GO-4** Changing the Owner's email needs an OTP to both the old and new addresses. The UPI ID cannot be changed for 24 hours afterwards. If the old address is lost, a platform admin can change it after a recorded identity check. The old address is notified, and the UPI ID then stays locked for 72 hours.
- **GO-5** Before go-live, a signed-in Owner or Manager can open a test table from the CRM, including on a phone through a temporary QR, and run a full order. Test bills use numbers such as `TEST-1` and show "TEST, do not pay" instead of a payment QR. Test records never affect sales or coupon counts and are deleted at go-live.

### 7.3 Assisted setup (₹999, optional)

- **SET-1 [Decided]** The Owner pays ₹999 online first, then uploads menu images and chooses a subdomain name.
- **SET-2** Request statuses: Awaiting payment, Awaiting material, In progress, Owner review, Completed, Cancelled. An admin can return a request to Awaiting material with a message, for example when an image is unreadable.
- **SET-3** Items an admin creates stay hidden from diners until the Owner approves them. One round of changes is included and returns the request to In progress. With no reply for 7 days, the request is marked Completed. Admins can edit the menu only from In progress to Completed.
- **SET-4** Proposed limits, stated before payment: up to 100 products and one landing page, with dish photos supplied by the restaurant. Target: ready for review 2 working days after usable images arrive.
- **SET-5** The fee is refundable until the request reaches In progress.
- **SET-6 [Decided]** Paying ₹999 during the trial pauses the trial clock and keeps full access. A new 14 days start at handover, when the request is Completed. If the restaurant sends no usable images for 30 days, the request is cancelled and the trial days that were left resume. The fee is refunded only if work never reached In progress. Admins can extend a trial with a reason.
- **SET-7** Setup can also be bought later, including during Grace or Suspended. It then does not restart a trial or change the subscription.

### 7.4 Subdomains and landing page

- **SUB-1 [Brief]** The restaurant chooses its own name. Names have 3 to 30 characters: lowercase letters, digits and hyphens, with no hyphen at either end. They are unique. Reserved names such as `www`, `app`, `order`, `api`, `admin` and `mail` are refused.
- **SUB-2 [Brief]** An admin creates the subdomain manually, then marks it Live. The application finds the restaurant from the web address, so a new subdomain needs no code change or deployment.
- **SUB-3** An unknown or disabled subdomain shows a neutral "not found" page. Only an admin can change a name after it is Live. An old name is never given to another restaurant.
- **SUB-4** The landing page uses one standard template: name, logo, photos, address, hours, phone, "View menu" and "Order takeaway". Owners and Managers edit this content in Settings, and admins can do so during setup.
- **SUB-5** Printed QR codes never depend on the subdomain (`TBL-2`).

> **Suggestion:** one wildcard DNS record and certificate would replace the manual step for every customer. The application works the same either way.

---

## 8. Restaurant CRM

### 8.1 Menu

- **MENU-1 [Brief]** The menu is divided into sections. A product has a name, "serves" text (for example "1-2"), a price and images. It can belong to several sections but has one price and one sold-out switch.
- **MENU-2** Each product also has a veg, non-veg or egg mark (required) and a description (optional).
- **MENU-3** Up to 3 images per product, as JPEG, PNG or WebP up to 10 MB each. The first is the cover. Images are optional, and location data is removed from them.
- **MENU-4** Prices must be above zero. Sections and products can be reordered.
- **MENU-5** Editing or archiving a product never changes orders already placed. A product that has been ordered is archived, not deleted.
- **MENU-6 [Brief]** Staff can mark a product sold out or available in one tap. Diner menus update live, and the item stays visible but greyed out. There is no automatic reset. The Menu screen lists everything currently sold out.
- **MENU-7** Marking a product sold out blocks new orders for it, including from carts. Orders already placed are not changed.

### 8.2 Tables and QR codes

- **TBL-1 [Brief]** Owners and managers create tables with unique names. Each table has its own QR.
- **TBL-2** A table QR holds a permanent web address on a shared ordering domain, with a long random code. It contains no table number and no UPI ID.
- **TBL-3** QRs can be printed singly or all together, at least 3 cm wide, with the restaurant and table name beside them.
- **TBL-4** A QR can be regenerated after a warning that the old print will stop working. A table with a live session cannot be archived.
- **TBL-5** The Tables screen shows each table as Free, Ordering, Served, or Bill issued. "Ask staff for the bill" and "Ask to add items" appear as alerts on the table. They change nothing by themselves, and staff can clear them.
- **TBL-6** A table is highlighted when a bill has been open for more than 15 minutes, an order has had no response for 3 minutes, or a session has had no activity for 60 minutes.
- **TBL-7** Staff can move a session to a free table. Every phone in the session moves with it.

### 8.3 Running orders

- **RUN-1 [Brief]** One live board has the columns New, Preparing, Ready and Served, for dine-in and takeaway. Each card shows table or token, iteration, items, notes and time waiting.
- **RUN-2 [Brief]** "Accept" takes one tap and accepts all items. Staff can also untick unavailable items, give a reason, and accept the rest.
- **RUN-3 [Brief]** Rejection needs a reason from a template. Defaults: Item sold out, Kitchen closing, Too busy, Cannot verify table, Other (with text). Managers can edit the list. When the reason is "Item sold out", staff are offered "Also mark sold out".
- **RUN-4 [Brief]** Staff mark an order Ready, then Served, with one tap each. Individual items can be marked separately.
- **RUN-5** A new order plays a sound that repeats every 10 seconds, on every counter device, until someone acts on it. A new order and an issued bill have different sounds, and each also shows text.
- **RUN-6** Browsers block sound until the user taps. The CRM therefore opens with "Start receiving orders", which enables and tests the sound.
- **RUN-7** If two staff act on one order, the first action wins. The second person sees who acted and the current status.
- **RUN-8** The first order of each session is marked "Check that this table is occupied".
- **RUN-9** A restaurant-wide "Accepting orders" switch pauses diner ordering at closing time. Staff can still add orders.

### 8.4 Orders added by staff

- **STF-1 [Brief]** Staff can add items to a table. This becomes the next iteration, labelled "Added by restaurant", and starts as Accepted. If the table is free, it starts a session.
- **STF-2** Staff can create takeaway orders the same way.
- **STF-3** Staff can run a whole visit without any diner phone: order, bill, payment and close.
- **STF-4** Rejecting or cancelling can apply to part of a quantity, for example 1 of 3 naan.

### 8.5 Kitchen screen

- **KIT-1 [Brief]** A read-only screen for a tablet or TV shows only what needs cooking. It has a total per dish, and tickets by order, oldest first, with table or token, quantity, notes and time waiting.
- **KIT-2** Items leave the screen when marked Ready. A cancelled item stays struck through for 2 minutes.
- **KIT-3** Text can be read from 2 metres. When disconnected, a full-width banner says "Not receiving orders. Check with the counter."

### 8.6 Coupons

- **CPN-1 [Brief]** Each restaurant manages its own coupons. Fields: code, flat or percentage discount, maximum discount (required for percentages), minimum order value, start and end dates, total number of uses, on or off.
- **CPN-2** One coupon per bill. A discount never exceeds the subtotal.
- **CPN-3** A use is counted when the bill is generated and returned if that bill is cancelled. When a table's bill is reopened, the coupon must be entered again. Takeaway replacements follow section 6.4. The last remaining use cannot be taken by two bills.
- **CPN-4** A refused coupon states why: not found, not active, expired, minimum not reached, or fully used. Repeated wrong codes are rate-limited.
- **CPN-5** "Once per customer" is not offered, because diners' phone numbers are optional and unverified.
- **CPN-6** After its first use a coupon can be switched off but not edited.

### 8.7 Sales and reports

- **SALE-1 [Brief]** Sales shows, for a date range: gross sales, discounts, refunds, net sales, amounts collected by method, dine-in against takeaway, top products, and a searchable bill list.

| Term | Meaning |
|---|---|
| Gross sales | Item subtotals on bills that are not cancelled |
| Net sales | Gross sales less discounts and refunds |
| Billed total | Payable amounts, including round-off, less refunds. Cancelled bills are excluded. |
| Collected | Payments less reversals and refunds. Excess received and "Refund due" money are never included. |
| Outstanding | Unpaid balance on Issued and Due bills |
| Written off | Balances given up |

- **SALE-2** For the bills **issued in the chosen range**, as they stand now: Billed total = Collected + Outstanding + Written off.
  Money received **by payment date** is a separate figure and need not match.
  Money received **by payment date** is a separate figure and need not match.
- **SALE-3** Sales use a business day that starts at 04:00, so late-night orders fall on the right day. Bill dates use the calendar date.
- **SALE-4** A day summary shows the money confirmed that day per method, so the Owner can compare the UPI total with their own UPI app. This is the main safeguard against faked payments.
- **SALE-5** An exceptions report lists, per user: rejections, cancellations after ready, undone Ready or Served taps, reopened bills, unpaid closes, write-offs, reversals, and UPI payments without a reference.
- **SALE-6** The bill list can be exported as CSV.

### 8.8 Other CRM screens

Dashboard with go-live checklist, Bills, Coupons, Reviews, Staff, Settings, Subscription, Setup request, and Audit trail.

---

## 9. Diner experience

### 9.1 Scanning and joining a table

- **DIN-1 [Brief]** Scanning opens the menu directly, with no login or app.
- **DIN-2** A scan lets that phone order at that table. A phone that has not joined a session loses this permission after 2 hours. Every phone in a session loses it when that session closes, and must scan again.
  - After a scan, the browser moves to an address without the table code. Refreshing, sharing or bookmarking that page gives no new permission.
  - Opening the QR's own address again counts as a new scan. Staff acceptance and `RUN-8` cover that remaining risk.
- **DIN-3 [Brief]** Any phone that scans during a session can join it and add orders. Phones that scanned the free table in the 30 minutes before its first order join automatically. Every other phone that has not joined is asked the `DIN-4` question before it sees or adds to a session.
- **DIN-4** If a session was already open at the time of the scan, the diner is asked "This table has an open order. Is this your group?" No order details are shown before they answer. "No" tells them to ask staff, and when the old session closes, that phone counts as having just scanned the free table. This protects new guests when staff forgot to free the table.
- **DIN-5** Phones appear to each other as "You", "Guest 1", "Guest 2".
- **DIN-6** After a session closes, its phones can still view their own bill for 24 hours, but cannot order.

### 9.2 Ordering

- **ORD-1 [Brief]** The menu shows section tabs, search, and for each product its image, name, veg mark, serves text and price.
- **ORD-2 [Brief]** Diners add products to a cart, with a quantity and a note of up to 140 characters for each.
- **ORD-3** The cart is private to each phone. Other people see items only after the order is placed.
- **ORD-4** When an order is placed, the server rechecks price, availability and session status. If something changed, no order is made. The diner sees exactly what changed, and the cart is kept.
- **ORD-5** Tapping twice, or retrying on a weak network, creates one order only. "Order placed" appears only after the server confirms it.
- **ORD-6 [Brief]** Everyone at the table sees the full list of orders in sequence as "1st Iteration", "2nd Iteration", "3rd Iteration", with time, who ordered, items, notes, status and running total. Rejected items stay visible with their reason and add ₹0.
- **ORD-7** Iterations are numbered in the order the server receives them. Two orders sent together become two iterations. Numbers never change.
- **ORD-8** The phone that placed an order can cancel it until staff accept it.
- **ORD-9** An order with no response for 3 minutes shows "Please tell a staff member".
- **ORD-10** A phone can have at most 3 orders waiting for acceptance, and a table at most 10. Limits are not based on IP address, because guests share the restaurant's Wi-Fi.

### 9.3 Bill and payment

> **Why the diner's phone has no pay button.** NPCI's [UPI Consolidated Circular v1.0](https://www.npci.org.in/uploads/UPI_Consolidated_Circular_f9c023a0ef.pdf) (18 September 2026), clause 7.9, does not allow app links to personal UPI IDs or to offline merchants that are not verified, at any amount. Paying from a saved QR image is limited to ₹2,000. A QR shown by staff has neither problem.

- **BILL-1 [Brief]** Any diner in the session, or staff, can tap **Generate bill** when nothing is in progress and at least one item was served. If it is unavailable, the button says why, for example "3rd Iteration is still being prepared", and offers "Ask staff for the bill".
- **BILL-2 [Brief]** The review screen shows items and total, and accepts a coupon. **Confirm** issues the bill. If the order changed in the meantime, the diner reviews it again.
- **BILL-3** If two people confirm together, one bill is created and both see it.
- **BILL-4 [Decided]** Once the bill is issued, the diner's phone shows its items, total and number, and "Please pay at the counter or ask our staff". It shows no payment button, QR or UPI ID. Staff are alerted that the table wants to pay.
- **BILL-5 [Decided]** Staff take payment in any of these ways:
  - **Bill QR**, shown full-screen on any CRM device, including a waiter's phone, or printed on the bill.
  - **The restaurant's own QR stand or soundbox**, where the customer types the amount.
  - **Cash or card.**
- **BILL-6** The bill QR contains the restaurant's UPI ID, payee name, amount and bill reference. On screens it always asks for the remaining balance. A printed QR keeps its original amount, so after a part payment staff use the screen or print again.
- **BILL-7** To order more after the bill, a diner taps "Ask to add items", and staff reopen it after checking that no money arrived. A new bill with a new number is issued later. Money that arrives for a cancelled bill is recorded against its replacement.
- **BILL-8** If the payable amount is ₹0, no QR is shown and staff can close the table.

### 9.4 Confirming payment and freeing the table

- **PAY-1 [Brief]** Staff check that the money arrived, then tap **"Payment received, free table"**. This records the payment, marks the bill Paid and closes the session in one step. The amount defaults to the balance. If less is entered, the button reads "Record part payment" and the table stays open.
- **PAY-2** The screen reminds staff to check the restaurant's own UPI app or soundbox, not the diner's phone.
- **PAY-3** Each payment records method (UPI, cash or card), amount, optional reference, user and time. One bill can have several payments, which covers guests who split it. Warn if a UPI reference was used before.
- **PAY-4** A short payment leaves a balance, and the table stays open until it is settled or closed unpaid. Any excess is recorded separately and never counted as sales.
- **PAY-5** If a guest leaves without paying, staff choose **"Close unpaid"** with a reason. The table is freed, the bill becomes Due, and the Owner is notified by email and in the CRM. Any staff member can later record payment. Only a Manager or Owner can write it off.
  - If no bill exists yet, this step issues one for the served items. Items not yet served must first be marked served or cancelled.
- **PAY-6** If staff change or reopen a bill while someone else is confirming it, the confirmation is refused and the new amount shown.
- **PAY-7** Once a payment is recorded, the bill cannot be reopened. Guests who want more start a new session.
- **PAY-8 [Brief]** After closing, the next order from a new scan starts a new session with 1st Iteration.

### 9.5 Name, number and review

- **REV-1 [Brief]** After the bill is generated, the diner is asked for name, number, an overall rating, and a rating per dish if the bill has fewer than 5 different dishes. Ratings are 1 to 5 stars with an optional comment.
- **REV-2** These appear below the payment details and never block payment. Everything can be skipped.
- **REV-3** One review and one set of contact details per session or takeaway order, kept if the bill is reissued. The first phone to submit wins. It can be submitted until 24 hours after the table closes or the order is collected.
- **REV-4** Reviews are visible to the restaurant only.
- **REV-5** Name and number come with a short notice (`PRIV-1`). Other phones at the table never see them.

### 9.6 Takeaway

- **TKW-1 [Brief]** Each restaurant has one takeaway QR and link, also used by the landing page. Takeaway never starts or joins a table session.
- **TKW-2 [Brief]** Each order is independent, even when several come from the same phone. A customer sees only their own orders.
- **TKW-3** A name is required and a phone number is optional. The customer gets a token number that is unique for the business day.
- **TKW-4** The bill can be generated and paid once the order is accepted, using the same bill screen and coupons as dine-in.
- **TKW-5** Food can be marked Collected only after payment is recorded. A restaurant that wants payment before cooking can simply wait for it.
- **TKW-6** The order's private link reopens it on the same phone. Staff can search by token or name.
- **TKW-7** Owners can turn takeaway off.

### 9.7 Wording for difficult moments

| Moment | Text |
|---|---|
| Order rejected | "The restaurant could not take your 2nd Iteration. Reason: Kitchen closing. You will not be charged for it." |
| Part rejected | "Paneer Tikka is not available. The rest of your order is being prepared." |
| Sold out in cart | "Paneer Tikka just sold out. Remove it to order your other 3 items." |
| Bill requested by someone else | "Someone at your table asked for the bill, so ordering is paused. Your cart is saved." |
| Bill issued | "Your bill is ₹815. Please pay at the counter or ask our staff." |
| Sending uncertain | "We are checking whether your order reached the restaurant. Please do not order again yet." |

---

## 10. Bill calculation and format

### 10.1 Calculation

The server does all calculations in whole paise and ignores totals sent by a browser. Halves round up.

1. **Subtotal** = sum of price × quantity for chargeable items, at the price when each order was placed. Chargeable means Served for dine-in, and accepted and not cancelled for takeaway.
2. **Discount** = coupon amount after its cap, never more than the subtotal.
3. **Total** = subtotal less discount. No tax is added. The menu price is the final price.
4. **Payable** = total rounded to the nearest rupee. The difference is shown as "Round off".

**Acceptance examples.** 2 Paneer Tikka at ₹245, 3 Butter Naan at ₹45, 1 Dal Makhani at ₹265.

| Line | 10% coupon, maximum ₹75 | 15% coupon, maximum ₹200 |
|---|---|---|
| Subtotal | 890.00 | 890.00 |
| Discount | -75.00 (89.00, capped) | -133.50 |
| Total | 815.00 | 756.50 |
| Round off | 0.00 | +0.50 |
| **Payable** | **815.00** | **757.00** |

### 10.2 What a bill shows

- **INV-1** The title is "Bill", never "Invoice" or "Tax Invoice". It shows restaurant name and address, FSSAI number if entered, bill number, date and time, table or token, items, quantity, rate, amounts, discount, round-off and payable.
- **INV-2** Bill numbers count up from 1 for each restaurant. A number is never reused, and cancelled bills stay in the list.
- **INV-3** An issued bill never changes. It stores its own copy of prices, coupon terms, UPI ID and restaurant details.
- **INV-4** After payment, a mistake is corrected with a **refund** linked to the bill, up to the amount collected. The money is returned outside our system, and the bill shows "Refunded ₹…".
- **INV-5** Bills are issued in the restaurant's name. We never hold or route diners' money.
- **INV-6** No service charge, fuel charge or UPI fee can be added.

---

## 11. Our subscription billing

- **SUBS-1 [Brief]** 14-day free trial, then ₹499 per month or ₹4,990 per year. Yearly saves ₹998 against twelve monthly payments.
- **SUBS-2** No payment details are needed to start the trial. Self-serve trials start when the email is verified. Assisted trials follow `SET-6`.
- **SUBS-3 [Decided]** The Owner approves an auto-debit by UPI AutoPay or card through a payment gateway. If this is done during the trial, the first debit happens when the trial ends, or as soon as the 24-hour notice allows, so no free days are lost. If the trial end moves, the debit moves with it. If the gateway cannot do that, we cancel the mandate before its old date and ask the Owner to approve a new one. Outside a trial, the first payment is taken at approval.
- **SUBS-4** The gateway's signed server notification is the only proof of payment. A browser returning from the payment page proves nothing. Repeated or out-of-order notifications must not extend a subscription twice. A daily check compares our records with the gateway's.
- **SUBS-5** The payer's bank must send notice at least 24 hours before each debit. We also email 3 days before.
- **SUBS-6** After a failed debit, retry within the limit (NPCI allows one attempt and three retries per UPI AutoPay cycle). The subscription moves to Grace, and the Owner gets an email and a banner. While a debit result is pending, the status does not change for up to 48 hours.
- **SUBS-7** The Owner can always pay the current period through a one-time online payment. This covers failed debits and banks that do not support mandates. It cancels all remaining retries for that period. If both payments still succeed, the later one is refunded automatically and the Owner is emailed. It never adds a second period. A one-time payment made during the trial starts the first paid period when the trial ends, and the status stays Trial until then. Whenever a payment changes the end of the paid period, the next auto-debit moves to that date, following `SUBS-3`.
- **SUBS-8** Mandates that are paused or revoked in the Owner's UPI app appear in the CRM within a day, with a prompt to set up a new one.
- **SUBS-9** Changing plan takes effect at the next renewal and may need a new mandate approval. There is no part-period billing.
- **SUBS-10** Cancelling stops future debits. Service continues to the end of the paid period, then Suspended applies without Grace.
- **SUBS-11** Paying during Grace continues from the old due date. Paying after suspension starts a new period that day.
- **SUBS-12** Trial reminders go out 7, 3 and 1 days before the end. While suspended, the Owner can still sign in, view and export past data, and pay.
- **SUBS-13** Diners at a suspended restaurant see "Ordering is not available here right now. Please order with staff." They never see a message about payment to us.
- **SUBS-14 [Decided]** We email a simple receipt for every payment, with no GST.

---

## 12. Platform admin console

- **ADM-1** Restaurant list with search and filters by status and plan, plus detail with trial dates, payments and activity.
- **ADM-2** Setup queue: claim a request, view images, build the menu, send it for Owner review.
- **ADM-3** Subdomain list with the statuses Requested, Live and Disabled. An admin can refuse a name, for example one that imitates a known brand.
- **ADM-4** Extend a trial, or block and unblock a restaurant, always with a reason. Show a warning if tables are open.
- **ADM-5** Gateway payments, failed debits and refunds.
- **ADM-6** Admins cannot change a restaurant's UPI ID, bills or payments.

---

## 13. Privacy, audit and security

### Privacy

India's Digital Personal Data Protection Act applies, and its main duties are expected to start on 13 May 2027. We build for it now. The restaurant is responsible for its diners' data, and we process it on the restaurant's behalf. We are responsible for owners' data.

- **PRIV-1** Diners can order, get a bill and pay without giving a phone number. Where contact details are requested, a short notice says who collects them, why, for how long and how to have them deleted. The person confirms they are 18 or older.
- **PRIV-2** There is no marketing use in release 1. We never use diner data across restaurants.
- **PRIV-3** Contact details are stored apart from the bill and not printed on it, so deleting them never changes a bill.
- **PRIV-4** Proposed retention: diner name and phone 12 months; order notes 90 days; bills, payments and audit trail 8 years.
- **PRIV-5** The restaurant can delete a diner's data on request. Restaurant terms include a data processing agreement.

### Audit trail

- **AUD-1** Record restaurant, time, user and role (or diner phone session), action, record, old and new values, and reason. Entries refer to diner contacts and reviews by ID and never contain names, phone numbers or comments.
- **AUD-2** Covers order decisions, cancellations, bills, reopening, payments, reversals, write-offs, refunds, coupons, prices, UPI ID, users, sign-ins, exports, deletions and every admin action.
- **AUD-3** Nobody can edit or delete entries. An action and its entry are saved together, or neither is.

### Security

- **SEC-1** Every record belongs to one restaurant. Automated tests try to read and change another restaurant's data through every endpoint, and must fail.
- **SEC-2** Sign-in cookies are not shared between subdomains. Every write checks which site it came from.
- **SEC-3** Restaurants can enter plain text and images only, never HTML or scripts.
- **SEC-4** OTP, sign-in, order and coupon endpoints are rate-limited.
- **SEC-5** We never store card numbers.

---

## 14. Realtime behaviour (SSE)

- **RT-1 [Brief]** Changes reach other screens through Server-Sent Events, without a refresh.
- **RT-2** An event says only that something changed, and the screen then loads the current state. Every connection and reconnection starts with a full load. A missed event therefore cannot leave a wrong screen.
- **RT-3** Each page uses one stream. The server decides what it may receive from the signed-in user or diner session, never from an ID sent by the browser.

| Audience | Receives |
|---|---|
| Diner at a table | Their session and menu availability |
| Takeaway customer | Their own orders and menu availability |
| Owner, Manager, Staff | All orders, tables and bills of their restaurant |
| Kitchen | Items to cook |

- **RT-4** The server sends a heartbeat every 20 seconds. After 45 seconds without one, the page shows "Reconnecting", loads data every 10 seconds, and keeps trying with random delays.
- **RT-5** Phones pause hidden pages. The page reloads its state when it becomes visible or the network returns. Diners get no alert while the phone is locked.
- **RT-6** When the CRM is disconnected, a red banner and sound say "New orders are not arriving. Take orders by hand."
- **RT-7** Hosting must support HTTP/2 and long-lived connections, with response buffering turned off for streams. HTTP/1.1 allows only about 6 connections per site in a browser.

### Rules when things happen at the same moment

All changes to a session, its orders and its bill are processed one at a time per session, in a database transaction. A first order and a table move also lock the tables involved. Issuing a bill also locks the coupon and the bill-number counter.

| Situation | Required result |
|---|---|
| Two first orders at a free table | One session with two iterations |
| Order placed while a bill is generated | Either the order is included and the bill is refused, or the bill is issued and the order is refused with an explanation |
| Item sold out while an order is placed | The order is refused, the item is named, and the cart is kept |
| Same order sent twice | One order |
| Two staff act on one order | The first wins, and the second sees the result |
| Two bills use a coupon's last use | One succeeds |
| Staff confirm an outdated amount | Refused, and the new amount is shown |

---

## 15. Data model

Conceptual only. Every restaurant-owned record carries the restaurant ID.

| Entity | Key contents | Important rules |
|---|---|---|
| Restaurant | Names, contacts, address, UPI ID, FSSAI (optional), switches | Email unique |
| Subdomain | Name, status | Unique, never reused |
| User | Restaurant (with its short code), role, login, active | Login unique within restaurant |
| Subscription, Mandate, Platform payment | Plan, status, dates, gateway references | Gateway event processed once |
| Setup request | Status, images, notes, admin | One open per restaurant |
| Section, Product, Product-section, Image | Menu data, order, sold out, archived | A product can be in many sections |
| Table | Name, QR code value | Both unique |
| Table session | Table, status, times, closed by | One live session per table |
| Diner device | Table, session (empty until joined), guest label, permission expiry | No personal data |
| Order | Session or takeaway, iteration or token, source, submit key | Iteration unique per session; submit key unique |
| Order item | Product, quantity, note, status, reason, was ever ready | Copies name and price when placed |
| Bill, Bill line | Number, status, amounts, copied details | Exactly one parent: a session or a takeaway order. One live bill per parent. |
| Payment, Refund | Method, amount, reference, user | Never edited, only reversed |
| Coupon | Terms, use count | Code unique per restaurant, ignoring case |
| Diner contact | Name, phone, session or takeaway order | One per visit. Can be deleted separately. |
| Review, Review item | Ratings, comment | One per session or takeaway order |
| Audit entry | See `AUD-1` | Append only |

Times are stored in UTC and shown in IST. The technology stack is not decided here. The design assumes one relational database and a server that can hold long-lived connections.

---

## 16. Quality targets

These are proposals, to be confirmed in the pilot.

| Area | Target |
|---|---|
| Menu usable on a budget Android phone on slow 4G | Under 3 seconds |
| Order submission, server time | 95% under 500 ms |
| Change visible on other screens | 95% within 2 seconds |
| Recovery after network returns | Under 5 seconds |
| Availability from 11:00 to 23:30 IST | 99.9% per month |
| Data loss and restore time after a failure | At most 5 minutes; at most 1 hour |
| Load test | 4,000 open streams with 4 orders per second (about 100 busy restaurants, or ₹49,900 a month) |
| Accessibility | WCAG 2.2 AA on diner pages; touch targets of 44 px or more; no status shown by colour alone |
| Screen sizes | Diner from 320 px; CRM from 768 px; order, table and payment actions also usable on a waiter's phone |

Every screen defines empty, loading, error, disconnected and no-permission states. Errors keep what the user typed.

---

## 17. Delivery, metrics and risks

### Milestones

These are gates, not dates. Together they form release 1.

| Milestone | Contents | Done when |
|---|---|---|
| **M0 Validate** | Customer tests and UPI device test below; gateway eligibility confirmed (O1) | Results are written down |
| **M1 Dine-in core** | Sign-in with email OTP, roles, go-live checklist and test mode, menu, tables, QR, shared ordering, running orders, kitchen, bill, payment, reversal, refund, close, audit trail, basic sales and day summary. The founder creates the pilot restaurant directly. | Backups have been restored in a test and `SEC-1` tests pass. One pilot restaurant then runs 7 service days with no lost order and no wrong total. |
| **M2 Complete service** | Takeaway, coupons, name, number and reviews, table move, full reports. The privacy notice and pilot data agreement come first. | Pilot uses each feature in real service |
| **M3 Sellable** | Self-registration, trial, auto-debit, admin console, assisted setup, subdomains and landing page | 3 restaurants go live without our help, and one real auto-debit after a trial succeeds |
| **M4 Launch** | Load test, final privacy documents, support process | Quality targets met and legal items closed |

A security review must be finished before any M3 restaurant goes live. Request the gateway account and AutoPay approval during M1, because approval takes time. Pilot restaurants have no subscription until M3, when their trial starts.

### Tests to run before building (M0)

| Assumption | Cheap test | Change plan if |
|---|---|---|
| Diners will order by phone | Printed QR to a simple menu in 3 restaurants for a weekend | Fewer than 30% of tables scan |
| Counter staff can see UPI receipts themselves | Ask 10 restaurants who receives the payment alert | Only an absent owner can. Then reconsider D1. |
| Staff will tap statuses at peak hours | Clickable prototype on a busy evening | Staff stop updating it |
| Owners will pay | Ask 10 owners to prepay | Fewer than 3 do |
| The bill QR works with common UPI apps | Scan it from a screen and from paper with GPay, PhonePe, Paytm and BHIM, on Android and iPhone, with personal and merchant UPI IDs | Any major app refuses it or changes the amount. Then rely on the restaurant's own QR stand. Also check whether an owner can pay their own UPI ID (`GO-2`). |

The thresholds are judgement, not industry benchmarks.

### Success metrics

| Metric | Definition | Proposed target |
|---|---|---|
| **Paid bills per active restaurant per week** (primary) | Bills marked Paid in 7 days, for restaurants with at least one | 100 |
| Activation | Verified sign-ups with a real order paid within 7 days (assisted: from handover) | 40% |
| Trial to paid | Trials that pay before suspension | 20% |
| Month-3 retention | First-time payers still paid in month 3 | 75% |
| Diner ordering share | Dine-in iterations placed by diners, not staff | 50% |
| Response time | Median time from order to accept or reject | Under 2 minutes |
| Bill accuracy | Bills cancelled or corrected | Under 2% |

### Risks

| Risk | Impact | Response |
|---|---|---|
| **GST law may treat the platform as an "e-commerce operator"** that owes GST on restaurant orders (section 9(5)) | Leaving GST out of the product does not remove this. It would fall on the founder personally. | Ask a chartered accountant once before charging restaurants (O2). Flat fees, no marketplace, never touch diner money. No ruling on QR-ordering software was found. |
| Staff accept a faked payment screen | Restaurant loses money | `PAY-2`, `SALE-4`, `SALE-5` |
| Staff must be present for every payment | Queues at the counter at busy times | Show the QR on a waiter's phone at the table, or print it on the bill (`BILL-5`) |
| Restaurants that need GST invoices will not buy | Smaller market | Target small, unregistered cafes. `REG-5` avoids surprises. |
| Fake orders from a photographed QR | Wasted food | Staff accept every order, `RUN-8`, `ORD-10`, `TBL-4`. A static QR cannot prove presence. |
| Staff forget to free a table | New guests see an old bill | `DIN-4`, `TBL-6` |
| Restaurant's internet fails | No new orders | `RT-6`, paper, then `STF-1` later. No offline mode. |
| Setup takes more labour than ₹999 covers | Loss per customer | `SET-4` limits. Track hours per setup. |
| Price is not unique; low-cost rivals list similar features | Weak sales | Compete on ease of setup and reliability. Validate in M0. |
| NPCI's December 2026 QR brand rules may apply to QRs we generate | QR redesign | Ask a bank or payment provider during M0 |

---

## 18. Coverage of the original brief

| Brief | Requirements |
|---|---|
| Subscription, 2 weeks free, ₹999, ₹499, ₹4,990 | SUBS-1 to 14, SET-1 |
| Optional setup from menu images | SET-1 to 7, ADM-2 |
| Landing page and restaurant-chosen subdomain, created manually | SUB-1 to 5, ADM-3 |
| Registration fields, email OTP | REG-1 to 4 |
| UPI ID required | GO-2, GO-3 |
| Tables with their own QR | TBL-1 to 4 |
| Scan, menu, cart, order without payment | DIN-1, ORD-1 to 5 |
| Accept or reject with template reason | RUN-2, RUN-3 |
| Ready, then served | RUN-4 |
| Others at the table can add orders at any time | DIN-3, section 6.1 |
| Generate bill when nothing is ongoing | BILL-1 |
| UPI QR with amount, coupons | BILL-2, BILL-5, BILL-6, CPN-1 to 6 |
| Pay via UPI apps or scanning | BILL-4 to 6. **Changed:** customers scan a QR that staff show, or the restaurant's own QR (D1) |
| Waiter verifies, table done, next scan is a new session | PAY-1, PAY-8, DIN-2 |
| Name, number, overall and per-food review | REV-1 to 5 |
| Everyone sees the numbered iterations | ORD-6, ORD-7 |
| Sections and products; name, serves, price, images | MENU-1 to 5 |
| Notes per product | ORD-2 |
| Running Orders, Sales, Tables, Kitchen, Menu screens | Sections 8.1 to 8.7 |
| Restaurant adds items to a table | STF-1 |
| Sold out | MENU-6, MENU-7 |
| Takeaway without a table session, many at once | TKW-1 to 7 |
| Realtime with SSE | RT-1 to 7 |

---

## 19. Open items

The document works with the defaults below. Correct any that are wrong.

| # | Question | Default used | Needed by |
|---|---|---|---|
| O1 | Will the gateway approve an individual without a registered business, **including UPI AutoPay**, and with which documents? | Yes. If AutoPay is refused, start with one-time payments (`SUBS-7`) each period. | M0 |
| O2 | One-time check with a chartered accountant on platform liability | No liability | Before charging restaurants |
| O4 | Lawyer review of privacy notice, retention and terms | Section 13 as written | M4 |
| O5 | Product name and domain | Not decided. Development uses placeholders, with the name and domain as settings. | **Before the first real table QR is printed,** because printed codes depend on it permanently |
| O6 | Payment gateway for our subscriptions | Choose by AutoPay support and fees. It must let us set debit dates, stop retries and refund by API. | During M1 |
| O7 | Refund policy | Monthly not refunded; yearly refundable within 7 days of payment | M3 |
| O8 | Setup limits | 100 products, one round of changes | M3 |

## 20. Facts checked and not checked

| Statement | Status |
|---|---|
| NPCI rule on UPI app links (clause 7.9) and AutoPay retries | Read in the circular itself |
| Pre-debit notice of 24 hours; debits up to ₹15,000 need no extra step | Reported from the [RBI framework, 21 April 2026](https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13374) |
| ₹2,000 limit applies to saved QR images, not to app links | Secondary source ([NPCI OC 76A copy](https://taxguru.in/finance/npci-circular-revision-transaction-limits-upi-merchants.html)) |
| FSSAI rules require the restaurant's number on food bills | Secondary source reproducing the order. The product prints it when entered. |
| Mandatory service charge barred; Delhi High Court upheld this in March 2025, appeals pending | Secondary sources |
| Privacy law main duties start 13 May 2027 | Secondary source; lawyer to confirm |
| How each UPI app treats the bill QR with a personal UPI ID | **Not tested** (M0) |
| Gateways accept unregistered individuals | [Cashfree onboarding guide](https://www.cashfree.com/docs/partners/embedded/get-started) and [Razorpay KYC list](https://razorpay.com/docs/build/llm-docs/payments/business-types-kyc-documents.md) accept other business proofs. AutoPay approval for such accounts is **not confirmed**. |
| Competitor prices | Mostly not public; not relied on here |

---

## 21. Other businesses

**Status: proposal, not part of release 1.** Sections 1 to 20 describe the restaurant product and are unchanged. This section describes how the same platform can later serve 31 more kinds of business. It needs the founder’s approval, and none of it is built.

### 21.1 Rules for adding a business

- **EXP-1** Restaurants come first. Cafés, sweet shops, bakeries, juice shops and food stalls may follow once 7 restaurants are paying and using the product daily.
- **EXP-2** Any other business starts only when about 100 restaurants are paying and 5 owners of that business have agreed to prepay. These numbers are judgement, not benchmarks.
- **EXP-3** Each business uses the same base: registration, roles, go-live checklist, QR codes, bills, payments, coupons, landing page, reviews, sales, audit trail, privacy and security (sections 4 to 14).
- **EXP-4** Decisions D1 and D2 also apply here. Staff take payments, and bills are simple bills without GST. A business that must issue GST invoices needs a separate billing system. **Open question:** customers who book from home cannot scan a QR shown by staff, so advances (`BOK-3`, `ADV-1`) and shared payments (`TUR-2`) need either staff confirming the money by hand or a payment gateway. D1 must be revisited before these are built.
- **EXP-5** Each business may have its own product name, words and look. Its data stays separate from every other business (`SEC-1`).
- **EXP-6** Reminders open a ready message that staff send from their own phone. Automatic SMS or WhatsApp stays out of scope.
- **EXP-7** Legal notes below are reminders, not advice. Rules differ by state and must be checked before selling.

### 21.2 Shared parts

Each part is built once and reused.

#### Booking

- **BOK-1** (Must) **Calendar of slots.** As the owner, I see every booking by day, person, room or court. One calendar for each thing that can be booked, with working hours, breaks and holidays. *Done when:* two people can’t get the same slot; works on a phone.
- **BOK-2** (Must) **Customer books online.** As a customer, I pick a service, day and time without calling. From the website or a QR. No app and no login. *Done when:* only free slots show; customer gets a link to the booking.
- **BOK-3** (Should) **Advance to hold a slot.** As the owner, I ask for an advance so fewer people don’t turn up. Fixed amount or percentage. The rule for cancelling is shown before paying. *Done when:* an unpaid slot is released after a set time.
- **BOK-4** (Must) **Reminders and changes.** As a customer, I’m reminded and can move my booking. Staff send a ready WhatsApp message in one tap. *Done when:* moving frees the old slot; cancelling follows the owner’s rule.
- **BOK-5** (Should) **Walk-in queue.** As a walk-in, I see my number and about how long I’ll wait. Mixes walk-ins with bookings. *Done when:* says “about”, never an exact time.

#### Timer

- **TIM-1** (Must) **Start, pause and stop.** As staff, I start a station and the charge counts by itself. The time is kept on the server, so closing the screen changes nothing. *Done when:* A power cut never loses the start time; every pause is recorded.
- **TIM-2** (Must) **Price by time.** As the owner, I set prices by hour, day and peak time. Smallest charge, rounding rule, weekday, weekend and night prices. *Done when:* price changes never affect a running session.
- **TIM-3** (Must) **Time nearly over.** As staff, I’m told 10 minutes before time ends. Alert on the counter and on the customer’s phone page. One tap adds time. *Done when:* adding time checks the next booking.
- **TIM-4** (Must) **One bill for time and food.** As a customer, I pay once for play time and snacks. Uses the same menu, orders and bill as restaurants. *Done when:* time and food show separately.

#### Plans and passes

- **PAS-1** (Must) **Plans and packs.** As the owner, I sell monthly plans, or packs such as 10 visits. Price, length, visits, freeze days and what’s included. *Done when:* old members keep their price until renewal.
- **PAS-2** (Must) **Who has paid and who hasn’t.** As the owner, I see dues in one list. Paid, due soon and late, with total money due. *Done when:* part payments are allowed; totals match the bills.
- **PAS-3** (Must) **Renewal reminder.** As the owner, I remind people before their plan ends. One tap opens a ready WhatsApp message with the amount. *Done when:* a person who paid isn’t reminded.
- **PAS-4** (Should) **Check in by QR.** As a member, I scan and I’m marked present. Shows staff the name, plan and days left. *Done when:* an ended plan shows a clear warning; one pack visit is used for each check-in.

#### Job tracking

- **JOB-1** (Must) **Job ticket.** As staff, I record what was left, its condition and the promised date. Photos, notes, price and a number tag. The customer gets a link. *Done when:* photos are saved before work starts.
- **JOB-2** (Must) **Status the customer can see.** As a customer, I check whether it’s ready without calling. Received, working, ready, handed over. Each business can rename the steps. *Done when:* link shows only that job.
- **JOB-3** (Should) **Approve the price first.** As a customer, I approve extra work before it’s done. Sends the estimate. Approve or refuse with one tap. *Done when:* work can’t be billed above the approved amount.
- **JOB-4** (Should) **Late and unclaimed jobs.** As the owner, I see jobs that are late or not collected. Sorted by promised date and money still due. *Done when:* handing over needs the balance or a reason.

#### Advance and balance

- **ADV-1** (Must) **Take an advance.** As the owner, I take part now and the rest later. Receipt for each payment, with the balance always visible. *Done when:* the balance is always total minus payments.
- **ADV-2** (Should) **Quotation to bill.** As the owner, I send a price and turn it into a bill once agreed. Each change keeps the older version. *Done when:* customer’s approval is saved with date.
- **ADV-3** (Must) **Cancel and return money.** As the owner, my cancellation rule is applied the same way for everyone. Shows how much to return by date. *Done when:* A manager can change it with a reason.

### 21.3 Overview

| # | Business | When | Uses |
|---|---|---|---|
| 1 | Restaurants and dhabas | Release 1 | Orders |
| 2 | Cafés | First | Orders |
| 3 | Sweet shops | First | Orders, Advance and balance |
| 4 | Bakeries | First | Orders, Advance and balance, Job tracking |
| 5 | Juice and ice cream shops | First | Orders |
| 6 | Food trucks and stalls | First | Orders |
| 7 | Cloud kitchens | Next | Orders |
| 8 | Food courts | Next | Orders |
| 9 | Canteens and mess services | Next | Plans and passes, Orders |
| 10 | Caterers | Next | Advance and balance, Orders |
| 11 | Small hotels and guest houses | Next | Booking, Orders, Advance and balance |
| 12 | Banquet halls | Later | Booking, Advance and balance |
| 13 | Gaming parlours | Next | Timer, Orders, Plans and passes, Booking |
| 14 | Snooker and pool clubs | Later | Timer, Orders, Plans and passes |
| 15 | Bowling and play zones | Later | Booking, Timer, Orders |
| 16 | Turfs and sports courts | Next | Booking, Advance and balance, Plans and passes |
| 17 | Salons and barber shops | Next | Booking, Plans and passes |
| 18 | Beauty parlours and spas | Next | Booking, Plans and passes, Advance and balance |
| 19 | Tattoo studios | Later | Booking, Advance and balance, Job tracking |
| 20 | Gyms | Next | Plans and passes, Booking |
| 21 | Yoga, dance and music classes | Later | Plans and passes, Booking |
| 22 | Tuition and coaching centres | Next | Plans and passes |
| 23 | PGs and hostels | Next | Plans and passes, Job tracking |
| 24 | Co-working spaces | Later | Booking, Plans and passes, Timer |
| 25 | Laundry and dry cleaners | Next | Job tracking, Advance and balance |
| 26 | Car and bike washes | Later | Job tracking, Plans and passes, Booking |
| 27 | Garages and service centres | Next | Job tracking, Advance and balance |
| 28 | Mobile and appliance repair shops | Next | Job tracking, Advance and balance |
| 29 | Tailors and boutiques | Next | Job tracking, Advance and balance, Booking |
| 30 | Photo studios | Later | Booking, Advance and balance, Job tracking |
| 31 | Pet grooming shops | Later | Booking, Plans and passes |
| 32 | Clinics and dentists | Last | Booking, Advance and balance |

### 21.4 Requirements for each business

Business 1, restaurants and dhabas, is covered by sections 1 to 20.

#### 2. Cafés

**How it works:** Customer orders at the counter or table → Gets a token → Collects when the token shows → Pays before or after

- **CAF-1** (Must) **Token screen.** A TV or tablet shows tokens being made and tokens ready. *Done when:* readable from 5 metres; ready tokens clear after collection.
- **CAF-2** (Must) **Sizes, milk and add-ons.** Small or large, oat milk, extra shot, less sugar, each with its price. *Done when:* choices print on the order slip; price changes as choices are tapped.
- **CAF-3** (Should) **Stamp card.** Buy 9 coffees and get 1 free, by phone number instead of a paper card. *Done when:* one stamp for each paid drink; staff can’t add stamps without a bill.
- **CAF-4** (Must) **Pay first or later.** The owner chooses for counter and table orders. *Done when:* pay-first orders reach the kitchen only after payment.
- **CAF-5** (Should) **Laptop hours.** Tells staff when a table has sat for 90 minutes without a new order, so they can offer something. *Done when:* time can be changed; never shown to the guest.

**Uses:** Orders. **Words on screen:** table or token, order, counter.

**Not included at first:** Coffee machine links, full stock keeping.

**Check before selling:** Food licence number on bills.

#### 3. Sweet shops

**How it works:** Customer picks sweets → Staff weigh and bill → Festival orders are booked with an advance

- **SWT-1** (Must) **Sell by weight.** Type 250 g or tap quick weights, and the price is worked out. *Done when:* price is right to the rupee for any weight; box weight can be taken off.
- **SWT-2** (Must) **Mixed box builder.** Fill a 1 kg box with several sweets at different prices. *Done when:* total weight and price always show; saved boxes can be reused.
- **SWT-3** (Must) **Festival pre-orders.** Diwali and Rakhi orders with pickup day, time slot and advance. *Done when:* orders stop when the day’s limit is full; balance shows at pickup.
- **SWT-4** (Should) **Packing list for the day.** Adds up all boxes to make for tomorrow, by sweet and weight. *Done when:* matches the open orders exactly.
- **SWT-5** (Should) **Best-before on the label.** Prints made-on and best-before dates for each sweet. *Done when:* date comes from the days set by the owner.

**Uses:** Orders, Advance and balance. **Words on screen:** counter, box, order.

**Not included at first:** Reading weight directly from a scale.

**Check before selling:** Food licence and best-before rules for sweets. Weighing scale rules.

#### 4. Bakeries

**How it works:** Customer buys at the counter or orders a cake → Pays an advance → Baker follows the day’s list → Customer collects

- **BAK-1** (Must) **Custom cake form.** Flavour, weight, eggless, message, photo, date and time in one form. *Done when:* message shows exactly as typed; date and phone number are required.
- **BAK-2** (Must) **Cake day board.** The baker sees cakes by pickup time, with photo and message. *Done when:* oldest pickup first; late cakes are marked in words.
- **BAK-3** (Must) **Advance and balance.** Take part now and see the balance at pickup. *Done when:* balance shows before handing over.
- **BAK-4** (Should) **Birthday reminder.** Next year, reminds the owner a week before the same birthday. *Done when:* only customers who agreed; one tap opens WhatsApp.
- **BAK-5** (Should) **Evening price for fresh items.** Lowers the price of today’s bread after a chosen time. *Done when:* price returns to normal next morning.

**Uses:** Orders, Advance and balance, Job tracking. **Words on screen:** counter, cake order.

**Not included at first:** Full recipe costing.

**Check before selling:** Food licence. Egg or eggless mark.

#### 5. Juice and ice cream shops

**How it works:** Customer orders → Pays → Token is called → Collects

- **JUI-1** (Must) **Three-tap billing.** Large picture buttons for the 12 best sellers. *Done when:* A common order takes 3 taps or fewer.
- **JUI-2** (Must) **Scoops, cones and toppings.** Pick scoops, cone or cup, and toppings with prices. *Done when:* free toppings can have a limit.
- **JUI-3** (Must) **Fruit of the day.** Turn seasonal fruits on or off each morning. *Done when:* changes show on the QR menu at once.
- **JUI-4** (Must) **Less sugar and no ice.** Quick buttons that print on the slip. *Done when:* choice is large on the maker’s screen.
- **JUI-5** (Should) **Hot day counter.** Shows how much more sells on hot days, using the shop’s own past sales. *Done when:* starts after 60 days of sales; always says “about”.

**Uses:** Orders. **Words on screen:** counter, token.

**Not included at first:** Freezer sensors.

**Check before selling:** Food licence number on bills.

#### 6. Food trucks and stalls

**How it works:** Customer scans at the stall → Orders and waits nearby → Phone says ready → Collects

- **TRK-1** (Must) **Today’s place and hours.** The owner taps “I’m here” and the website shows the map spot and closing time. *Done when:* switches off by itself at closing time.
- **TRK-2** (Must) **Ready alert.** The customer’s page changes and makes a sound when food is ready. *Done when:* works while the page is open; token is also called on the stall screen.
- **TRK-3** (Must) **Short menu for today.** Pick today’s dishes from the full menu. *Done when:* yesterday’s choice can be copied.
- **TRK-4** (Must) **Pause new orders.** One tap stops orders for 10 minutes during a rush. *Done when:* customers see when ordering starts again.
- **TRK-5** (Should) **Best spot report.** Compares sales by place and hour. *Done when:* needs 3 visits to a place before comparing.

**Uses:** Orders. **Words on screen:** spot, token.

**Not included at first:** Route planning.

**Check before selling:** Food licence, local vending permission.

#### 7. Cloud kitchens

**How it works:** Order arrives by website or phone → Kitchen cooks → Rider collects → Payment is matched

- **CLO-1** (Must) **Several brands, one kitchen.** Each brand has its own menu and page, and one cooking screen. *Done when:* ticket shows the brand clearly; sales show separately.
- **CLO-2** (Must) **Delivery address and area.** Customer gives an address. The owner sets areas, fee and smallest order. *Done when:* outside areas are refused politely.
- **CLO-3** (Must) **Packing check.** A list to tick before sealing: dishes, cutlery, sauces. *Done when:* can’t be marked packed until all are ticked.
- **CLO-4** (Must) **Rider handover.** Rider name, phone and time of pickup. *Done when:* customer sees “On the way”; cash to collect is shown.
- **CLO-5** (Should) **Orders typed from other apps.** Quickly enter an outside order so sales stay in one place. *Done when:* marked by source; fees can be entered to show what’s left.

**Uses:** Orders. **Words on screen:** order, rider, brand.

**Not included at first:** Direct Zomato and Swiggy link, live rider map.

**Check before selling:** Food licence for each kitchen and rules for each brand.

#### 8. Food courts

**How it works:** Guest scans one QR → Orders from many stalls → Each stall gets its part → Guest collects by token

- **FCT-1** (Must) **One QR for all stalls.** All menus in one place, with one cart. *Done when:* each stall sees only its own dishes.
- **FCT-2** (Must) **Split money by stall.** Shows what each stall sold and what it should receive. *Done when:* stall totals add up to the full total.
- **FCT-3** (Must) **Token for each stall.** The guest sees which stall is ready. *Done when:* one ready stall doesn’t close the others.
- **FCT-4** (Must) **Stall on and off.** Each stall opens, closes and marks dishes sold out itself. *Done when:* A closed stall can’t get orders.
- **FCT-5** (Should) **Rent and share report.** Works out fixed rent or a share of sales for each stall. *Done when:* rules can differ by stall; shows how the total was reached.

**Uses:** Orders. **Words on screen:** stall, token, shared table.

**Not included at first:** Holding prepaid money until the legal rules are checked.

**Check before selling:** Prepaid balance may need approval under payment rules. Ask a lawyer.

#### 9. Canteens and mess services

**How it works:** Member joins a monthly plan → Scans at each meal → Skips when away → Pays dues

- **CAN-1** (Must) **Meal plans.** Lunch, dinner or both, veg or non-veg, monthly or by meal count. *Done when:* A plan can start on any date.
- **CAN-2** (Must) **Scan for a meal.** The member scans, and staff see a green or red screen. *Done when:* one meal is counted only once; works for 100 people in a rush.
- **CAN-3** (Must) **Skip a meal.** Members mark leave before a cut-off time. *Done when:* the skipped meal is adjusted by the owner’s rule.
- **CAN-4** (Must) **Tomorrow’s count.** Shows how many meals to cook after skips. *Done when:* final after the cut-off time.
- **CAN-5** (Should) **Guest meals.** A member brings a guest, added to the monthly bill. *Done when:* shown separately on the bill.

**Uses:** Plans and passes, Orders. **Words on screen:** member, meal, plan.

**Not included at first:** Salary deduction links to company software.

**Check before selling:** Food licence.

#### 10. Caterers

**How it works:** Customer asks → Caterer sends a price per plate → Advance is paid → Event is cooked and billed

- **CAT-1** (Must) **Menu per plate.** Build a menu from starters, mains and sweets at a price per plate. *Done when:* extra dishes change the price at once.
- **CAT-2** (Must) **Event calendar.** Dates, guests, place and stage of each event. *Done when:* warns when two events clash.
- **CAT-3** (Must) **Payment stages.** For example 30% to book, 50% a week before, 20% after. *Done when:* shows what’s due this week.
- **CAT-4** (Should) **Shopping list for the event.** Works out rough amounts from guests and recipes. *Done when:* the owner can correct amounts; marked as an estimate.
- **CAT-5** (Must) **Extra plates on the day.** Record extra guests with the host’s approval. *Done when:* host’s approval is saved; added to the final bill.

**Uses:** Advance and balance, Orders. **Words on screen:** event, quotation, plate.

**Not included at first:** Full vendor accounts.

**Check before selling:** Food licence. Clients who need GST invoices cannot be served (D2).

#### 11. Small hotels and guest houses

**How it works:** Guest books → Checks in → Orders food to the room → Pays one bill at checkout

- **HOT-1** (Must) **Room board.** Free, booked, staying, needs cleaning and closed for repair. *Done when:* A dirty room can’t be given out.
- **HOT-2** (Must) **Quick check-in.** Name, phone, ID type, people and dates. *Done when:* ID details are visible only to allowed staff.
- **HOT-3** (Must) **Room service QR.** Order food, water, towels or cleaning from the room. *Done when:* charges go to the right room only; stops working after checkout.
- **HOT-4** (Must) **One final bill.** Room, food, laundry and extras together. *Done when:* advance is taken off; late checkout can be added.
- **HOT-5** (Should) **Cleaning list.** Tells cleaners which rooms to do first. *Done when:* rooms with arrivals today come first.

**Uses:** Booking, Orders, Advance and balance. **Words on screen:** room, guest, stay.

**Not included at first:** Links to booking sites.

**Check before selling:** Guest ID records and extra registration for foreign guests. Protect ID copies.

#### 12. Banquet halls

**How it works:** Family visits → Date is held → Advance is paid → Event happens → Balance is cleared

- **BAN-1** (Must) **Date hold.** Hold a date for a few days without full booking. *Done when:* hold ends by itself; second family can join a waiting list.
- **BAN-2** (Must) **Packages.** Hall, food, decoration, music and rooms with prices. *Done when:* changes show in the quotation.
- **BAN-3** (Must) **Payment dates.** A clear plan of what’s due and when. *Done when:* late payments show in one list.
- **BAN-4** (Must) **Event sheet.** One page for staff: timing, menu, stage, contacts. *Done when:* latest version is always clear; prints on one A4 page.
- **BAN-5** (Should) **Damage and extra hours.** Record with a photo and add to the final bill. *Done when:* reason and photo are required.

**Uses:** Booking, Advance and balance. **Words on screen:** hall, event, package.

**Not included at first:** Ticket sales.

**Check before selling:** Fire, noise and local event permissions.

#### 13. Gaming parlours

**How it works:** Player picks a station → Timer starts → Orders snacks → Time ends → Pays one bill

- **GAM-1** (Must) **Station board.** Every PC, PS5 and VR station as free, playing, nearly over or broken. *Done when:* updates by itself; time left is shown in minutes.
- **GAM-2** (Must) **Price by station and players.** PS5 for 2 players can cost more than for 1. *Done when:* changing players mid-game is priced correctly.
- **GAM-3** (Must) **Prepaid hours.** Sell 10 hours at a lower price and use them over time. *Done when:* hours left always show; expiry is shown before sale.
- **GAM-4** (Must) **Food to the station.** Scan the station QR and order without stopping the game. *Done when:* added to the same bill.
- **GAM-5** (Should) **Games list.** Shows which games are installed on which station. *Done when:* player can filter stations by game.
- **GAM-6** (Should) **Small tournaments.** Entries, match list and results. *Done when:* entry fee is on a proper bill; no betting.

**Uses:** Timer, Orders, Plans and passes, Booking. **Words on screen:** station, session, player.

**Not included at first:** Locking PCs and consoles by software, betting or money games.

**Check before selling:** Local licence, rules for children, age ratings.

#### 14. Snooker and pool clubs

**How it works:** Players start a table → Time counts → They order snacks → Loser or group pays

- **SNO-1** (Must) **Table timer.** Charge by hour or by frame. *Done when:* changing the method needs a manager.
- **SNO-2** (Must) **Who pays.** Split by player, or put it all on the loser of the frame. *Done when:* shares add up to the bill; can be changed before payment.
- **SNO-3** (Must) **Member prices.** Different price for members and for quiet hours. *Done when:* lower price is chosen by itself.
- **SNO-4** (Must) **Move to another table.** Keeps the time and orders. *Done when:* different table prices are counted correctly.
- **SNO-5** (Should) **Club balance list.** Regulars who pay weekly, with a limit set by the owner. *Done when:* warns at the limit; each entry needs the member’s name.

**Uses:** Timer, Orders, Plans and passes. **Words on screen:** table, frame, member.

**Not included at first:** Automatic lights over the table.

**Check before selling:** Local club licence.

#### 15. Bowling and play zones

**How it works:** Family books or walks in → Gets a slot → Plays → Extends or leaves

- **BOW-1** (Must) **Group booking.** People, ages, slot and package. *Done when:* can’t go above the safe limit.
- **BOW-2** (Must) **Child entry and exit.** A matching band number for parent and child. *Done when:* child leaves only with the matching adult; entry and exit times are saved.
- **BOW-3** (Must) **Time-up alert.** Tells staff which group’s time is ending. *Done when:* 10 minutes and 0 minutes.
- **BOW-4** (Must) **Birthday party plan.** Cake time, food, decoration, host and advance. *Done when:* one page for the party team.
- **BOW-5** (Should) **Shoe or sock count.** Tracks what was given and returned. *Done when:* shows what’s missing at closing.

**Uses:** Booking, Timer, Orders. **Words on screen:** lane, group, slot.

**Not included at first:** Score machine links.

**Check before selling:** Safety rules for children and rides.

#### 16. Turfs and sports courts

**How it works:** Captain books a slot → Pays an advance → Team plays → Balance is cleared

- **TUR-1** (Must) **Live slot page.** Players see free slots by court and book by phone. *Done when:* two teams can’t book one slot.
- **TUR-2** (Must) **Split between players.** The captain shares a link and each player pays a share. *Done when:* shows who has paid; works only with a payment company.
- **TUR-3** (Must) **Weekly fixed slot.** Every Tuesday 8 pm for a regular team. *Done when:* one week can be skipped; holidays are handled.
- **TUR-4** (Must) **Rain rule.** Cancel for rain and give a new date or credit. *Done when:* same rule for every team; all affected teams are listed.
- **TUR-5** (Should) **Find a player.** A team short of one player can post an open spot. *Done when:* phone numbers stay hidden until both agree.

**Uses:** Booking, Advance and balance, Plans and passes. **Words on screen:** court, slot, team.

**Not included at first:** Live scoring.

**Check before selling:** Local lighting and noise timings.

#### 17. Salons and barber shops

**How it works:** Customer books or walks in → Stylist does the service → Pays → Gets a reminder later

- **SAL-1** (Must) **Queue for walk-ins.** Scan at the door and see your place in line. *Done when:* wait time is always “about”.
- **SAL-2** (Must) **Choose your stylist.** Book by person or first free. *Done when:* shows only that person’s free times.
- **SAL-3** (Must) **Staff commission.** Percentage by service and person. *Done when:* matches paid bills only; staff see only their own.
- **SAL-4** (Must) **Next haircut reminder.** Uses each person’s usual gap, such as 24 days. *Done when:* starts after 3 visits; easy to say no.
- **SAL-5** (Should) **Last style record.** Saves notes such as “side 2, top scissors”. *Done when:* photos only with permission.

**Uses:** Booking, Plans and passes. **Words on screen:** chair, stylist, service.

**Not included at first:** Full stock keeping.

**Check before selling:** Care with customer photos.

#### 18. Beauty parlours and spas

**How it works:** Customer books → Shares skin notes → Has the service → Uses a package or pays

- **BEA-1** (Must) **Packages and sessions.** Buy 6 facials, use them over time. *Done when:* sessions left always show.
- **BEA-2** (Must) **Bridal booking.** Trial, wedding day, family members, place and payments. *Done when:* all dates are on one page.
- **BEA-3** (Must) **Therapist and room together.** Both must be free for a booking. *Done when:* A room can’t be booked twice.
- **BEA-4** (Must) **Allergy and skin notes.** Shows before the service starts. *Done when:* seen only by staff who need it; customer can remove it.
- **BEA-5** (Should) **Choose a female or male therapist.** The customer’s choice is kept with the booking. *Done when:* changing it needs the customer’s yes.

**Uses:** Booking, Plans and passes, Advance and balance. **Words on screen:** room, therapist, package.

**Not included at first:** Medical treatments.

**Check before selling:** Patch tests, trained staff, privacy in rooms.

#### 19. Tattoo studios

**How it works:** Customer shares an idea → Artist designs → Deposit is paid → Sessions are done → Aftercare follows

- **TAT-1** (Must) **Design approval.** Share drafts and approve the final one. *Done when:* the approved version is locked.
- **TAT-2** (Must) **Consent form.** Age, health questions and signature on a phone. *Done when:* no session starts without it; under 18 is refused.
- **TAT-3** (Must) **Several sessions.** Large work over many days, with a price for each. *Done when:* shows what’s done and what’s left.
- **TAT-4** (Must) **Aftercare messages.** Ready messages for day 1, 3 and 14. *Done when:* studio’s own text; says when to see a doctor.
- **TAT-5** (Should) **Needle and ink record.** Batch numbers used for each session. *Done when:* can be found by customer or batch.

**Uses:** Booking, Advance and balance, Job tracking. **Words on screen:** artist, design, session.

**Not included at first:** Medical advice.

**Check before selling:** Age proof, consent, needle safety and waste rules.

#### 20. Gyms

**How it works:** Person joins → Pays → Checks in daily → Renews

- **GYM-1** (Must) **Renewals this week.** Who ends soon, who’s late and how much is due. *Done when:* totals match unpaid plans.
- **GYM-2** (Must) **QR entry.** Scan at the door. Staff see name, photo and days left. *Done when:* an ended plan shows clearly; A shared code is noticed by photo.
- **GYM-3** (Must) **Freeze a plan.** Pause for travel or illness by the owner’s rule. *Done when:* end date moves correctly; limit on days.
- **GYM-4** (Must) **Members going quiet.** Lists people who stopped coming for 10 days, before they leave. *Done when:* uses their own usual pattern.
- **GYM-5** (Should) **Workout card.** The trainer gives a simple plan on the phone. *Done when:* member can tick sets; old plans stay saved.

**Uses:** Plans and passes, Booking. **Words on screen:** member, plan, trainer.

**Not included at first:** Body sensors, diet or medical advice.

**Check before selling:** Health declaration and emergency contact.

#### 21. Yoga, dance and music classes

**How it works:** Student tries a class → Joins a batch → Attendance is marked → Fees are paid

- **YOG-1** (Must) **Batches.** Days, time, teacher, level and number of places. *Done when:* A full batch opens a waiting list.
- **YOG-2** (Must) **Trial class.** Book one class and follow up after it. *Done when:* shows who hasn’t joined yet.
- **YOG-3** (Must) **Class packs.** 10 classes to use within 60 days. *Done when:* classes left always show.
- **YOG-4** (Must) **Missed class swap.** Join another batch when a class is missed. *Done when:* only when a place is free; limit set by owner.
- **YOG-5** (Should) **Practice notes.** The teacher shares a song, video link or note after class. *Done when:* only that batch can see it.

**Uses:** Plans and passes, Booking. **Words on screen:** batch, student, class.

**Not included at first:** Live video classes.

**Check before selling:** Permission from parents for children.

#### 22. Tuition and coaching centres

**How it works:** Student joins → Attendance is marked → Tests are held → Parents see fees and progress

- **TUI-1** (Must) **Fees and instalments.** Fee plan by course, with dues and receipts. *Done when:* part payment is allowed; late list by batch.
- **TUI-2** (Must) **Attendance to parents.** Marks absent students and opens a ready message for parents. *Done when:* sent only to the saved parent number.
- **TUI-3** (Must) **Test marks.** Marks by subject with progress over time. *Done when:* each parent sees only their child.
- **TUI-4** (Must) **Homework and notices.** One page for each batch. *Done when:* new notice shows at the top.
- **TUI-5** (Should) **Brothers and sisters.** One parent sees all children and pays together. *Done when:* family discount can be set.

**Uses:** Plans and passes. **Words on screen:** student, batch, parent.

**Not included at first:** Online exams and full school records.

**Check before selling:** Children’s data needs a parent’s permission. Check government coaching rules on age and refunds.

#### 23. PGs and hostels

**How it works:** Tenant books a bed → Pays deposit → Pays monthly → Leaves with notice

- **PGH-1** (Must) **Bed map.** Every room and bed as free, booked, living or leaving soon. *Done when:* A bed can have one tenant only.
- **PGH-2** (Must) **Rent day.** Rent, food and electricity share in one monthly bill. *Done when:* mid-month joining is worked out by days.
- **PGH-3** (Must) **Electricity by room.** Enter the meter reading, and it splits among people. *Done when:* shows the reading and the maths.
- **PGH-4** (Must) **Complaints.** Tenant sends a photo. The owner gives it to someone and closes it. *Done when:* shows days open; tenant confirms it’s fixed.
- **PGH-5** (Must) **Leaving and deposit.** Notice date, damage, dues and money to return. *Done when:* each deduction has a reason.

**Uses:** Plans and passes, Job tracking. **Words on screen:** bed, tenant, rent.

**Not included at first:** Making legal rent agreements.

**Check before selling:** Tenant ID and local police registration. Protect ID copies.

#### 24. Co-working spaces

**How it works:** Visitor books a day pass or plan → Checks in → Uses rooms → Pays

- **COW-1** (Must) **Desk plans.** Day pass, 10-day pack, hot desk and fixed desk. *Done when:* can’t sell more than the seats.
- **COW-2** (Must) **Meeting room hours.** Book by the hour, with free hours in some plans. *Done when:* free hours are used first.
- **COW-3** (Must) **Company account.** One bill for a team, with people added or removed. *Done when:* shows cost by person.
- **COW-4** (Must) **Visitor entry.** The visitor scans, and the host is told. *Done when:* leaving time is saved.
- **COW-5** (Should) **Empty desk offers.** Sell unused desks for the afternoon at a lower price. *Done when:* never shows desks already booked.

**Uses:** Booking, Plans and passes, Timer. **Words on screen:** desk, member, meeting room.

**Not included at first:** Door lock links.

**Check before selling:** Visitor records and data privacy.

#### 25. Laundry and dry cleaners

**How it works:** Clothes are collected → Tagged and washed → Marked ready → Returned and paid

- **LAU-1** (Must) **Quick item count.** Tap shirt, trouser or saree with a price for wash, iron or dry clean. *Done when:* total shows as items are tapped.
- **LAU-2** (Must) **Tags.** A printed number for each item or bag. *Done when:* any tag finds its order.
- **LAU-3** (Must) **Stain and damage photos.** Saved before washing, and the customer can see them. *Done when:* photo can’t be replaced later.
- **LAU-4** (Must) **Pickup and delivery slots.** The customer chooses the time. *Done when:* day list is sorted by area.
- **LAU-5** (Should) **Missing item check.** Counts items again before packing. *Done when:* can’t be marked ready if the count is different.

**Uses:** Job tracking, Advance and balance. **Words on screen:** bag, item, tag.

**Not included at first:** Route maps.

**Check before selling:** Clear rule for loss and damage.

#### 26. Car and bike washes

**How it works:** Vehicle arrives → Photo is taken → Wash is done → Owner pays and leaves

- **CAR-1** (Must) **Vehicle number search.** Type the number and see the owner, last wash and plan. *Done when:* A new vehicle takes under 30 seconds to add.
- **CAR-2** (Must) **Bay board.** Waiting, washing, drying, ready. *Done when:* shows the time in each step.
- **CAR-3** (Must) **Monthly wash pass.** For example 4 washes a month for one vehicle. *Done when:* can’t be used for another vehicle.
- **CAR-4** (Must) **Before photos.** Four quick photos of scratches before washing. *Done when:* saved with time.
- **CAR-5** (Should) **Rain promise.** A free rinse if it rains within 24 hours, by the owner’s rule. *Done when:* used once for each wash.

**Uses:** Job tracking, Plans and passes, Booking. **Words on screen:** vehicle, bay, wash.

**Not included at first:** Reading number plates by camera.

**Check before selling:** Water use rules in some cities.

#### 27. Garages and service centres

**How it works:** Vehicle comes in → Problem is noted → Estimate is approved → Work is done → Bill is paid

- **GAR-1** (Must) **Job card.** Kilometres, fuel level, complaints, photos and promised time. *Done when:* customer gets a copy.
- **GAR-2** (Must) **Approve before repair.** Parts and labour prices with photos. Approve each line. *Done when:* unapproved work can’t be billed.
- **GAR-3** (Must) **Parts and labour bill.** Shown separately, with warranty for each part. *Done when:* parts and labour add up to the bill total.
- **GAR-4** (Must) **Service reminder.** By date or by likely kilometres. *Done when:* kilometres are marked as a guess.
- **GAR-5** (Should) **Old parts shown.** A photo of the replaced part builds trust. *Done when:* photo is saved with the bill.

**Uses:** Job tracking, Advance and balance. **Words on screen:** vehicle, job card, part.

**Not included at first:** Full parts stock.

**Check before selling:** Garages that must give GST invoices cannot be served (D2).

#### 28. Mobile and appliance repair shops

**How it works:** Device is given → Checked → Price is approved → Repaired → Collected

- **REP-1** (Must) **Device check-in.** Model, IMEI or serial number, problem, condition photos. *Done when:* checks what works before opening.
- **REP-2** (Must) **Repair status link.** The customer sees each step without calling. *Done when:* shows only that device.
- **REP-3** (Must) **Price approval.** The estimate is approved before repair. *Done when:* A refused repair has a checking fee rule.
- **REP-4** (Must) **Warranty by part.** Saves days of warranty for each repair. *Done when:* search by phone or IMEI.
- **REP-5** (Should) **Uncollected devices.** Lists devices left for over 30 days. *Done when:* reminder is ready to send.

**Uses:** Job tracking, Advance and balance. **Words on screen:** device, ticket, repair.

**Not included at first:** Asking for or saving phone passwords.

**Check before selling:** Never save a customer’s passcode. E-waste rules.

#### 29. Tailors and boutiques

**How it works:** Measurements are taken → Advance is paid → Trial is done → Garment is delivered

- **TAI-1** (Must) **Measurement book.** Saved by person and garment, with dates. *Done when:* old measurements are never overwritten.
- **TAI-2** (Must) **Family under one number.** Father, mother and children in one account. *Done when:* each has separate measurements.
- **TAI-3** (Must) **Design photos and fabric.** Photo of the cloth, design and customer’s notes. *Done when:* shows on the worker’s slip.
- **TAI-4** (Must) **Trial and delivery dates.** A day list for trials and deliveries. *Done when:* warns when a day is too full.
- **TAI-5** (Should) **Work by tailor.** Shows who is cutting, stitching or finishing, and pay by piece. *Done when:* only finished pieces count.

**Uses:** Job tracking, Advance and balance, Booking. **Words on screen:** customer, garment, measurement.

**Not included at first:** Automatic body measuring by camera.

**Check before selling:** Care with customer photos and measurements.

#### 30. Photo studios

**How it works:** Client books → Pays an advance → Shoot is done → Photos are chosen → Album is delivered

- **PHO-1** (Must) **Shoot calendar.** Date, place, team and equipment. *Done when:* A camera or person can’t be booked twice.
- **PHO-2** (Must) **Packages.** Hours, photographers, album and video. *Done when:* extra hours are priced.
- **PHO-3** (Must) **Photo choice page.** The client marks favourites from small copies. *Done when:* private link; closes after final choice.
- **PHO-4** (Must) **Delivery steps.** Shoot, choice, editing, album, delivered. *Done when:* client sees the step and date.
- **PHO-5** (Should) **Family dates.** Reminds the studio of the first birthday or anniversary. *Done when:* only for clients who agreed.

**Uses:** Booking, Advance and balance, Job tracking. **Words on screen:** shoot, client, album.

**Not included at first:** Storing full-size photos for free.

**Check before selling:** Permission before showing client photos.

#### 31. Pet grooming shops

**How it works:** Owner books → Pet is checked → Grooming is done → Next visit is set

- **PET-1** (Must) **Pet card.** Breed, age, weight, photo and behaviour, such as “bites”. *Done when:* warnings show in large text.
- **PET-2** (Must) **Vaccination dates.** Shows what’s due and asks for proof. *Done when:* date and photo are saved.
- **PET-3** (Must) **Grooming by size.** Price and time change with size and coat. *Done when:* slot length adjusts by itself.
- **PET-4** (Must) **Before and after photos.** Shared with the owner when ready. *Done when:* owner’s permission before posting.
- **PET-5** (Should) **Pickup time message.** Tells the owner about 20 minutes before finishing. *Done when:* one tap by the groomer.

**Uses:** Booking, Plans and passes. **Words on screen:** pet, owner, groomer.

**Not included at first:** Vet treatment.

**Check before selling:** Vaccination and safety. No medical advice.

#### 32. Clinics and dentists

**How it works:** Patient books → Gets a token → Sees the doctor → Pays → Follow-up is set

- **CLI-1** (Must) **Live token.** Patients see the current number and wait nearby. *Done when:* no patient names on the public screen.
- **CLI-2** (Must) **Appointments and walk-ins.** Both in one list, with emergency first. *Done when:* doctor’s breaks are respected.
- **CLI-3** (Must) **Visit notes and prescription.** The doctor writes and prints or shares it. *Done when:* only the doctor can change it; every view is recorded.
- **CLI-4** (Must) **Follow-up.** Reminder for the next visit, with no health details in the message. *Done when:* patient can say no.
- **CLI-5** (Should) **Treatment plan with payments.** For dentists: several visits, each with cost and balance. *Done when:* balance always matches payments.

**Uses:** Booking, Advance and balance. **Words on screen:** patient, token, visit.

**Not included at first:** Diagnosis, insurance claims, online medicine sales.

**Check before selling:** Health data needs strict privacy, legal advice and a security check before starting.
