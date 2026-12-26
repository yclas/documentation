---
title: Connect a Hostinger domain
description: Point a Hostinger domain to your Yclas site with one CNAME record for www in hPanel's DNS editor, step by step.
section: account
order: 26
permalink: /custom-domain-hostinger/
keywords: hostinger, hostingr, hostinguer, hpanel, h panel, hostinger dns, dns zone editor, dns records, hostinger cname, alias, point domain, connect domain hostinger, dns-parking, redirect, www
updated: 2026-12-26
---

This guide shows you where to add the one record Yclas needs when your domain is at Hostinger.

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- Your domain must use Hostinger's name servers (they end in `dns-parking.com`). If it uses another company's, add
  the record there instead.

The record goes on `www`, not on `@`: Hostinger turns a CNAME on `@` into an **ALIAS** record, which can't be verified, so
your site would never move.
{: .important}

Already connected your domain with a record on `@`? It keeps working: leave it as it is. See
[Sites connected before](/custom-domain/#sites-connected-before).
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the record at Hostinger

1. Sign in to hPanel and click **Domains › DNS** in the sidebar, then your domain. (You can also go to **Domains**,
   click **Manage** next to the domain, then **DNS / Nameservers › DNS records**.)
2. In the list of records, find any **A**, **AAAA** or **CNAME** record whose **Name** is `www`. Click the bin icon next
   to each one and confirm with **Delete**. Leave **MX** and **TXT** records alone.
3. Under **Manage DNS records**, fill in:
   - **Type**: `CNAME`
   - **Name**: `www`
   - **Target** (some screens say **Content**): `transfer.yclas.com`
   - **TTL**: leave the default
4. Click **Add Record**.
{: .steps}

## Make the address without www work too

Set up a redirect from your domain to `https://www.yourdomain.com` in hPanel: open the domain under **Domains**, then
**DNS / Nameservers › Redirects**, and choose **301** (permanent). If you don't see it, or it doesn't work, your site
still works at the address with `www`.

## After you add the record

DNS changes at Hostinger usually reach everyone within an hour, sometimes up to 24 hours. Once we see the record, a free certificate is issued and your site moves to
`https://www.yourdomain.com` by itself. We email you when it's done. **Check again** on the **Domain & SSL** page looks
straight away. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Hostinger won't add the record | An A, AAAA or CNAME record for `www` is still there. Delete it and add ours again. |
| The **Domain & SSL** page says your record is an ALIAS | You added it on `@`. Add a CNAME with the name `www` instead. |
| The DNS page says your domain uses other name servers | Your DNS is managed elsewhere. Add the record there, or set the domain back to Hostinger's name servers. |
| The **Domain & SSL** page says **Not found yet** | Check the record's **Name** is `www` and it points to exactly `transfer.yclas.com`. |
| Email stopped working | An MX record was deleted. Add it back, or restore an earlier version from the **DNS history** tab. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Connect a Cloudflare domain](/custom-domain-cloudflare/) — if your domain's DNS is on Cloudflare.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
- [Get help from Yclas support](/use-yclas-support-system/) — open a ticket if you're stuck.
{: .cards}
