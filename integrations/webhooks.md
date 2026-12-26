---
title: Send your site's events to other apps with webhooks
nav_title: Webhooks, Zapier and Slack
description: Send new listings, sign-ups, paid orders and reviews to Zapier, Make, Pabbly Connect, Slack, Google Sheets, HubSpot, Mailchimp or any URL the moment they happen.
section: integrations
order: 900
permalink: /webhooks/
keywords: webhook, webhooks, zapier, make, integromat, pabbly, pabbly connect, webhook by pabbly, slack, google sheets, spreadsheet, hubspot, crm, mailchimp, automation, automate, catch hook, notify, new listing, new user, order paid, signing secret, signature, delivery log, endpoint, n8n, paused, webhook paused, order created, order refunded, booking webhook, dispute webhook, return webhook, new lead, lead webhook, enquiry webhook, lead revealed, lead details unlocked, paid quote webhook, auction webhook, bid placed, auction ended, import webhook
updated: 2026-12-26
plans: All-in plan (and the older Professional and Marketplace plans)
---

A webhook is a message your marketplace sends to another app the moment something happens: a listing is published,
a member signs up, an order is paid. The other app then does its part, for example posts the listing to a Slack
channel, adds a row to a spreadsheet, creates a contact in your CRM or starts a Zapier workflow.

You don't need to write code. Services such as Zapier and Make give you a webhook URL; you paste it into your admin
panel and pick the events to send.

Webhooks are included in the **All-in** plan. If your site is on an older plan, see [Compare plans](/compare-plans/).
{: .note}

## Before you start

Webhooks are on the **Add-ons** page in the admin panel, in the **Automation** tab. There are two ways in:

- **Ready-made add-ons** for **Zapier**, **Make**, **Pabbly Connect**, **Google Sheets**, **Mailchimp**, **Slack** and **HubSpot**: one
  short page each. Start here if you use one of these services.
- **Webhooks**: the full page, for any other app or your own code, with every event, the personal-data options and
  the delivery log.

Both feed the same list of webhooks. Only administrators can open these pages. Sellers can have their own webhooks for
their own sales: see [Sellers' own keys](/api-keys/#sellers-own-keys).

On sites created from mid-October 2026, webhooks are switched on from the start, but nothing is sent until you add a
URL. On older sites they start switched off; connecting one of the ready-made add-ons switches them on for you.
{: .note}

## Connect Zapier, Make, Slack and other services

1. In the service, create a webhook trigger and copy its URL. For Zapier this is the **Catch Hook** trigger of
   *Webhooks by Zapier*; for Pabbly Connect, the *Webhook by Pabbly* trigger of a workflow; for Slack, an *Incoming
   Webhook*. Each add-on page has a **How to get a webhook URL** link to
   the service's own instructions.
2. In your admin panel, go to **Add-ons**, open the **Automation** tab (Mailchimp is under **Email**) and click the
   service's card.
3. Paste the URL into **Webhook URL**.
4. Under **Send on**, tick the events the service should get. **Listing published** is ticked for you.
5. Leave **Include email addresses** off unless the service needs them (see [Personal data](#personal-data)).
6. Click **Connect Zapier** (or the name of your service).
{: .steps}

The page then shows the webhook under **Connected to Zapier**, with a **Log** link and a **Send test** button. You also
see a **Signing secret** once: you only need it if the app checks where requests come from, so most people can ignore
it.

You can add several webhooks for the same service, for example one Slack channel for new listings and another for
paid orders. Pause or delete them on the **Webhooks** page, where they are marked *Added from the Slack add-on*.

Google Sheets has no webhook trigger of its own. Use a Zapier or Make scenario that writes the row, or a Google Apps
Script web app, and paste its URL. The same goes for Mailchimp automations that can't receive webhooks directly.
{: .tip}

## Add a webhook for any app

1. Go to **Add-ons**, open the **Automation** tab and click **Webhooks**.
2. Check that **Enable webhooks** is on. The switch saves straight away.
3. Under **Add an endpoint**, paste the **Endpoint URL** and, if you like, a **Description** such as *New listings to
   Facebook*.
4. Tick the **Events** to send.
5. Under **Personal data**, tick only what the app needs.
6. Click **Add endpoint**.
7. Copy the **Signing secret** shown at the top. It is shown only once.
{: .steps}

The URL must start with `https://` or `http://` and be reachable on the internet: addresses inside a private network
are refused.

## Events

| Event | Sent when | Code |
| --- | --- | --- |
| **Listing created** | A listing is posted, whether or not it is live yet. | `ad.created` |
| **Listing published** | A listing goes live, for example straight away or when you approve it. | `ad.published` |
| **Listing updated** | A listing is edited. | `ad.updated` |
| **Listing deactivated** | A listing is taken off the site. | `ad.deactivated` |
| **User signed up** | A new member registers. | `user.created` |
| **Order paid** | A payment is confirmed: a featured listing, a plan, a Buy Now purchase and so on. | `order.paid` |
| **Message sent** | A member sends a private message. Needs its own permission (below). | `message.created` |
| **Review posted** | A member leaves a review. | `review.created` |
| **Order created** | A member reaches the checkout and an order is made, before it is paid. | `order.created` |
| **Order refunded** | An order is refunded: by you, through a return, a dispute or Stripe. | `order.refunded` |
| **Booking requested** | A buyer asks to book a listing, free or paid. See [Bookings](/bookings/). | `booking.requested` |
| **Booking confirmed** | The seller accepts a booking. | `booking.confirmed` |
| **Dispute opened** | A buyer or seller opens a [dispute](/disputes/) about an order, or a card payment is disputed with the bank. | `dispute.opened` |
| **Return requested** | A buyer asks to [return](/returns/) what they bought. | `return.requested` |
| **New lead** | A seller gets a new enquiry: a message, the contact form, a booking, viewing or test drive request, a quote request, a trade-in offer, a valuation request or (if switched on) a phone or WhatsApp tap. See [Leads](/leads/). | `lead.created` |
| **Lead details unlocked** | A seller pays for a quote request that is charged per lead, so the buyer's contact details are unlocked. | `lead.revealed` |
| **Bid placed** | A bid is placed on an [auction](/auctions/), including each automatic bid. | `auction.bid` |
| **Auction ended** | An auction ends: sold, without reaching its reserve price, without bids, or cancelled. | `auction.ended` |

**Bid placed** and **Auction ended** are listed once your site uses auctions.

Listings brought in by an [import](/how-to-import-ads/) or a [feed](/import-listing-feed/) send the listing events too;
listings the import leaves unchanged don't. A big import can take hours to reach your app, and other events go first.
Members created by an import don't send **User signed up**.

Drafts that sellers haven't posted yet don't send anything. An order's **Order created** always arrives before its
**Order paid** or **Order refunded**.

**New lead** isn't sent again when the same buyer asks again about the same listing: that joins the open lead. It
needs [Leads](/leads/) to be on. A phone or WhatsApp tap comes without any buyer details.

## Personal data

What leaves your site is then in the other app's hands, so personal data is left out unless you allow it for each
webhook:

| Option | What it adds |
| --- | --- |
| **Include email addresses of users** (on the Webhooks page) or **Include email addresses** (on an add-on page) | The email address of the seller, buyer or new member. Without it, every email address is removed from the events. |
| **Private messages between users** | Lets the webhook receive **Message sent**: the full text of the message and both members. It also adds what the buyer wrote in their own words to **Dispute opened**, **Return requested**, **New lead** and **Lead details unlocked**; without it, disputes and returns only say the reason chosen from the list, and a lead comes without the buyer's message. Only on the Webhooks page. |

Without the email option, the seller's phone number and address are also left out of listings that aren't live.
Without it, **New lead** and **Lead details unlocked** also leave out the buyer's email address and phone number.

Forwarding private messages sends your members' conversations, word for word, to another company. Only tick it for
an app you control or fully trust, and check that your [privacy policy](/cookie-consent/) covers it. Every delivery
that carried a message or email addresses is marked in the delivery log.
{: .warning}

## Manage your webhooks

The **Endpoints** list on the Webhooks page shows each webhook's URL, its events, the last delivery and its status.
Next to each one:

| Button | What it does |
| --- | --- |
| **Log** | The last 100 deliveries, with the app's answer. |
| **Send test** | Sends a test event with a sample listing, within a minute or two. |
| **Pause** / **Switch on** | Stops sending to this webhook, or starts again. |
| **New secret** | Creates a new signing secret. The old one stops working at once. |
| **Delete** | Removes the webhook and its delivery log. |

You can have up to 10 webhooks, plus up to 5 that apps add themselves with an [API key](/api-keys/).

To stop all webhooks at once, switch off **Enable webhooks**. Your webhooks are kept, and nothing is sent until you
switch it on again.

## Deliveries and retries

Events are queued and sent within a minute or two, so a slow app never slows down your site. The app must answer with
a success status (2xx) within 5 seconds. If it doesn't, the delivery is tried again after 1 minute, 10 minutes,
1 hour and 6 hours, and then marked **Failed**.

In the delivery log each delivery is **Waiting**, **Sending**, **Delivered** or **Failed**, with the answer the app
sent back. Click **Resend** to send a delivered or failed event again. Deliveries are kept for 30 days.

If a webhook fails 50 times in a row, it is paused and you get the *webhook-disabled* email ("A webhook on your site
was paused") at the **Sender email** address in **Email** settings. Fix the URL or the app, then click **Switch on**.

## For developers: what the app receives

Each delivery is a `POST` with a JSON body:

```json
{"id": "evt_…", "event": "ad.published", "created": "2026-10-20T10:15:00+00:00",
 "site": {"name": "…", "url": "…"}, "data": {…}}
```

and these headers: `X-Yclas-Event`, `X-Yclas-Event-Id`, `X-Yclas-Delivery`, `X-Yclas-Timestamp` and
`X-Yclas-Signature`. The event id stays the same when a delivery is retried or resent, so you can ignore duplicates.

To check a request really comes from your site, compute an HMAC-SHA256 of the timestamp, a dot and the raw body, with
the webhook's signing secret as the key, and compare it with the signature:

```
expected = "sha256=" + hex(hmac_sha256(secret, timestamp + "." + body))
```

Reject requests whose timestamp is more than 5 minutes old. Redirects aren't followed, so give the final URL.

The content of `data` depends on the event. Prices and amounts are plain numbers, with the `currency` next to them.
`ad.updated` also has `changed`, the names of the fields that were edited. To see a real example of any event, call
`GET /api/v1/webhooks/sample?event=…` with an [API key](/api-keys/), or read the reference at `/api/docs` on your site.

A webhook added with the **Slack** add-on gets a short text message instead of this JSON.

### The New lead event

`data` for `lead.created`:

```json
{"object": "lead", "id": 123, "source": "message", "status": "new", "revealed": true,
 "created": "2026-11-17 09:30:00",
 "ad": {"id": 456, "title": "…"},
 "seller": {"id": 7, "name": "…", "email": "…"},
 "buyer": {"id": 89, "name": "…", "email": "…", "phone": "…"},
 "message": "…"}
```

- `source` is one of `message`, `profile`, `contact`, `booking`, `viewing`, `testdrive`, `quote`, `tradein`,
  `phone`, `whatsapp`, `valuation`.
- `ad` is `null` for an enquiry about the seller rather than a listing (a profile message or a valuation request).
- `buyer.id` is `null` for a visitor without an account. Empty contact details are `null`.
- `revealed` is `false` for a paid quote request not paid for yet: `buyer` and `message` are then `null`. Once the
  seller pays for it, `lead.revealed` (**Lead details unlocked**) is sent with the same `data`, the same `id`,
  `revealed` true, and the `buyer` and `message`. Tick that event too if your app needs those buyers' details.
  `lead.created` isn't sent again.
- Without **Include email addresses of users**, every `email` and `buyer.phone` are removed. Without **Private
  messages between users**, `message` is `null`.
- An app that subscribes with an [API key](/api-keys/) needs the `messages:read` permission for these events.

### Auction events

`data` for `auction.bid`:

```json
{"ad_id": 456, "title": "…", "url": "https://…", "currency": "EUR", "price": 120, "bids": 7,
 "ends_at": "…", "reserve_met": true, "buy_now": false, "bidder_id": 89}
```

`data` for `auction.ended`:

```json
{"ad_id": 456, "title": "…", "url": "https://…", "currency": "EUR", "outcome": "sold", "price": 150,
 "bids": 9, "winner_id": 89, "order_id": 512}
```

- `price` is the price after this bid, or the final price. It is `null` when an auction ended without bids or was
  cancelled.
- `buy_now` is `true` when the buyer used **Buy now**. `auction.ended` follows straight after.
- `outcome` is `sold`, `reserve_not_met`, `no_bids` or `cancelled`. `order_id` is only filled in when it sold.
- The reserve price and members' maximum bids are never sent.
- An app that subscribes with an [API key](/api-keys/) needs `users:read` for `auction.bid` and `orders:read` for
  `auction.ended`.

The full reference, with every field and the API for apps that subscribe themselves (REST hooks), is on your own site
at `/api/docs`, linked as **API & webhook docs** at the top of the **Add-ons** page. See also the
[REST API](/api-documentation/#webhook-subscriptions-rest-hooks).

## Good to know

- If the Webhooks page says *Yclas support has switched webhooks off for your site*, the switch is greyed out. Ask us
  through [Support](/use-yclas-support-system/) if you need them.
- A webhook's events and personal-data options can't be changed after you add it. Add a new one and delete the old.

## Related guides

- [API keys](/api-keys/) — for apps that subscribe to webhooks themselves.
- [Connect an AI assistant](/mcp-server/) — run your marketplace from Claude or ChatGPT.
- [ActiveCampaign, Constant Contact and Zoho CRM](/crm-email-marketing/) — ready-made CRM and email list connections (Enterprise).
- [Add-ons and integrations](/addons/) — everything on the Add-ons page.
- [REST API](/api-documentation/) — read and write your data from your own app.
{: .cards}
