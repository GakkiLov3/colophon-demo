---
title: "Get Google and Bing to Index Your Site: Verification, Saving and Submission"
published: 2026-12-20
description: "Get verification codes from Google Search Console and Bing Webmaster Tools, paste them into Colophon Site settings, save and verify after publishing."
tags: ["指南"]
cover: ""
lang: "en"
translationOf: "colophon-search-console-guide"
---

This guide walks through submitting a Colophon site to Google and Bing. There are only two stages: prove the site is yours (site verification), then ask search engines to index it. You only need two external tools, Google Search Console and Bing Webmaster Tools. The site works fine without verification codes, and search engines may still discover and index it; verification lets you submit URLs and check crawl status in their dashboards, but it is not a requirement for going live or being indexed.

## Before you start

- Publish the site first and make sure the live URL opens (for example `https://your-username.github.io/your-repo/`).
- Copy the full site URL from the Overview or browser address bar, including the leading `https://`.
- A verification code is public `<meta>` tag content, not a password, and it never exposes your GitHub token.
- The dashboard screenshots below come from the current UI; Google and Bing may update their layouts, so follow what you see after signing in.

## Google: Search Console verification

1. Open Google Search Console ([https://search.google.com/search-console/welcome](https://search.google.com/search-console/welcome)) and sign in with a Google account.
2. Choose the URL prefix property type, paste the full site address, and continue. A GitHub Pages address with a repository path fits URL prefix; do not choose Domain.
3. Under verification methods, choose HTML tag. Google shows something like:

   ```html
   <meta name="google-site-verification" content="AbCdEf123..." />
   ```

4. **Copy only the value inside `content="…"`** (for example `AbCdEf123...`). Do not paste the whole `<meta>` tag or include the quotation marks.
5. Go back to the Colophon studio, open Site → Search engines, paste the value into Google verification, and click Save theme settings at the bottom of the page. Saving triggers a build that usually goes live in about a minute.
6. Wait for the build to finish, reload the live site, view the page source, and search for `google-site-verification` to confirm the tag contains the same value.
7. Return to Search Console and click Verify. Once verified, use URL Inspection on the home page or a post URL and choose Request indexing. Search engines need time to crawl; results will not appear immediately.

![Google Search Console Verify ownership dialog with the HTML tag verification method expanded](/uploads/guide-search-console-html-tag-2026-12-20.png)

*Google Search Console's Verify ownership dialog: expand HTML tag under Other verification methods and copy only the value inside content from the meta tag shown.*

## Bing: Webmaster Tools verification

1. Open Bing Webmaster Tools ([https://www.bing.com/webmasters](https://www.bing.com/webmasters)), sign in with a Microsoft account, and add the site.
2. If Google is already verified, Bing usually offers a shortcut to import from Google Search Console. You can also add the URL manually and choose HTML Meta Tag verification.
3. Bing shows a snippet like:

   ```html
   <meta name="msvalidate.01" content="1234ABCD..." />
   ```

4. Again, **copy only the value inside `content`**, paste it into Colophon Site → Search engines → Bing verification, click Save theme settings, and wait for the build.
5. Return to Bing Webmaster Tools and verify. After that you can submit a sitemap or inspect URLs.

![Bing Webmaster Tools verification methods dialog with HTML Meta Tag expanded showing the msvalidate.01 meta tag](/uploads/guide-bing-meta-tag-2026-12-20.png)

*Bing Webmaster Tools' HTML Meta Tag verification method: expand it and copy only the value inside content from the msvalidate.01 meta tag.*

## Why can't I find the site after verifying?

- Make sure the build finished (the latest publish in Overview succeeded), then check the live site's `<head>` for the verification tag.
- Saving settings in Colophon does not notify Search Console or Bing automatically; click Verify in the corresponding dashboard.
- Crawling and indexing take time — anywhere from days to weeks. Check crawl status in Search Console or Bing.
- If Let search engines index the site is off, pages output `noindex, nofollow` and search engines will not index them. Keep the switch on.
- Pasting the entire `<meta>` tag or including quotation marks makes verification fail. Keep only the value inside `content`.

## Related settings

Colophon Site → Search engines also includes:

- Let search engines index the site: turning it off asks search engines to stop indexing, but already-indexed pages do not disappear immediately.
- A built-in Get indexed by Google box with a direct Search Console link and three quick steps; use it alongside this guide.
