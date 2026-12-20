---
title: "Visitor Stats with GoatCounter: Site Code, Read-Only Key and Privacy"
published: 2026-12-20
description: "From signing up for GoatCounter and finding your site code to creating a read-only API key and showing read counts in Colophon — including what differs between code and key, privacy notes and FAQ."
tags: ["指南"]
cover: ""
lang: "en"
translationOf: "colophon-goatcounter-guide"
---

This guide shows how to connect a Colophon site to GoatCounter analytics. Visitor data lives in your own GoatCounter account — Colophon never holds it or proxies it through our servers. The site works normally without analytics too.

## Before you start: two different things

Colophon Site → Visits has two inputs that are easy to confuse:

- **GoatCounter site code**: the short name you chose when signing up for GoatCounter — the `<code>` in `https://<code>.goatcounter.com`, for example `your-site`. It is stored in your site repository settings and tells the analytics script which GoatCounter account receives page views.
- **Read-only API key**: a token that lets the Colophon studio read your stats. It is **kept only in this browser tab's sessionStorage** and never written to the GitHub repository; it survives page reloads, but closing the tab means entering it again.

## Step 1: Sign up for GoatCounter and get the site code

1. Open [https://www.goatcounter.com/](https://www.goatcounter.com/) and create an account and site.
2. The site code (Site code / subdomain) you choose during signup is your analytics subdomain prefix. For example, `your-site` gives you the dashboard at `https://your-site.goatcounter.com`.
3. Sign in and confirm you can see the stats dashboard. Note the code: no `https://`, no `.goatcounter.com` — just the short name in the middle.

## Step 2: Enter the site code in Colophon and publish

1. Open the Colophon studio at Site → Visits.
2. Enter the code into GoatCounter site code, for example `your-site`.
3. Turn Show read counts on posts on or off as you prefer. When off, post pages hide read counts, but dashboard stats still work.
4. Click Save theme settings at the bottom of the page and wait about a minute for the build to go live.
5. Open your live site's home page or any post and confirm the GoatCounter script loads. The theme adds the script automatically; you do not need to write a `<script>` tag yourself. You can open the browser DevTools Network panel, visit a page, and check for a request to `https://<code>.goatcounter.com/count`.
6. Refresh the GoatCounter dashboard and you should see that visit. It is normal to see 0 or very few hits right after setup.

## Step 3: Create a read-only API key and view reports in the studio

1. In the GoatCounter dashboard, open Settings → API.
2. Create an API token / key with read-only permission and copy the generated value. Read-only is enough to read stats; it does not need write access.
3. Back in Colophon Site → Visits, paste the key into Read-only API key (kept in this tab only).
4. Click Keep for this tab and wait for the Kept badge. Click Forget to clear it; the key survives reloads but closing the tab drops it, so paste it again when needed.
5. With both the site code and key filled in, the Overview visits panel reads and shows today, 7 days, and total numbers. You can also click Open the full report ↗ to view sources and top pages directly in GoatCounter.
6. If Show read counts on posts is on, post pages show read counts after the next build goes live; brand-new posts may not have data yet.

## Privacy and data boundaries

- Visitor data stays in your own GoatCounter account. Colophon does not proxy analytics requests or store any visitor data.
- The read-only API key lives only in the current tab's sessionStorage and never enters the site repository or publish commits. Never paste it into posts, screenshots, or public issues.
- Leaving the GoatCounter site code or key empty does not affect site access or publishing; analytics is optional.
- GoatCounter's signup flow, plans, and UI labels may change; follow what you see after signing in. Official help is at [https://www.goatcounter.com/help/](https://www.goatcounter.com/help/) and API docs are at [https://www.goatcounter.com/help/api](https://www.goatcounter.com/help/api).

## FAQ

- **I entered the code but see no data.** Make sure settings were saved and the build finished, visit the live site rather than a local preview, and refresh GoatCounter afterwards. Repeated visits from the same visitor in a short period may be deduplicated or filtered.
- **The Overview still says it is empty after I entered a key.** Confirm the key is read-only, has no extra whitespace, and the site code matches your GoatCounter subdomain exactly. If you clicked Forget or closed the tab, paste it again and click Keep for this tab.
- **I switched browser or computer.** The read-only key is not synced across devices; generate or paste it again. The site code is saved in the repository settings and stays put.
