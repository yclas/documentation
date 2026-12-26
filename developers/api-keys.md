---
title: API keys and permissions
nav_title: API keys
description: Give each app, automation tool or AI assistant its own key with only the permissions it needs, and rotate or revoke it at any time.
section: developers
order: 900
permalink: /api-keys/
keywords: api key, api keys, scoped key, permissions, scopes, token, bearer, rotate key, revoke key, zapier key, claude key, chatgpt key, developer, yck_, listings:read, users:read, webhooks:manage, rate limit, requests per minute, 429, too many requests, seller api key, sellers api keys, ycs_, stock software, shipping software, seller webhooks, users:moderate, catalog:write, stats:read
updated: 2026-12-26
plans: All-in plan (and the older Marketplace plan)
---

An API key lets another app work with your marketplace: a mobile app, a script your developer wrote, Zapier, or an AI
assistant such as Claude. On the **API keys** page you create a separate key for each of them, with only the
permissions it needs. A key that may only read listings can't change anything, and you can switch off one app without
touching the others.

API keys are included in the **All-in** plan. If your site is on an older plan, see [Compare plans](/compare-plans/).
{: .note}

Every site also keeps its original, single **API key** in **Settings › General › Advanced**, on every plan. It is built
into the mobile apps, so treat it as public: it opens your published listings and pages, members' public profiles, and
signing members in and up. Everything else (orders, changing listings, statistics, settings, webhook subscriptions and
the [MCP server](/mcp-server/)) needs a key from the API keys page.

## Create a key

1. In the admin panel, go to **Add-ons**, open the **Automation** tab and click **API keys**.
2. Under **Create a key**, give it a **Name** that says who uses it, for example *Zapier*, *Claude* or *CRM*.
3. Tick the **Permissions** the app needs (see the table below).
4. Click **Create key**.
5. Copy the key shown under **Your new API key** and paste it into the app. It is shown only once.
{: .steps}

Keys start with `yck_`. Your site stores only a fingerprint of each key, so nobody, not even Yclas support, can show
it to you again. If you lose it, rotate the key to get a new one.

Only administrators can open the API keys page.

## Permissions

Pick only what the app needs. Read permissions can't change anything on your site.

| Permission | What it allows |
| --- | --- |
| `listings:read` | Read listings, categories, locations, custom fields, reviews, reports and the moderation queue. |
| `listings:write` | Create, publish, deactivate and edit listings, approve or reject listings waiting for review, and decide reports. |
| `users:read` | Read members, and see email addresses in listings, orders and webhooks. |
| `users:write` | Create members and sign them in through the API. |
| `users:edit` | Edit members' names, descriptions and profile fields through the API, including fields only administrators see. |
| `users:moderate` | Block and unblock members. |
| `orders:read` | Read orders, seller plans, subscriptions and coupons. |
| `orders:write` | Create orders through the API. Orders created this way count as paid. |
| `subscriptions:write` | Change members' [plan subscriptions](/membership-plans/) through the API: the plan, listings left, expiry date and status. |
| `messages:read` | Receive private messages between members, word for word, through webhooks, and read [leads](/leads/) through the API. |
| `stats:read` | Read site statistics. |
| `content:read` | Read pages, blog posts, FAQ, email templates and translations. |
| `content:write` | Create and edit pages, blog posts and FAQ (AI assistants). |
| `texts:write` | Change your site's wording, in any language (AI assistants). |
| `emails:write` | Change the emails your site sends (AI assistants). |
| `catalog:write` | Create, edit and reorder categories and locations, and add custom fields. AI assistants can also edit seller plans with it. |
| `catalog:delete` | Delete categories, locations and unused custom fields. Their listings move to the one the app names. |
| `fields:write` | Add profile fields, and edit custom fields and profile fields. |
| `settings:read` | Read your site's settings. Passwords and keys stay hidden. |
| `settings:write` | Change the settings of the General, Listings, Media, Payment, Email and SEO pages (AI assistants). Never passwords, keys, sign-in or security. |
| `features:write` | Switch features, add-ons and integrations on or off and change their options, scheduled jobs and redirects (AI assistants). |
| `pricing:write` | Change prices, fees, coupons and seller plans (AI assistants). |
| `changes:read` | Read the history of changes made by the assistant and by API keys (AI assistants). |
| `webhooks:manage` | Let the app subscribe and unsubscribe its own [webhooks](/webhooks/), for the events the key can read. |

*AI assistants* marks what only works through the [MCP server](/mcp-server/).

Without `users:read`, email addresses are left out of everything the key gets back, including orders.

Every permission that ends in *write*, *edit*, *delete* or *moderate* changes your site, and `messages:read` hands over
private conversations. Only give them to an app you control, and never put a key in a public web page.
{: .warning}

A key can make at most 60 changes an hour, through the API and the MCP server together, and each change is recorded in
your [Audit log](/admin-support-tools/#audit-log) with the key's name.

A key's permissions can't be changed after you create it. To change them, create a new key, switch the app over and
revoke the old one.

## Manage your keys

The **Keys** list shows each key's name, who created it and when, the first characters of the key, its permissions and
when it was last used.

| Button | What it does |
| --- | --- |
| **Rotate** | Replaces the key with a new one, with the same name and permissions. The old key stops working at once, so paste the new one into the app straight away. |
| **Revoke** | Switches the key off for good. Apps using it can no longer connect, and any webhooks the app subscribed with it are paused. |

A key also stops working when the administrator who created it is no longer an administrator of your site. The list
then says *Not working: the person who made it is no longer an admin.* Create a new key for the app.

Rotate a key straight away if it may have leaked, for example if it was pasted in an email or a shared document.
{: .tip}

## Sellers' own keys

You can let your sellers connect their own software, for example a stock or shipping system, to their account on your
marketplace. Their keys only reach their own listings and sales, never their messages or profile, and never anyone
else's data.

1. Go to **Add-ons**, open the **Automation** tab and click **API keys**.
2. Under **Sellers' own keys**, switch on **Sellers can make API keys and webhooks**.
3. Click **Save**.
{: .steps}

The section appears when members can sell on your site. Sellers then find **API keys** in their account menu. If your
theme doesn't show that link, the page gives you the address to send them.

A seller can tick what each key may do:

| Permission | What it allows |
| --- | --- |
| **Read your sales, with the buyer's name and delivery address** | See what they sold and where to send it. |
| **Mark your sales as shipped** | Mark a sale as shipped, with its carrier and tracking number. The buyer is emailed. |
| **Read your listings** | See their own listings. |
| **Create and edit your listings, their stock, price and photos** | Keep listings and stock up to date. Listings can't be deleted with a key. |
| **Send your sales to another address as they happen (webhooks)** | Let the software subscribe its own webhooks. |

On the same page, under **Webhooks**, a seller can add an address that gets each sale as it is paid, shipped, cancelled
or refunded. A seller can have up to 5 keys and 5 webhooks.

- A key or webhook secret is shown only once, and the seller gets an email when one is added.
- Changing their password, or signing out everywhere, deletes a seller's keys with the webhooks those keys made, and
  pauses their other webhooks.
- Administrators and moderators can't make a seller key.
- Switching **Sellers can make API keys and webhooks** off stops all of them at once. They are kept, and work again if
  you switch it back on.

The endpoints are in the [REST API](/api-documentation/#the-members-sales).

## Rate limit

To keep one busy app from slowing down your site, each API key may make a set number of requests a minute. Set it in
the **Rate limit** section of the **API keys** page: **Requests a minute**, from 10 to 10,000,
120 by default. Click **Save**.

| Who | How the limit counts |
| --- | --- |
| Each key from the API keys page | The limit, for that key. Its [MCP server](/mcp-server/) calls count together with its API calls. |
| Your site's own **API key** (used by the mobile app) | Counted per caller's internet address, at 5 times the limit, because many app users can share one address. |
| Each member signed in to an app | The limit, per member, and never less than 120. |
| Each [seller's own key](#sellers-own-keys) | The limit, for that key, and never less than 120. |
| Requests without a key (published listings, categories, locations and so on) | Per internet address, at 5 times the limit, and never less than 600. |

The rate limit section is on the page on every plan, because it also covers your site's own API key.

An app that goes over the limit gets error `429` and is told how many seconds to wait. Good apps slow down by
themselves; if one keeps hitting the limit, raise it a little or ask the app's developer to cache more.

## How apps send the key

Most apps ask for the key in a box and handle the rest. For developers, send it with every request as:

```
Authorization: Bearer yck_…
```

or in an `apikey` header. Changes are refused when the key is in the address. The MCP server can
also take it at the end of its URL, for apps that can't send headers; see
[Connect an AI assistant](/mcp-server/).

What each permission opens in the REST API, and every webhook event and MCP tool with the permission it needs, is
listed on your site's developer page at `/api/docs` (the **API & webhook docs** link at the top of **Add-ons**). Once
you have created a key, that page is public, so a developer can read it without signing in.

## Related guides

- [REST API](/api-documentation/) — the full API reference.
- [Your own front end](/your-own-front-end/) — build your pages in Lovable, Bolt, v0 or your own code.
- [Webhooks](/webhooks/) — send events to other apps.
- [Connect an AI assistant](/mcp-server/) — Claude, ChatGPT and other MCP apps.
{: .cards}
