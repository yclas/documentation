---
title: Connect a GoDaddy domain
description: Point a GoDaddy domain to your Yclas site with one CNAME record for www, and forward the bare domain to it.
section: account
order: 22
permalink: /custom-domain-godaddy/
keywords: godaddy, go daddy, godady, goddady, godaddy dns, godaddy cname, godaddy nameservers, point domain, point godaddy domain, connect domain godaddy, record name @ conflicts, domain portfolio, domain forwarding, forward domain, www
updated: 2026-12-26
---

This guide shows you where to add the one record Yclas needs when your domain is at GoDaddy.

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- Your domain must use GoDaddy's name servers (they end in `domaincontrol.com`). If it uses another company's, add the
  record there instead.

The record goes on `www`, not on your domain itself: GoDaddy doesn't accept a CNAME record on `@`. You don't need to
move your domain or its DNS anywhere.
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the record at GoDaddy

1. Sign in to GoDaddy and open your **Domain Portfolio**. Click your domain, then **DNS**.
2. Look for a record whose **Name** is `www`. New domains usually have a **CNAME** there already, pointing to your
   domain: edit that one. If it's an **A** record, delete it and add a new record.
3. Fill in:
   - **Type**: `CNAME`
   - **Name**: `www`
   - **Value**: `transfer.yclas.com`
   - **TTL**: leave the default
4. Click **Save**. GoDaddy may ask for a verification code if your domain has Domain Protection.
{: .steps}

Leave your **MX** and **TXT** records alone, so your email keeps working.

## Make the address without www work too

1. On the same **DNS** page, open **Forwarding**.
2. Add forwarding for your domain, with `https://www.yourdomain.com` as the destination.
3. If GoDaddy asks for the type, choose **Permanent (301)**, without masking. Save.
{: .steps}

People who type `yourdomain.com` then land on your site.

## After you add the record

GoDaddy usually publishes changes within an hour, sometimes up to 48 hours. Once we see the record, a free certificate is issued and your site moves to
`https://www.yourdomain.com` by itself. We email you when it's done. **Check again** on the **Domain & SSL** page looks
straight away. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| GoDaddy won't save a CNAME record with the name `@` | That's expected. Use the name `www`. |
| GoDaddy says the record conflicts with another one | An A or CNAME record named `www` is still there. Edit or delete it. |
| Your site opens with `www` but not without it | Set up the forwarding above. |
| You can't edit the records at GoDaddy | Your domain uses another company's name servers. Add the record there. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Connect a Cloudflare domain](/custom-domain-cloudflare/) — if your domain's DNS is on Cloudflare.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
- [Get help from Yclas support](/use-yclas-support-system/) — open a ticket if you're stuck.
{: .cards}
