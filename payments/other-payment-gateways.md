---
title: Other payment gateways
description: Connect a regional or specialist payment provider besides Stripe and PayPal, and find what each one needs.
section: payments
order: 50
permalink: /other-payment-gateways/
redirect_from:
  - /2checkout-configuration/
  - /bitcoin-integration/
keywords: payment gateway, 2checkout, flutterwave, bitcoin, mobile money, ussd, africa, nigeria, ghana, kenya, uganda, mercadopago, mollie, paguelofacil, payfast, payline, paymill, paysbuy, paytabs, razorpay, robokassa, securepay, serfinsa, zenith, globalpay, crypto, local payments
plans: Available on all plans
updated: 2026-12-26
---

Besides [Stripe](/stripe/) and [PayPal](/paypal/), Yclas works with a range of regional payment providers. Use one
when your members prefer a local payment method, or when Stripe and PayPal aren't available in your country.

These gateways take payments **to you**: featured listings, bring to top, pay to post, membership plans and eWallet
top-ups. They can't pay sellers for their items; for that, use Stripe Connect, PayPal or Escrow.com (see
[Let members sell with Buy Now](/pay-directly-from-ad/)).

## How to connect a gateway

1. Open an account with the provider and get your API details from their dashboard.
2. In your admin panel, go to **Add-ons**, open the **Payments** tab and click the provider.
3. Enter the details, tick **Sandbox** if you want to test first, and click **Save**.
4. Some providers need your site's addresses: the page shows them, usually under **Integration URLs**. Copy them
   into the provider's dashboard.
5. Make sure your **Currency** (**Settings › Payments**) is a currency the provider accepts.
{: .steps}

The gateway's button then appears at checkout next to your other payment methods. You can connect several at once;
members choose.

Secret keys and passwords aren't shown again once saved. Leave the field blank to keep the saved one, or tick **Remove
the saved key** and save to delete it.

Several of these providers have changed hands, renamed their products or closed to new merchants since they were
added. Check that the provider still offers the service in your country before you sign up, and always test a payment.
{: .important}

## The gateways

Paymill, Paysbuy, SecurePay and Zenith GlobalPAY have closed, or the connection Yclas uses no longer works.
PagueloFacil isn't offered to new sites either. They are hidden on the Add-ons page, unless your site already had one
set up: then its card stays, so you can still see or clear its settings. For a new site, choose another gateway.
{: .note}

Paystack, M-Pesa, Omise, CCAvenue, eWay, Braintree, CoinGate, Xendit, VNPAY, iyzico, Tap Payments, Paymob, Safepay,
SSLCommerz, Peach Payments, Chapa, CMI and Konnect have their own guides:
[Paystack and M-Pesa](/paystack-mpesa/), [Omise and CCAvenue](/omise-ccavenue/),
[eWay and Braintree](/eway-braintree/), [crypto with CoinGate](/coingate/), [Xendit and VNPAY](/xendit-vnpay/) for Southeast Asia, [iyzico](/iyzico/) for Turkey,
[Tap and Paymob](/tap-paymob/) for the Middle East and Egypt, [Safepay and SSLCommerz](/safepay-sslcommerz/) for
Pakistan and Bangladesh, [Peach Payments and Chapa](/peach-chapa/) for southern and east Africa, and
[CMI and Konnect](/cmi-konnect/) for Morocco and Tunisia.

### 2Checkout

International card payments. Enter your **Merchant code** and **Secret word** from the 2Checkout dashboard. In
2Checkout's site settings, set the return method to a header redirect so members come back to your site after
paying.

### Bitcoin and other cryptocurrencies

To take payments in crypto, connect [CoinGate](/coingate/).

To let sellers show their own Bitcoin address on listings and profiles instead, use the `bitcoinaddress`
[special-purpose field](/special-custom-fields/). To show prices in Bitcoin, choose **Bitcoin** as your
[Price format](/how-to-currency-format/).

### Flutterwave

Many African countries. Members pay on Flutterwave's page by card, bank transfer, USSD or mobile money, in your site's
currency.

1. In your Flutterwave dashboard, go to **Settings › API Keys** and copy the **Secret Key** (v3).
2. In your admin panel, go to **Add-ons**, open the **Payments** tab and click **Flutterwave**.
3. Paste the key in **Secret Key** and click **Save**.
4. Copy the **Webhook URL** shown on the page into Flutterwave, under **Settings › Webhooks**. It confirms payments
   that complete after the member has left, such as bank transfers.
{: .steps}

At checkout, members click **Pay with Flutterwave**. The button appears when your **Currency** is one of these: NGN, GHS,
KES, UGX, TZS, RWF, ZAR, XAF, XOF, ZMW, MWK, EGP, ETB, SLL, MZN, USD, EUR, GBP or CAD.

To test, save your test Secret Key and pay with Flutterwave's test cards. Those payments pay real orders on your site,
so switch to your live key before you tell your members.
{: .warning}

A Flutterwave account has only one webhook URL. If you run more than one site, use a separate account for each.
{: .important}

### Mercado Pago

Popular across Latin America. Enter your **Client ID** and **Client secret** from Mercado Pago's developer panel.

### Mollie

Cards and local European methods such as iDEAL and Bancontact. Enter your **API key** (use the test key to try it
out). Members choose on Mollie's payment page from the methods you have switched on in Mollie.

### PagueloFacil

No longer offered to new sites. Panama. Enter your **CCLW** code and your **Access token**, and copy the **Result URL**
shown on the page into your PagueloFacil settings. Both are needed: without the access token, which Yclas uses to check
each payment, the button doesn't appear.

### PayFast

South Africa. Enter your **Merchant ID** and **Merchant key**, from **Settings** in your PayFast account. Use
**Sandbox** with PayFast's sandbox details to test.

### Payline

Card payments in Europe. Enter your **Merchant ID**, **Access key** and **Contract number**, and copy the
**Result URL** into Payline. **Sandbox** uses Payline's test (homologation) environment.

### Paymill

No longer offered to new sites: Paymill has closed. Card payments in Europe. Enter your **Paymill private key** and
**Paymill public key**.

### Paysbuy

Thailand. Paysbuy closed its payment gateway in 2017, so it isn't offered any more.

### PayTabs

The Middle East and North Africa. Enter your **Merchant email** and the **Secret key** from your PayTabs merchant
dashboard.

### Razorpay

India. Enter your **Key ID** and **Key secret** from the Razorpay dashboard. Razorpay always charges in Indian rupees,
so use it only if your currency is **Indian Rupee**.

### Robokassa

Russia. Enter your **Shop identifier**, **Password 1** and **Password 2**, and copy the **Result URL**,
**Success URL** and **Fail URL** shown on the page into your Robokassa shop settings.

### SecurePay

No longer offered to new sites: the old SecurePay connection doesn't work. Australia. Enter your SecurePay
**Merchant ID** and **Password**.

### Serfinsa

El Salvador. Enter your **Serfinsa token**, and copy the **Result URL** into Serfinsa.

### Zenith GlobalPAY

No longer offered to new sites: GlobalPAY moved to a new system. Nigeria. Enter the **merchantid**, **Web service
username** and **Web service password** Zenith gave you, plus your
**Merchant name** and **Merchant phone**, and copy the **Result URL** into GlobalPAY. Zenith needs the buyer's phone
number: members without one on their profile are asked to add it before they can check out.

## Fraud checks with FraudLabs Pro

FraudLabs Pro, also listed under Payments on the Add-ons page, isn't a gateway: it screens payments for signs of
fraud. See [Other integrations](/other-integrations/).

## Bank transfer, cash and other offline payments

To accept a payment method that isn't listed, such as a bank transfer, use the **Other payment method** setting and
confirm payments by hand. See [Bank transfer and cash](/offline-payments/).

## Related guides

- [Take payments on your marketplace](/setup-payment-gateways/) — the overview.
- [Stripe and Stripe Connect](/stripe/) — card payments in most countries.
- [PayPal](/paypal/) — PayPal and cards.
- [Currency and price format](/how-to-currency-format/) — the currency you charge in.
{: .cards}
