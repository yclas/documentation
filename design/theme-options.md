---
title: Theme options
description: Set your theme's colours, layout, home page texts, banners and listing pages without writing any code, or the few layout choices a new site has.
section: design
order: 20
permalink: /theme-options/
redirect_from:
  - /configuration-of-premium-themes/
  - /set-infinite-ads/
keywords: theme options, appearance, settings appearance, no design link, colour, color, accent, layout, sidebar, breadcrumb, infinite scroll, hero, headline, how it works, font, social links, nova, marketplace, mercury, premium theme, managed in ai studio
updated: 2026-12-26
plans: Available on all plans
---

**Theme options** is where you set how your theme looks: your logo, an accent colour, what the home page says, where the
sidebar goes and how listing pages behave. Which options you have depends on when your site was created.

## Where to find them

| Your sidebar | Where to go |
| --- | --- |
| There is no **Design** link (new sites) | Colours, fonts, logo, header, footer and home page are in [AI Studio](/ai-page-builder/). A few layout choices are in **Settings › Appearance**: see [New sites](#new-sites-settings--appearance). |
| There is a **Classic design** group (older sites on the Nova theme) | **Classic design › Theme options**, or design the site in [AI Studio](/ai-page-builder/) |
| There is a **Design** group (other themes) | **Design › Theme options** |

## New sites: Settings › Appearance

On a new site your design lives in AI Studio, so **Settings › Appearance** only has what the Studio doesn't cover.
Change what you need and click **Save changes**.

| Setting | What it does |
| --- | --- |
| **Show breadcrumbs** | The path at the top of pages, such as *Home › Cars*. |
| **Hide header and footer** | Hides them on listing pages, member profiles and the guest checkout page. |
| **Header banner** and **Footer banner** | HTML shown on every page, such as an ad code. See [Banners and ad slots](/how-to-add-banner/). |
| **Banner between listings** | HTML shown once on each page of listings, at a random place between them. |
| **Right-to-left layout** | For Arabic, Hebrew, Persian and other right-to-left languages. See [Right-to-left languages](/activate-right-left/). |
| **Default profile photo** | Shown for members who have no photo of their own. |

Looking for your logo, site icon or social links? In AI Studio, open **Site**. Colours and fonts are under **Style**.
{: .tip}

The rest of this guide is for older sites.

## Change your theme options

1. In the admin panel, go to **Classic design › Theme options** or **Design › Theme options**.
2. Pick a group in the list on the left, such as **Home page** or **Color**.
3. Change the options you want. A bar appears at the bottom: *Unsaved changes*.
4. Click **Save changes**. You see *Theme configuration updated*.
5. Open your site in another tab and reload it to check the result.
{: .steps}

{% include figure.html src="panel/theme-options.webp" alt="Theme options in the admin panel, with the Layout group open" %}

Images (logo, favicon, hero picture…) are uploaded straight from this page. To take one away, click **Remove**
under its preview. See [Logo and favicon](/add-logo-classifieds-website/) for sizes and formats. Options are saved per
theme, so switching themes and back again keeps them.

**Discard** on the bottom bar throws away what you changed since the last save.
{: .tip}

### Options managed by AI Studio

If you've published a design with [AI Studio](/ai-page-builder/), it takes over the Nova options it controls. For
example, once its home page has a hero section, the hero image and texts come from the design. Those options show
*Managed in AI Studio: change it there, or publishing the design again replaces it.* The other options here keep
working as usual.

## Nova options

### Layout

| Setting | What it does |
| --- | --- |
| **Show breadcrumbs** | Shows the "Home › Category › …" trail at the top of pages. |
| **Sidebar position** | **Left side** (default), **Right side** or **None**, on category and search pages. The sidebar holds your [sidebar widgets](/overview-of-widgets/), or Nova's filters. |
| **Hide listing counts** | **Yes** hides the number of listings next to each category. |
| **Hide header and footer** | **Yes** turns listing pages, member profiles and the guest checkout page into clean landing pages without your header, menu and footer. Useful when sellers share their listing or profile link as a "shop" page. |
| **Categories in the top bar** | How many main categories the bar under the header shows (6 by default). The bar shows on every page except the home page. Enter **0** to hide it. |

### General

| Setting | What it does |
| --- | --- |
| **Logo** | Shown at the top left of every page, up to 40 px high. Without one, Nova shows the brand icon and your site name. |
| **Brand icon** | The small icon before your site name when there is no logo. Enter a Font Awesome 5 solid icon, such as `fas fa-car`. |
| **Favicon** | The small icon in the browser tab. |
| **Home screen icon** | The icon used when someone adds your site to a phone's home screen. |
| **Sharing image** | The default picture for links to your site shared on social media and in chat apps. |
| **Default profile photo** | The picture shown for members who haven't uploaded their own. |
| **Header banner** and **Footer banner** | HTML shown on every page, near the top or at the bottom. See [Banners and ad slots](/how-to-add-banner/). |
| **Right-to-left layout** | For Arabic, Hebrew, Persian and other right-to-left languages. See [Right-to-left languages](/activate-right-left/). |
| **Nova font** | **Yes** (default) uses Plus Jakarta Sans, the font included with Nova. **No** uses each visitor's system font. |
| **Facebook page**, **X (Twitter) profile**, **Instagram profile**, **YouTube channel**, **TikTok profile**, **LinkedIn page** | Full addresses of your social profiles. Each one you fill in adds an icon to the footer. |

### Home page

| Setting | What it does |
| --- | --- |
| **Listings per home page row** | How many listing cards each home page row shows (8 by default). |
| **Home page HTML** | HTML shown on the home page only, just under the search area. Good for an announcement or a banner. |
| **Category tiles** | Shows your main categories as tiles, with their [icons](/how-to-add-icons-to-categories/). |
| **Hero image** | A photo behind the big search area at the top of the home page (1920 × 640 px recommended). Without one, Nova uses a plain background. |
| **Home page headline** | The big title above the search. Leave it empty to show *Find it nearby. Sell it this weekend.* |
| **Home page subtitle** | The line under the title. Leave it empty to show *Buy and sell with people near you. Free to list, simple to use.* |
| **How it works band** and **How it works title** | A band explaining three steps for sellers and three for buyers, and its title. |
| **Seller step 1–3** and **Buyer step 1–3**, title and text | Your own text for each of the six steps. Leave a field empty to keep the built-in text. |
| **Just listed row** | Adds a row of the newest listings when your main row shows featured, popular or random listings. |
| **Popular locations** | A section with your busiest locations, once at least two have listings. |

Which listings fill the main home page row is not a theme option: it is **Home page listings** in
**Listings › Listing settings**. See [Your home page](/customise-home-page/).

Leave the home page texts empty if your site is [multilingual](/how-to-activate-multilingual-mode/). Empty fields
show Nova's built-in texts, which are translated into each visitor's language. Text you type here appears as
typed, in every language.
{: .important}

### Listing pages

| Setting | What it does |
| --- | --- |
| **Infinite scroll** | **Yes** loads more listings automatically as visitors scroll down category and search pages, instead of showing page numbers. |
| **Banner between listings** | HTML placed at a random spot among the listings on category and search pages. |
| **Sidebar filters** | Nova's own filters (keyword, category, location, price and your searchable [custom fields](/how-to-create-custom-fields/)) in the sidebar of category pages, when the sidebar has no widgets. |

If you add any widget to the **Sidebar** area, it replaces Nova's filters on category pages. The search results
page always keeps the filters (above your widgets) unless one of your widgets is a **Search** widget.
{: .note}

### Color

| Setting | What it does |
| --- | --- |
| **Accent color** | Your brand colour, used for buttons, links and highlights across the site. Leave it empty for Nova's green. |
| **Accent hover color** | The colour when the mouse is over a button. Leave it empty and Nova darkens your accent colour for you. |

Buttons have white text, so pick an accent colour that is dark enough for white text to stay readable. Type a
hex code such as `#2B59F0`, or click the field to use the colour picker.
{: .tip}

## Marketplace options

**Marketplace** (formerly Mercury) has most of Nova's options, plus a few of its own:

| Setting | What it does |
| --- | --- |
| **Listings on the home page** | How many listings the home page shows (21 by default). |
| **Category page slider** | A slider above category pages: **None**, **Default**, **Featured** or **Featured Random**. |
| **Main color** and **Hover color** | The colour of links and buttons, and the colour under the mouse pointer. |
| **Sign-up banner image** | The picture behind the sign-up banner at the bottom of the home page. |
| **First banner tab** | Whether the banner at the top of the home page opens on **Buy** or **Sell**. |
| **Buy headline** and **Sell headline** | The title on each of the two tabs. |

Marketplace does not have Nova's just listed row, popular locations, font choice or sidebar filters.

## Options in the older themes

The other themes each have their own list, but most share these:

| Setting | What it does |
| --- | --- |
| **Color scheme** | Picks one of the theme's built-in colour schemes. |
| **Browser bar color** | The colour of the browser's address bar on some phones. |
| **Fixed top bar** | Keeps the top bar visible while visitors scroll. |
| **Default view** | Whether category pages open as a list or a grid. |
| **Font** | The font used for text. |
| **Category page slider** and **Listings on the home page** | The slider on category pages, and how many listings the home page shows. |
| **Hide page links in footer** | Removes the links to your pages from the footer. |
| **Infinite scroll**, **Show breadcrumbs**, banners, logo and favicon | As in Nova. |

If you can't find an option for what you want to change, [custom CSS](/how-to-use-custom-css/) can usually do it.

## Related guides

- [AI Studio](/ai-page-builder/) — design your pages by describing them.
- [Choose and change your theme](/how-to-change-theme/) — preview and switch themes on an older site.
- [Your home page](/customise-home-page/) — the start page and which listings it shows.
- [Logo and favicon](/add-logo-classifieds-website/) — image sizes and formats.
- [Banners and ad slots](/how-to-add-banner/) — what to put in the banner fields.
{: .cards}
