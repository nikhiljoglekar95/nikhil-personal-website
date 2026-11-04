# Nikhil Joglekar — Editorial personal website v2

Astro website for a personal publication on privacy, AI and technology. Designed for GitHub + Cloudflare Pages.

## What's changed
- More ambitious editorial homepage with publication-inspired typography, custom abstract monogram illustration, and topic-led sections.
- Navigation: Home, About, Writing (`/insights` route retained), Now, and Connect.
- New `/now` page: update regularly with genuine current interests.
- Connect page intentionally avoids soliciting clients or consulting projects; LinkedIn-only primary contact.
- Existing draft articles remain unpublished, and the Resources page remains accessible at `/resources` and from the footer.
- Existing colors, Astro content collection, SEO and deployment architecture retained.

## IMPORTANT: Update your LinkedIn URL
Open `src/config/site.js`, and replace `linkedin: ''` with your public LinkedIn profile URL. The link stays disabled until configured. Set the `url` field to your custom domain once attached; the initial `pages.dev` URL is preconfigured.

## How to update an existing GitHub repository
1. Download and extract the ZIP.
2. In GitHub, replace the contents of your existing `src` folder with this project's `src` folder (including new `src/pages/now.astro`). Replace `README.md` as well. The `public` folder and root configuration may stay unchanged.
3. GitHub's website file uploader does not always overwrite duplicate files cleanly. For a reliable workflow, clone your repository with GitHub Desktop, replace the local files, and commit/push to `main`. You can also edit each modified file using the GitHub web editor. For many changes, GitHub Desktop is easier.
4. Cloudflare Pages builds automatically from `main`; review the deployment status before treating the update as live.

## File map
- Home: `src/pages/index.astro`
- About: `src/pages/about.astro`
- Writing: `src/pages/insights/index.astro`
- Individual articles: `src/content/insights/*.md` (unpublished until draft: false)
- Now: `src/pages/now.astro`
- Resources (still available): `src/pages/resources.astro`
- Connect: `src/pages/contact.astro`
- Global identity, URL, LinkedIn: `src/config/site.js`
- Navigation/footer/metadata: `src/layouts/Base.astro`
- Design: `src/styles/global.css`

## Build (Astro)
Install Node.js 22, then run `npm install` and `npm run build`. Cloudflare Pages settings: build command `npm run build`, output `dist`, branch `main`. No backend required. Review any build errors before publishing.

## Editorial integrity
This is an independent personal website. Review all content for accuracy and employer confidentiality obligations. The website explicitly says its content is personal opinion, not legal advice or professional solicitation. No employer, client, testimonial or service offer is invented.
