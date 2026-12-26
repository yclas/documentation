---
title: Manage users
description: Find any member, see what they post, change their details, role or password, and deal with spammers and old accounts.
section: users
order: 10
permalink: /manage-users/
keywords: users, members, accounts, search, edit user, role, status, inactive, ban, spam, delete user, change password, add user, unconfirmed
updated: 2026-12-26
plans: Available on all plans
---

The **Users** page lists everyone who has an account on your marketplace: members who signed up, people who posted a
listing (an account is created for them automatically), and your own team. From here you can look anyone up, change
their details, reset their password, and stop spammers.

Open it from **Users › Users** in the admin panel sidebar.

## The Users page at a glance

At the top, four counters give you a quick health check:

| Counter | What it counts |
| --- | --- |
| **Total users** | Every account, with how many joined in the last 30 days. |
| **Sellers** | Members who have posted at least one listing. |
| **Unconfirmed** | Members who signed up but haven't confirmed their email address yet. |
| **Spam** | Accounts marked as spam, with a link to the **Black list**. |

Below the counters, tabs filter the list by status: **All**, **Waiting for approval**, **Active**, **Unconfirmed**,
**Inactive** and **Spam** (a tab only appears when at least one account has that status).

At the top right are the other user tools:

- **Invite members** — send people a personal sign-up link by email. See [Invite members](/joining-and-approval/#invite-members).
- **Add user** — create an account yourself.
- **More** opens a menu with the rest:
  - **Roles** — what each kind of account may do in the admin panel. See [Roles and permissions](/roles-work-classified-ads-script/).
  - **User fields** — extra profile fields. See [User custom fields](/users-custom-fields/).
  - **Import** and **Export CSV** — see [Import users](/how-to-import-users/) and
    [Export users](/how-to-export-users/). **Export CSV** downloads the members the list is showing (tab, role and
    search).

## Find a member

- Type in **Search name or email…** and press Enter. You can also search by a member's ID number.
- Use **Any role** to show only administrators, moderators, translators or normal users. The number next to each role
  is how many accounts have it.
- Use **Any activity** to show only accounts that have been inactive for a number of months. See
  [Inactive members](/member-safety-privacy/#inactive-members).
- Sort with the menu on the right: **Newest**, **Oldest**, **Last active**, **Name A–Z** or **Most logins**.

Each row shows the member's role, how many listings they have (click the number to see them), when they were last
active, their status and the date they joined. The list shows 50 members per page.

## Edit a member

Click a member's name or **Edit**. The edit page has their account details on the left and shortcuts to their
listings, orders, reviews and [timeline](/member-timeline/) on the right.

1. Change what you need: name, email, description, phone, address, **Status**, **Role** or any
   [user custom field](/users-custom-fields/).
2. Click **Save**.
{: .steps}

The account type list offers **Private seller** and **Business**, or
[your own account types](/account-types/#your-own-account-types) while they're on.

On sites with SMS sign-in, changing a member's phone number means they must confirm it again before signing in with it.

Changing a member's **Role** is recorded in the [Audit log](/admin-support-tools/#audit-log), with the old and new
role.

The form doesn't show the member's wallet balance. To add credit, use **Add money** in the **⋯** menu on their row.

Technical details such as login counts, tokens and payment-account IDs are tucked away under **Advanced**. You rarely
need them; leave them alone unless support asks you to change one.

### What each status means

| Status | What happens |
| --- | --- |
| **Active** | Normal account: can sign in, post and send messages, and has a public profile. |
| **Unconfirmed** | Signed up but hasn't clicked the confirmation link yet (only when [email verification](/registration-and-login/#confirm-email-addresses) is on). Can't sign in until confirmed. |
| **Inactive** | Can't sign in (the login form says the email or password is wrong). Their public profile is hidden. |
| **Spam** | Is signed out straight away and can't use the account. Their messages are hidden from the people they wrote to. With the [Black list](/activate-blacklist-works/) on, their email address also can't post or send messages. |
| **Waiting for approval** | Signed up while [member approval](/joining-and-approval/) is on, and can't sign in until you click **Approve**. |

Changing a member's status doesn't change their listings. To hide a deactivated member's listings too, open
**Listings** from the row's menu and deactivate or delete them there.
{: .note}

A member stuck on **Unconfirmed** who never got the confirmation email can be let in by setting their **Status** to
**Active** and clicking **Save**.
{: .tip}

## Change a member's password

Administrators can set a new password for any member, which is the quickest fix when someone is locked out.

1. Open the member (or choose **Change password** from the **⋯** menu on their row).
2. In the **Change password** box, type the new password in **New password** and **Repeat password**.
3. Click **Save**.
{: .steps}

The member gets an email saying their password was changed. It doesn't contain the password, so tell them what it is
yourself and ask them to change it to one of their own from their profile.

The new password also lifts any login block from too many wrong passwords, and the devices that remembered the member
have to sign in again.

## Other actions in the ⋯ menu

| Action | What it does |
| --- | --- |
| **Listings** | Opens All listings filtered to this member. |
| **Orders** | Opens Orders filtered to this member. |
| **Timeline** | Everything about this member in date order, with your notes and tags. Administrators only; see [Member timeline](/member-timeline/). |
| **Add money** | Adds credit to the member's balance. Only shown to administrators, when the [eWallet](/ewallet/) is on. |
| **Change password** | Goes to the password box described above. Administrators only. |
| **Log in as this user** | Signs you in as this member, to see what they see. Administrators only; see [Support tools](/admin-support-tools/#log-in-as-a-member). |
| **Mark as spam** | Sets the account to **Spam**. You'll be asked to confirm. |
| **Delete** | Deletes the account for good. You'll be asked to confirm. |

**Mark as spam** and **Delete** aren't offered on your own account, and administrators, moderators and translators
can't be marked as spam.

## Mark a member as spam

Marking a member as spam is the right tool for someone who posts junk: it's reversible and, with the
[Black list](/activate-blacklist-works/) on, it stops them coming back with the same email address. The
messages they already sent are hidden from other members.

You can mark an account as spam from the Users page, or by marking one of their listings as spam in
[All listings](/how-to-manage-advertisements/), which marks the poster too. Their existing listings stay as they
are, so remove or mark those as well.

To undo it, set the member's **Status** back to **Active**, or remove them from the Black list.

## Delete a member

Deleting is permanent and removes much more than the account:

- all their listings, with their photos and reviews,
- their profile pictures, favourites, reviews, orders, forum posts and newsletter subscription.

<div class="warning" markdown="1">
Deleted accounts and everything above can't be recovered. If you only want someone gone from your site, set their
**Status** to **Inactive** or mark them as spam instead: you can change your mind later and their order history is kept.
</div>

Each deletion is recorded in the [Audit log](/admin-support-tools/#audit-log), with who deleted the account.

## Add a member yourself

1. Click **Add user**.
2. Fill in at least **Name**, **Email** and **Password**, and pick a **Role** and **Status** (new accounts are
   **Active** if you leave the status empty).
3. Click **Save**.
{: .steps}

No welcome email is sent when you create an account this way, so let the person know their password yourself. To
add many people at once, use [Import users](/how-to-import-users/).

To see the site as one member sees it, use **Log in as this user** in the **⋯** menu. See
[Support tools for administrators](/admin-support-tools/#log-in-as-a-member).
{: .tip}

## Related guides

- [Roles and permissions](/roles-work-classified-ads-script/) — give your team access to parts of the admin panel.
- [Sign-up and login settings](/registration-and-login/) — who can register, email confirmation and login limits.
- [Fight spam](/how-to-avoid-spam-in-my-site/) — every anti-spam tool in one place.
- [Member profiles](/member-profiles/) — what visitors see on a member's public page.
- [Admin support tools](/admin-support-tools/) — log in as a member to see what they see, and the audit log.
{: .cards}
