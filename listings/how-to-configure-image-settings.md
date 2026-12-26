---
title: Photos
description: Set how many photos sellers can add, which formats and sizes are accepted, how photos are resized, and how to rotate a photo or choose the main one.
section: listings
order: 130
permalink: /how-to-configure-image-settings/
redirect_from:
  - /how-to-mark-image-as-primary/
keywords: images not posting, photos not uploading, pictures not showing, photos, images, pictures, upload, number of images, number of photos, how many photos, 10 images, 30 photos, more photos, photos per listing, size, megabytes, format, jpeg, png, webp, gif, quality, width, height, thumbnail, resize, crop, cropped, cut off, upside down, sideways, rotated, rotate, rotate a photo, turn photo, orientation, mobile, iphone, nude, primary, main photo, cover
updated: 2026-12-26
plans: Available on all plans
---

Good photos sell. Yclas resizes every photo sellers upload so that pages load quickly, while keeping them large
enough to look sharp. Photo settings live in two places:

- **How many** photos a listing can have: **Listings › Listing settings › Form fields › Photos per listing**.
- **What** sellers may upload and how photos are processed: **Settings › Media › Listing photos**.

## Number of photos per listing

1. Go to **Listings › Listing settings**.
2. In **Form fields**, set **Photos per listing**.
3. Click **Save changes** in the bar at the bottom.
{: .steps}

Your Yclas plan sets the maximum, and the field shows it (*Your plan allows up to N photos per listing.*). The All-in
plan allows up to 30; for older plans see [Compare plans](/compare-plans/). If you enter more, the plan's maximum is
saved. Set 0 to remove photos from the posting form altogether, for example on a jobs board.

If the number changed without you touching it, your plan changed. A number you never chose yourself follows the new
plan's maximum. A number you did choose stays, unless the new plan allows fewer.
{: .note}

## Upload and resize settings

1. In the admin panel, click **Settings** › **Media** in the sidebar.
2. Go to the **Listing photos** section.
3. Change the settings and click **Save changes** in the bar at the bottom.
{: .steps}

{% include figure.html src="panel/media-settings.webp" alt="The Media settings page, with the allowed photo formats, maximum size, quality and width" %}

| Setting | What it does |
| --- | --- |
| **Allowed photo formats** | Tick the formats sellers may upload: JPEG, JPG, PNG, WebP, GIF. Keep at least JPEG/JPG and PNG ticked: they are what phones and computers produce. |
| **Maximum photo size** | The largest file a seller can upload, in MB, up to 12 MB. |
| **Photo quality** | How strongly photos are compressed when they are saved, from 1 to 100 %. Around 80–90 % looks good and keeps files small. |
| **Photo width** | Photos wider than this (in pixels) are scaled down. |
| **Photo height** | Photos taller than this are scaled down. Leave it empty (**Auto**) to only limit the width and keep every photo's proportions. |
| **Thumbnail width** / **Thumbnail height** | The size of the small version of photos used in lists of listings. |
| **Block nude photos** | Checks each upload and rejects photos that look like nudity. The seller sees *… Seems a nude picture so you cannot upload it*. |

### What happens to an uploaded photo

1. It is checked against the allowed formats, the maximum size and, if switched on, the nudity check.
2. It is turned the right way up (phones often save photos sideways).
3. If you use a [watermark](/how-to-add-a-watermark/), the watermark is added.
4. If it is larger than **Photo width** or **Photo height**, it is scaled down, keeping its proportions.
5. It is saved as a JPEG at your **Photo quality** and stored in Yclas's cloud storage.
{: .steps}

Changes to these settings apply to photos uploaded from now on. Photos already on your site keep the size and
quality they were saved with.
{: .note}

Because every photo is saved as a JPEG, transparent backgrounds in PNG files become solid and animated GIFs stop
moving. That's fine for product photos; use the [image library](/how-to-manage-uploaded-images/) for logos and
graphics in your pages.
{: .tip}

## Photos upside down or sideways

Phones don't always turn the photo itself when you hold them sideways or upside down. Instead they save it as it came
off the camera, with a note inside the file saying which way is up. Some apps and browsers read that note, others
don't, which is why a photo can look right on the seller's phone and wrong on your site.

Yclas reads the note when a photo is uploaded and turns the photo the right way up before saving it, so the saved
photo looks the same in every browser. A photo that was edited or sent through a messaging app first may have lost its
note, and can still show the wrong way round. To turn it:

- **The seller** edits the listing and, under **Manage Images**, clicks **Rotate** under the photo.
- **You** open the listing in **Listings › All listings** and click **↻** under the photo.

Each click turns the photo a quarter turn clockwise. Click again until it's upright.

## Why photos look cropped in lists

Your site shows each photo in two ways:

- **On the listing's own page**, the whole photo is shown, scaled to fit, so nothing is cut off.
- **In lists, search results and on the home page**, every listing gets a tile of the same shape, so the grid lines
  up on computers and phones. Photos are scaled to fill the tile, and the edges that don't fit are trimmed: the top
  and bottom of a tall photo, or the sides of a wide one. The tile's shape comes from your theme and from
  **Thumbnail width** and **Thumbnail height**.

So a portrait photo taken on a phone may lose its top and bottom in the list, while it shows in full when you open the
listing. Nothing is removed from the photo itself. To make the most of the tiles, ask sellers to take photos in
landscape (phone held sideways) with the item in the middle, and put the best one first, since that's the one shown
in lists.

## The main photo

The first photo of a listing is its main (cover) photo: it is the one shown in lists, search results and on the
home page. On the posting form, *the first one is the cover*.

To choose another one later, the seller edits the listing and, under **Manage Images**, clicks **Make Primary** under
the photo they want. Photos can also be deleted there with **Delete**, and new ones added with **Add image**. In your
admin panel, click **★** under the photo instead: see [Edit a listing](/how-to-manage-advertisements/#edit-a-listing).

## Good to know

- You don't need to set up any storage: listing photos are stored and delivered from cloud storage for you.
- If uploads fail with *Is not valid format*, check that the format is ticked in **Allowed photo formats**. iPhones
  may send HEIC photos, which aren't accepted; most phones convert them to JPEG when uploading through the browser.
- If a seller's photos aren't added, the posting form says why: there are more photos than you allow, they are too large
  to send together, or the connection was lost.
- Sellers can also pick photos from Google Drive or Dropbox if you set that up: see
  [Upload photos from Google Drive and Dropbox](/cloud-photo-uploads/).
- The **Image library** at the top of the **Media** page holds the images you insert in pages and emails, not listing
  photos. See [Media library](/how-to-manage-uploaded-images/).

## Related guides

- [Watermark your photos](/how-to-add-a-watermark/) — stamp your site name on every photo.
- [How members post a listing](/how-members-post-listings/) — the photo step of the form.
- [Plans and billing](/plans-and-billing/) — photo limits per plan.
{: .cards}
