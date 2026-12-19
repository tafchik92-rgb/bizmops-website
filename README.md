# Bizmops website

Static site for [bizmops.com](https://bizmops.com). Plain HTML, no build step.

- `public/index.html` - the home page
- `public/assets/hero.jpg` - hero background photo
- `public/favicon.svg` - browser tab icon
- `wrangler.jsonc` - tells Cloudflare to serve the `public` folder

Hosted on Cloudflare (Workers static assets). Every push to `main` redeploys the site.
