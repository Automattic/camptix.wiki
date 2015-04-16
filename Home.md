CampTix is an easy to use event ticketing plugin for WordPress.

## Getting Started

After installing and activating the plugin, you'll need to do some configuration. Browse to **Tickets > Setup** and follow the on-screen instructions. On the **Payment** tab, you should enable one or more payment methods for your event, and configure them. CampTix currently ships with one payment method which is PayPal Express Checkout. PayPal has a good article on [Obtaining API Credentials](https://cms.paypal.com/us/cgi-bin/?cmd=_render-content&content_ID=developer/e_howto_api_ECAPICredentials). If you're using the PayPal Sandbox, make sure you enable Sandbox Mode for your payment method. Click [here](https://developer.paypal.com/) for more information about the Sandbox.

### Configuring PayPal IPN

CampTix will automatically choose the correct IPN URLs for PayPal to send notifications to, but you'll have to make sure that IPN is turned on for your PayPal account. Go to Profile > My Selling Tools > Instant payment notifications > Enable. You will be asked to enter a notifications URL, you can just use your site URL, and make sure you select **Receive IPN messages**.

You will need IPN configured and working if you'd like to use echecks, track refunded transactions, chargebacks and so on.

## Tickets and Coupons

As soon as your payment method is configured, you should create a ticket or two and start selling.

### Creating Tickets

After your payment methods have been set up, browse to **Tickets** and create a new ticket, just like you would create a new post or page. Tickets have a few different options and fields, here's a quick overview:

* **Ticket Title** - as the name suggests, this is the ticket title which will be displayed on the ticketing page, an will appear in your PayPal reports and receipts

* **Ticket Excerpt** - this is a description of what the ticket includes, like lunch, a T-shirt, parking and so on. The excerpt will appear below the ticket title on the ticketing page.

* **Price** - the price of one ticket in the selected currency. You can change the currency **Tickets > Setup**

* **Quantity** - the maximum number of tickets to sell. As soon as this amount of tickets is sold, the ticket is no longer visible on the ticketing page.

* **Availability** - optional fields to restrict the availability of the ticket purchase to certain dates. You can use these fields to create early-bird tickets at a cheaper price. To avoid selling tickets during or after your event, it's a good idea to set the tickets end date to the date of your event.

* **Questions** - you can use this section to build the form users have to fill in, before they can purchase their tickets.

You can save your ticket at any time, and as soon as you're comfortable with the ticket settings, hit **Publish**.

### Opening Ticket Sales

After publishing a ticket or two, your sales are open, but to actually allow people to purchase a ticket, you'll need to create the ticketing form. Create a new (or use an existing) page and add the `[camptix]` shortcode somewhere in your content. It's best to have only one single page with such a shortcode and CampTix will use it for pretty much everything:

* List tickets available for purchase
* Show the attendee and checkout form
* Show a receipt after returning from PayPal
* Show an edit attendee information form

The text before and after the shortcode will be shown in all the above cases, so don't write things like "use the form below..." since there might be no form at all.

### Creating and Using Coupons

Coupons are discount codes you can give to your attendees. To create a new coupon code, browse to **Tickets > Coupons** and create a New Coupon. The fields are quite self-explanatory:

* **Title** - the coupon code. This is the code people will type in to get their discount. It's **not** case sensitive, so Coupon will work the same as COUPON or cOuPOn.

* **Discount** - can either be a fixed amount or a percentage, which will be deducted from the ticket price. If a ticket price is $10 and the discount is set to $3 or 30%, people will be able to purchase the ticket for $7.

* **Quantity** - the maximum number of times this coupon can be used. Note, that if the coupon quantity is more than one, an event attendee can purchase as much tickets as the coupon quantity will allow them to. This means they are not restricted to a single coupon usage per purchaser. If you'd like a coupon to be used only once, create a coupon and set the quantity to one.

* **Applies to** - check the tickets that should be discounted when this coupon code is used. Note that when you create a new ticket, it **will not** automatically be discounted by the saved coupons. You will have to add them explicitly.

* **Availability** - similar to tickets availability, defines the date period when the coupon can be used.

You can save the coupon as a draft at any point, but it has to be **Published** in order to work.

Also, if no coupons are available (because they're not published, the quantity is 0, or the availability date has passed) then the field that attendees use to enter a coupon code on the registration form will not be shown.

### Refunds

The Refunds feature allows an attendee to cancel the ticket they purchased and get a full refund. Once a ticket is refunded, it goes back into the pool of available tickets for someone else to buy.

Refunds are turned off by default, but you can enable them by going to the <b>Setup &gt; General</b> screen. If you'd like, you can choose a cut-off date, after which refunds will no longer be available. That can be useful if you want to have a final head-count a few days before the event starts, or avoid fluctuations in the budget close to the event.

## Attendees

Under **Tickets > Attendees** you will find a list of people who have signed up (or who have tried to sign up) for your event. You can use the search box to find attendees by name, e-mail, transaction ID, etc. Attendees can have several different statuses:

* **Published** - form was filled out and payment was completed.

* **Draft** - an attendee has filled the purchase form and sent to a payment gateway, but has not completed the payment yet. Draft attendees will be set to **Timeout** if they never return from the chosen payment gateway.

* **Pending** - the payment was made, but was not completed yet, usually caused by echeck payments, or other payments that need to be reviewed. Pending payments will be processed as soon as their status is changed at the payment gateway if IPN is configured. Pending payments count towards the ticket totals, and are exported together with Published payments. If IPN has not been set up, you will have to process pending payments manually.

* **Cancelled** - used when the buyer cancels their payment at the payment gateway.

* **Timeout** - when a purchase has been initiated but never completed, a **Draft** ticket will turn into this state.

* **Failed** - used when the payment gateway fails to collect payment, usually because the credit card was declined due to the wrong name/address being entered, insufficient funds, etc.

* **Refunded** - when a ticket is refunded, initiated by the buyer or the seller. You'll need a properly configured IPN to make this work.

You can further click on any of the attendees is the list to learn more about them. **Note** that changing statuses, creating or deleting attendees manually, may cause errors in your Revenue reports, so try to avoid that as much as possible.

### Attendees List

You can create a list of attendees on any page by using the `[camptix_attendees]` shortcode. This will create a list of avatars, names, URLs and Twitter handles if provided by the attendees. You can style the list with CSS, each item is fairly easy to target with selectors. You can change the number of columns using the `columns` attribute, like this:

```
[camptix_attendees columns="2"]
```

As of version 1.2, the default number of columns is three.

You can pass a comma-separated list of ticket IDs to the tickets parameter if you want to restrict the list to only attendees who’ve purchased certain tickets.

```
[camptix_attendees tickets="53,85"]
```

## Summaries, Revenue, and more

If you browse to **Tickets > Tools** you'll see a bunch of cool stuff that will help you with your ticketing workflow. Here's a brief description of each section:

* **Summarize** - allows you to create a quick summary of all purchased tickets by their various fields, including ticket type, purchase date, coupon code, and all the various questions you have added to your tickets. This section will help you determine what T-shirt sizes to order, or the number of attendees who require a parking space. You can also export the chosen summary to CSV.

* **Revenue** - will give you a quick snapshot of the financials and the total number of tickets sold and remaining. You can compare this data with your PayPal reports to make sure everything is going smooth.

* **Export** - allows you to export all your attendee data in various formats. This is useful when you need to work with a badge-printing company (you can just send them the CSV), or print a registration list, or just backup your CampTix data.

* **Notify** - is a very simple e-mail client. It allows you to send a message to your attendees, useful to send out reminders, or offers, before or after your event. You can even use shortcodes in your messages to make them more personalized. Hit the **Preview** button to see what a message will look like. At the bottom of the page you'll also find a History of sent messages.

## Displaying stats

You can use the `[camptix_stats]` shortcode to display stats on your event. For example, you can show how many tickets have been sold by adding `[camptix_stats stat="sold"]` to a post. The valid stats are "sold", "remaining", "subtotal", "discounted", "revenue", and "last_modified".

## Other topics

* [Creating a Payment Method](https://github.com/Automattic/camptix/wiki/Creating-a-Payment-Method)
* [Addons](https://github.com/Automattic/camptix/wiki/Addons)
* [Manually upgrading via WP-CLI](https://github.com/Automattic/camptix/wiki/Manually-upgrading-via-WP-CLI)