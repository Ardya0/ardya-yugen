# ARDYA YŪGEN — Starter package

## What's included
- `index.html`: current responsive visual prototype.
- `favicon.svg`: site icon.
- `robots.txt`: crawler access baseline.
- `sitemap-template.xml`: replace the placeholder domain after deployment.
- `rules.html`: community rules starter.
- `privacy.html`: privacy notice starter (must be reviewed before real user accounts).
- `404.html`: not-found page.

## Important current limitations
This is a static front-end prototype. Reviews and profile data are stored only in the visitor's own browser using localStorage. There is no real authentication, shared database, moderation dashboard, server-side validation, or public review feed yet. Do not collect sensitive or personal information through this prototype.

The language switch changes visible text on the same page. For proper multilingual SEO, build separate crawlable `/fa/` and `/en/` pages with correct `hreflang` links before launch.

## Deploy (simple static hosting)
One beginner-friendly route is Cloudflare Pages:
1. Create a repository on GitHub and upload the contents of this folder.
2. In Cloudflare, open Workers & Pages and create a Pages project.
3. Connect the GitHub repository.
4. For plain static HTML, use build command `exit 0` (or leave it empty if accepted) and output directory `/` (repository root).
5. Deploy. Cloudflare will provide a public `pages.dev` address.
6. Later, connect a custom domain if desired.

Official guide: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

Alternative: GitHub Pages can publish a repository from a selected branch/folder:
https://docs.github.com/en/pages/quickstart

## After the site has a public URL
1. Replace `YOUR-DOMAIN.example` in `sitemap-template.xml` with the exact real domain, then rename it to `sitemap.xml`.
2. Add the sitemap URL to `robots.txt`.
3. Open Google Search Console: https://search.google.com/search-console
4. Add a Domain property and verify ownership using the DNS method, or use a URL-prefix property and one of its offered verification methods.
5. Submit `/sitemap.xml` in Search Console.
6. Use URL Inspection to request indexing of the homepage and important pages.
7. Publish original, useful reviews with descriptive titles, author names/pseudonyms, dates, spoiler labels, and clear analysis. Link related articles together.
8. Check Search Console's indexing and performance reports periodically.

Google does not guarantee indexing or a ranking position. A sitemap helps discovery but does not guarantee inclusion.

## Before accepting public user accounts
Build a backend with:
- secure sign-up/sign-in and email verification,
- database-backed users, reviews, ratings, comments and likes,
- server-side validation and rate limits,
- moderation/reporting and spam controls,
- password reset and account deletion,
- backups and access controls,
- reviewed privacy notice and community rules.

Do not put database passwords, API secrets, or private keys in browser JavaScript or public repository files.
