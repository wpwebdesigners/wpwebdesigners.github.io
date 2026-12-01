# WordPress Migration Checklist How to Protect SEO with 301 Redirects

Moving a WordPress website to a new host, domain or design can help speed and sales, but a careless move can lose search traffic in one day. Most losses come from changed URLs with no redirect, missing pages, and no monitoring after launch. This checklist shows the order that protects SEO during a migration, so existing rankings and links keep working.

## Start with a full URL audit.

Before anything moves, export every indexed URL from Google Search Console and your sitemap. Note which pages bring traffic, which pages have backlinks, and which pages convert. Keep the exact old URL, including trailing slash and letter case. This list becomes your control sheet. If a URL is not in the audit, it is easy to forget it during the move. Also record current titles, headings and internal links for your most important service and product pages, so the new version can match or improve them without guessing.

## Build the redirect map before launch.

For every old URL that will change, plan one new URL and one permanent 301 redirect. Redirect each old page to the closest matching new page, not to the homepage. A service page should go to the same service page. A guide should go to the same guide. Avoid chains where one redirect points to another redirect. Chains slow the page and waste crawl effort. Test the map on staging first. Google explains permanent redirects and how they pass signals in its [redirects and Google Search guide](https://developers.google.com/search/docs/crawling-indexing/301-redirects), which is worth reading before you finalize the map.

## Test on staging like a real visitor.

Build and test the new site on a staging address that search engines cannot index. Click every menu link, form and checkout step. Check mobile layout, page speed and image sizes. Confirm that the new sitemap lists only live canonical URLs. Check that robots.txt does not block important pages. If you change design at the same time as hosting, test even more carefully, because design changes often change headings and internal links without anyone noticing.

## Launch day checks in order.

On launch day, take a full backup first. Then move files and database, update DNS, and force HTTPS across the whole site. As soon as the new site is live, submit the new sitemap in Search Console and request indexing for the homepage and top service pages. Spot check redirects from the audit list, starting with pages that had traffic and backlinks. Watch server logs and Search Console coverage for 404 errors in the first week. Fix any missing redirect the same day, while the old URL is still fresh in search results.

## Common migration mistakes to avoid.

The most common mistake is redirecting everything to the homepage. It looks tidy, but it tells search engines that specific pages no longer exist. The second mistake is changing URLs, design and content all at once with no audit, so no one can tell what caused a drop. The third mistake is forgetting internal links. Old internal links that point to redirected URLs should be updated to point directly to the new URLs. The fourth mistake is launching without monitoring. Rankings can move for a few days, and early fixes prevent a small dip becoming a long loss.

## After launch, monitor for at least four weeks.

Check Search Console performance weekly for four weeks. Compare clicks and impressions for your top pages against the pre migration baseline from your audit. Keep redirects in place for at least a year, and longer for pages with strong backlinks. If you need help scoping a move that protects traffic, the development process is outlined at [wpwebdesigners.com](https://wpwebdesigners.com/wordpress/wordpress-development/), including staging, redirect and launch checks. A migration done in this order protects the traffic you already earned, while still giving you a faster and cleaner site.
