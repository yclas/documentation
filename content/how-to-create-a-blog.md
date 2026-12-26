---
title: Blog
description: Switch on the built-in blog to publish news, guides and tips for your members, with its own RSS feed and search-friendly pages, or import articles from other sites.
section: content
order: 20
permalink: /how-to-create-a-blog/
keywords: import rss, import articles, rss import, auto blog, news feed, blog category, blog categories, blog, post, posts, news, articles, rss, feed, seo, content marketing, comments, disqus, blog on home page, latest posts
updated: 2026-12-26
plans: Available on all plans
---

The blog gives your marketplace a place for news and articles: new features, buying and selling tips, local
stories, seasonal guides. Posts are listed newest first at `/blog`, each one has its own page, and the blog has an
RSS feed that readers and other sites can follow.

A blog is also one of the easiest ways to bring visitors in from search engines. People search for questions
("how much is a used tractor worth?") long before they search for a listing, and a good post answers them on your
site. See [SEO for your marketplace](/seo-classifieds-website/) for more ideas.

## Switch the blog on

1. In the admin panel, go to **Add-ons**.
2. Open **Blog** and click **Enable**.
{: .steps}

**Blog** now appears in the sidebar under **Content**, and your site gets a **Blog** link. To switch the blog off
again, open it in **Add-ons** and click **Disable**. Your posts are kept, but `/blog` sends visitors to the home page
until you switch it back on.

## Write a post

1. Go to **Blog** in the sidebar.
2. Click **New post**.
3. Type the post title at the top and write the post in the editor below it.
4. Under **Publish**, switch on **Published** to put it live now, or leave it off to save a draft.
5. Click **Create post**.
{: .steps}

A new post can take a short while to appear because of the [cache](/modify-cache-time/); the confirmation message
has a **Delete cache** button if you are in a hurry.

To edit a post, click it in the **Blog** list, make your changes and click **Save changes**. Published posts have a
**View post** button. To remove one, open it and click **Delete post** (this is permanent; switching it back to a
draft hides it instead).

## Post settings

| Setting | What it does |
| --- | --- |
| **Title** | The post heading and the title in the blog list. |
| **Content** | The post. Use headings, lists, links, tables, images and videos from the toolbar. |
| **Category** | Files the post under one of your blog categories (see below). |
| **Featured image (URL)** | The address of the picture shown with the post in lists. It must start with `https://`. |
| **Members only** | Only your members can read the post. See [Members, groups and documents](/members-groups-documents/). |
| **Published** | When off, the post is a draft: hidden from visitors and members, but you and your team can preview it. |
| **Language** | Only on [multilingual sites](/how-to-activate-multilingual-mode/): which language the post is written in. |
| **Address** | The end of the post's address, `/blog/your-address.html`. Made from the title if you leave it empty. Changing it later breaks existing links. |
| **Meta title** and **Meta description** | Appear once the post is saved, under **Search engines**. What search engines show for the post. Empty means the title and the start of the post. |

Without a **Featured image**, the first image in a post is used as its picture when someone shares the post on
social networks, so put a good image near the top.
{: .tip}

### Let AI write a first draft

Switch on **AI-assisted blog drafting** in **AI features › Overview**, and new posts get **Write a draft with AI**:
type what the post should be about, and edit the draft before you publish. It's included in the All-in plan, with a
monthly allowance. See [AI features](/ai-features/).

## Blog categories

On the **Blog** page, click **Categories**, type a **New category name** and click **Add**. Then choose the
category in each post.

## Import articles from other sites

If you or your partners already publish articles somewhere else, your blog can pick them up from an RSS feed by itself.

1. Go to **Blog** in the sidebar and click **Import from RSS**.
2. Enter the feed's address in **Feed 1 address**. You can follow up to three feeds.
3. Choose a **Blog category** for its articles, if you like.
4. Leave **Publish straight away** on, or untick it to get each article as a draft you check first.
5. Click **Save and import now**.
{: .steps}

From then on your site checks the feeds every hour and adds up to 10 new articles from each at a time. An article
comes in with its title, its picture and a short summary that links to the full article on the original site. Each
one is imported only once: if you delete it, it doesn't come back. To stop a feed, empty its address and click
**Save**.

**Copy the full article** brings in the whole text instead of a summary. Only use it for your own feed, or when the
publisher has given you permission. Search engines may also rank the original above your copy.
{: .important}

## What visitors see

| Address | What it shows |
| --- | --- |
| `/blog` | All published posts, newest first, with page numbers when there are many. |
| `/blog?search=word` | What the **Search the blog** box shows: posts whose title or text contains the word (at least three letters). |
| `/blog/post-address.html` | A single post, with links to the previous and next post. |
| `/rss/blog.xml` | The RSS feed of your posts. |

To show your newest posts on the home page or any other page, add the **Blog posts** section in
[AI Studio](/ai-page-builder/#sections-worth-knowing).

### The Blog link

While you haven't set up your own [menu](/modify-top-menu/), the Nova theme puts **Blog** in the top menu by
itself. Once you build your own menu, add a link to `/blog` there if you want to keep it. The footer link stays
either way.

### Blogs on multilingual sites

On a [multilingual site](/how-to-activate-multilingual-mode/), visitors see only the posts written in the language
they are browsing in. The **Blog** list in the admin panel has a language menu (**All languages** or one language)
so you can check what each audience sees. A post opened in another language falls back to the British English
version if one exists with the same address.

## Comments on posts

Posts have no comment box of their own, but you can add one from Disqus or Facebook. See
[Comments on listings and posts](/how-to-activate-comments-with-disqus/).

## Ideas for your first posts

- How to write a listing that sells, with a checklist.
- How to stay safe when buying and selling (link it from your [scam advice](/5-facts-get-scammed/)).
- A short story about a happy buyer or seller.
- A guide to the most popular category on your site, linking to it.

## Related guides

- [Pages](/how_to_add_pages/) — for fixed pages like About us and Terms.
- [FAQ](/create-frequent-asked-questions-faq/) — answers to common questions.
- [Comments on listings and posts](/how-to-activate-comments-with-disqus/) — add Disqus or Facebook comments.
- [SEO for your marketplace](/seo-classifieds-website/) — get found in search engines.
{: .cards}
