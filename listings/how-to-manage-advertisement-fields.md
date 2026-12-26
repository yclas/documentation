---
title: Listing page and form fields
description: "Choose which built-in fields sellers fill in, and what visitors see on a listing page: contact form, views, sharing, QR code, report button and more."
section: listings
order: 50
permalink: /how-to-manage-advertisement-fields/
redirect_from:
  - /how-to-configure-advertisement-display-option/
keywords: fields, form fields, posting form, remove field, hide field, delete field, remove a field from the form, description, price, location, phone, address, website, upload file, file attachments, number of images, photos per listing, contact form, login to contact, login to view, price on contact form, price offers, price drop emails, count visits, views, sharing, share buttons, report, qr code, free tag
updated: 2026-12-26
plans: Available on all plans
---

Every listing has a title and a category. Everything else on the posting form is up to you: a car
marketplace needs a price and a location, a jobs board probably doesn't need photos, and a community swap site may
not want phone numbers at all. The same settings page controls what visitors see on each listing.

Both sections are on **Listings › Listing settings**:

1. In the admin panel, go to **Listings › Listing settings**.
2. Use the section menu to jump to **Form fields** or **Listing details**.
3. Switch fields on or off and click **Save changes** in the bar at the bottom.
{: .steps}

{% include figure.html src="panel/listing-settings.webp" alt="The Listing settings page in the admin panel, with the Listing pages group open" %}

## Form fields

*Title and category are always on. Choose the other fields on the post-a-listing form.*

| Setting | What it does |
| --- | --- |
| **Description** | The listing's main text. When it is on, sellers must fill it in. |
| **Price** | A price field. Listings are shown in the currency and format you set in [Currency and price format](/how-to-currency-format/). |
| **Location** | Lets sellers pick one of your [locations](/how-to-add-locations/). Turn it off if your marketplace serves one town only. |
| **Phone** | A phone number, with a country selector (its starting country is **Country** in **Settings › General**). |
| **Address** | A street address. With [maps](/how-to-configure-Google-Map-Settings/) set up, sellers can place a pin and the listing gets a map. |
| **Website** | A link to the seller's website. |
| **File attachments** | Lets buyers attach a file when they contact the seller through the contact form. Hidden while the Messaging add-on is on, because messages don't take attachments. |
| **Photos per listing** | The most photos per listing. Set 0 to remove photos from the form. You can't go above your plan's limit, which the field shows (30 on the All-in plan). |

Need more than this, like mileage, number of rooms or a salary? Click **Add custom fields** under the list, or see
[Custom fields](/how-to-create-custom-fields/).
{: .tip}

Switching a field off hides it on the form for new listings. Existing listings keep what sellers already entered.
{: .note}

Want different words on the form, such as **Name** instead of **Title** on a dating or matrimony site? The built-in
labels are part of your site's wording: change them in **Settings › Languages**. See
[Language and translations](/how-to-change-language/).
{: .tip}

## Remove a field from the posting form

| Field | How to remove it |
| --- | --- |
| Description, price, location, phone, address, website | Switch it off under **Form fields** (above) and click **Save changes**. |
| Photos | Set **Photos per listing** to 0. |
| A [custom field](/how-to-create-custom-fields/) | To keep it for some categories only, limit it to those categories. To remove it everywhere, open it in **Listings › Custom fields** and click **Delete field** (this also deletes what sellers entered in it). |
| Title and category | Can't be removed: every listing needs them. |
| Captcha or the terms box | **Captcha** and **Terms of service** under **Posting** on the same page. See [Publishing options](/how-to-configure-publish-options/). |

## Listing details

*What visitors see and can do on a listing page.*

| Setting | What it does |
| --- | --- |
| **Contact form** | Shows a form on each listing so buyers can write to the seller. The message goes to the seller by email, or into their inbox when the [Messaging add-on](/how-to-use-messaging-system/) is on. |
| **Require login to contact** | Only signed-in members can contact sellers. With Messaging on, contacting always needs an account. |
| **Price offers** | Lets buyers suggest a price when they message a seller. Only works when **Price** and the Messaging add-on are both on. |
| **Require login to view listings** | Visitors can browse lists of listings, but must sign in to open a listing. For a whole members-only site, use [Private site](/private-site/) instead. |
| **Count listing views** | Counts views of each listing and shows the number on the listing page, in **All listings** and in the sellers' **Stats**. It also enables *Most viewed last month* on the home page. |
| **Sharing buttons** | A **Share** button so visitors can pass the listing on. |
| **Report button** | A **Report** button. See [Reported listings](/flag-ad-inappropriate/). |
| **QR code** | A QR code of the listing's address, handy for printed flyers. |
| **Free tag** | Shows *Free* instead of a price when the price is 0. |
| **Price drop emails** | When a seller lowers a price, members who saved the listing get an email. See [Price drop emails](/add-chosen-ads-favourites/#price-drop-emails). |

### Contact settings that work together

- A buyer can only contact a seller about a **published** listing.
- If you turn **Contact form** off, buyers need another way to reach sellers, such as the **Phone** field or a
  WhatsApp number in [user custom fields](/users-custom-fields/).
- Messages from the contact form go through your [email settings](/general-email-configuration/); if sellers say
  they never get them, see [Emails aren't arriving](/troubleshooting-email-errors/).

## Settings that live elsewhere

Some things you see on a listing page are switched on in other places:

| Feature | Where |
| --- | --- |
| Map on the listing and on the posting form | [Maps](/how-to-configure-Google-Map-Settings/) |
| Comments (Disqus, Facebook) | [Comments on listings and posts](/how-to-activate-comments-with-disqus/) |
| Reviews and star ratings | [Reviews and ratings](/review-system-works/) |
| Buy Now button | [Let members sell with Buy Now](/pay-directly-from-ad/) |
| Favourites (the heart) | Always on for signed-in members. See [Favourites](/add-chosen-ads-favourites/) |
| Price and photo in search engine results | [SEO for your marketplace](/seo-classifieds-website/) |
| The look of the page | Your [theme](/how-to-change-theme/) and its [theme options](/theme-options/) |

## Related guides

- [Publishing options](/how-to-configure-publish-options/) — the rest of the Listing settings page.
- [Custom fields](/how-to-create-custom-fields/) — add your own fields.
- [Photos](/how-to-configure-image-settings/) — photo sizes and quality.
- [How members post a listing](/how-members-post-listings/) — the form your sellers see.
{: .cards}
