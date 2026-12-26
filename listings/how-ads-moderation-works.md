---
title: Moderation
description: "Decide how new listings go live: straight away, after you approve them, after the seller confirms by email or after they pay. Then work the queue."
section: listings
order: 20
permalink: /how-ads-moderation-works/
keywords: moderation, approve, review, queue, pending, post directly, email confirmation, payment, paid category, needs review, unconfirmed, publish, reject, rejection, reject with a reason, reactivate, listing checks, duplicate listings, reused photo, low price, refuse listing, decline listing, send back, needs changes, find duplicate listings, do my own listings need approval
updated: 2026-12-26
plans: Available on all plans
---

Moderation controls what happens between a member clicking **Publish ad** and their listing appearing on your site.
You can let listings go live straight away, check each one yourself first, ask sellers to confirm their email
address, or charge them to post — or combine these.

Approving listings yourself is the surest way to keep spam and unsuitable listings off a new marketplace. Once you
trust your members, posting directly is less work for you and faster for them.

## Choose how new listings go live

1. In the admin panel, go to **Settings › General**.
2. In **How new listings go live**, pick one of the six options.
3. Click **Save changes** in the bar at the bottom.
{: .steps}

| Option | What happens to a new listing |
| --- | --- |
| **Post directly** | Goes live as soon as it is posted. |
| **Moderation** | Waits in the moderation queue until you approve it. |
| **Payment** | Goes live once the seller pays the price of its category. |
| **Email confirmation** | The seller gets an email with a confirmation link; the listing goes live when they click it. |
| **Email confirmation and moderation** | The seller confirms by email, then the listing waits for your approval. |
| **Payment and moderation** | The seller pays, then the listing waits for your approval. |

This is for your sellers. Listings posted by an administrator or moderator go live straight away, whichever option you
choose: no approval, no payment and no confirmation email.
{: .note}

### Payment modes and free categories

The payment modes charge the **Price** you set on each [category](/how-to-add-categories/). A subcategory without
a price uses its parent's price. When neither has a price, posting there is free and the listing is handled as
**Post directly** (with **Payment**) or **Moderation** (with **Payment and moderation**). The same choice is also
offered as **Charge for posting** in **Settings › Payments**, under **Pay to post**. To take payments you need a
payment gateway: see [Take payments on your site](/setup-payment-gateways/).

## The moderation queue

When you use one of the three modes with moderation, **Moderation** appears under **Trust & safety** in the sidebar,
with a badge counting the listings waiting for you. It also appears when [AI
pre-screening](/ai-features/#ai-pre-screening) holds a listing on a site that posts directly.

1. Go to **Trust & safety › Moderation**.
2. Read each card: photo, title, price, category, location, seller, date and the start of the description.
3. Click **Approve** to publish it, **Edit** to correct it first, or **Mark as spam** to reject
   it as spam (**Mark as spam and block seller** with the [Black list](/activate-blacklist-works/) add-on on).
{: .steps}

{% include figure.html src="panel/moderation-queue.webp" alt="The moderation queue with a listing waiting, and its Approve, Edit and Spam buttons" %}

The **⋯** menu on each card has **Preview on site ↗**, **Stats** and **Delete**, plus **Make featured** and **Go to
top** when you sell those. To handle many listings at once, tick them (or **Select all on this page**) and use
**Approve**, **Mark as spam** or **Delete** in the bar at the bottom. When the queue is empty you'll see **All caught
up**.

A listing you approve for the first time gets today's date as its publication date, so it appears at the top of the
newest listings and its [expiry](/ad-expiration/) starts counting from the day you approve it. Approving an **edit**
keeps the original date, so sellers can't jump to the top by changing a word. [Saved search alerts](/saved-searches/)
also go out only the first time a listing goes live.

To tell a seller what to fix instead of deleting their listing, switch on [Reject with a reason](#reject-with-a-reason).

## Reject with a reason

Many listings are almost right: a missing photo, the wrong category. Rather than delete them, you can send them back
to the seller with the reason. It's off until you switch it on:

1. Go to **Listings › Listing settings**.
2. In **Posting**, switch on **Reject with a reason**.
3. Click **Save changes** in the bar at the bottom.
{: .steps}

Each card in the queue then has a **Reject…** button. Click it, choose a **Reason** and add a **Note to the seller
(optional)**, then click **Send back to the seller**.

The reasons are **Missing information or photos**, **Wrong category**, **Duplicate listing**, **Misleading title,
price or description**, **Item not allowed on this site**, **Inappropriate content** and **Another reason**, which
needs a note.

What happens next:

- The listing stays unpublished and leaves the queue, which shows how many listings are *sent back to their
  sellers*. They don't count in the **Moderation** badge.
- The seller gets an email, *Your listing "…" needs changes*, with the reason, your note and an **Edit my listing**
  button. In **My listings**, the listing says *Not published:* with the reason.
- When the seller edits and saves it, the listing comes back to the queue for you to check again. Approving it
  clears the rejection too.

Each rejection is recorded in your [audit log](/admin-support-tools/#audit-log).

## Edits go back to the queue

With any of the moderation modes, every time a **seller** edits and saves a listing, it goes back to **Needs review**
and disappears from the site until it is approved again. The seller sees *Listing is updated, but first administrator
needs to validate*. When you or a moderator edit a listing, it stays live.

Two more things sellers can do go through the queue:

- **Activate the listing** on a sold, deactivated or [expired](/ad-expiration/) listing sends it to you for approval.
- **Deactivate the listing** on a listing that is waiting for approval takes it out of the queue. If the seller
  activates it later, it comes back.

## Listing checks

**Listing checks** look for listings that need a second look, so you don't have to spot them yourself. Switch it on in
**Listings › Listing settings › Posting** and click **Save changes**. It looks for:

- the same listing posted twice (**Duplicate**);
- a photo taken from another seller's listing (**Reused photo**);
- with the [vehicles pack](/vehicles-pack/), a price far below similar vehicles (**Low price**);
- with the [property pack](/property-pack/), wording common in rental scams or a rent that is far too low (**Rental scam
  wording**, **Low rent**).

If you review listings before they go live, or use [AI pre-screening](/ai-features/#ai-pre-screening), a listing that is
flagged waits in **Moderation** with the reason. Otherwise it goes live as usual and is listed under
**Trust & safety › Listing checks**, where you open it, decide, and click **Mark as checked**. Nothing is ever deleted
for you.

## Emails that are sent

| When | Who gets it | Email template |
| --- | --- | --- |
| A listing is posted directly | The seller, with a link to the listing | *ads-user-check* |
| A listing enters the queue (**Moderation**) | The seller, with a link to edit it | *ads-notify* |
| A listing enters the queue (**Moderation**) | The address in **Moderation email**, if you filled it in | *awaiting-moderation* |
| Email confirmation is needed | The seller, with the confirmation link | *ads-confirm* |
| You approve a listing | The seller, with a link to the live listing | *ads-activated* |
| You [reject a listing with a reason](#reject-with-a-reason) | The seller, with the reason and a link to edit it | Not a template: written in your site's language |
| Any new listing, if **New listing alerts** is on | Every administrator and moderator who accepts emails | *ads-to-admin* |

**Moderation email** and **New listing alerts** are on the **Email** settings page, in the
**Addresses** section. You can change the wording of every email in your
[email templates](/automatic-emails-sent-to-users/).

A seller who posts without an account under **Email confirmation** gets an account automatically; the
confirmation link also signs them in.
{: .tip}

## Who can moderate

Administrators can always moderate. Members with the **Moderator** role can use the queue too, as long as their role
allows the moderation action. See [Roles and permissions](/roles-work-classified-ads-script/).

## Related guides

- [Manage listings](/how-to-manage-advertisements/) — statuses and actions on every listing.
- [Publishing options](/how-to-configure-publish-options/) — who may post and how often.
- [Fight spam](/how-to-avoid-spam-in-my-site/) — every anti-spam tool in one place.
- [Categories](/how-to-add-categories/) — set a price to post in a category.
{: .cards}
