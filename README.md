# Polvilho · Pão de Queijo Orders

Online order page for **Polvilho**, a Brazilian pão de queijo (cheese bread) business in Mississauga, Ontario, Canada.

**Live page:** https://polvilho-ca.github.io/polvilho-orders/

Customers choose fresh baked or frozen pão de queijo, pick a pickup date and time, and send their order by WhatsApp, Instagram DM or Facebook Marketplace. Pickup only.

## Follow Polvilho

- Instagram: [@polvilho_cafe](https://www.instagram.com/polvilho_cafe/)
- TikTok: [@polvilho.ca](https://www.tiktok.com/@polvilho.ca)
- Facebook: [Marketplace listing](https://www.facebook.com/marketplace/item/2255944961615025/)

## Files

| File | What it does |
|---|---|
| `index.html` | The whole order page (design, logic and embedded images in one file) |
| `preview.jpg` | 1200 × 630 px image shown when the link is shared (WhatsApp, Instagram, Facebook) |
| `favicon.ico`, `favicon.png` | Icon on the browser tab |
| `apple-touch-icon.png` | Icon when the page is added to an iPhone home screen |
| `README.md` | This file |

All files must stay in the same folder (the repo root).

## Changing prices, items and pickup rules

Open `index.html` and find the block marked `// ---- Edit these ----`:

```js
var CONFIG = {
  whatsapp: "...",           // digits only, with country code
  minNoticeHours: 1,         // minimum notice before pickup
  closedDays: [],            // days with no pickup: 0=Sun ... 6=Sat
  items: [
    {id:"b6", name:"Fresh baked · 6 pieces", note:"Ready to eat", price:10},
    {id:"f6", name:"Frozen · 6 pieces", note:"Bake at home", price:10}
  ]
};
```

- **Price:** change the `price` number (CAD).
- **No pickup on certain days:** add day numbers to `closedDays`, for example `[0, 1]` closes Sunday and Monday.
- **Minimum notice:** change `minNoticeHours`.
- **New product:** copy one `{id:..., name:..., note:..., price:...}` line, give it a **unique** `id`, and add a comma between items.

Note: the order summary currently counts 6 pieces per item. If you add a product with a different piece count, the code that builds the order message needs to be updated too.

## Updating the site

1. Edit the file on GitHub (pencil icon) or upload the new version.
2. Click **Commit changes**.
3. Wait 1 to 2 minutes for GitHub Pages to publish.
4. Refresh the page. Use Ctrl + Shift + R (Windows) or Cmd + Shift + R (Mac) if you still see the old version.

Hosting is **GitHub Pages**, set under **Settings → Pages** and published from the main branch.

## Link previews (WhatsApp, Instagram, Facebook)

The preview card comes from the Open Graph tags near the top of `index.html` and the image `preview.jpg`.

- To change the preview image, replace `preview.jpg` (keep 1200 × 630 px, under 300 KB).
- WhatsApp and other apps **cache** previews. After a change, share the link with a new ending, such as `https://polvilho-ca.github.io/polvilho-orders/?v=2`. The page looks the same, but apps treat it as a new link and fetch the latest preview.
- Check what Facebook and Instagram see with the [Sharing Debugger](https://developers.facebook.com/tools/debug) and click **Scrape Again**.

## Notes

- The logo and photo are embedded inside `index.html`, so the page is a single file of roughly 250 KB.
- Allergens shown on the page: **eggs and milk**. Keep this line up to date if the recipe changes.
- Baking instructions on the page: air fryer 175 °C for 13 minutes, oven 205 °C for 30 minutes.

© Polvilho. All rights reserved.
