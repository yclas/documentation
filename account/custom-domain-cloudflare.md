---
title: Connect a Cloudflare domain
description: Point a domain registered at Cloudflare, or with its DNS on Cloudflare, to your Yclas site with DNS-only CNAME records.
section: account
order: 21
permalink: /custom-domain-cloudflare/
keywords: cloudflare dns, cloud flare, cloudfare, cloudflair, cloudflare registrar, grey cloud, gray cloud, dns only, orange cloud, proxied, too many redirects, point domain, cname flattening, connect domain cloudflare, www, subdomain
updated: 2026-12-26
---

If you bought your domain from Cloudflare, or your domain's DNS is managed in a Cloudflare account, this guide shows
you exactly where to add the record Yclas needs.

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- Your domain must use Cloudflare's name servers. Domains registered at Cloudflare always do. If you bought the
  domain elsewhere and added it to Cloudflare, check that the domain shows as **Active** in your Cloudflare account.

Did you connect your domain to Yclas earlier, with a record on `@` or a proxied record pointing to `yclas.ovh`? Leave it
exactly as it is. This guide is for new connections. See
[Sites connected before](/custom-domain/#sites-connected-before).
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the records at Cloudflare

1. Sign in to Cloudflare and click your domain.
2. Open **DNS › Records**.
3. Find any **A**, **AAAA** or **CNAME** record named `www`. Click **Edit** on each one, then **Delete**. Leave **MX**
   and **TXT** records alone, so your email keeps working.
4. Click **Add record** and fill in:
   - **Type**: `CNAME`
   - **Name**: `www`
   - **Target**: `transfer.yclas.com`
   - **Proxy status**: switched off, so it says **DNS only** (grey cloud)
   - **TTL**: leave it on **Auto**
5. Click **Save**.
6. Optional, so your domain works without `www` too: delete any **A**, **AAAA** or **CNAME** record for the domain itself
   (shown as your domain or `@`), then add the same record with **Name** `@`.
{: .steps}

**DNS only (grey cloud) is the setting that matters.** If a record is **Proxied** (orange cloud), we can't read it, and
visitors can see a "too many redirects" error. Cloudflare's **SSL/TLS** setting doesn't matter for these records, so you
don't need to change it.
{: .important}

Cloudflare accepts a CNAME record on your domain itself and handles it for you behind the scenes (it calls this
"CNAME flattening"), so there's nothing else to switch on. Most other DNS companies don't, which is why they only get
the `www` record.

## After you add the records

Cloudflare publishes them within a few minutes. Once we see one, a free certificate is issued and your site moves to
your domain by itself. We email you when it's done. If both records work, your site's address is the one without `www`,
and `www` forwards to it. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| "Too many redirects" | The CNAME to `transfer.yclas.com` must be **DNS only** (grey cloud), not **Proxied**. |
| Cloudflare says a record with that host already exists | An A, AAAA or CNAME record with the same name is still there. Delete it, then add ours again. |
| The **Domain & SSL** page keeps saying **Checking** | The record is **Proxied**. Set it to **DNS only**. |
| Your domain isn't listed in your Cloudflare account | Its DNS is managed somewhere else. The **Domain & SSL** page names the company once you've typed your domain. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
{: .cards}
