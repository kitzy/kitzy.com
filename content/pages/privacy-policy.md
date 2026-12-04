---
layout: default
title: Privacy Policy
description: "What data this site collects, what it doesn't, and how analytics, comments, and delivery work here."
permalink: /privacy-policy/
---

<div class="markdown-content" markdown="1">

This site doesn't have accounts, forms, or a newsletter. There isn't much to collect, and I've kept it that way on purpose.

## Analytics

This site uses [Plausible Analytics](https://plausible.io), a privacy-friendly analytics tool. Plausible doesn't use cookies, doesn't collect personal data, and doesn't track you across other sites. It reports aggregate stats like page views, referrers, and general location (country/region, derived from IP address, which is never stored). When you change themes, Plausible also records which theme you picked, so I can see which ones get used. It isn't tied to you in any way.

If you'd rather not be counted at all, you can [opt out of analytics]({{ '/plausible-exclude/' | relative_url }}) for your browser.

## Comments

Blog post comments are powered by [giscus](https://giscus.app), which stores comments as [GitHub Discussions](https://docs.github.com/en/discussions) on this site's repository. Reading comments doesn't require anything of you, but posting one requires signing in with a GitHub account and authorizing the giscus app, which is handled entirely by GitHub.

## Fonts

Pages load fonts from Google Fonts. Loading a font from Google's servers means your browser makes a request to Google, which can see your IP address. See [Google's privacy policy](https://policies.google.com/privacy) for how that request is handled.

## Hosting and delivery

This site is built as static files and hosted on GitHub Pages, delivered through Cloudflare's CDN. Both may log standard access data (like IP addresses) as part of serving and caching the site. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/) for details.

## Cookies and local storage

This site doesn't set any cookies of its own. GitHub and Cloudflare may set their own as part of the services described above.

The site does use your browser's local storage for two settings, and neither one leaves your device:

- **Theme:** if you pick a theme from the sidebar, or open a link that sets one (like `?theme=lcars`), it's saved as `kitzy-theme` so it sticks between visits.
- **Analytics opt-out:** if you [opt out of analytics]({{ '/plausible-exclude/' | relative_url }}), that choice is saved as `plausible_ignore`.

You can clear either by clearing this site's data in your browser.

## Contact

Questions about this policy can go to any of the profiles linked in the sidebar.

</div>
