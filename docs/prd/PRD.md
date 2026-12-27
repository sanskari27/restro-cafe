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
