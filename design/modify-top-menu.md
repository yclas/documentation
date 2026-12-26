---
title: Menu and footer links
description: Put your own links in the top bar of your site, and see where the links in the header and footer come from.
section: design
order: 50
permalink: /modify-top-menu/
keywords: menu, ai studio menu, top menu, navigation, nav bar, header links, footer links, link, icon, reorder, external link, submenu, dropdown, menu per language, menu language, multilingual menu, menu links not working
updated: 2026-12-26
plans: Available on all plans
---

The top bar of your site is how visitors find their way around. Out of the box your theme shows sensible links,
such as **Browse**, **Blog** and **FAQ**. You can replace them with your own: a link to your
"How to sell" page, your best category, your shop on another site, anything with an address.

There are two places to do it, and your site uses one of them:

| Where | When to use it |
| --- | --- |
| **AI Studio › Site › Header** and **Footer** | You design your site in [AI Studio](/ai-page-builder/), as every new site does. |
| The **Menu** page | You haven't published a header menu in the Studio. |

If your Studio design has its own menu, the **Menu** page says so (*Your Studio design has its own menu, so these links
don't show on your site*) and links to the right place.

## Change the menu in AI Studio

1. Click **AI Studio** in the sidebar and open **Site › Header**.
2. Add, rename, reorder or remove links: up to 8, and a link can open a drop-down with more links.
3. For the bottom of the page, open **Site › Footer** and change its links, text and social icons.
4. Check the preview and click **Publish**.
{: .steps}

When you add a page in the Studio, **Show in the menu** puts it in the header for you.
{: .tip}

## The Menu page

On a new site it's **Settings › Menu**. On an older site it's **Classic design › Menu** or **Design › Menu**.

### How the menu works

- **No links on the Menu page:** your theme shows its default links. In Nova that is **Browse**, plus **Blog**,
  **FAQ** and **Forums** when those features are switched on.
- **One or more links:** your links replace the default ones. Add every link you want visitors to see, including
  the defaults you want to keep.

In Nova, the **Post an ad** button, the sign-in and account menu and the category bar under the header always
stay; they are not part of the menu.
{: .note}

### Add a link

1. In the admin panel, open the **Menu** page.
2. Click **+ Add link**.
3. Fill in the form (see the table below).
4. Click **Add link**.
{: .steps}

| Field | What to enter |
| --- | --- |
| **Title** | The text visitors see, for example *How it works*. Keep it short so the bar fits on smaller screens. |
| **URL** | The full address the link opens, for example `https://www.example.com/how-it-works.html`. |
| **Opens in** | **Same tab** for pages on your site, **New tab** for other websites. **Parent frame** and **Whole window** are only for sites shown inside another page. |
| **Icon** | Optional. Click the field and pick an icon to show before the title, or type its name (for example `fa fa-home`). |
| **Language** | Only on [multilingual sites](/how-to-activate-multilingual-mode/). See the note below. |

Links that start with `javascript:`, `data:` or `vbscript:` are refused, so a menu link can never run a script on
your visitors' browsers.

### Addresses on your own site

The easiest way to get the right address is to open the page on your site and copy it from your browser's address
bar. On an English site the main pages are:

| Page | Address after your domain |
| --- | --- |
| All listings | `/all` |
| A category | `/` followed by the category's SEO name, for example `/cars` |
| Post a listing | `/publish-new.html` |
| Search | `/search.html` |
| Contact | `/contact.html` |
| One of your [pages](/how_to_add_pages/) | `/` followed by its SEO title and `.html`, for example `/about-us.html` |
| Blog, FAQ, Forum | `/blog`, `/faq`, `/forum` |
| Member directory | `/user` |
| Stores directory, with [seller storefronts](/storefronts/) on, so buyers can find the stores | `/stores` |

On a site in another language some addresses are translated, which is why copying them from the browser is safest.
{: .tip}

### Reorder, edit or delete links

- **Reorder:** drag a link by its handle (the dots on the left) to a new position. The order is saved straight away.
- **Edit:** click **Edit** next to the link, change it and click **Save**.
- **Delete:** click **Edit**, then **Delete** and confirm. Delete every link to bring back the theme's default links.

## Where the footer links come from

In AI Studio you choose the footer's links yourself. Without a Studio design, Nova builds the footer for you:

| Footer column | What it lists | How to change it |
| --- | --- | --- |
| Your site name | Your **Site description**, and icons for your social profiles. | Description in **Settings › General**; social links in **Theme options › General** (**Facebook page**, **X (Twitter) profile**, **Instagram profile** and others). |
| **Marketplace** | Browse Listings, Post an ad, Pricing (when membership plans are on) and Map (when the map is on). | Follows your settings. |
| **Information** | Every published [page](/how_to_add_pages/), in page order, plus Blog, FAQ and Contact. | Publish, unpublish or reorder [pages](/how_to_add_pages/). |
| **Account** | Log in and Sign up, or My Listings, My Favorites and Edit profile for signed-in members. | Automatic. |

Need more in the footer? Add [footer widgets](/overview-of-widgets/), such as **Links** or **Follow**, or a
**Footer banner** in [Theme options](/theme-options/).

## Things to know

- **Links per language:** on the Menu page of [multilingual sites](/how-to-activate-multilingual-mode/), the form
  lets you give each link a language, but the themes show every link in every language. You can't have a separate
  menu per language today. What works: use short titles that make sense in all your languages (or an icon), and
  link to your own [pages](/how_to_add_pages/) with an address that is the same in every language, such as
  `/about-us.html`. If each language has its own version of the page under that address, visitors get the one in
  their language.
- **Drop-downs:** links on the Menu page are single items. For drop-downs, make your menu in AI Studio.
- **Space:** on phones the top bar folds into a menu button, but on a laptop too many links push each other onto
  two lines. Five or six short links is a good maximum.
- **Changes don't show?** See [My changes don't show up](/changes-not-showing/).

## Related guides

- [Pages](/how_to_add_pages/) — create the pages your menu and footer link to.
- [Widgets](/overview-of-widgets/) — add blocks of links to the sidebar or footer.
- [AI Studio](/ai-page-builder/) — design your header and footer.
- [Theme options](/theme-options/) — social links and the category bar under the header.
{: .cards}
