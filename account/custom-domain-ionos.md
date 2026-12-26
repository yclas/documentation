---
title: Connect an IONOS domain
description: Point an IONOS domain to your Yclas site with one CNAME record for www, and forward the bare domain to it.
section: account
order: 25
permalink: /custom-domain-ionos/
keywords: ionos, 1&1, 1and1, 1und1, one and one, ionos dns, ionos cname, domains & ssl, point domain, connect domain ionos, aaaa record, domain forwarding, www
updated: 2026-12-26
---

This guide shows you where to add the one record Yclas needs when your domain is at IONOS (formerly 1&1).

## Before you start

- Read [Connect your own domain](/custom-domain/) once, so you know the steps.
- Your domain must use IONOS's own name servers. If it uses another company's, add the record there instead.

The record goes on `www`, not on your domain itself, so it doesn't clash with the **MX** records your email needs.
{: .note}

Already connected your domain with a record on `@`? It keeps working: leave it as it is. See
[Sites connected before](/custom-domain/#sites-connected-before).
{: .note}

## Start in Yclas

Open **Settings › Domain & SSL** in your site's admin panel, type your domain and click **Connect my domain**. The page
then shows the record to add, with copy buttons. Your site stays online at its current address the whole time. The
full details are in [Connect your own domain](/custom-domain/#step-1-enter-your-domain).

## Add the record at IONOS

1. Sign in to IONOS and open **Domains & SSL**.
2. Click the three-dots menu under **Actions** next to your domain and choose **DNS**.
3. Delete any **A**, **AAAA** or **CNAME** record whose **Host name** is `www`: click the bin icon next to each one. Leave
   **MX** and **TXT** records alone.
4. Click **Add record** and choose **CNAME**. Fill in:
   - **Host name**: `www`
   - **Points to**: `transfer.yclas.com`
   - **TTL**: leave the default
5. Click **Save**.
{: .steps}

Type just `www`, never your full address: IONOS would read `www.yourdomain.com` as
`www.yourdomain.com.yourdomain.com`.
{: .tip}

## Make the address without www work too

Set up domain forwarding at IONOS from your domain to `https://www.yourdomain.com`, as an HTTP redirect. IONOS only offers
forwarding on some contracts. If you don't see it, your site still works at the address with `www`.

## After you add the record

IONOS applies the change straight away, and it usually reaches everyone within an hour. Once we see the record, a free certificate is issued and your site moves to
`https://www.yourdomain.com` by itself. We email you when it's done. **Check again** on the **Domain & SSL** page looks
straight away. See [Step 3: Wait while we check](/custom-domain/#step-3-wait-while-we-check).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| IONOS says the record conflicts with an existing one | An A, AAAA or CNAME record for `www` is still there. Delete it and add ours again. |
| IONOS won't accept a CNAME for `@` | That's expected. Use `www`. |
| The **Domain & SSL** page says **Not found yet** | Check the CNAME's **Host name** is `www` and it points to exactly `transfer.yclas.com`. |
| Email stopped working | An MX record was deleted. Add it back in the same **DNS** page. |

## Related guides

- [Connect your own domain](/custom-domain/) — the full setup, what each message means and troubleshooting.
- [Connect a Cloudflare domain](/custom-domain-cloudflare/) — if your domain's DNS is on Cloudflare.
- [Email addresses on your domain](/host-email-with-your-domain/) — keep your email working.
- [Get help from Yclas support](/use-yclas-support-system/) — open a ticket if you're stuck.
{: .cards}
