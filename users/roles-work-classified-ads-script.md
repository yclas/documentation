---
title: Roles and permissions
description: Let moderators, translators and other helpers into the parts of the admin panel they need, and nothing more.
section: users
order: 20
permalink: /roles-work-classified-ads-script/
keywords: roles, permissions, admin, administrator, moderator, translator, staff, team, access, privileges, delegate
updated: 2026-12-26
---

Every account on your marketplace has a role. The role decides which parts of the admin panel that person can open.
Roles let you hand work to other people, such as approving listings or translating the site, without giving them
the keys to your payments, settings and members.

## The four built-in roles

| Role | Who it's for | What it can do |
| --- | --- | --- |
| **user** | Every member who signs up | Their own account only: profile, listings, messages, favourites, orders and wallet. No admin panel. |
| **translator** | Someone who translates your site | Everything a user can do, plus **Settings › Languages**. |
| **moderator** | Someone who looks after listings and content | Everything a user can do, plus **All listings**, **Categories**, **Locations**, **Moderation**, **Reports**, **Blog** and **Settings › Languages**. |
| **admin** | You and anyone you fully trust | Everything. |

New members always get the **user** role. Only an administrator can change it.

Listings that administrators and moderators post themselves go live straight away: they skip moderation, email
confirmation and any posting fee.

Moderators and translators can see the admin panel sidebar, but a link outside their permissions tells them
they don't have access. Members with the **user** role who open the admin panel are sent to their own account pages.
{: .note}

## Give someone a role

1. Go to **Users** and find the person (they need an account first; ask them to sign up or click **Add user**).
2. Click **Edit**.
3. Choose the new **Role** and click **Save**.
{: .steps}

The new permissions apply the next time the person signs in. If they're already signed in, ask them to sign out and
back in.

<div class="warning" markdown="1">
Be careful when you edit your own account. If you change your own role away from **admin** and you're the only
administrator, you lose access to the admin panel. See [Locked out of the admin panel](/accidentally-changed-admin-privilege-can-fix/)
if that happens.
</div>

## Create a custom role

When none of the built-in roles fits, for example a "support" person who may only see orders, create your own.

1. Go to **Users**, open the **More** menu and click **Roles**.
2. Click **New**, enter a **Name** and a **Description**, and click **Save**.
3. In the list of roles, click **Edit** next to your new role.
4. Tick what this role may open (see below) and click **Save changes**.
5. Give the role to the right people as described above.
{: .steps}

You can also change what the **user**, **translator** and **moderator** roles may do in the same way. The **admin**
role can't be changed: it always has full access.

### How the permission list works

The page shows one box per section of the admin panel, such as **Listings**, **Categories**, **Users**, **Orders** or
**Blog**. Each box has:

- **Everything in this section**, which grants the whole section;
- one tick per action, such as **View**, **Create**, **Edit** or **Delete**, for finer control: for example only
  **View** to look but not change anything.

In most cases tick **Everything in this section**. Hover over a name to see its internal name.

The **Settings**, **Integrations** and **Add-ons** boxes also have **Pages in this section**: open it to grant single
pages, such as **Listing settings** or **Black list**.

Keep the member's own account pages ticked on every role: **Profile**, **My listings** and **Messages**.

A few boxes, such as **Users**, **Roles**, **Access**, **Settings** and **Integrations**, say *Admin-level right*:
whoever has them can change your whole site or other people's access. Give them only to people you trust fully.
{: .warning}

Custom roles can't be deleted once created. If you no longer need one, move its members to another role and untick
all its permissions except the member account pages.
{: .note}

## When your team edits a listing

Where an administrator or moderator clicks **Edit** decides which form they get:

- **on your site** (a listing page, a card or a profile), the site's own edit form opens, and saving takes them back to
  the page they came from;
- **in the admin panel** (**All listings** or **Moderation**), the panel's editor opens, and saving takes them back to
  that list with its filters.

## Good practice

- Give each helper their own account. Never share your administrator login.
- Start with the smallest set of permissions and add more when they need it.
- Have at least two administrator accounts (for example yours and a second address you control), so one mistake
  can't lock you out.
- Moderators can't be marked as spam or caught by the [Black list](/activate-blacklist-works/), so check who you promote.

## Related guides

- [Manage users](/manage-users/) — find, edit and change the status of accounts.
- [Moderation](/how-ads-moderation-works/) — the work moderators usually do.
- [Language and translations](/how-to-change-language/) — the page translators use.
- [Locked out of the admin panel](/accidentally-changed-admin-privilege-can-fix/) — what to do if you lose admin access.
{: .cards}
