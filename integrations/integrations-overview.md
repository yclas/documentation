---
title: Integrations
nav_title: Connect outside services
description: Every outside service you can connect from the Add-ons page, from payments and email to maps, automation, analytics and spam protection.
section: integrations
order: 20
permalink: /integrations-overview/
keywords: integrations, connect, services, api key, third party, flutterwave, adsense, google drive, salesforce, klaviyo, shipstation, stripe, paypal, paystack, m-pesa, mpesa, omise, ccavenue, eway, braintree, coingate, xendit, vnpay, iyzico, tap payments, paymob, safepay, sslcommerz, bkash, peach payments, chapa, cmi, konnect, crypto, mangopay, avalara, avatax, taxjar, sales tax, easypost, shipengine, aftership, shipping labels, activecampaign, constant contact, zoho, pabbly, pinterest, tiktok, plausible, search console, mapbox, connected accounts, mailgun, google maps, openstreetmap, google analytics, recaptcha, turnstile, akismet, algolia, cloudinary, dropbox, twilio, apple, zapier, make, slack, hubspot, mailchimp, google sheets, webhooks, mcp, where is integrations
updated: 2026-12-26
---

Integrations connect your marketplace to services run by other companies: payment providers, email services, maps,
analytics, automation tools and more. You create an account with the service, copy a key it gives you, and paste it
into your admin panel. The service then does its job for your site.

Most integrations are free to connect, but the service itself may charge you. Check its pricing before you rely on it.

## Connect a service

1. In the admin panel menu, under **Configure**, click **Add-ons**.
2. Find the service: type its name in **Search add-ons…** or open its tab (**Payments**, **Email**, **Shipping**,
   **Automation** and so on).
3. Click its card and follow the guide linked below for the keys it needs.
4. Paste the keys and click **Save**.
{: .steps}

Connected services show an **On** label. Integrations used to have their own page; it is now part of
[Add-ons](/addons/), together with the built-in features, and old links still work.

Keys are like passwords: anyone who has them can use your account with that service. Don't share them, and if one
leaks, create a new key at the service and paste it in again.
{: .warning}

## Payments

| Service | What it does | Guide |
| --- | --- | --- |
| **Stripe** | Card payments, and with Stripe Connect, commissions on sales between members. | [Stripe](/stripe/) |
| **PayPal** | PayPal payments. | [PayPal](/paypal/) |
| **Escrow** | Payments held by Escrow.com until the buyer receives the item. | [Escrow payments](/escrow-pay/) |
| **FraudLabs Pro** | Checks card payments for fraud before they are accepted. | [Other integrations](/other-integrations/#fraudlabs-pro) |
| **QuickBooks Online** and **Xero** | Sends your paid orders and commissions to your accounting software, each one once. | [QuickBooks and Xero](/quickbooks-xero/) |
| **Avalara AvaTax** and **TaxJar** | Work out US sales tax at cart checkout and record each sale. | [US sales tax](/us-sales-tax/) |
| **Mangopay** | Collect for your sellers in Europe: card payments into each seller's wallet, ID checks and payouts to their bank. | [Mangopay](/mangopay/) |
| **Paystack** and **M-Pesa** | Cards and bank payments in Nigeria, Ghana, Kenya and South Africa; M-Pesa phone payments in Kenya. | [Paystack and M-Pesa](/paystack-mpesa/) |
| **Omise** and **CCAvenue** | Card payments in Thailand, Japan, Singapore and Malaysia; cards, net banking and wallets in India. | [Omise and CCAvenue](/omise-ccavenue/) |
| **eWay** and **Braintree** | Card payments in Australia and New Zealand, or through your Braintree account. | [eWay and Braintree](/eway-braintree/) |
| **CoinGate** | Bitcoin and other cryptocurrencies. | [CoinGate](/coingate/) |
| **Xendit** and **VNPAY** | Cards, bank transfers, e-wallets and QR in Indonesia, the Philippines, Malaysia, Thailand and Vietnam; VNPAY-QR and bank payments in Vietnam. | [Xendit and VNPAY](/xendit-vnpay/) |
| **iyzico** | Turkish cards, with installments. | [iyzico](/iyzico/) |
| **Tap Payments** and **Paymob** | Cards, mada, KNET, Benefit and Apple Pay in the Gulf, Egypt and Jordan; cards and mobile wallets in Egypt, Saudi Arabia, the UAE and Pakistan. | [Tap and Paymob](/tap-paymob/) |
| **Safepay** and **SSLCommerz** | Card payments in Pakistan; bKash, Nagad, Rocket, cards and internet banking in Bangladesh. | [Safepay and SSLCommerz](/safepay-sslcommerz/) |
| **Peach Payments** and **Chapa** | Card, EFT and M-PESA in South Africa, Kenya and Mauritius; telebirr, CBE Birr, bank and card payments in Ethiopia. | [Peach Payments and Chapa](/peach-chapa/) |
| **CMI** and **Konnect** | Moroccan and international cards in dirhams; bank cards, e-DINAR and Konnect wallet in Tunisia. | [CMI and Konnect](/cmi-konnect/) |
| **2Checkout**, **Flutterwave**, **Mercado Pago**, **Mollie**, **PayFast**, **Payline**, **PayTabs**, **Razorpay**, **Robokassa**, **Serfinsa** | Other payment gateways, many of them for a particular country or region. | [Other payment gateways](/other-payment-gateways/) |

A few older gateways (PagueloFacil, Paymill, SecurePay and Zenith) only show on sites that already had them set up.

## Email

| Service | What it does | Guide |
| --- | --- | --- |
| **Elastic Email** | Sends your site's emails through your Elastic Email account. | [Elastic Email](/configure-elasticemail-yclas/) |
| **Mailgun** | Sends your site's emails through your Mailgun account. | [Mailgun](/mailgun/) |
| **Mailchimp** | Tells a Mailchimp automation when a listing is published, through a webhook. | [Webhooks](/webhooks/) |
| **ActiveCampaign**, **Constant Contact** and **Zoho CRM** (under **Enterprise**) | New members become contacts or leads, and paid orders become deals. Only members who accept emails join your lists. | [CRM and email marketing](/crm-email-marketing/) |

For any other provider, use SMTP in **Email** settings. See [Send email through SMTP](/smtp-configuration/).

## Automation

| Service | What it does | Guide |
| --- | --- | --- |
| **Webhooks** | Sends new listings, sign-ups, paid orders, messages and reviews to any URL as they happen. | [Webhooks](/webhooks/) |
| **Zapier**, **Make**, **Pabbly Connect**, **Google Sheets**, **Slack**, **HubSpot** | Ready-made webhook set-ups for these services: paste their webhook URL and pick the events. | [Webhooks](/webhooks/#connect-zapier-make-slack-and-other-services) |
| **API keys** | Keys with only the permissions an app needs, for the API, Zapier and AI assistants. | [API keys and permissions](/api-keys/) |
| **MCP server** | Manage your marketplace from Claude, ChatGPT or another AI assistant. | [Connect an AI assistant](/mcp-server/) |
| **Your own front end** | Build the pages your visitors see in Lovable, Bolt, v0 or your own code, with your Yclas site as the back end. | [Your own front end](/your-own-front-end/) |
| **Calendar & video** | Accepted bookings go into sellers' Google or Outlook calendars, busy times block slots, and bookings get Meet, Teams or Zoom links. | [Calendar sync and video links](/calendar-sync/) |

These are for administrators only and included in the **All-in** plan. Webhooks, API keys, the MCP server and your own
front end need an active plan; Calendar & video works in the free trial too.

## Social

| Service | What it does | Guide |
| --- | --- | --- |
| **Social posting** | Posts new listings to X, a Facebook Page, Telegram, Pinterest and TikTok automatically. | [Auto-post listings to social media](/auto-post-social-media/) |
| **Facebook** | Facebook comments on listings. | [Comments on listings and posts](/how-to-activate-comments-with-disqus/) |
| **Disqus** | Disqus comments on listings, blog posts and FAQs. | [Comments on listings and posts](/how-to-activate-comments-with-disqus/) |
| **Smartarget** | WhatsApp and Messenger contact buttons, pop-ups, message bars and more. | [Other integrations](/other-integrations/#smartarget) |

Signing in with Facebook, Google and other accounts is a built-in add-on, **Social login**. See
[Social login](/how-to-login-using-social-auth-facebook-google-twitter/).

## Analytics and search

| Service | What it does | Guide |
| --- | --- | --- |
| **Google Analytics** | Statistics about your visitors. | [Google Analytics](/google-analytics/) |
| **Plausible** | Simple, privacy-friendly visitor statistics. | [Google Analytics](/google-analytics/#plausible-analytics-instead) |
| **Google Search Console** | Verify your site with Google and get your sitemap address to submit. | [Google Search Console](/google-search-console/) |
| **Google AdSense** | Google's ads in your site's ad slots. | [Banners and ad slots](/how-to-add-banner/) |
| **Algolia** | Instant search suggestions as visitors type. | [Algolia search](/algolia-search/) |
| **Listing feeds** (under **Other**) | Product, job and vehicle feeds for Google Merchant Center, job boards, Google vehicle ads and Meta's automotive catalog. | [Listing feeds](/listing-feeds/) |
| **Property portal feeds** (under **Other**, with the property pack on) | Sends your properties to Rightmove, Zoopla and portals that read Kyero feeds. | [UK property portals](/uk-property-portals/) |
| **Logbee** | Adds Logbee tags to listing pages. Leave it off. | [Other integrations](/other-integrations/#logbee) |

## Maps

| Service | What it does | Guide |
| --- | --- | --- |
| **OpenStreetMap** (under **Other**) | Free maps, with no key and no billing. New sites use it by default. | [Maps](/how-to-configure-Google-Map-Settings/) |
| **Google Maps** | Google's maps on listings, profiles, the posting form and the home page. | [Maps](/how-to-configure-Google-Map-Settings/) |
| **Mapbox** | Mapbox map styles on your listing and search maps. | [Maps](/how-to-configure-Google-Map-Settings/#mapbox-map-tiles) |
| **Address autocomplete** | Address suggestions as members type, from getAddress.io or Loqate in the UK and Google Places elsewhere. | [Address autocomplete](/address-autocomplete/) |

## Security and sign-in

| Service | What it does | Guide |
| --- | --- | --- |
| **Cloudflare Turnstile** and **reCAPTCHA** | Stop bots on sign-up, contact and posting forms. | [Captcha](/set-recaptcha-website/) |
| **Akismet** | Filters spam out of listings, contact messages and forum posts. | [Other integrations](/other-integrations/#akismet) |
| **Google Authenticator** | Two-step sign-in with an authenticator app. | [Two-step login](/2-step-authentication/) |
| **2Factor** | Two-step sign-in with a code sent by SMS. | [Two-step login by SMS](/2-step-sms-authentication/) |
| **Twilio** (under **Other**) | Phone number sign-in and two-step verification with a code sent by SMS through Twilio. | [Two-step login by SMS](/2-step-sms-authentication/) |
| **Apple** (under **Other**) | Sign in with Apple, next to your other sign-in options. | [Social login](/how-to-login-using-social-auth-facebook-google-twitter/) |
| **ID verification** | Automatic ID checks with Stripe Identity or Onfido for the verified seller badge. | [Automatic ID checks](/id-verification/) |
| **Connected accounts** (in **Trust & safety**) | Sellers show the Google or Facebook account they connected on their profile. Not an ID check. | [Connected social accounts](/connected-accounts/) |

## Shipping

| Service | What it does | Guide |
| --- | --- | --- |
| **EasyPost** and **ShipEngine** | Live carrier rates in the cart, and shipping labels for your orders. | [Shipping labels and tracking](/shipping-labels/) |
| **AfterShip** | Tracking updates on the buyer's order, and delivery emails. | [Shipping labels and tracking](/shipping-labels/#aftership-tracking) |

## Media, vehicles and notifications

| Service | What it does | Guide |
| --- | --- | --- |
| **Cloudinary** | Video uploads in listings. | [Cloudinary video uploads](/cloudinary/) |
| **Dropbox** and **Google Drive** | Members attach files from Dropbox or Google Drive. | [Files from Google Drive and Dropbox](/cloud-photo-uploads/) |
| **Vehicle catalogue** (under **Other**) and **Auto-Data** | Make, model and year lists for vehicle listings, from the free built-in catalogue or Auto-Data. | [Vehicle data](/vehicle-data/) |
| **Vehicle checks** | Fill in the posting form from a UK or Australian number plate, and show UK tax, MOT and mileage history. | [Vehicle checks](/vehicle-checks/) |
| **Pusher** | On-screen notifications for signed-in members. | [Push notifications](/push-notifications/) |
| **Firebase Cloud Messaging** | Push notifications for a mobile app. | [Push notifications](/push-notifications/) |
| **WhatsApp notifications** | Messages about new messages, bookings, payments and saved searches on WhatsApp, for members who opt in. | [WhatsApp notifications](/whatsapp-notifications/) |

## Enterprise

On sites with **Enterprise** switched on, the Add-ons page has an **Enterprise** tab with **Salesforce**, **Klaviyo**,
**ShipStation**, **ActiveCampaign**, **Constant Contact** and **Zoho CRM**. Ask us through
[Support](/use-yclas-support-system/) if you need one of them.

## Services that aren't listed

For a service that gives you a code snippet to paste (a chat widget, a verification tag, a tracking pixel), use
**Design › Custom code** (**Settings › Custom code** on newer sites). See [Add code to the head and footer](/html-in-head-element/). For a service that can
receive webhooks, see [Webhooks](/webhooks/).

## Related guides

- [Add-ons](/addons/) — the Add-ons page and the built-in features.
- [Webhooks](/webhooks/) — connect Zapier, Make, Slack and any other app.
- [Add code to the head and footer](/html-in-head-element/) — for services that aren't listed here.
- [Tracking codes and analytics pixels](/how-to-add-tracking-codes/) — Meta Pixel, Google Ads and others.
{: .cards}
