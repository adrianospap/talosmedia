# TALOS Digital Media

One-page agency website (Greek default, EN switch). Single file: `index.html`.

- Hosting: Netlify (site `talosmedia`), deploys straight from this repo, no build step.
- Content and images: Supabase (`site_content` table, `talos-images` bucket), edited through the admin panel at `/#admin`.
- Contact form: Netlify Forms.
- Motion: GSAP + ScrollTrigger; optional Lenis smooth scroll and Three.js hero (loaded from CDN, the site works without them).
- Add `?plain` to the URL to turn off the 3D hero, smooth scroll and tilt for comparison.
