---
title: Connect a Namecheap domain
description: Point a Namecheap domain to your Yclas site with one CNAME record for www in Advanced DNS, step by step.
section: account
order: 23
permalink: /custom-domain-namecheap/
keywords: namecheap, name cheap, namecheep, namecheap dns, advanced dns, alias record, namecheap alias, point domain, connect domain namecheap, url redirect record, parking page, basicdns, cname record, www
updated: 2026-12-26
---

This guide shows you exactly where to add the one record Yclas needs when your domain is at Namecheap.

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- Your domain must use Namecheap's own DNS. In Namecheap, on your domain's **Domain** tab, **Nameservers** should say
  **Namecheap BasicDNS** (or PremiumDNS). If it shows other name servers, add the record where those are managed.

Add a **CNAME** record for `www`, not an ALIAS record for `@`: an ALIAS can't be verified, so your site would never move.
{: .important}

Already connected your domain with a record on `@`? It keeps working: leave it as it is. See
[Sites connected before](/custom-domain/#sites-connected-before).
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the record at Namecheap

1. Sign in to Namecheap, open **Domain List** and click **Manage** next to your domain.
2. Open the **Advanced DNS** tab and find **Host Records**.
3. Delete any record whose **Host** is `www` (new domains often have a CNAME there, pointing to a parking page). Click
   the bin icon next to it. Leave your mail records alone.
4. Click **Add New Record** and fill in:
   - **Type**: `CNAME Record`
   - **Host**: `www`
   - **Value**: `transfer.yclas.com`
   - **TTL**: leave the default
5. Click the tick next to the record, or **Save All Changes**.
{: .steps}

## Make the address without www work too

1. On the same **Advanced DNS** tab, delete any **A**, **ALIAS**, **CNAME** or **URL Redirect** record whose **Host** is
   `@`.
2. Click **Add New Record** and choose **URL Redirect Record**, with **Host** `@`, **Value**
   `https://www.yourdomain.com` and **Permanent (301)**.
3. Save it.
{: .steps}

Namecheap's redirect doesn't come with its own certificate, so a visitor who types `https://yourdomain.com` (with https
and without `www`) may see a warning. Share the address with `www`.
{: .note}

## After you add the record

Namecheap says DNS changes take up to 30 minutes to reach everyone, occasionally longer. Once we see the record, a free certificate is issued and your site moves to
`https://www.yourdomain.com` by itself. We email you when it's done. **Check again** on the **Domain & SSL** page looks
straight away. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Namecheap won't save the CNAME record | Another record for `www` is still there. Delete it and try again. |
| You can't edit Host Records | Your domain isn't on Namecheap BasicDNS. Switch it back on the **Domain** tab, or add the record where your DNS is managed. |
| The **Domain & SSL** page says **Not found yet** | Check the record's **Host** is `www` and its **Value** is exactly `transfer.yclas.com`. |
| Email stopped working | A mail record was deleted. Add your **MX** records back under **Mail Settings** on the same tab. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Connect a Cloudflare domain](/custom-domain-cloudflare/) — if your Namecheap domain's DNS is on Cloudflare.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
- [Get help from Yclas support](/use-yclas-support-system/) — open a ticket if you're stuck.
{: .cards}
