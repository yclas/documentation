---
title: REST API
description: Read and write your marketplace's listings, categories, users, messages, orders and payments from your own app, website or script.
section: developers
order: 10
permalink: /api-documentation/
keywords: api, rest, json, mobile app, ios, android, integration, api key, scoped key, permissions, bearer, user token, endpoint, developer, api docs, rest hooks, zapier, openapi, swagger, postman, openapi.json, rate limit, 429, oauth, sign in with yclas, access token, refresh token, session, checkout api, sales api, mark as shipped, statistics api, moderation api, auction api, json schema, cors, llms.txt
updated: 2026-12-26
plans: Available on all plans
---

Every Yclas marketplace comes with a REST API. Developers use it to build mobile apps, show your listings on
another website, sync data with other systems or automate jobs such as adding listings and recording payments.

This page is the full reference, written for developers. If you only want to connect a ready-made service, you
don't need it.

## Before you start

- **Base address.** Every request goes to your marketplace's own address followed by `/api/v1/`, for example
  `https://www.your-marketplace.com/api/v1/categories`. Use your custom domain if you have one, and always use HTTPS.
- **A key.** Reading published listings, categories and locations needs no key on most sites. For the rest, use one of
  these:
  - **A scoped key** (recommended): create one in **Add-ons › API keys** with only the permissions your app needs.
    See [API keys and permissions](/api-keys/) and [Scoped keys](#scoped-keys) below.
  - **The site key**: in **Settings › General**, open **Advanced** and copy the **API key**. Every marketplace gets a
    random key when it is created. You can replace it with your own value and click **Save changes**; the old key
    stops working straight away.
- **Which plan.** Every plan includes the REST API with the site key and with your members' own sign-in. Scoped keys,
  [webhook subscriptions](#webhook-subscriptions-rest-hooks), [your own front end](/your-own-front-end/) and the
  [MCP server](/mcp-server/) are included in the **All-in** plan. If your site is on an older plan, see
  [Compare plans](/compare-plans/).
- **Your site's own developer page.** `/api/docs` on your site (for example
  `https://www.your-marketplace.com/api/docs`) lists every endpoint with the permission it needs, every webhook event
  and every MCP tool, generated from your site itself. Administrators reach it from the **API & webhook docs** link at
  the top of **Add-ons**. It is public once your site uses [webhooks](/webhooks/), the [MCP server](/mcp-server/), a
  scoped key, [your own front end](/your-own-front-end/) or [sellers' own keys](/api-keys/#sellers-own-keys); until
  then only your administrators can see it. Search engines are asked not to index it.
- **OpenAPI.** The same API is described as an OpenAPI 3.1 file at `/api/openapi.json` on your site, for code
  generators, Postman and AI tools. It lists every endpoint with the permission it needs, and every webhook event.
  The same people who can read `/api/docs` can download it.
- **For AI tools.** `/api/llms.txt` on your site explains the same API in plain words, for AI app builders and coding
  assistants.
- **Rate limit.** Requests are limited per minute: 120 per key by default, which you can change. See
  [Rate limits](#rate-limits) below.

The site key is public by design: the mobile apps carry it. It opens your published content and signing members in and
up, and nothing that changes your site. A scoped key can do far more, so keep it on a server, never in a web page's
JavaScript or an app you hand out.
{: .warning}

## Three levels of access

| Level | How you prove it | What it opens |
| --- | --- | --- |
| Public | Nothing | [Site settings and form schemas](#site-settings-and-forms), categories, locations, custom field definitions, vehicle data and, unless your site is private, [published listings](#listings). |
| API key | The site key or a scoped key (see below) | Members' public profiles, blog posts, pages, FAQs, translations, and signing members in or up. A scoped key also opens orders, statistics and [managing your site](#manage-the-site-with-a-scoped-key), as far as its permissions allow. |
| User token | A member's token (see below) | Acting as one member: their listings, favourites, messages, purchases, sales and profile. |

You get a **user token** when a member signs in or registers through the API (see
[Sign in and sign up](#sign-in-and-sign-up)). There are two kinds:

- **A session** (recommended): an access token that starts with `yca_` and lasts an hour, with a refresh token that
  starts with `ycr_` to renew it. See [Sessions](#sessions).
- **The member's permanent token**: the same one each time, until it is regenerated or the member signs out
  everywhere. The mobile apps use it. Store it securely.

Requests that use a user token don't need the API key. Send the token as `Authorization: Bearer yca_…` (sessions), or
in a `user-token` header or a `user_token` parameter (both kinds). Write the header with a hyphen: many servers drop
headers with underscores in their names.
{: .note}

### Sending the key

| Key | How to send it |
| --- | --- |
| Site key | An `apikey` HTTP header, or an `apikey` parameter. |
| Scoped key (starts with `yck_`) | `Authorization: Bearer yck_…` (recommended), an `apikey` header, or, for reading only, an `apikey` parameter. |
| A seller's own key (starts with `ycs_`) | `Authorization: Bearer ycs_…`, or an `apikey` or `user-token` header. Never in the address. |

Sellers can make their own keys when you allow it. Such a key acts as that seller, but only for their listings, sales
and webhooks: see [Sellers' own keys](/api-keys/#sellers-own-keys).

### Scoped keys

A scoped key only opens the parts of the API its permissions allow. Each permission covers one group of endpoints:

| Endpoints | To read | To change |
| --- | --- | --- |
| Listings (`/listings`) | `listings:read` | `listings:write` |
| Moderation queue and reports (`/moderation`, `/reports`) | `listings:read` | `listings:write` |
| Reviews (`/reviews`) | `listings:read` | |
| Users (`/users`) | `users:read` | `users:edit` to edit a profile, `users:moderate` to block and unblock |
| Sign in and sign up (`/auth`) | | `users:write` |
| Categories and locations (`/categories`, `/locations`) | Public | `catalog:write`; `catalog:delete` to delete |
| Custom fields (`/customfields`) | Public | `catalog:write` to add a listing field; `fields:write` for user fields and to edit or reorder |
| Orders (`/orders`) | `orders:read` | `orders:write` |
| Members' subscriptions (`/subscriptions`) | `orders:read` | `subscriptions:write` |
| Bookings, disputes and returns (`/bookings`, `/disputes`, `/returns`) | `orders:read` | |
| Leads (`/leads`) | `messages:read` | |
| Statistics (`/stats`) | `stats:read` | |
| Blog, pages, FAQs and translations (`/blog`, `/pages`, `/faqs`, `/translation`) | `content:read` | |
| Webhook subscriptions (`/webhooks`) | `webhooks:manage` | `webhooks:manage` |

Without `users:read`, email addresses are removed from the answers, for example the buyer's email in orders.

A missing permission returns `403` with `This API key does not have the orders:write scope` (or the permission
needed). The public endpoints and the user-token endpoints work whatever the key.

Changes made with a scoped key follow a few extra rules:

- Send them as a real `POST`, `PUT` or `DELETE`, with the key in a header. A `GET`, or a key in the address, is
  refused.
- A key can make at most **60 changes an hour**, counted together with its [MCP server](/mcp-server/) changes. After
  that the answer is `429`.
- Each change is recorded in your [Audit log](/admin-support-tools/#audit-log) with the key's name.

The site key can't do any of this: it only works for published listings, members' public profiles, content, and
signing members in or up.
{: .note}

## How requests work

### Addresses and methods

```
/api/v1/<resource>(/<action>)(/<id>)(.<format>)
```

The HTTP method picks the action when you don't name one:

| Method | Action | Example |
| --- | --- | --- |
| `GET` | List, or show one item when you add an id | `GET /api/v1/categories/3` |
| `POST` | Create | `POST /api/v1/ads` |
| `PUT` | Update | `PUT /api/v1/ads/12` |
| `DELETE` | Delete | `DELETE /api/v1/favorites/12` |

A named action goes in the address, for example `POST /api/v1/auth/login`. Use the method shown in the tables below.

If your client or hosting can't send `PUT` or `DELETE`, send a `POST` with the real method in an
`X-HTTP-Method-Override` header.

### Sending data

Send parameters in the query string, as a form body (`application/x-www-form-urlencoded` or `multipart/form-data`
for file uploads) or as JSON with `Content-Type: application/json`. Query and body parameters are merged. Always send
passwords and tokens in the body: a password in the address is refused with `400`.

### Calls from a web page

A browser only lets a page on another address read the API's answers when that address is allowed. Add your front end's
address in **Add-ons › Your own front end**; see [Your own front end](/your-own-front-end/). Calls from a server or a
mobile app don't need this.

### Output formats

Responses are JSON by default. Add an extension for another format:

| Format | Example |
| --- | --- |
| JSON (default) | `/api/v1/categories/3` or `/api/v1/categories/3.json` |
| XML | `/api/v1/categories/3.xml` |
| CSV | `/api/v1/categories.csv` |

In CSV, a value that is itself a list or an object (such as a listing's category) comes as JSON in one cell. Any other
extension is refused with `406`.

Add `attachment=name` to download the response as `name.<format>`. For JSONP, add `callback=yourFunction`.

### Filtering

Most lists accept any of the item's database fields as a filter: `GET /api/v1/categories?id_category_parent=1`.

| Filter | Meaning | Example |
| --- | --- | --- |
| `field=value` | Equal to | `id_user=5` |
| `field>=value` | Greater than or equal to | `price>=100` |
| `field<=value` | Less than or equal to | `price<=500` |
| `field!=value` | Not equal to | `status!=40` |
| `field__between=a,b` | Between two values, inclusive | `price__between=100,500` |

Unknown fields are ignored. Private fields (passwords, tokens, email addresses, IP addresses, wallet balances and
the like) can never be used to filter or sort.

### Searching, sorting and choosing fields

| Parameter | What it does | Example |
| --- | --- | --- |
| `q` | Text search, on the endpoints that support it (listings, categories, locations, blog). | `q=mountain+bike` |
| `sort` | Comma-separated fields; a leading `-` sorts newest/highest first. | `sort=-published,title` |
| `fields` | Return only these fields. | `fields=id_ad,title,price` |

### Pagination

Listings, your own listings, users, orders, sales, blog posts, messages and the lists for scoped keys are paginated with
`page` (starting at 1) and `items_per_page` (10 by default). The most you can ask for depends on the list: 100 listings
a page without a key, 100 users, 50 sales, and never more than 1,000. Every list also returns:

- an `X-Total-Count` header with the total number of matching items;
- a `Link` header with the `next`, `last`, `first` and `previous_page` addresses, where they exist.

Categories, locations, pages and FAQs always return everything in one response.

You can combine all of these: `GET /api/v1/listings?q=bike&id_category=7&price<=500&sort=-published&page=2&items_per_page=20`

### Errors

Errors come back with a matching HTTP status and a body like this:

```json
{"code": 401, "error": "Wrong Api Key"}
```

| Status | Typical cause |
| --- | --- |
| `400` | Something in the request is missing or wrong, or a password or a key for a change was sent in the address. |
| `401` | Missing or wrong API key or user token, or wrong email, password or authenticator code. |
| `403` | A scoped key without the permission this request needs, the site key where a scoped key is needed, or something the member may not do. |
| `404` | The item doesn't exist, isn't yours or isn't published, or **a list has no results** (`No records found`). |
| `405` | The method isn't supported for that address. |
| `406` | An output format the API doesn't have. |
| `409` | It clashes with how things stand, for example an account that already exists or a sale already marked as shipped. |
| `422` | Some of the values aren't valid. See below. |
| `429` | Too many requests in this minute (see [Rate limits](#rate-limits)), or too many sign-in attempts, sign-ups or changes. |
| `503` | The marketplace is in [maintenance mode](/how-to-activate-maintenance-mode/): `{"ERROR": "Maintenance mode"}`. |

A `422` names each field, so you can show the message next to it:

```json
{"code": 422, "error": "Category must not be empty - Title must not be empty",
 "errors": {"id_category": "Category must not be empty", "title": "Title must not be empty"}, "field": "id_category"}
```

By default an empty list is a `404`, not an empty array. Send the header `X-Yclas-Empty: list`, or add `empty=list`, to
get `200` with an empty list instead. Calls from [your own front end's](/your-own-front-end/) address get this
automatically.
If your client can't read error statuses, add `suppressResponseCodes=true`: every response is then `200` and the
real code is in a `responseCode` field.
{: .tip}

### Rate limits

Every request counts towards a limit per minute, set by the site owner in **Add-ons › API keys › Rate limit** (120 by
default). A scoped key is counted on its own; the site key is counted per caller's internet address at 5 times the
limit; requests with a user token are counted per member; a seller's own key is counted on its own; and requests
without a key are counted per address at 5 times the limit. See [API keys: Rate limit](/api-keys/#rate-limit).

Each counted response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` (when the minute
ends, as a Unix time). Over the limit the answer is `429` with a `Retry-After` header in seconds: wait that long
before trying again.

## Public endpoints

No key needed.

### Site settings and forms

An app or a front end can read these when it starts, so it follows your settings without being told.

| Request | Returns |
| --- | --- |
| `GET /api/v1/site` | Your site's name, logo, colours, languages, currency format and distance unit, which features are on (auctions, offers, bookings, cart, reviews and so on), the sign-in options, the posting and contact rules, and your terms and privacy pages. |
| `GET /api/v1/schema/listing?category={id}` | A JSON Schema of the posting form for a category: the core fields and that category's custom fields, with what is required, the limits and the options. |
| `GET /api/v1/schema/user` | The same for the sign-up form, with your [user custom fields](/users-custom-fields/). |

The answer to `/site` may be kept for 5 minutes, so a setting you change can take that long to show.

### Categories

| Request | Returns |
| --- | --- |
| `GET /api/v1/categories` | All categories, with `icon`, `price` (formatted) and `translate_name`. Filter, sort and search (`q` looks in name and description). |
| `GET /api/v1/categories/{id}` | One category, plus `parents`, `siblings` (its own id and those of its subcategories) and `customfields`. |
| `GET /api/v1/categories/all` | The whole tree in a nested format. |
| `GET /api/v1/categories/count` | Number of listings per category. Add `id_location` to count only one location. |

Useful filters: `id_category_parent=1` (children of category 1), `parent_deep=1` (top level), `has_image=1`.

To add or change categories, see [Categories, locations and custom fields](#categories-locations-and-custom-fields).

### Locations

| Request | Returns |
| --- | --- |
| `GET /api/v1/locations` | All locations, with `icon`, `translate_name` and `location_parent_name`. Filter, sort and search. |
| `GET /api/v1/locations/{id}` | One location, plus `siblings` (its own id and those of its sub-locations). |
| `GET /api/v1/locations/all` | The whole tree in a nested format. |

If **Automatically Sort All Locations Alphabetically** is on in **Settings › General**, the list is always sorted
by name and your `sort` is ignored.

### Custom fields

These describe the [custom fields](/how-to-create-custom-fields/) your forms use: type, label, options and which
categories they apply to.

| Request | Returns |
| --- | --- |
| `GET /api/v1/customfields` | Every listing custom field (same as `/customfields/ads`). |
| `GET /api/v1/customfields/category/{id}` | The listing fields that apply to one category. |
| `GET /api/v1/customfields/categories/{id}-{id}-{id}` | The fields for several categories at once, ids separated by hyphens. |
| `GET /api/v1/customfields/user` | Every [user custom field](/users-custom-fields/). |

In listings, a custom field's value is stored as `cf_<name>`, for example `cf_mileage`.

### Listings

Published listings, as visitors see them. Expired listings and past events are left out. No key is needed, unless your
site is private or only shows listings to signed-in or paying members: then send the site key or a scoped key with
`listings:read`.

| Request | Returns |
| --- | --- |
| `GET /api/v1/listings` | Published listings, newest first. Each has `price` (formatted), `thumb`, `url` and `customfields` (with each field's `value`). Paginated. |
| `GET /api/v1/listings/{id}` | One published listing, with all `images`, its `category`, `location`, the seller's public `user` profile and `customfields`. |

- `q` searches listing titles, custom fields that are searchable as text and, when your site's search looks in
  descriptions, the descriptions too.
- `id_category` and `id_location` include subcategories and sub-locations.
- Add `latitude` and `longitude` to get the distance of each listing (listings without coordinates are left out):
  `distance` as text (*12.3 km*), `distance_value` as a number and `distance_unit`. Then `radius=25` keeps only the
  listings that close, and `sort=distance` shows the nearest first. Distances are in your site's unit; send `unit=km`
  or `unit=mi` to choose.
- Any other listing field works as a filter: `id_user=5`, `price__between=100,500`, `cf_condition=new`.
- When your site keeps phone numbers for signed-in members, `phone` is only filled in when you send a user token.
- On a site where sellers can mark a listing as **Reserved**, each listing also has `reserved` (`true` or `false`).

```
GET /api/v1/listings?latitude=41.40&longitude=2.20&radius=50&sort=distance&items_per_page=20
```

Listing `status` values: `0` not published, `1` published, `20` waiting for email confirmation, `30` spam, `40`
sold, `50` unavailable.

#### Auctions

A listing that is an [auction](/auctions/) also has an `auction` object; other listings don't have the key.

| Field | Meaning |
| --- | --- |
| `status` | `active`, `sold`, `reserve_not_met` or `no_bids`. |
| `start_price`, `current_price`, `currency` | The prices, as numbers. |
| `bids` | How many bids there are. |
| `ends_at` | When it ends. |
| `reserve_met` | Whether the reserve price has been reached. The reserve price itself is never shown. |
| `buy_now_price` | The **Buy now** price, or `null` when buying now isn't possible. |

Bids can't be placed through the API: send the bidder to the listing's `url`. To hear about each bid and each result as
it happens, use the [auction webhooks](/webhooks/#auction-events).

### Vehicle data

When [vehicle data](/vehicle-data/) is switched on, the brand, model and generation lists behind its drop-downs
are available too: `GET /api/v1/autodatabrands`, `/autodatabrands/{id}` (with its models),
`/autodatamodels`, `/autodatamodels/{id}` (with its generations), `/autodatagenerations` and
`/autodatagenerations/{id}`.

## Endpoints that need the API key

### Sign in and sign up

| Request | Parameters | Returns |
| --- | --- | --- |
| `POST /api/v1/auth/login` | `email`, `password`, optional `code`, `session`, `device_id` | The member, with their token. |
| `POST /api/v1/auth` | `name`, `email`, optional `password` (one is generated if you leave it out), optional `cf_…` user custom fields, optional `session` | The new member, with their token. |
| `POST /api/v1/auth/social` | `social_network` (`google` or `facebook`), `token`, optional `code`, `session`, `device_id` | The member, with their token. Creates the member if needed. |

```
POST /api/v1/auth/login
apikey: YOUR_SITE_KEY
Content-Type: application/json

{"email": "member@example.com", "password": "…", "session": 1}
```

```json
{"user": {"id_user": "42", "name": "Ana", "image": "https://…", …},
 "session": {"access_token": "yca_…", "refresh_token": "ycr_…", "expires_in": 3600}}
```

- `session=1` gives you a [session](#sessions) that expires. Without it, the answer has the member's permanent
  `user_token` instead.
- Members with [two-step login](/2-step-authentication/) also need `code`, the six digits from their authenticator app.
  Without it the answer is `401` with `Enter the code from your authenticator app`: ask for the code and send the
  request again.
- When members must confirm their email first, `session` is `null` until they do.
- `device_id` stores the device's push-notification id on the member, for mobile apps.
- `GET /api/v1/schema/user` lists the fields your sign-up form needs.
- Repeated wrong passwords, or many sign-ups from one address, are refused with `429` for a while.

For social sign-in, `token` is an **access token your app got from Google or Facebook**. The provider must be set
up in [social login](/how-to-login-using-social-auth-facebook-google-twitter/), and the marketplace checks the
token with the provider: a Google token must have been issued to the same client ID, and Facebook needs the app
secret saved in the settings. The member's identity, email and name always come from the provider. If an account
with that email already exists and the provider hasn't confirmed the email, sign-in is refused with `409` and the
member has to sign in with their password.

Common errors: `Wrong Api Key`, `Wrong user name or password`, `User already exists`, `Invalid social login`.

### Sessions

A session is an access token for an hour and a refresh token for 30 days. Each refresh gives a new pair, so a member who
keeps using your app stays signed in.

| Request | Parameters | What it does |
| --- | --- | --- |
| `POST /api/v1/auth/refresh` | `refresh_token` | Returns a new access token and a new refresh token. |
| `POST /api/v1/auth/logout` | `refresh_token`, or send the access token; optional `all=1` | Ends the session. `all=1` signs the member out everywhere, which also stops their [own seller keys](/api-keys/#sellers-own-keys). |

Each refresh token works once, so save the new one every time. If an old one is used again, the session ends and the
member has to sign in again.

### Passwords and email confirmation

| Request | Parameters | What it does |
| --- | --- | --- |
| `POST /api/v1/auth/forgot` | `email`, optional `reset_url` | Emails a password reset link. |
| `POST /api/v1/auth/reset` | `token`, `password`, optional `code`, `session` | Sets the new password with the token from that link, and signs the member out everywhere else. |
| `POST /api/v1/auth/resend_verification` | `email` | Sends the email confirmation link again. |

`forgot` and `resend_verification` always give the same answer, whether or not the email has an account. `reset_url`
sends the member to a page of [your own front end](/your-own-front-end/) instead of your Yclas site, with the token
added as `?token=…`; it only works for an address on your list.

### Sign in with Yclas

With **Sign in with Yclas**, members sign in on your marketplace's own login page and come back to your front end, so it
never handles a password. It is OAuth 2.1 with PKCE, needs no API key and no client secret, and is included in the
**All-in** plan as part of [Your own front end](/your-own-front-end/).

1. Send the member to `/oauth/authorize` on your site with `response_type=code`, `client_id` (your front end's address,
   exactly as you added it under **Add-ons › Your own front end**), `redirect_uri` (a page on that address),
   `code_challenge`, `code_challenge_method=S256` and `state`.
2. They sign in, agree, and come back to `redirect_uri` with a `code` and your `state`. The code works once, for one
   minute.
3. Send `POST /api/v1/oauth/token` with `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id` and
   `code_verifier`. You get `access_token`, `refresh_token`, `expires_in` and the `user`.
4. To renew, send the same request with `grant_type=refresh_token`, `refresh_token` and `client_id` (not
   `auth/refresh`).
5. To sign out, send `POST /api/v1/oauth/revoke` with `token`.
{: .steps}

`GET /api/v1/oauth/metadata` describes these addresses for OAuth libraries. Addresses with a wildcard, such as
`https://*.lovable.app`, can't be used to sign in.

### Users

| Request | Returns |
| --- | --- |
| `GET /api/v1/users` | Active members' public profiles. Filter, sort, paginated, at most 100 a page. |
| `GET /api/v1/users/{id}` | One member's public profile. Send that member's `user_token` too and you get their full profile, as at sign-in. |

A public profile contains the id, name, description, role, location, dates, rating, phone, address, coordinates,
language, user custom fields (`cf_…`) and `image`. Email addresses are never included, and members who keep their
profile private are left out. If you closed your members directory, the list is a `404`.

A scoped key can also search every member, edit profiles and block members: see [Members](#members).

### Orders

| Request | Returns |
| --- | --- |
| `GET /api/v1/orders` | Orders, newest first, each with the buyer's `user`, `product` name and `coupon`. Filter, sort, paginated. |
| `GET /api/v1/orders/{id}` | One order. |
| `GET /api/v1/orders/products` | Your site's products, with their ids. |
| `POST /api/v1/orders` | Creates an order **and marks it as paid**. Needs a scoped key with `orders:write`. |

A scoped key with `orders:read` reads every order. With the site key, send the member's user token too: you get that
member's own orders only.

Useful filters: `id_user`, `id_ad`, `id_product`, `status` (`0` created, `1` paid, `5` refused, `10` waiting for
confirmation, `99` refunded), `paymethod`, `created`, `pay_date`.

To create an order, send `id_user`, `id_ad` and `id_product`. Optional: `amount` (otherwise the normal price is
used), `currency`, `featured_days` (for featuring), `paymethod` (defaults to `API`) and `txn_id` (your payment
provider's transaction id). Because the order is confirmed as paid, the purchase takes effect immediately, exactly
as if the member had paid on your site. Use it to record payments taken somewhere else. To let a member pay on your
site instead, use the [checkout](#checkout).

| Product id | Product |
| --- | --- |
| `1` | Post in a paid category |
| `2` | Move a listing back to the top |
| `3` | Feature a listing (send `featured_days`) |
| `4` | Buy the item (marketplace checkout) |
| `5` | Application fee |
| `6` | Custom |
| `7` | Add money to the wallet |
| other | A [membership plan](/membership-plans/), by its plan id |

Boosts can't be created this way, because they are bought as a bundle. Use the [checkout](#checkout).

### Blog posts, pages and FAQs

| Request | Returns |
| --- | --- |
| `GET /api/v1/blog` | Published [blog posts](/how-to-create-a-blog/), newest first, each with its `url`. `q` searches title and text. Paginated. |
| `GET /api/v1/blog/{id}` | One post. |
| `GET /api/v1/pages` | Published [pages](/how_to_add_pages/), in menu order. |
| `GET /api/v1/pages/{id}` | One page. |
| `GET /api/v1/faqs` | Published [FAQ](/create-frequent-asked-questions-faq/) entries, in order. |
| `GET /api/v1/faqs/{id}` | One FAQ entry. |

Filter by `locale` to get one language, for example `locale=es_ES`.

### Translations

Fetch the wording of your site in each language, including your own edits from
[Language and translations](/how-to-change-language/), to use in an app.

| Request | Returns |
| --- | --- |
| `GET /api/v1/translation` | Your site's languages, each with its name and `last_update_apps` / `last_update_messages` (Unix time of your last edit, or `null`). |
| `GET /api/v1/translation/translate/{locale}` | Every translated text for that language, as `"original": "translation"`. |
| `GET /api/v1/translation/translate/{locale}?q=Search` | The translation of one text. |
| `GET /api/v1/translation/export/{locale}` | Downloads the translation as a `.po` file, or `.mo` with `mo=1`. |

Add `all=1` to include texts that aren't translated yet (with an empty translation), and `file=apps` for the
texts used by the mobile apps instead of the website's (`file=messages`, the default). An unknown locale falls back
to `en_US`. Compare the `last_update_…` times with the time you last downloaded to know when to fetch again.

### Webhook subscriptions (REST hooks)

Instead of the site owner adding a [webhook](/webhooks/) in the panel, an app such as a Zapier integration can
subscribe itself. This needs a scoped key with `webhooks:manage`, plus the read permission of each event it subscribes
to. Webhooks must be switched on in **Add-ons › Webhooks**.

| Events | Permission |
| --- | --- |
| `ad.…` (listings) and `review.created` | `listings:read` |
| `user.created`, `auction.bid` | `users:read` |
| `order.…`, `booking.…`, `dispute.opened`, `return.requested`, `auction.ended` | `orders:read` |
| `message.created`, `lead.created`, `lead.revealed` | `messages:read` |

| Request | Parameters | Returns |
| --- | --- | --- |
| `GET /api/v1/webhooks` | | The webhooks this key subscribed. |
| `POST /api/v1/webhooks` | `url` (or `target_url` / `hookUrl`), `event` or `events` (comma-separated), optional `description` | The new webhook with its `id` and signing `secret` (`201`). |
| `DELETE /api/v1/webhooks/{id}` | | Unsubscribes it. |
| `GET /api/v1/webhooks/events` | | The events you can subscribe to. |
| `GET /api/v1/webhooks/sample?event=ad.created` | `event` | The latest real record for that event, in the same shape as a delivery. |

A site can have up to 5 webhooks added this way, on top of the owner's own. A subscribed webhook gets email addresses
only if its key has `users:read`, and private messages only with `messages:read`. Revoking the key pauses its
webhooks. Deliveries, retries and the signature are the same as for any webhook: see
[What the app receives](/webhooks/#for-developers-what-the-app-receives).

## Manage the site with a scoped key

These endpoints do what an administrator does in the panel. They need a [scoped key](#scoped-keys) with the permission
shown; the site key is refused with `403`. Lists of ids can be sent as a list or separated by commas.

### Listings of any seller

All three need `listings:write`.

| Request | Parameters | What it does |
| --- | --- | --- |
| `POST /api/v1/listings` | `title`, `description`, `category` (required); `price`, `location`, custom fields; `id_user` or `seller_email`; `status` (`publish`, the default, or `unpublished`) | Creates a listing for a member (`201`). Without a seller it belongs to the administrator who made the key. |
| `PUT /api/v1/listings/{id}` | Any of `title`, `description`, `price`, `category`, `location`, custom fields; `status` (`publish` or `deactivate`) | Changes only what you send. The answer lists what `changed`. |
| `POST /api/v1/listings/status/{id}` | `status` (`publish` or `deactivate`); `ids` instead of the id, for up to 25 listings | Publishes or deactivates. With `ids`, each listing is reported. |

Send custom fields as `cf_<name>`, or together as `customfields`: `{"name": "value"}`. Video and file fields can't be
set this way. A listing whose seller hasn't paid the [fee to post](/pay-to-post/) isn't published unless you add
`publish_unpaid=1`.

If your app changes listings when it receives a webhook, remember that its own change sends `ad.updated` too. Ignore
the events your app caused, or it will answer itself for ever.
{: .warning}

### Moderation, reports and reviews

| Request | Parameters | What it does |
| --- | --- | --- |
| `GET /api/v1/moderation` | `page`, `items_per_page` (at most 50) | The listings waiting for approval, oldest first, with the reasons you can reject for. |
| `POST /api/v1/moderation/approve/{id}` | | Publishes the listing. |
| `POST /api/v1/moderation/reject/{id}` | `reason`, optional `note` | Sends it back to the seller, who is emailed. Only when [rejecting with a reason](/how-ads-moderation-works/#reject-with-a-reason) is on. |
| `GET /api/v1/reports`, `/reports/{id}` | `status` (`open` by default, `new`, `reviewing`, `actioned`, `dismissed`, `any`), `listing` | What visitors [reported](/flag-ad-inappropriate/). |
| `POST /api/v1/reports/decide/{id}` | `decision` (`dismiss`, `restrict` or `remove`), optional `note` | Settles a report. `restrict` unpublishes the listing, `remove` marks it as spam; both email the seller, with your note. |
| `GET /api/v1/reviews`, `/reviews/{id}` | `listing`, `user` (the author), `seller`, `status` (`active`, `hidden`, `any`) | Reviews. |

### Members

| Request | Permission | What it does |
| --- | --- | --- |
| `GET /api/v1/users/search` | `users:read` | Finds members by part of their name or email (`q`) and `status` (`active`, `inactive`, `pending`, `unverified`, `spam`, `any`). At most 50 a page. |
| `PUT /api/v1/users/{id}` | `users:edit` | Changes a member's `name`, `description` and user custom fields, including those marked for administrators only. Nothing else can be changed. |
| `POST /api/v1/users/block/{id}`, `/users/unblock/{id}` | `users:moderate` | Blocks or unblocks a member. |

Administrators and moderators can't be edited or blocked through the API.

### Categories, locations and custom fields

| Request | Parameters |
| --- | --- |
| `POST /api/v1/categories` | One: `name`, optional `parent`, `description`, `price`, `subcategories`, `fields`. Several: `names`, optional `parent`, `price`, and `before` (a category id) or `first=1`. |
| `PUT /api/v1/categories/{id}` | `name`, `description`, `price`, `parent` (`1` is the top level) |
| `POST /api/v1/categories/reorder` | `ids` in their new order, optional `parent` |
| `DELETE /api/v1/categories/{id}` | `listings_to` (a category id) or `listings_to_name`: where its listings go. `ids` deletes several. |
| `POST /api/v1/locations` | `names`, `name`, or `locations` (each with a `name` and its `children`); optional `parent` |
| `PUT /api/v1/locations/{id}` | `name`, `parent`, `latitude`, `longitude` |
| `POST /api/v1/locations/reorder` | `ids`, optional `parent` |
| `DELETE /api/v1/locations/{id}` | `listings_to` (a location id). `ids` deletes several. |
| `POST /api/v1/customfields` | `name`, `label`, `type`; optional `kind` (`listing`, the default, or `user`), `tooltip`, `values`, `required`, `searchable`, `categories` |
| `PUT /api/v1/customfields/{name}` | The field's `label`, `tooltip`, `values`, switches and `categories` (or `all=1`), with `kind`. Its name and type never change. |
| `POST /api/v1/customfields/reorder` | `order` (the field names), optional `kind` |

The permissions are in the [Scoped keys](#scoped-keys) table. Custom fields can't be deleted through the REST API.

### Bookings, disputes, returns and leads

Read only, in the same shape as the [webhooks](/webhooks/) send them, newest first. Add `/{id}` for one.

| Request | Permission | Filters |
| --- | --- | --- |
| `GET /api/v1/bookings` | `orders:read` | `listing`, `buyer`, `seller`, `status`, `from` and `to` (`YYYY-MM-DD`) |
| `GET /api/v1/disputes` | `orders:read` | `status` (`open`, `resolved`, `any`), `order` |
| `GET /api/v1/returns` | `orders:read` | `status`, `order`, `seller`, `buyer` |
| `GET /api/v1/leads` | `messages:read` | `seller`, `listing`, `status` (`new`, `contacted`, `meeting`, `won`, `lost`, `open`), `source` |

### Members' subscriptions

These are your members' [membership plans](/membership-plans/).

| Request | Permission | Parameters |
| --- | --- | --- |
| `GET /api/v1/subscriptions`, `/subscriptions/{id}` | `orders:read` | `id_user`, `id_plan`, `status` (`1` active, `0` not), `expired` (`1` or `0`), `sort` |
| `PUT /api/v1/subscriptions/{id}` | `subscriptions:write` | `id_plan`, `amount_ads`, `amount_ads_left` (`-1` for unlimited), `expire_date`, `status` |

A subscription starts when a member buys a plan, and is never deleted: set `status` to `0` to end it. A member can have
one active subscription, so switching on a second answers `409`.

### Statistics

All need `stats:read`.

| Request | Returns |
| --- | --- |
| `GET /api/v1/stats/summary` | New listings, members, paid orders, revenue and messages for the last 7 and 30 days, and for `from` and `to` if you send them. |
| `GET /api/v1/stats/trend` | One `metric` (`new_listings`, `new_users`, `paid_orders`, `revenue` or `messages`) over the last `days` (7 to 730). |
| `GET /api/v1/stats/breakdown` | The 15 categories or locations (`by=category` or `by=location`) with the most new listings over `days` (1 to 730). |
| `GET /api/v1/stats/active_members` | Members who signed in during the last day, 7 days and 30 days. |

## Endpoints that need a user token

These act as the signed-in member. Send their [token](#three-levels-of-access) with every request.

### The signed-in member

| Request | Returns |
| --- | --- |
| `GET /api/v1/me` | The member's own profile, how many sessions they have and the current one. |
| `GET /api/v1/me/sessions` | Where they are signed in: the front end or app, the browser and when it was last used. |
| `DELETE /api/v1/me/sessions/{id}` | Signs one of them out. |

### The member's listings

| Request | Parameters | Returns |
| --- | --- | --- |
| `GET /api/v1/ads` | Filters, sort, pagination | The member's own listings in any status, newest first. |
| `GET /api/v1/ads/{id}` | | One of the member's listings, with images, category, location and custom fields. |
| `POST /api/v1/ads` | See below | Posts a new listing. |
| `PUT /api/v1/ads/{id}` | Any of the fields below | Updates the listing. |
| `DELETE /api/v1/ads/{id}` | | Deactivates the listing (it isn't deleted). Returns `true`. |
| `POST /api/v1/ads/image/{id}` | `image` (file upload) | Adds a photo after the existing ones. |
| `DELETE /api/v1/ads/delete_image/{id}` | `num_image` | Removes photo number `num_image`. |
| `POST /api/v1/ads/set_primary_image/{id}` | `num_image` | Makes that photo the main one. |

Listing fields you can send when creating or updating:

| Field | Notes |
| --- | --- |
| `title` | Required, 2–145 characters. |
| `description` | Required unless you turned descriptions off. |
| `id_category` | Required. |
| `id_location`, `price`, `address`, `phone`, `website`, `latitude`, `longitude`, `stock` | Optional. |
| `locale` | The listing's language, for example `en_UK`. Matters on [multilingual sites](/how-to-activate-multilingual-mode/). |
| `cf_<name>` | Any listing custom field. Fields marked for administrators only are accepted only from administrators and moderators. |

Any other field is ignored. The owner, status, featured dates and counters are set by the marketplace itself, so
a member can't publish, feature or move a listing to another member this way. Values that aren't valid answer `422`, and
a member who may not post (for example because they reached their limit) gets `403` with the reason.

A new listing goes through the same rules as one posted on your site: spam checks, banned words,
[moderation](/how-ads-moderation-works/), confirmation emails and paid categories. The answer tells you what to show
the member:

```json
{"message": "Please pay before we publish your listing.", "checkout_url": "https://…/ad/checkout/123", "ad": {…}}
```

`message` is the text to show (it depends on the marketplace's moderation setting). When `checkout_url` isn't
empty, open it so the member can pay. Changing the category of a listing in a paid category can also return a
`checkout_url`.

Administrators can update and deactivate any listing with their own token. Setting `stock` to `0` marks a listing
as unavailable, and raising it again republishes it.

### Checkout

Let a member pay from your app or front end without handling card details: ask for what they want to buy, then send them
to the `checkout_url`. They pay on your marketplace with any of your payment methods.

| Request | What it does |
| --- | --- |
| `POST /api/v1/checkout` | Starts a checkout and returns it (`201`). |
| `GET /api/v1/checkout/{id_order}` | Where one of the member's own checkouts stands. |

| `product` | What the member buys | Also send |
| --- | --- | --- |
| `buy` | An item, with **Buy now** | `id_ad`, optional `quantity`, `shipping_pickup=1` to collect it |
| `featured` | Featuring their listing | `id_ad`, `featured_days` |
| `top` | Moving their listing back to the top | `id_ad` |
| `boost` | A [boost](/boosts/) for their listing | `id_ad`, `bundle` |
| `plan` | A [membership plan](/membership-plans/) | `id_plan` |
| `category` | The fee to post their listing | `id_ad` |

Optional for all: `coupon`, and `return_to`, a page of [your own front end](/your-own-front-end/) or of your marketplace.
After paying, the buyer sees a link back to it. Prices and rules are the same as on your site.

```json
{"checkout": {"id_order": 512, "status": "unpaid", "product": "buy", "id_ad": 123, "quantity": 1,
 "amount": 45, "currency": "EUR", "checkout_url": "https://…", "expires_at": "…", …}}
```

- The `checkout_url` signs the member in for that order. It works once, for 10 minutes. If it has expired, `GET` the
  checkout for a fresh one.
- `status` is `unpaid`, `paid`, `pending`, `refunded`, `refused` or `cancelled`. Something that costs nothing is
  `paid` straight away, with no `checkout_url`.
- Send an `Idempotency-Key` header with a value of your own, so a repeated request returns the same checkout instead of
  making another. It is remembered for a day.
- To be told when an order is paid, use the `order.paid` [webhook](/webhooks/).

### The member's sales

For sellers, on sites where members can sell. A [seller's own key](/api-keys/#sellers-own-keys) works here too.

| Request | Returns |
| --- | --- |
| `GET /api/v1/sales` | The member's sales, newest first, at most 50 a page. Filter by `status` (`paid`, `refunded`, `cancelled`), `shipped` (`1` or `0`) and `listing`. |
| `GET /api/v1/sales/{id_order}` | One sale. |
| `POST /api/v1/sales/shipped/{id_order}` | Marks it as shipped, with `tracking_code` and `carrier`. The buyer is emailed. |

Each sale has the listing, the option and SKU sold, `quantity`, `amount`, `currency`, the dates it was paid, shipped,
received or cancelled, the buyer's name, and `shipping` with the delivery address (where your site has it), the carrier
and the tracking number. The buyer's email address and phone number are never included.

- `can_mark_shipped` says whether the sale can be marked now. When `tracking_required` is `true`, you must send both
  `tracking_code` (at most 40 characters) and `carrier` (at most 60).
- Items the same buyer bought from this seller in one checkout go in the same parcel. The answer's `shipped` lists the
  orders that were marked.
- A sale that is already shipped, cancelled or refunded answers `409`.
- On a site where members can't sell, the list is empty with `"enabled": false`.

### The seller's webhooks

When you let sellers connect their own software, a seller's app can have each sale sent to it. Use the seller's token,
or their own key with **Send your sales to another address as they happen (webhooks)** and **Read your sales** ticked.

| Request | Parameters | Returns |
| --- | --- | --- |
| `GET /api/v1/sellerwebhooks` | | The seller's webhooks. |
| `POST /api/v1/sellerwebhooks` | `url` (`https://` only), `events` | The new webhook, with its signing `secret`, shown once (`201`). |
| `DELETE /api/v1/sellerwebhooks/{id}` | | Removes it. |
| `GET /api/v1/sellerwebhooks/sample` | optional `event` | The seller's latest sale, as that event would send it. |

The events are `sale.paid`, `sale.shipped`, `sale.cancelled` and `sale.refunded`. `data` is the sale, as
`GET /api/v1/sales/{id_order}` returns it, and the signature is the same as for
[your site's webhooks](/webhooks/#for-developers-what-the-app-receives).

### Favourites

| Request | Returns |
| --- | --- |
| `GET /api/v1/favorites` | The member's [favourites](/add-chosen-ads-favourites/) that are still published, newest first, each with the listing's title (`ad`), `price` and `image`. |
| `POST /api/v1/favorites/{id_ad}` | Adds the listing to favourites. |
| `DELETE /api/v1/favorites/{id_ad}` | Removes it. |

### Messages

These use your marketplace's [messaging system](/how-to-use-messaging-system/). Messages are grouped in threads,
and a thread is identified by the id of its first message (`id_message_parent`).

| Request | Returns |
| --- | --- |
| `GET /api/v1/messages` | The member's threads, newest first, each with `user_from`, `user_to` (name, last sign-in, picture) and the `ad` it is about (title, price, status, picture), if any. Paginated. |
| `GET /api/v1/messages/unread` | Only threads with unread messages for the member. |
| `GET /api/v1/messages/{id_message_parent}` | Every message in a thread, oldest first. Messages to the member are marked as read. |
| `POST /api/v1/messages` | Sends a message (see below). Returns the message. |

Filter threads with `id_ad` (messages about one listing) or `id_user_from` (threads started by one member).
A thread with no `id_ad` is a direct message between members. When [offers](/make-an-offer/) are on, each thread also has its
latest `offer`.

To send a message, always include `message` and one of:

| Send | To |
| --- | --- |
| `id_ad` (and optional `price`, an offer) | Contact the seller of a published listing. |
| `id_user` | Message a member directly. |
| `id_message_parent` (and optional `price`) | Reply in an existing thread. |

If the member already has an open thread with that seller about that listing (or with that member), the message is
added to it instead of starting a new one.

On sites where members can block each other, `GET /api/v1/messages/blocked` lists the
members this one blocked, and `POST /api/v1/messages/block` and `/messages/unblock` with `id_user` change it.
Neither can then message the other.

### Profile

| Request | Parameters | Returns |
| --- | --- | --- |
| `PUT /api/v1/profile` | See below | `User updated`, or the validation errors with `400`. |
| `POST /api/v1/profile/picture` | `profile_image` (file upload) | `true`. |
| `DELETE /api/v1/profile/picture_delete` | optional `num_image` (default `1`) | `true`. |
| `GET /api/v1/profile/export` | | Everything your site holds about the member, when your site lets members download their data. |
| `DELETE /api/v1/profile` | `password` | Deletes the member's account for good, when your site lets members delete it. |

`PUT /api/v1/profile` accepts `name`, `email`, `description`, `password`, `phone`, `id_location`, `address`,
`latitude`, `longitude`, `subscriber` (`1` to receive newsletters, `0` not to), `digest_interval`
(`never`, `daily`, `weekly` or `monthly`) and the member's
[user custom fields](/users-custom-fields/) as `cf_<name>`, except those marked for administrators only and the
verified badge (`cf_verifiedbadge`). Any other field, such as the role or status, is ignored. To change the `email` or
the `password`, also send `current_password`.

To read the member's own profile, use `GET /api/v1/me`.

## Tips

- **Cache what rarely changes.** Categories, locations, custom fields and translations change only when you edit
  them, so fetch them once per session rather than on every screen.
- **Build links with `url`.** Listings, blog posts, pages and FAQs include their public address, which already
  follows your marketplace's URL settings.
- **Prices come formatted.** `price` in listings and categories is formatted for display in your site's currency
  and format. In favourites and messages it is the plain number.
- **Test safely.** Create a test member and a test category, and use them while you develop; switch them off
  when you are done.

## Related guides

- [API keys and permissions](/api-keys/) — scoped keys for each app.
- [Your own front end](/your-own-front-end/) — build your pages in Lovable, Bolt, v0 or your own code.
- [Webhooks](/webhooks/) — get events pushed to your app as they happen.
- [Connect an AI assistant](/mcp-server/) — the MCP server.
- [General settings](/change-site-name-site-description/) — where the site key lives.
- [Custom fields](/how-to-create-custom-fields/) — the extra listing fields the API returns as `cf_…`.
- [Social login](/how-to-login-using-social-auth-facebook-google-twitter/) — needed for `auth/social`.
- [Messaging between members](/how-to-use-messaging-system/) — the conversations behind the messages endpoints.
{: .cards}
