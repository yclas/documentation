---
title: Connect your own domain
description: "Show your marketplace at your own address, such as www.yourdomain.com, with free SSL: the one DNS record to add, and how your site moves by itself."
section: account
order: 20
permalink: /custom-domain/
redirect_from:
  - /redirect-www-to-non-www/
  - /move-classifieds-site-http-https/
keywords: custom domain, could not verify dns, dns not pointing to us, domain not recognised, change my domain, change domain name, too many redirects, dns only, grey cloud, proxied, orange cloud, confirm your email, transfer.yclas.com, own domain, domain name, dns, cname, cname record, one record, www record, subdomain, record found, not found yet, needs a change, alias, aname, caa, stop connecting, check again, cloudflare, ssl, https, certificate, www, non-www, redirect, forwarding, registrar, godaddy, namecheap, hover, nameservers, dns provider, point my domain, domain without www, not working
updated: 2026-12-26
---

<div class="summary" markdown="1">
- Type your domain on the **Domain & SSL** page, then add the one DNS record it shows you: a **CNAME** for `www`
  pointing to `transfer.yclas.com`.
- Your site stays online at its current address while you wait. It moves by itself once the record works, with https
  already on, and we email you.
- Your old `.yclas.com` address then forwards to the new one.
</div>

Every Yclas site starts at an address like `yourname.yclas.com`. When you're ready, you can show it at your own
domain instead, such as `www.yourdomain.com`. Members, search engines and your emails then use your address, and the
site runs on https with a free SSL certificate.

Connecting a domain is included on every paid plan. It takes about 5 minutes of work: you add **one DNS record**
where your domain is managed, and we take care of the rest. You don't need a Cloudflare account or any other service.

Connect your domain before you promote your site. Links people share and pages search engines index then use the
final address from the start.
{: .tip}

## Before you start

You need **a domain name**. If you don't have one, buy it from any domain registrar; the page links to one option.

Open the page from either place:

- In your site's admin panel, click **Settings** › **Domain & SSL** in the sidebar.
- At yclas.com, open **My sites**, click **More** (···) on the site's card, then **Use your own domain**.

If your Yclas account's email address isn't confirmed yet, you see a **Confirm your email** link instead of the box for
your domain: click it, and open the link we email you. Accounts that have paid for a plan skip this. See
[Confirm your email](/yclas-account-settings/#confirm-your-email).

Already connected a domain before? Your setup stays exactly as it is. See
[Sites connected before](#sites-connected-before) at the end of this guide.
{: .note}

## Step-by-step for your domain company

If your domain is at one of these companies, its guide shows exactly where to add the record:

- [GoDaddy](/custom-domain-godaddy/)
- [Namecheap](/custom-domain-namecheap/)
- [Cloudflare](/custom-domain-cloudflare/)
- [Squarespace Domains](/custom-domain-squarespace/) (including former Google Domains)
- [IONOS](/custom-domain-ionos/)
- [Hostinger](/custom-domain-hostinger/)

## Step 1: Enter your domain

1. Under **What’s your domain?**, type your domain, with or without `www`, for example `yourdomain.com`.
2. Click **Connect my domain**.
{: .steps}

Nothing changes on your site yet. You see a **Connecting yourdomain.com** card with your address now and after, the
record to add, and what we see in your domain's DNS at this moment.

## Step 2: Add the DNS record

The card tells you which company manages your domain's DNS, with a link to it when we recognise the company. Sign in
there, open the DNS settings and add the record shown. Each value has a **Copy** button.

| Type | Name | Target |
| --- | --- | --- |
| CNAME | `www` | `transfer.yclas.com` |

- If there's already an A, AAAA or CNAME record named `www`, delete it or change it into this one: a name can only
  point to one place.
- Leave your other records as they are, above all **MX** and **TXT**: your email uses them. See
  [Email addresses on your domain](/host-email-with-your-domain/).
- It must be a **CNAME** record. An ALIAS, ANAME or A record can't be verified, even if it leads to the same place.

**Using a subdomain?** If you connect a name such as `market.yourdomain.com`, the card shows that name instead: a CNAME
for `market`. The website on your main domain isn't touched.
{: .note}

**Is your domain's DNS on Cloudflare?** Set the record's proxy status to **DNS only** (grey cloud). On Cloudflare the
card also shows an optional second record, a CNAME for `@`, so your domain works without `www` too. See
[Connect a Cloudflare domain](/custom-domain-cloudflare/).
{: .important}

### If someone else manages your domain

Open **Someone else manages your domain? Send them the steps** at the bottom of the card. It has a ready message with
the record: click **Copy**, or **Open in email**.

## Step 3: Wait while we check

You don't have to do anything else. DNS changes usually take a few minutes, sometimes up to 48 hours. While the page is
open it looks again every 30 seconds, and **Check again** looks straight away. You can also close it: we keep checking
in the background.

Under **What we see now**, the record has one of these labels, with a sentence on what to do:

| Label | What it means |
| --- | --- |
| **Not found yet** | We don't see the record. If you've just added it, wait a few minutes. |
| **Needs a change** | Something is in the way: another record with the same name, an ALIAS or A record instead of a CNAME, or a target with your own domain added at the end. |
| **Checking** | We couldn't read the record just now, or it goes through your own Cloudflare proxy. If it isn't connected within an hour, set it to **DNS only**. |
| **Record found** | The record is right. We're setting up https, usually within a few minutes. |

If your domain still isn't connected after a day, and again after a week, we email you what we see and the record to
add. After 30 days we stop waiting and tell you by email; your site stays where it is, and you can connect the domain
again whenever you like.

Changed your mind, or mistyped the name? Click **Stop connecting** and start again. Your site keeps its current
address.

## When your site moves

As soon as the record and the certificate work, your site moves to your domain by itself, with https already on. You
get an email saying your domain is connected.

- Your old `.yclas.com` address forwards to the new one, so links you've shared keep working.
- You sign in to your admin panel at the new address, for example `https://www.yourdomain.com/oc-panel`.
- **Keep the DNS record in place.** Your site needs it for as long as it uses the domain.

Then take a few minutes for the things that depend on your address: your
[sender email](/general-email-configuration/), your [captcha keys](/set-recaptcha-website/),
[social login](/how-to-login-using-social-auth-facebook-google-twitter/) if you use it, and your
[sitemap](/sitemap-classifieds-website/).

## SSL (https) turns on by itself

There's nothing to buy, renew or switch on. The free certificate is issued while your domain is connecting, and your
site only moves once it's ready, so visitors always get https.

To check it, open **Settings › Domain & SSL**: **https** says **On** and **Certificate** says **Ready**. In your Yclas
account, **My sites** shows **Own domain** and **SSL on** on the site's card.

## www or no www?

The record connects `www.yourdomain.com`, and that becomes your site's address. We ask for `www` because every DNS
company accepts a CNAME there, while most refuse one on the domain itself.

To make `yourdomain.com` (without `www`) open your site too, set up **forwarding** (a redirect) from it to
`https://www.yourdomain.com` at the company that manages your domain. The guides above show where.

On Cloudflare you can add the CNAME for `@` instead, and no forwarding is needed. Your site's address is then
whichever name works first, or the one without `www` if both do. The other one forwards to it.

## Move to another domain

If your site is on its own domain already and you want another one, open **Settings › Domain & SSL** in the admin panel
and click **Move to another domain**. The steps are the same: your site stays at its current domain until the new
one works. Your previous domain then stops opening your site, so update the links you've shared.

If you see *To move your site to another domain, open a ticket* there instead, your domain was connected the older
way: we'll do it with you.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| **Not found yet**, hours after adding the record | Check the record's **Name** is just `www`, that it was saved, and that you added it at the company named on the card. Another company's DNS settings have no effect. |
| *There is another record for www…* | Delete the A, AAAA or CNAME record it shows, then add ours. |
| *Your DNS provider added your domain to the end of the target* | Type the target with a dot at the end: `transfer.yclas.com.` |
| *This is an ALIAS, ANAME or A record…* | Replace it with a CNAME record. |
| *A CAA record on yourdomain.com stops us from getting your https certificate* | Delete the CAA record, or add CAA records that allow `pki.goog` and `ssl.com`. |
| *We can’t find yourdomain.com* | Check the spelling, and that the domain is registered and paid for. |
| *The name servers of yourdomain.com don’t answer* | Set them back to the ones your DNS company gave you, where you bought the domain. |
| *Domain name in use or invalid, please try another one* | The domain is connected to another Yclas site, or it isn't a valid name. |
| "Too many redirects", and your DNS is on Cloudflare | Set our record to **DNS only** (grey cloud). |
| Some images or links still use the old address | Clear your site's cache (**Tools › Cache**) and your browser's cache. See [Cache](/modify-cache-time/). |
| Email stopped working | An MX record was changed or deleted. Add it back in your DNS settings. |

Still stuck? [Open a ticket](/use-yclas-support-system/) and tell us your domain and who manages its DNS.

## Sites connected before

If your site is already on its own domain, nothing changes and there's nothing to do. That includes two older setups:

- **A CNAME for `@` pointing to `transfer.yclas.com`.** It keeps working. Leave the record as it is.
- **Your own Cloudflare account**, with a proxied record pointing to `yclas.ovh` and SSL/TLS set to **Flexible**. Leave
  the records and that setting as they are. SSL comes from Cloudflare here; if you see too many redirects or an SSL
  error, check that **SSL/TLS** is still **Flexible** (not **Full** or **Full (strict)**).

On sites with their own Cloudflare account you can turn SSL off and on from **My sites › Settings** at yclas.com, with
**Deactivate SSL** and **Activate SSL** (then **Turn on SSL**).

## Related guides

- [Email addresses on your domain](/host-email-with-your-domain/) — use `you@yourdomain.com` for your email.
- [Make sure your emails arrive](/emails-go-to-spam/) — send your site's emails from your domain.
- [Plans and billing](/plans-and-billing/) — your own domain is included on every paid plan.
- [Sitemap](/sitemap-classifieds-website/) — regenerate it after switching, then tell Google.
{: .cards}
