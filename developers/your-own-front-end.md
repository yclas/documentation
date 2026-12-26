---
title: Build your own front end on your marketplace (Lovable, Bolt, v0)
nav_title: Your own front end
description: Design the pages your visitors see in Lovable, Bolt, v0, Replit or your own code, and keep Yclas as the back end for listings, accounts, payments and moderation.
section: developers
order: 15
permalink: /your-own-front-end/
keywords: headless, headless marketplace, front end, frontend, lovable, bolt, v0, replit, base44, cursor, react, next.js, own design, custom front end, api, openapi, cors, starter prompt, starter template, back end, backend, sign in with yclas, allowed addresses, allow my website to call the api, website, call the api
updated: 2026-12-26
plans: All-in plan (and the older Marketplace plan)
---

Your marketplace can be the back end of a front end you build somewhere else. You design the pages your visitors see in
an AI app builder such as **Lovable**, **Bolt**, **v0** or **Replit**, or in your own code. Your Yclas site keeps doing
the hard part: listings, accounts, messages, payments, seller payouts and moderation.

You don't need this to change how your site looks. To design your Yclas site itself, use
[AI Studio](/ai-page-builder/).

Your own front end is included in the **All-in** plan. If your site is on an older plan, see
[Compare plans](/compare-plans/).
{: .note}

## What stays on Yclas

- **Listings, categories, locations and custom fields.** Your front end reads them from your site.
- **Accounts.** Your front end can send people to your Yclas site's own login page, with its social login and two-step
  login, and they come straight back signed in. This is called **Sign in with Yclas**. Or it can have its own sign-up
  and login forms.
- **Posting and messages.** Signed-in members post listings with photos and write to sellers from your front end.
- **Payments.** Buyers pay on your Yclas site, with your payment methods, commission and seller payouts. Card details
  never touch your front end. Afterwards, buyers see a link back to it.
- **Moderation, emails and your admin panel.** These work as they always do.

## Set it up

1. In the admin panel, go to **Add-ons**, open the **Automation** tab and click **Your own front end**.
2. Under **Front end addresses**, add the addresses where your front end runs, one per line (see the table below).
3. Click **Save**.
4. Under **Starter prompt**, click **Copy prompt** and paste it into your AI app builder.
{: .steps}

| Address | When to use it |
| --- | --- |
| `https://shop.example.com` | Your front end's own domain. |
| `https://*.lovable.app` | While you build, for the builder's preview addresses. Pages there can read your site's data, but can't use **Sign in with Yclas** or get the link back after paying. |
| `http://localhost:5173` | For a developer running it on their computer. |

Only these addresses can call your site from a visitor's browser. You can add up to 10, and they must start with
`https://`, except on a developer's own computer.

Remove a wildcard address such as `https://*.lovable.app` once your front end has its own domain: other people's apps
live there too.
{: .important}

If the page says your site has no API key yet, create one in **Settings › General › Advanced** and reload the page, so
the prompt includes it.

## The starter prompt

The prompt tells the builder to use your marketplace as its back end and not to build its own database. It already has
your site's address, and it explains:

- which data is public and needs no key;
- how to read your site's name, logo, colours, languages, currency and switched-on features, so the front end follows
  your settings;
- how to build the posting and sign-up forms from your own categories and custom fields;
- how to sign people in, and how to send buyers to your site to pay.

From there, ask the builder for the pages you want in your own words: *a map of listings near me*, *a seller page with
their reviews*, *a darker home page with a big search box*.

## The starter template

Under **Starter template**, **Download the starter (ZIP)** gives you a working front end to start from: search, listing
pages, sign-in, and posting with photos and messages, in React and TypeScript. The download is there once your plan is
active, not during a trial.

1. Unzip it and put it in a **private** GitHub repository of your own.
2. Open it in Lovable, Bolt, v0 or Replit, or in your editor. The README inside explains each one.
{: .steps}

The template is for your own marketplace only. Please don't share or publish it.
{: .important}

## Bookings, offers and auctions

Buying, featuring a listing and seller plans can all start from your front end. For bookings, offers and auction bids,
the front end sends the visitor to the listing's page on your Yclas site instead. The starter prompt explains this to the
builder.

## For your developer

Under **API reference**, the same page links to three versions of your site's reference:

| Link | What it is |
| --- | --- |
| **API documentation** | For people, at `/api/docs` on your site. |
| **OpenAPI file** | For code generators, Postman and AI tools, at `/api/openapi.json`. |
| **Guide for AI tools** | The API in plain words, at `/api/llms.txt`. |

The Help Centre's [REST API](/api-documentation/) guide covers [sessions](/api-documentation/#sessions),
[Sign in with Yclas](/api-documentation/#sign-in-with-yclas) and [checkout](/api-documentation/#checkout) in detail.

## Good to know

- **Search engines** see your front end, not your Yclas pages, when people link to it. Its titles, sitemap and speed are
  up to your front end. Your Yclas site keeps its own pages and sitemap.
- **Your theme and AI Studio** style your Yclas site only, not your front end.
- **Keys.** The site's own API key in the prompt is public by design. Any key that starts with `yck_` belongs on a
  server: if one ends up in a web page, revoke it in **Add-ons › API keys** and create a new one.
- **Requests** are limited per minute. You can change the limit in [API keys](/api-keys/#rate-limit).
- **Without this feature**, a server or a mobile app can still use the API: only calls from another website's pages, and
  the link back after paying, need it.

## Related guides

- [REST API](/api-documentation/) — the full reference for developers.
- [API keys and permissions](/api-keys/) — keys for servers, automation tools and AI assistants.
- [Webhooks](/webhooks/) — get events sent to your own server as they happen.
- [Connect an AI assistant](/mcp-server/) — run your marketplace from Claude or ChatGPT.
{: .cards}
