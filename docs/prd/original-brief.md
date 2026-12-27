# Original brief (verbatim from the founder, 2026-12-27)

This repo will be used to serve a crm + its client to manage their resturants billing 
Basically product is 
A resurants registers with us pays for the the subscription 
Free for 2 weeks, then one time setup fee 0f 999 and then each month 499 or yearly 4990 
One time setup is optional, if user opts for it we will take their menu images, we will provide them a landing page as well on their own unique subdomain (subdomain slug will be given by them) [creating subdomain will be done manually but application should be manage all kind of subdomains]

For registration we will ask their resturant name, owner name, email, phone. Email verification via otp
After their setup complete their can add a upi id of their returant that will be attached in qr (in future along with billing amount) [this is a required step]

After registration and menu setup (either from our end or their end) They will be able to create tables in their crm
each table will have their own qr codes 

A Customer can scan their qr code then it will open the menu
Where customer will select items from menu and then add them to card and finally 
create their order (no payment now)
their order gets to our crm where resturant can accept or reject that order (reject will take a reason from them template based)
 accepted flow -> when food is ready resturant will mark it ready and finally server.
In the meanwhile if someone else scans the qr. they can add their items to that table order as well. and the process repeats. [this is regarless it previous order is accepted or rejected]
After the order is served and no other ongoing order on that table user can finally click on generate bill 
When generate bill is clicked A qr code will be generated with the given Upi and final billing amount. (user can also attach coupons if applicable) [ these will be based on resturants if they have any ongoing]
User can pay via upi apps or scanning the bill

Finally while leaving a physical waiter cross verifies the payment and mark the table order as done hence new scan on that table will start a new session and whole thing repeats.
after clicking on generate bill 
we will ask for their name, number and review (overall and per food as well, per food  if less than 5 items)
 
Note when a order for table is started then it will continue adding items to the same table even if another user has scanned the qr code. eg. A father can order on their phone and daughter on their.
But each user will be able to see total list or what was ordered and in what sequence (so if a table ordered 3 times then it should say 1st Iteration, 2nd Iteration and then 3rd Iteration)

Coming back to menu 
Menu should be divided into section and each products go inside the section (not only one necessariry)
Product will have its name, serves, price, images
and user can add their notes for each product when they order

CRM will have their screens like
Running Orders, Sales, Tables, Kitchen (this is just to  show a summary to kitchen screen so that  cooks can see what they have to make)
Menu
Returant can also add order item to table (lets say a request was raised manually, directly to counter)

An option where resturant can mark items as sold out 

Their should be an option takeaway as well this will not start any session on table
Many multiple user can have their own takeaway orders so session continuty should not be here

Everything needs to be updated realtime so SSE is required
