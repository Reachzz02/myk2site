# KOI Thé Cambodia — Step-by-Step AI Production Guide

Use this guide inside **Google Antigravity IDE** to build your high-quality, multi-file KOI Thé Cambodia concept website one step at a time. Breaking the build into 5 focused phases ensures cleaner code, better responsive design, and consistent, realistic product photography.

---

## 1. Project Folder Structure

Set up your workspace folder to match this structure before running the prompts:

```text
koi-the-cambodia-website/
├── index.html
├── styles.css
├── script.js
├── README.txt
└── assets/
    ├── koi-drinks-reference.webp      (Your main hero/product reference photo)
    └── images/
        ├── golden-bubble-milk-tea.webp
        ├── black-tea-macchiato.webp
        ├── brown-sugar-fresh-milk.webp
        ├── jumbo-golden-green-tea.webp
        ├── uji-matcha-latte.webp
        ├── taro-q-milk-tea.webp
        ├── yakult-green-tea.webp
        ├── ovaltine-macchiato.webp
        ├── honey-green-tea.webp
        ├── koi-cafe-macchiato.webp
        ├── story-tea-craft.webp
        └── store-phnom-penh-cafe.webp
```

---

## Phase 1: Prepare & Generate High-Quality KOI Photos

If you already have real photos, rename them to match the list above and drop them into `assets/images/`. If you need AI-generated realistic photos to fill any missing slots, use these prompts so every image shares the same warm café lighting and style:

- **Hero Banner Photo** *(if not using `assets/koi-drinks-reference.webp`)*:
  > Commercial food photography of an iced Golden Bubble Milk Tea in a clear plastic cup with translucent golden tapioca pearls, condensation droplets, fresh green tea leaves beside the cup, resting on a warm light-oak wooden café counter. Soft natural morning sunlight, blurred modern minimalist Asian tea café interior in the background, warm cream and amber color palette, ultra-sharp 8k, shot on 85mm lens.

- **Individual Drink Cards (Template — swap `[DRINK NAME]` and `[DETAILS]`):**
  > Clean studio product photography of `[DRINK NAME]` (`[DETAILS]`) in a clear sealed bubble tea cup, centered on a warm cream `#FAF6F0` background with soft natural side lighting and subtle shadow, appetizing condensation, photorealistic commercial menu style, 1:1 square aspect ratio.

- **Our Story / Craft Photo (`story-tea-craft.webp`):**
  > Editorial lifestyle photograph of a barista pouring freshly brewed amber tea over ice and golden boba pearls in a warm, sunlit modern tea bar in Phnom Penh, shallow depth of field, warm wood and cream tones, authentic and inviting.

---

## Phase 2: Build the Design System & Page Skeleton

Copy and paste this prompt into **Antigravity** first (attach the homepage mockup image for visual reference):

```text
Step 1 of 4: Set up the foundation in `index.html` and `styles.css`.

Requirements:
1. Create a clean, semantic HTML5 structure in `index.html` with SEO metadata:
   - Page title, meta description, canonical placeholder, Open Graph tags, and JSON-LD Organization schema with Cambodia service area.
   - Load Google Fonts: `Playfair Display` (headings), `Plus Jakarta Sans` (UI/body), `Noto Sans Khmer` (Khmer text), and `Dancing Script` (eyebrow tagline).
2. In `styles.css`, define CSS custom properties for the warm café palette:
   - Cream background `#FAF6F0`, soft beige `#F3ECE1`, white cards `#FFFFFF`, espresso text `#1E1915`, muted brown `#6B5E53`, KOI gold `#C8922A`, gold hover `#B07D1E`.
3. Build the sticky header navigation bar:
   - Left: KOI Thé CAMBODIA brand mark.
   - Center: 7 navigation links (Home, Our Menu, Our Story, Store Locator, KOI Rewards, Promotions, Contact).
   - Right: `EN | ខ្មែរ` toggle, Search icon, Shopping Bag icon with live counter badge, golden `ORDER ONLINE` button, and mobile hamburger button.
4. Build the footer with quick links and the disclaimer banner:
   "Student Concept Proposal — For Demonstration Purposes Only. Not an official KOI Thé Cambodia website."

Keep CSS modular, clean, and fully responsive. Do not add placeholder cartoon SVGs for drinks.
```

---

## Phase 3: Build All 7 Pages with Real Photography

Once Phase 2 looks good, run this prompt in **Antigravity**:

```text
Step 2 of 4: Implement all 7 page sections inside `index.html` and style them in `styles.css`.

Use real photography from `assets/koi-drinks-reference.webp` (for the Hero) and `assets/images/*.webp` (for drink cards, story, and store visuals). Add clean `object-fit: cover` framing and a graceful fallback style if an image is missing.

Build these 7 sections with smooth active-page transitions:
1. Home:
   - Split hero with script tagline ("Your Daily Best"), Playfair Display headline ("Crafting Joy in Every Sip — KOI Thé Cambodia"), Phnom Penh & Siem Reap subcopy, dual buttons (EXPLORE OUR MENU, FIND A STORE), "15+ Locations" badge, and hero photo on the right.
   - 4-column Quick Order signature drink row with real photos, short descriptions, Sweetness/Ice tags, and Quick Order trigger.
   - Trust strip ("The KOI Experience — Handcrafted Golden Bubbles, Brewed Fresh Daily") with 3 feature pills.
2. Our Menu:
   - Category filter pills (All, Milk Tea, Macchiato, Flavored Tea, Fresh Milk, Café & Matcha) + live search bar.
   - 10 signature drinks with real photos, descriptions, and USD pricing.
3. Our Story:
   - Brand craft banner, 4-milestone timeline (Taiwan to Cambodia), and 3 Pillars of KOI Quality.
4. Store Locator:
   - City filter (All, Phnom Penh, Siem Reap), branch search, 7 Cambodia branches (BKK1, AEON 1, AEON Sen Sok, Exchange Square, Toul Kork, Chip Mong 271, Siem Reap Old Market), and an interactive map panel.
5. KOI Rewards:
   - Digital membership card preview, 3-tier comparison (Classic, Silver, Gold), and 3-step How It Works.
6. Promotions:
   - 2 featured promo banners + 4 active promo cards with copyable codes (`KOIGOLD10`, `KHQR2026`, `STUDENT15`, `BKK1FREE`).
7. Contact & Careers:
   - Cambodia HQ details, social placeholders, interactive inquiry form with confirmation state, and a Careers at KOI highlight.
```

---

## Phase 4: Wire Up Interactive JavaScript (`script.js`)

Run this prompt next to make every button, modal, and cart feature work:

```text
Step 3 of 4: Write clean, modular JavaScript in `script.js` to power all interactive features:

1. SPA Page Navigation:
   - Clicking any header, mobile drawer, or footer link switches the active page smoothly and scrolls to the top.
2. Bilingual Switcher (`EN | ខ្មែរ`):
   - Translate navigation links, hero headline/subcopy, page titles, and primary CTA buttons between English and natural Khmer.
3. Menu Filtering & Drink Customizer Modal:
   - Live category + search filtering on the Menu page.
   - Clicking "Quick Order" or "Customize & Order" opens a modal to choose Size (M / L +$0.60), Sweetness (0%–100%), Ice Level, and Toppings (+$0.50 each) with live price calculation.
4. Slide-Over Shopping Bag Drawer:
   - Add/remove drinks, adjust quantities, select a Cambodia pickup branch, apply promo codes (`KOIGOLD10` for 10% off), and display live totals in both USD and KHR (`1 USD = 4,100 ៛`).
   - "Place Demo Order" generates a random confirmation number (e.g. `#KOI-4821`).
5. Store Locator & Utilities:
   - Clicking a branch card or map pin highlights the selected store and allows "Order from Store" to pre-select that pickup branch.
   - Copy-to-clipboard promo buttons, contact form validation, and toast notifications.
```

---

## Phase 5: Final Polish & Quality Assurance

Run this final prompt in **Antigravity** before presenting or publishing your project:

```text
Step 4 of 4: Review and polish the entire project for production quality.

Please verify:
1. All image paths in `index.html` and `script.js` match the files in `assets/` and `assets/images/`, with descriptive `alt` text and no broken links.
2. Zero console errors when navigating all 7 pages, customizing drinks, switching EN/ខ្មែរ, and placing a demo order.
3. Responsive layout works cleanly at 375px (mobile), 768px (tablet), and 1440px (desktop), including the mobile navigation drawer.
4. Update `README.txt` to list all final files and image assets.
