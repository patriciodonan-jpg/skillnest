# SkillNest

An animated shop page for affiliate courses. Visitors can view details, save courses to a cart and buy through affiliate links. Payment happens on the seller's website.

## Files
- `index.html`: the whole website (design and code)
- `README.md`: this guide
- `img/`: drawn pictures for courses that have no promo image
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: make the site installable as an app

## Put it online
1. Create a GitHub repository, for example `skillnest`.
2. Upload all the files and commit.
3. In Vercel, choose **Add New > Project**, import the repository and click **Deploy**.

After that, each commit to the main branch updates the site.

## Make changes
Open `index.html` on GitHub, click the pencil icon, edit and commit.

**WhatsApp number:** find `const WHATSAPP` and change the digits inside the quotes (country code first, digits only).

**Products:** find `const P=[`. Each product has, in this order: name, price in US dollars, description, link, picture and an optional list of contents. Keep the quotes and commas.

## Check after deploying
- Each **Buy now** button opens the right product.
- Product pictures load.
- The cart adds and removes items.
- The WhatsApp button opens your chat.
- **Install app** adds SkillNest to the phone's home screen.
