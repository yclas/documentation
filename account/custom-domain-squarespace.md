---
title: Connect a Squarespace domain
description: Point a Squarespace domain, including one moved over from Google Domains, to your Yclas site with one CNAME record for www.
section: account
order: 24
permalink: /custom-domain-squarespace/
keywords: squarespace, square space, squarspace, squarespace domains, google domains, google domain, squarespace dns, alias record, squarespace defaults, point domain, connect domain squarespace, custom records, domain forwarding, www, cname record
updated: 2026-12-26
---

This guide shows you where to add the one record Yclas needs when your domain is at Squarespace Domains. That
includes domains that were bought from Google Domains, which moved to Squarespace.

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- You manage the domain in Squarespace's domains dashboard. You don't need a Squarespace website.

Add a **CNAME** record for `www`, not an ALIAS record for `@`: an ALIAS can't be verified, so your site would never move.
{: .important}

Already connected your domain with a record on `@`? It keeps working: leave it as it is. See
[Sites connected before](/custom-domain/#sites-connected-before).
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the record at Squarespace

1. Sign in to Squarespace, open your domains dashboard and click your domain.
2. Click **DNS** in the side panel. Squarespace may ask for your password again before you change anything.
3. If you see a **Squarespace Defaults** group, it points the domain and `www` at a Squarespace site: delete it with the
   bin icon and confirm. Delete any other **A**, **AAAA** or **CNAME** record whose host is `www`. Leave your email
   records (**MX**, and **TXT** for SPF or DKIM) alone.
4. Under **Custom records**, click **Add record** and fill in:
   - **Type**: `CNAME`
   - **Host**: `www`
   - **Data**: `transfer.yclas.com`
   - **TTL**: leave the default
5. Click **Save**.
{: .steps}

Deleting **Squarespace Defaults** disconnects the domain from any Squarespace website it was showing. That's what you
want if your marketplace is replacing that site.
{: .warning}

## Make the address without www work too

1. In your domains dashboard, open the domain, click **Website** and scroll to **Domain Forwarding Rules**.
2. Click **Add rule** and enter `@` as the subdomain and `www.yourdomain.com` as the address to forward to.
3. Under **Advanced settings**, choose **Permanent Redirect (301)** and leave **SSL** on. Save.
{: .steps}

## After you add the record

It often works within an hour, but Squarespace says DNS changes can take 24 to 48 hours. Once we see the record, a free certificate is issued and your site moves to
`https://www.yourdomain.com` by itself. We email you when it's done. **Check again** on the **Domain & SSL** page looks
straight away. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Squarespace won't save the CNAME record | Another record or forwarding rule for `www` is still there, often inside **Squarespace Defaults**. Delete it and try again. |
| Squarespace won't save the forwarding rule | An A, AAAA or ALIAS record for `@` is still there. Delete it. |
| The **Domain & SSL** page says **Not found yet** | Check the record's host is `www` and its data is exactly `transfer.yclas.com`. Allow up to 48 hours. |
| Email stopped working | An email record was deleted with the defaults. Add your provider's **MX** records back under **Custom records**. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Connect a Cloudflare domain](/custom-domain-cloudflare/) — if your domain's DNS is on Cloudflare.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
- [Get help from Yclas support](/use-yclas-support-system/) — open a ticket if you're stuck.
{: .cards}
