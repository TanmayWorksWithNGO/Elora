# ÉLORA — Elegance Beyond Eternity

> *More than Jewellery. A Feeling.*

ÉLORA is a premium luxury jewellery e-commerce front end designed as an exclusive international jewellery house rather than a conventional online catalogue. It opens with a cinematic five-chapter brand introduction, then leads into a fully working shopping experience: four collections, 32 products, Quick View, wishlist, a sliding cart drawer, filtering, sorting, search and a demonstration checkout.

The whole site is a single, self-contained `index.html` file built with plain HTML, CSS and JavaScript. There is no framework, no build step and no backend.

---

## Table of Contents

1. [Design Direction](#design-direction)
2. [Visitor Journey](#visitor-journey)
3. [Features](#features)
4. [Cinematic Introduction](#cinematic-introduction)
5. [Dashboard](#dashboard)
6. [Collections and Catalogue](#collections-and-catalogue)
7. [Shopping Interactions](#shopping-interactions)
8. [Responsive Design](#responsive-design)
9. [Animation Language](#animation-language)
10. [Typography and Colour](#typography-and-colour)
11. [Project Structure](#project-structure)
12. [Getting Started](#getting-started)
13. [Deployment](#deployment)
14. [Customisation](#customisation)
15. [Data and Storage](#data-and-storage)
16. [Accessibility and Performance](#accessibility-and-performance)
17. [Browser Support](#browser-support)
18. [Known Limitations](#known-limitations)
19. [Image Credits and Licensing](#image-credits-and-licensing)

---

## Design Direction

ÉLORA follows a **Midnight Luxury** aesthetic that blends two ideas:

**Editorial Atelier**
- High-fashion, magazine-inspired layouts
- Large editorial photographs and carefully placed typography
- Generous whitespace and balanced, symmetrical compositions

**Cinematic Maison**
- Immersive photography on deep black and charcoal backgrounds
- Dark bronze and champagne-gold accents
- Slow, restrained transitions and atmospheric sections

The result is intended to feel like a luxury fashion house and an exclusive jewellery showroom, not a standard storefront template.

---

## Visitor Journey

```
Opening hero  →  Four introduction chapters  →  Dashboard
      →  Jewellery category  →  Product catalogue
      →  Quick View / Wishlist / Cart  →  Visual checkout
```

Clicking **ENTER ÉLORA** on the final chapter goes straight to the dashboard. There is no sign-up screen, guest button or intermediate page.

---

## Features

| Area | What is included |
| --- | --- |
| Introduction | Five cinematic chapters, slow image zoom, staggered text, crossfades, progress lines, previous/next arrows, swipe, keyboard arrows, Skip Introduction |
| Dashboard | Editorial banner, four category panels, new arrivals, journal, signature collection, craftsmanship story, bestsellers, campaign banner, newsletter, footer |
| Categories | Rings, Necklaces, Earrings, Bracelets, each with its own hero and eight products |
| Catalogue | 32 products with photograph, name, price, description, Add to Cart, wishlist heart and Quick View |
| Filtering | Metal filter chips per category (Yellow Gold, White Gold, Rose Gold) |
| Sorting | Featured, Newest, Price: Low to High, Price: High to Low |
| Search | Full-screen search overlay across name, category, metal and description |
| Quick View | Modal with large photograph, price, description, Add to Cart and wishlist |
| Wishlist | Animated heart, saved-items drawer, add to bag from the wishlist |
| Cart | Right-side sliding drawer with thumbnails, quantity controls, remove and subtotal |
| Checkout | Polished visual checkout with order summary and confirmation (no real payment) |
| Navigation | Centred logo, navigation on both sides, hamburger menu on small screens |

---

## Cinematic Introduction

The introduction is the signature experience. Each stage is a chapter of the brand identity.

| Stage | Heading | Content |
| --- | --- | --- |
| Opening hero | **ÉLORA** | *Elegance Beyond Eternity.* / More than Jewellery. A Feeling. / **Discover the Collection** |
| Chapter I | **Beyond the Ordinary.** | "Jewellery isn’t simply something you wear. It’s something you feel, remember and carry." |
| Chapter II | **Every Detail Matters.** | "A celebration of intricate details, brilliant stones and thoughtful design." |
| Chapter III | **Made to Be Remembered.** | Emotional high-fashion portrait |
| Chapter IV | **Enter the World of ÉLORA.** | Group portrait, **Enter ÉLORA →** button |

### Controls

- **Arrows:** two round buttons at the bottom corners move between chapters. The left arrow is dimmed on the first chapter and the right arrow on the last.
- **Progress lines:** a thin line per chapter fills while that chapter plays and stays filled once complete. They are decorative and do not capture taps.
- **Autoplay:** each chapter advances after seven seconds and stops on the final chapter.
- **Swipe and keyboard:** swipe left or right on touch devices, or use the arrow keys.
- **Skip Introduction:** available throughout.
- **Returning visitors:** once the introduction has been completed, it is skipped for the rest of that browser session.

### Motion

- Slow cinematic zoom on every photograph
- Staggered text fade-ins (eyebrow, heading, description, button)
- Crossfade between chapters
- Subtle pointer-based parallax on desktop
- The introduction fades and scales out into the dashboard

---

## Dashboard

The dashboard is a curated editorial homepage. It deliberately shows a small selection of products rather than all 32.

1. **Header:** large centred ÉLORA logo, Rings and Necklaces on the left, Earrings and Bracelets plus search, wishlist and bag icons on the right.
2. **Editorial banner:** "Elegance is never just seen. It is felt."
3. **Category panels:** four dimmed, low-contrast photographic panels with an elegant title and an "Explore" link, for example `EXPLORE RINGS →`.
4. **New arrivals:** four featured pieces.
5. **The Journal:** three fashion-inspired stories.
6. **The Signature Collection:** split editorial section.
7. **Crafted to Perfection:** brand storytelling with craftsmanship highlights.
8. **Bestsellers:** four most-loved pieces.
9. **Campaign banner:** "Discover Your ÉLORA".
10. **Newsletter and footer.**

---

## Collections and Catalogue

Each category has its own page (`#rings`, `#necklaces`, `#earrings`, `#bracelets`) with a full-width hero photograph, an editorial description and exactly eight products.

### Rings

| Product | Metal | Price |
| --- | --- | --- |
| Aurelia Twist Halo | White Gold | $4,850 |
| Solène Radiant Solitaire | White Gold | $7,400 |
| Maison Emerald Solitaire | Yellow Gold | $9,200 |
| Sovereign Eternity Band | Yellow Gold | $6,900 |
| Duchess Cushion Halo | Yellow Gold | $5,600 |
| Trinity Stack | Rose Gold | $8,300 |
| Étoile Eternity | White Gold | $3,900 |
| Éclat Trio | White Gold | $11,500 |

### Necklaces

| Product | Metal | Price |
| --- | --- | --- |
| Larmes Pear Pendant | Rose Gold | $4,200 |
| Fleur Pear Necklace | Rose Gold | $3,150 |
| Cascade Collar | White Gold | $18,900 |
| Lumière Tennis Pendant | White Gold | $2,750 |
| Laurier Leaf Necklace | Rose Gold | $4,650 |
| Rivière Emerald Pendant | White Gold | $6,300 |
| Aubade Vine Necklace | White Gold | $3,900 |
| Majesté Pavé Choker | White Gold | $9,800 |

### Earrings

| Product | Metal | Price |
| --- | --- | --- |
| Duo Pavé Drops | White Gold | $2,150 |
| Coussin Halo Drops | White Gold | $1,450 |
| Poire Halo Drops | White Gold | $5,900 |
| Rond Halo Drops | White Gold | $1,980 |
| Marguerite Drops | White Gold | $3,400 |
| Larme Cluster Hoops | White Gold | $2,900 |
| Solitaire Huggie Drops | White Gold | $1,750 |
| Orbite Halo Drops | White Gold | $2,650 |

### Bracelets

| Product | Metal | Price |
| --- | --- | --- |
| Souple Tennis Bangle | Yellow Gold | $3,800 |
| Sérénité Bangle | Yellow Gold | $6,200 |
| Rose Cuff Brillant | Rose Gold | $5,400 |
| Rivière Tennis Bracelet | Yellow Gold | $4,950 |
| Double Rang Bangle | Yellow Gold | $8,900 |
| Fil d’Or Flex Cuff | Yellow Gold | $3,450 |
| Ligne Open Cuff | Yellow Gold | $3,100 |
| Ardoise Flex Bracelet | Yellow Gold | $3,650 |

Product names, descriptions and prices are fictional and written for demonstration.

---

## Shopping Interactions

### Quick View
Opens an animated modal with a large photograph, category and metal, name, price, description, **Add to Cart** and a wishlist control. Close it with the × button, the Escape key or by clicking outside.

### Wishlist
Tapping the heart on any product saves it. The heart pops, the header counter updates and a short confirmation appears. The wishlist icon in the header opens a drawer of saved pieces, each with **Add to Bag** and **Remove**.

### Add to Cart
Adding a piece updates the bag counter immediately, plays a refined bag animation, flashes the button to **Added ✓** and shows a short confirmation message.

### Cart drawer
A right-side drawer slides in without leaving the page. It shows each item’s thumbnail, name and price, quantity controls (decreasing from one removes the item), a Remove option, the subtotal and a Checkout button. On mobile it fills the screen width.

### Checkout
A visual checkout with delivery and card fields, an order summary and a confirmation screen with a generated order number. **No payment is processed and no data is sent anywhere.**

### Search
The magnifier opens a full-width search panel. Results update as you type and open the matching product in Quick View.

---

## Responsive Design

The layouts are designed per screen size rather than simply scaled down.

| Screen | Behaviour |
| --- | --- |
| Desktop and laptop | Full navigation around the centred logo, four-column product grid, large editorial compositions, split layouts |
| Tablet (up to 1000px) | Compact navigation with hamburger menu, two-column product grid, two-by-two category panels, rebalanced typography |
| Phone, portrait (up to 720px) | Stacked editorial sections, two-column product cards, touch-friendly controls, full-width cart drawer |
| Phone, landscape and short screens | Reduced type scale and tighter spacing so nothing overlaps |

### Introduction on phones
On portrait phones the photograph sits in the upper part of the screen and the text below it, so text never covers faces. Each photograph has its own crop position (for example the model portraits are centred on the face) and the necklace and group photographs are shown in full with a soft blurred fill instead of being cropped. Notched devices are supported through safe-area insets.

---

## Animation Language

- Smooth fade and slide page transitions between routes
- Slow image zoom on hover for products, panels and editorial frames
- Scroll-triggered reveals with gentle staggering across rows
- Animated underline on navigation links
- Refined button hover effects
- Heart pop animation, bag bounce and counter animation
- Smooth cart drawer, menu, search and modal transitions
- Cinematic introduction effects described above

Animations avoid bouncing, spinning and flashing. If a visitor’s device is set to **reduce motion**, nearly all animation and transition durations are shortened to a minimum.

---

## Typography and Colour

**Typefaces** (loaded from Google Fonts, with serif and sans-serif fallbacks):

- **Cormorant Garamond:** high-contrast serif for headings and editorial statements
- **Jost:** clean sans-serif for navigation, product details and supporting text

**Palette** (CSS custom properties on `:root`):

| Variable | Value | Use |
| --- | --- | --- |
| `--bg` | `#0b0907` | Page background |
| `--bg2` | `#15110d` | Drawers, modals, footer |
| `--ink` | `#f3ebdd` | Primary text |
| `--mut` | `#b4a58d` | Secondary text |
| `--gold` | `#dcc08d` | Champagne-gold accent |
| `--bronze` | `#8d6a3f` | Dark bronze accent |
| `--line` | `rgba(220,192,141,.22)` | Fine borders |

---

## Project Structure

The project is intentionally minimal:

```
.
├── index.html     # The complete site: markup, styles, scripts and embedded images
└── README.md
```

Inside `index.html`:

| Section | Purpose |
| --- | --- |
| `<style>` | All styling, organised as Introduction, App shell, Overlays and responsive media queries |
| `const IMG` | Photographs stored as JPEG data URIs, keyed by name |
| `const RAW` | The product catalogue as a compact array |
| `const C` | Category titles, hero crop positions and descriptions |
| `const SL` | Introduction slide content and per-slide image crops |
| Rendering functions | `homeHTML()`, `catHTML()`, `card()`, `fillGrid()` |
| Interaction functions | `addToCart()`, `toggleWish()`, `renderDrawer()`, `quickView()`, `checkout()`, `search()` |
| Routing | `route()` renders a page based on `location.hash` |
| Events | A single delegated click handler driven by `data-act` attributes |

### Routes

| Hash | Page |
| --- | --- |
| `#home` (or none) | Dashboard |
| `#rings` | Rings |
| `#necklaces` | Necklaces |
| `#earrings` | Earrings |
| `#bracelets` | Bracelets |

---

## Getting Started

No installation is required.

**Option 1 — open the file**

Double-click `index.html` to open it in a modern browser.

**Option 2 — serve it locally**

```bash
# Python
python3 -m http.server 8080

# or Node
npx serve .
```

Then open `http://localhost:8080`.

An internet connection is only needed to load the Google Fonts. Without it the site falls back to system serif and sans-serif fonts.

---

## Deployment

Because the site is a single static file, it can be hosted anywhere:

- **Netlify:** drag and drop the folder onto the Netlify dashboard
- **Vercel:** import the repository, framework preset “Other”, no build command
- **GitHub Pages:** push to a repository, then enable Pages from the main branch
- **Cloudflare Pages** or any static web host

---

## Customisation

### Replace a photograph
Each photograph is stored in the `IMG` object under a key. Replace the value with your own JPEG data URI (or a normal image URL) and keep the key.

| Key | Used for |
| --- | --- |
| `i0` | Introduction opening hero |
| `i1` | Chapter I, necklace |
| `i2` | Chapter II, ring |
| `i3` | Chapter III, portrait |
| `i4` | Chapter IV, group portrait |
| `h_rings`, `h_necklaces`, `h_earrings`, `h_bracelets` | Category page heroes |
| `c_rings`, `c_necklaces`, `c_earrings`, `c_bracelets` | Dashboard category panels |
| `p1` to `p32` | Product photographs (Rings 1–8, Necklaces 9–16, Earrings 17–24, Bracelets 25–32) |
| `ed1`, `ed2` | Editorial banner and signature collection |
| `craft` | Craftsmanship section |
| `j1`, `j2`, `j3` | Journal stories |
| `camp` | Campaign banner |

### Edit products
Each product is one row in `RAW`:

```js
['rings', 'Aurelia Twist Halo', 4850, 'White Gold', 'Emerald-cut diamond in a pavé halo on a twisted band.']
//  category, name, price, metal, description
```

Keep eight products per category and the order (Rings, Necklaces, Earrings, Bracelets) so the image keys `p1` to `p32` still match.

### Change the look
Edit the CSS variables on `:root` to change the palette, and the `--serif` and `--sans` variables to change typefaces.

### Change the introduction
Edit the `SL` array. Each slide has an image key (`k`), a desktop crop position (`pos`), a phone crop position (`mpos`), a phone fit mode (`fit`, either `cover` or `contain`) and its text markup (`h`). Autoplay timing is the `7000` value in `show()` and the `7s` duration of the `fill` animation.

---

## Data and Storage

| Key | Storage | Contents |
| --- | --- | --- |
| `elora-cart` | `localStorage` | Cart items and quantities |
| `elora-wish` | `localStorage` | Wishlist product ids |
| `elora-seen` | `sessionStorage` | Whether the introduction has been completed in this session |

All storage access is wrapped in `try/catch`, so the site still works when storage is unavailable (for example in some private browsing modes). Nothing is sent to a server.

---

## Accessibility and Performance

- Icon buttons carry `aria-label` text
- Product images have descriptive `alt` text
- Visible focus styling on form fields and the Escape key closes overlays
- `prefers-reduced-motion` support
- Readable contrast for body text against dark backgrounds
- Images are compressed, lazy-loaded and decoded asynchronously
- Animations use `transform` and `opacity` to stay smooth on mobile
- Safe-area insets for notched phones

---

## Browser Support

Designed for current versions of Chrome, Edge, Safari and Firefox on desktop, iOS and Android. It uses modern CSS (grid, custom properties, `aspect-ratio`, `backdrop-filter`) and ES2020 JavaScript (optional chaining, nullish coalescing).

---

## Known Limitations

- **Demonstration checkout:** there is no payment gateway, inventory or order backend.
- **Single file:** the photographs are embedded, so `index.html` is roughly 3 MB. For a production site, move images to separate optimised files or a CDN.
- **Product photographs:** some product images have light studio backgrounds and are displayed on an ivory card to keep the grid consistent.
- **Fonts:** typography relies on Google Fonts when online.

---

## Image Credits and Licensing

The photographs in this project were supplied by the project owner for the ÉLORA concept. Several appear to be professional campaign or editorial images. **Before using the site publicly or commercially, confirm that you hold the rights to every photograph, or replace them with licensed or original imagery.**

Product names, descriptions and prices are fictional. ÉLORA is a demonstration brand.

---

<p align="center"><strong>ÉLORA</strong><br><em>Elegance Beyond Eternity.</em></p>
 
