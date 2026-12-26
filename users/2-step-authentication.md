---
title: Two-step login with an authenticator app
nav_title: Two-step login by app
description: Protect your admin account and let members protect theirs with a six-digit code from an authenticator app.
section: users
order: 70
permalink: /2-step-authentication/
keywords: two-step, 2-step, two-factor, 2fa, mfa, authenticator, google authenticator, microsoft authenticator, authy, verification code, qr code, security, totp
updated: 2026-12-26
plans: Available on all plans
---

Two-step login asks for a second proof after the password: a six-digit code from an authenticator app on the
member's phone. The code changes every 30 seconds, so a stolen password alone is no longer enough to get into an
account. We strongly recommend it for every administrator and moderator account.

Any standard authenticator app works, such as Google Authenticator, Microsoft Authenticator, Authy or a password
manager with one-time codes.

Two-step login is optional for each person: members switch it on for their own account. Turning the feature on for
your site only makes the option available.

## Turn the feature on for your site

On new sites it's already on. To check:

1. In the admin panel, go to **Add-ons** and open **Google Authenticator**.
2. Tick **Enable Google Authenticator**.
3. Click **Save**.
{: .steps}

**2 Step Authentication** now appears under everyone's **Edit profile**: as a page of its own in the Nova theme, as a
section of the page in other themes.

## Set it up on an account

Do this for your own administrator account first:

1. Sign in on your site's front end and open **Edit profile** from your account menu.
2. In **2 Step Authentication**, open your authenticator app, add an account and scan the QR code. If you can't scan
   it, type the key shown under the code (Nova and Atlantic Lite) into the app instead.
3. If the key is shown, save it somewhere safe, such as your password manager: with it you can add the account to a
   new phone.
4. Click **Enable**.
5. Type the six-digit code your app shows into **Verification Code** and click **Verify**.
{: .steps}

You'll see "2 Step Authentication Enabled". If the code is refused, check your phone's clock is set automatically and
try the newest code.

Members follow the same steps. You may want to explain them on an FAQ page.

## Signing in with two-step login

1. Enter your email and password as usual.
2. On the **2 Step Authentication** page, open your authenticator app, type the current code for your site and click
   **Verify**.
{: .steps}

The code is asked for again each time you sign in after signing out.

## Turn it off or recover an account

- **On your own account:** open **2 Step Authentication** under **Edit profile**, click **Disable** and type a current
  code from your app. After 5 wrong codes you have to wait 15 minutes.
- **For a member who lost their phone** (administrators only): go to **Users**, edit the member, open **Advanced**, empty the
  **Google Authenticator** field and click **Save**. They can sign in with their password and set up two-step login
  again.

The QR code and the key are only shown while you set two-step login up, never again afterwards. If you didn't save the
key, click **Disable** and set it up again while you still have your old phone.
{: .tip}

When an administrator or moderator switches two-step login on or off for their own account, it's recorded in the
[Audit log](/admin-support-tools/#audit-log).

<div class="warning" markdown="1">
If you're the only administrator and lose your phone, nobody on your site can clear your code for you. Keep the
key safe, or create a second administrator account. As a hosted customer you can also ask
[Yclas support](/use-yclas-support-system/) to help.
</div>

## Switching the feature off for the whole site

Unticking **Enable Google Authenticator** stops asking everyone for codes and hides the section from profiles. Members'
setups are kept: if you switch it on again, members who had it set up are asked for codes again.

## Related guides

- [Two-step login by SMS](/2-step-sms-authentication/) — codes by text message instead of an app.
- [Sign-up and login settings](/registration-and-login/) — login limits and password resets.
- [Roles and permissions](/roles-work-classified-ads-script/) — keep admin access to the people who need it.
{: .cards}
