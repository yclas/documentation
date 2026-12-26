---
title: Coupons
description: Create discount codes for featured listings, pay to post, plans and other extras, one by one or in bulk, share them with a link, and import or export them.
section: payments
order: 100
permalink: /how-to-use-coupon-system/
keywords: coupon, coupons, discount, discount code, promo code, voucher, percentage, fixed amount, free, promotion, import coupons, export coupons, bulk coupons, bulk create, generate coupons, single-use codes, unique codes, delete coupon, delete coupons, delete all coupons, bulk delete, remove coupons, checkout, seller coupons, coupon on sales, referral coupon
updated: 2026-12-26
---

Coupons are discount codes members type at checkout, such as `SUMMER20` for 20% off. Use them to win back sellers,
reward your best members, run a launch offer or give partners a free featured listing.

Coupons work on what members pay **you** for: featured listings, bring to top, boosts, pay to post, membership plans and
other extras. They don't apply to [eWallet](/ewallet/) top-ups, or to items sellers sell with
[Buy Now](/pay-directly-from-ad/).

With a [shopping cart](/shopping-cart/), sellers can also make coupons for their own items, and you can offer codes paid from your
commission, which buyers enter when they pay for their cart. See
[Coupons on sales](/coupons-on-sales/).

Coupons aren't the same as [deals](/listing-deals/): a deal is an offer a seller shows on their listing and honours
themselves, in their shop or with their own checkout. Coupons take money off a payment made on your site.
{: .note}

With [referrals](/referrals/) on, the reward coupons members earn appear in your coupon list too, with codes starting
`REF`.

## Create a coupon

1. Go to **Settings › Coupons** and click **New coupon**.
2. Fill in the form (see the table below).
3. Click **Create coupon**.
{: .steps}

| Field | What it does |
| --- | --- |
| **Coupon code** | What members type at checkout, for example `WELCOME10`. Each code must be unique and can't be changed later. |
| **Applies to** | **Any product**, or one product only, such as *Post in paid category*, *Bring to top*, *Featured listing*, *Boost*, or one of your [membership plans](/membership-plans/). Don't choose *Add money*: no discount is given on eWallet top-ups. *Buy product* is listed while [coupons on sales](/coupons-on-sales/) are on. |
| **Discount** | Choose **%** for a percentage off, or your currency for a fixed amount off, and enter the value. A 100% discount makes the purchase free. |
| **Valid until** | The last day of the coupon. It works until the end of that day. |
| **Uses left** | How many times the coupon can still be used in total, across all members. Each paid order uses one. |

A coupon needs a discount: a percentage up to 100, or a fixed amount. Without one, it isn't saved.
{: .note}

The coupon list shows each coupon's discount, product, uses left and end date, with a status: **Active**,
**Expired**, **Used up** or **Inactive**.

## Edit or pause a coupon

Click a coupon's code to edit it. You can change everything except the code. The coupon keeps its product, even one
that isn't in the **Applies to** list, such as a seller's coupon. Switch off **Active** to pause a coupon: inactive
coupons are refused at checkout. Click **Save changes**.

To give a coupon more uses, raise **Uses left**.

## Delete coupons

1. Click the coupon's code to open it.
2. Under **Delete coupon**, click **Delete coupon** and confirm.
{: .steps}

Coupons are deleted one at a time; there's no button to delete them all at once. You rarely need to: a coupon that
has expired, is used up or is switched off is refused at checkout, so old coupons do no harm. To stop a large batch,
for example codes from a finished campaign, let them run out on their **Valid until** date.

## How members use a coupon

Members have three ways to apply a code:

- **At checkout.** The checkout page shows a coupon box whenever you have at least one active coupon. The member
  types the code and clicks **Add**.
- **With a link.** Add `?coupon=CODE` to any link to your site, for example
  `https://your-site.com/?coupon=WELCOME10`. The coupon is remembered for that visitor and applied at their next
  checkout. Ideal for newsletters and social posts.
- **From a widget.** Add the **Coupon** [widget](/overview-of-widgets/) in **Design › Widgets** so members can enter a
  code from any page.

A coupon that doesn't exist, has expired or has no uses left is refused with *Coupon not valid, expired or already
used.*

The discount is taken off before [VAT](/eu-vat/) is added. If the discount brings the price to zero, the member
clicks **Click to proceed** instead of paying.

## Create many coupons at once

To make a batch of unique, single-use codes, for example 200 codes for a printed flyer:

1. Go to **Settings › Coupons** and click **Bulk create**.
2. Enter the **Number of coupons**, up to 500 at a time.
3. Choose what they apply to, the discount and the **Valid until** date. All the coupons share these.
4. Click **Create coupons**.
{: .steps}

Each coupon gets a random code and can be used once. Use **Export CSV** to download the codes.

## Import and export coupons

Use import when a partner gives you a list of codes, or when each coupon needs its own discount or date.

1. Click **Download example** on the Coupons page to get the sample file.
2. Prepare a CSV file with this header row and one coupon per line:
   `name,id_product,discount_amount,discount_percentage,number_coupons,valid_date,status`
3. In **Import coupons**, choose the file and click **Upload**.
{: .steps}

| Column | What to enter |
| --- | --- |
| `name` | The code. |
| `id_product` | Empty for any product, or a product number: `1` pay to post, `2` bring to top, `3` featured. Membership plans use their own plan number (100 or above). |
| `discount_amount` / `discount_percentage` | Fill in one of the two. Coupons with neither are skipped. |
| `number_coupons` | Uses. |
| `valid_date` | Last day as `YYYY-MM-DD`. |
| `status` | `1` active, `0` inactive. |

Files can be up to 1 MB and 10,000 coupons. **Export CSV** downloads all your coupons in a spreadsheet file.

## Related guides

- [Featured listings and bring to top](/how-to-create-featured-plan/) — the most common thing to discount.
- [Membership plans](/membership-plans/) — coupons work for plans too.
- [Orders and transactions](/how-to-manage-orders/) — orders show which coupon was used.
- [Unpaid checkout reminders](/make-money/#unpaid-checkout-reminders) — add a coupon to the reminder emails.
- [Coupons on sales](/coupons-on-sales/) — sellers' coupons and yours, in the shopping cart.
- [Referrals](/referrals/) — reward members who invite friends with a coupon.
{: .cards}
