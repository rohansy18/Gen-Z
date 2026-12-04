# GENZ — Premium Streetwear Store

Static React storefront, ready for GitHub Pages. No build step.

## Deploy
1. Create a GitHub repo and upload **everything in this folder** (including the hidden `.github` and `.nojekyll`) to the `main` branch.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Push. The included workflow publishes the site at `https://<user>.github.io/<repo>/`.

All paths are relative, so it works under `/<repo>/` and on a custom domain. Navigation uses `#` routes, so refreshing never 404s.

## Adding images (no code, no paths)
Put images in the `assets/` folder with the right **file name**. On every push the workflow lists the folder, and the site picks them up. Any of `.jpg .jpeg .png .webp .avif` works, and name case does not matter. Anything missing falls back to the built-in artwork.

| What | File name |
|---|---|
| Product photo | slug of the product name, e.g. `genz-motorsport-hoodie.jpg` |
| Product 2nd view (optional) | same name + `-2`, e.g. `genz-motorsport-hoodie-2.jpg` |
| Hero slides | `hero-1`, `hero-2`, `hero-3` |
| Collection cards | `collection-anime`, `collection-automotive`, `collection-premium` |
| Promo banners | `banner-1`, `banner-2`, `banner-3` |
| Lookbook | `lookbook-1` … `lookbook-6` |
| Brand story | `story` |

Product slugs: `genz-classic-textured-shirt`, `genz-motorsport-hoodie`, `genz-midnight-speed-tee`, `tokyo-anime-oversized-tee`, `dark-matter-hoodie`, `jdm-street-culture-tee`, `genz-essential-black-tee`, `manga-revolution-hoodie`.

Tips: portrait 4:5 for products, 1600px wide max for hero/banners, keep files under about 200 KB (WebP is smallest).
If you use "Deploy from a branch" instead of Actions, run `python3 tools/make-manifest.py` and commit `assets/manifest.json` after adding images.

## Edit products
Products, prices, sizes and colours are the `P` array in `js/app.js`. Renaming a product changes its image file name.

## Preview locally
`python3 -m http.server` in this folder, then open http://localhost:8000

## Notes
- Checkout is **not** connected to any payment gateway. Add Razorpay/Stripe in the cart's checkout button.
- Newsletter and contact forms are demo-only until connected to a service.
- The Motorsport Hoodie photo shows BMW branding. Replace it with your own artwork before launch.
- Tailwind runs from its CDN. For maximum speed, later swap it for compiled CSS.
