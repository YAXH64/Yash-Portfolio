# SEO deployment checklist — yashyadav.xyz

This repository has been updated for the canonical domain `https://yashyadav.xyz/`.

## Included in this update

- Search title, meta description, author and robots directives in `index.html`.
- Canonical URL and Open Graph / X (Twitter) sharing metadata.
- JSON-LD `Person` and `WebSite` entities connected by stable `@id` values.
- `public/robots.txt` and a single-page `public/sitemap.xml`.
- Web app manifest and a favicon aligned with the site's red/black visual identity.
- Portfolio preview image at `public/og-image.png`.
- Visible full-name identity text and corrections to the LinkedIn, GitHub, contact-email and portfolio links.

## Before deploying

1. Deploy the updated project to the Vercel project that serves `yashyadav.xyz`.
2. In Vercel Project → Settings → Domains, add `yashyadav.xyz` and make it the production domain.
3. If `www.yashyadav.xyz` is also attached, configure Vercel to redirect it permanently to `yashyadav.xyz`. Do not keep both hostnames serving duplicate copies.
4. Ensure any old Vercel production hostname redirects to `https://yashyadav.xyz/` rather than serving a duplicate site.
5. Check these URLs after deployment:
   - `https://yashyadav.xyz/`
   - `https://yashyadav.xyz/robots.txt`
   - `https://yashyadav.xyz/sitemap.xml`
   - `https://yashyadav.xyz/og-image.png`

## Google Search Console

1. Open https://search.google.com/search-console/
2. Add a **Domain** property for `yashyadav.xyz`.
3. Verify it using the DNS TXT record Google provides. Add that exact record at your DNS provider; do not guess the value.
4. Submit `https://yashyadav.xyz/sitemap.xml`.
5. Use URL Inspection for `https://yashyadav.xyz/` and request indexing after the live test succeeds.
6. Review Page indexing and Enhancements reports over the following weeks.

## Validation

- Rich Results Test: https://search.google.com/test/rich-results
- Schema Markup Validator: https://validator.schema.org/
- PageSpeed Insights: https://pagespeed.web.dev/
- Google Search Console URL Inspection: https://support.google.com/webmasters/answer/9012289

The Person schema helps search engines disambiguate the site owner, but does not guarantee a Knowledge Panel or a first-place ranking. Google chooses whether and when to show those features.

## Important technical note

This project is a client-rendered React + Vite single-page app. The metadata and JSON-LD are present in the initial HTML response, which is an improvement over adding them only after React starts. Most of the portfolio's main body text is still rendered by React. For stronger crawler resilience and reliable social previews on every route, consider pre-rendering the homepage or moving to a framework with static rendering if the site later grows beyond this single-page portfolio.

## Content accuracy

Keep the same full name and the same canonical domain across LinkedIn, GitHub, résumé PDFs, project READMEs and public profiles. Only add credentials, awards, dates, locations or performance claims that can be independently substantiated.
