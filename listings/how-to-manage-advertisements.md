---
title: Manage listings
description: Find any listing on your marketplace, add or edit listings yourself, publish or hide them, mark them as sold or spam, and clean up in bulk.
section: listings
order: 10
permalink: /how-to-manage-advertisements/
keywords: listings, ads, all listings, search, filter, sort, edit, activate, deactivate, sold, spam, delete, bulk, featured, go to top, bring to top, bump, stats, status, unconfirmed, unavailable, my listings, seller bulk actions, bulk edit, change price of many listings, new listing, add a listing, create listing, post a listing as admin, listing from a photo, export listings, csv, reserved, move listings to another category, mark many as sold
updated: 2026-12-26
plans: Available on all plans
---

**Listings › All listings** is where you look after every listing on your marketplace, whoever posted it. You can
search and filter the list, open any listing to edit it, change its status, and act on many listings at once.

## Find a listing

1. In the admin panel, go to **Listings › All listings**.
2. Pick a status tab, type in **Search by title or ID…**, or click one of the filter chips.
3. Choose an order in the sort menu on the right.
{: .steps}

The list shows 50 listings per page, with the photo, title, category, location, ID, seller, price, status and date.
If **Count listing views** is on in [listing settings](/how-to-manage-advertisement-fields/), a **Views** column
shows how often each listing has been opened.

| Tool | What it does |
| --- | --- |
| Status tabs | **All**, **Published**, and a tab for every other status that currently has listings, each with a count. |
| Search | Matches words in the title. Type a number to find a listing by its ID. If **Search descriptions** is on in **Settings › General**, descriptions are searched too. |
| Seller | Click a seller's name to see only their listings. Click the **✕** chip to show everyone again. |
| **Featured** filter | Listings that are featured right now. Only shown when you [sell featured listings](/how-to-create-featured-plan/). |
| **Not expired** / **Expired** filters | Only shown when listings [expire](/ad-expiration/). |
| Sort | **Newest published**, **Oldest published**, **Newest created**, **Title A–Z**, **Price: high to low**, **Price: low to high**, **ID** or **Status**. |

A pill next to the status shows when a listing has an order attached, for example a paid category: **Paid** or
**Not paid**, with the amount. Click it to see the order.
{: .tip}

**Export CSV** at the top downloads the listings you are looking at, with the same tab, search and filters. After any
action you come back to the same list, so you can carry on where you were.

## What each status means

| Status | Meaning | Visible on the site? |
| --- | --- | --- |
| **Published** | Live. | Yes, until it expires. |
| **Needs review** (or **Not published** when moderation is off) | Waiting for your approval, or waiting for the seller to pay for a paid category. See [Moderation](/how-ads-moderation-works/). | No |
| **Unconfirmed** | The seller hasn't clicked the confirmation link in their email yet. | No |
| **Sold** | Marked as sold by you or the seller, or sold out through [stock control](/stock-control/). | No |
| **Unavailable** | Deactivated by you or the seller, or [expired](/ad-expiration/). | No |
| **Spam** | Marked as spam. | No |

## Edit a listing

1. Click the listing's title or **Edit**. The **Edit listing** page opens in your admin panel.
2. Change what you need: **The basics** (title, category, location), **Photos**, **Description**, **Details** (your
   custom fields) and **Price and contact**.
3. Click **Save changes**. You go back to the list you came from.
{: .steps}

Under each photo, **★** makes it the cover photo, **↻** rotates it a quarter turn and **×** deletes it. To add photos,
choose them and click **Upload photos**.

For the map pin, files and videos, opening hours, auction and SEO settings, click **Open the full editor**. If you
click **Edit** on a page of your site instead of in the admin panel, the site's own edit form opens, and saving takes
you back to that page.

Changes made by you or a moderator are live straight away. Only a **seller's** edit sends a listing back to the
[moderation](/how-ads-moderation-works/#edits-go-back-to-the-queue) queue.
{: .note}

## Actions on one listing

Open the **⋯** menu at the end of a row:

| Action | What happens |
| --- | --- |
| **View on site ↗** | Opens the public page of the listing. |
| **Activate** | Publishes the listing and emails the seller that it is live. If it had expired, it gets a new publication date, so it runs for a full period again. |
| **Mark as sold** | Sets the status to Sold and the stock to zero. |
| **Not reserved any more** | Ends a reservation, on listings with a **Reserved** pill. See [Reserved listings](/embed-and-community-board/#reserved-listings). |
| **Deactivate** | Hides the listing without deleting it (status Unavailable). |
| **Mark as spam** | Hides the listing and flags the seller's account as a spammer (see below). With the [Black list](/activate-blacklist-works/) add-on on, it is called **Mark as spam and block seller**. |
| **Make featured** / **Remove featured** | Makes a published listing featured through the checkout, or ends its featured period. Only when featured listings are on. |
| **Go to top** | Moves a published listing back to the top through the checkout. Only when you sell [bring to top](/how-to-create-featured-plan/#bring-to-top). |
| **Stats** | Visits and contacts for a published listing, by day. |
| **Delete** | Deletes the listing permanently, with its photos, favourites, reviews and stats. Orders are kept, without the link to the listing. |

If you sell [membership plans](/membership-plans/) and the seller's plan has no listings left, **Activate** stops with
a message instead of publishing.
{: .note}

## Bulk actions

Tick the boxes next to the listings (or the box in the header to select the whole page). A bar appears at the bottom
with **Activate**, **Mark as sold**, **Deactivate**, **Mark as spam** and **Delete**. They work exactly like the
single actions above.

### Bulk actions for sellers

Sellers with many listings, such as dealers and shops, can act on several of their own listings at once too. Switch on
**Bulk actions for sellers** in **Listings › Listing settings › Posting** and click **Save changes**. It's off until
you do.

Sellers then see a bar at the top of **My listings**: they tick listings (or **Select all**), pick an action under
**With the selected…** and click **Apply**. They can act on up to 200 listings at a time.

| Action | What it does |
| --- | --- |
| **Deactivate** | Takes the listings off the site. |
| **Activate** | Puts sold, deactivated or expired listings back online. On a site with [moderation](/how-ads-moderation-works/) they go to your queue first. |
| **Mark as sold** | Marks them as sold. |
| **Change price** | Changes the price **by %** (from -90% to +500%) or **to the amount** the seller enters. |
| **Move to category** | Moves them to another category. |

Each listing follows the same rules as when the seller acts on it alone, and one that can't is skipped, never forced.
The seller is told how many were changed and why the others were skipped, for example *waiting for review*,
*auction with bids*, *sold in options* (for a price change) or *needs payment* (a move to a category you charge
for, which the seller does from the listing's edit page instead).

## What "Spam" does to the seller

Marking a listing as spam also sets the seller's account to **Spam** (administrators, moderators and translators
are never flagged). The seller is signed out and can't use their account any more, and with the
[Black list](/activate-blacklist-works/) add-on on, their email address can't be used to post or send messages
either. Their other listings stay as they are, so check those too.

To undo it, set the member's **Status** back to **Active** in [Users](/manage-users/). For all your options against
spammers, see [Fight spam](/how-to-avoid-spam-in-my-site/).

## Add listings yourself

1. Go to **Listings › All listings** and click **New listing**.
2. To let AI write it, click **Choose a photo** in **Start from a photo**. It fills in the title, description, category
   and price for you to check. The box shows while [listings from a photo](/listing-from-a-photo/) is on.
3. Fill in the form. Drag photos to reorder them; the first one is the cover. The **Preview** on the right shows how the
   listing will look.
4. Click **Publish listing**.
{: .steps}

The listing is posted under your account and is live straight away: listings by your team skip review and payment. To
see the form your sellers use, click **Public posting form ↗**.

To add many listings at once, click **Import** and [import them from a file](/how-to-import-ads/).

Your plan sets the maximum number of listings your site can hold, counting listings of every status, including spam
and expired ones. If you get close to the limit, deleting old spam and expired listings frees up room.
See [Plans and billing](/plans-and-billing/).
{: .tip}

## Related guides

- [Moderation](/how-ads-moderation-works/) — approve listings before they go live.
- [How members post a listing](/how-members-post-listings/) — what your sellers see.
- [Listing expiry and renewal](/ad-expiration/) — when listings go offline by themselves.
- [Listings disappeared](/listings-disappeared/) — when listings are missing from the site.
{: .cards}
