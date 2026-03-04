---
sync:
  type: doc
  layer: Website — Retail & Product Showcase
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Build Retail & Product Showcase Website

**Goal:** A complete, deployed retail showcase website with all sections — hero, featured products, product categories, brand story, newsletter, contact & social. Mobile-first, semantic HTML, performance-optimised.

**PRD Reference:** `docs/01-planning/product-requirements/website-retail-prd.md`

---

## Build Path Detection

Detect your environment:

- **IDE Path** (Claude Code, Cursor, Codex) — you have filesystem access, can create files, run dev servers
- **Conversational Path** (Claude Desktop, Host Direct) — you have MCP tools, build in conversation, deploy via `host_app_upload`

Both paths produce the same output — a deployed website. Follow the instructions for your environment below.

---

## IDE Path

### 1. Project Setup

Create a single-page website project:

```
website-retail/
├── index.html          # Main page with all sections
├── styles.css          # All styles (mobile-first)
├── script.js           # Minimal JS (smooth scroll, mobile menu toggle, newsletter form)
└── assets/             # Images and icons
    ├── hero.jpg            # Hero banner image (lifestyle shot or product flat-lay)
    ├── products/           # Product images (optimised WebP/JPG, consistent aspect ratios)
    ├── categories/         # Category images (lifestyle or collection shots)
    ├── brand/              # Brand story images (founder, workshop, process)
    ├── favicon.svg         # Brand icon or monogram
    └── og-image.jpg        # Social sharing image (1200x630)
```

### 2. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Brand Name] — [what you sell]. [One-line USP]. Shop online or visit us in [city].">
  <title>[Brand Name] — [Tagline]</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <meta property="og:title" content="[Brand Name] — [Tagline]">
  <meta property="og:description" content="[One-line description of the brand and products]">
  <meta property="og:image" content="assets/og-image.jpg">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">

  <!-- Structured Data: Organization + Product -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "[Brand Name]",
    "url": "[Website URL]",
    "logo": "[Logo URL]",
    "description": "[Brand description]",
    "sameAs": [
      "https://instagram.com/[handle]",
      "https://facebook.com/[handle]",
      "https://tiktok.com/@[handle]"
    ],
    "contactPoint": {
      "@type": "ContactPoint",
      "telephone": "[Phone Number]",
      "contactType": "customer service",
      "email": "[Email]"
    }
  }
  </script>
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "ItemList",
    "name": "Featured Products",
    "itemListElement": [
      {
        "@type": "ListItem",
        "position": 1,
        "item": {
          "@type": "Product",
          "name": "[Product Name]",
          "image": "[Product Image URL]",
          "description": "[Product description]",
          "offers": {
            "@type": "Offer",
            "price": "[Price]",
            "priceCurrency": "[AUD]",
            "availability": "https://schema.org/InStock",
            "url": "[Link to buy]"
          }
        }
      }
    ]
  }
  </script>
</head>
<body>
  <div id="announcement-bar" class="announcement-bar">
    <!-- Optional: Free shipping, sale, or promo message -->
    <p>[Free shipping on orders over $[X] | Use code [CODE] for [X]% off]</p>
  </div>
  <nav id="navbar"><!-- Sticky nav with logo + links + Shop Now CTA --></nav>
  <main>
    <section id="hero"><!-- Hero banner with brand statement and CTA --></section>
    <section id="featured"><!-- Featured products grid --></section>
    <section id="categories"><!-- Product category tiles --></section>
    <section id="story"><!-- Brand story --></section>
    <section id="newsletter"><!-- Newsletter signup --></section>
    <section id="contact"><!-- Contact info, store location, social links --></section>
  </main>
  <footer><!-- Links, social, legal --></footer>
  <script src="script.js"></script>
</body>
</html>
```

### 3. Build Sections

#### 3.1 Announcement Bar

A thin bar at the very top of the page with a promotional message. Common in retail — free shipping thresholds, sale announcements, or discount codes.

```html
<div id="announcement-bar" class="announcement-bar">
  <p>[Free shipping on orders over $99] &nbsp;|&nbsp; <a href="#featured">Shop now</a></p>
  <button class="announcement-close" aria-label="Close announcement">&times;</button>
</div>
```

- Full-width, contrasting background colour (accent or primary).
- Small text, centred. Dismissible with a close button.
- On close, JS hides it and adjusts the page offset.
- Optional — if the user does not have a promotion, skip this.

#### 3.2 Navigation

Sticky nav with the brand logo/name prominently displayed.

```html
<nav id="navbar" class="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">[Brand Name]</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger"></span>
    </button>
    <ul class="nav-links">
      <li><a href="#featured">Shop</a></li>
      <li><a href="#categories">Collections</a></li>
      <li><a href="#story">Our Story</a></li>
      <li><a href="#contact">Contact</a></li>
      <li class="nav-social">
        <a href="[instagram-url]" target="_blank" rel="noopener" aria-label="Instagram">
          <!-- Instagram SVG icon -->
        </a>
      </li>
      <li><a href="[shop-url]" class="nav-cta" target="_blank" rel="noopener">Shop Now</a></li>
    </ul>
  </div>
</nav>
```

- Clean, minimal nav. The brand name or logo is the hero element.
- Instagram icon in the nav (retail brands live on Instagram).
- "Shop Now" CTA links to the external store (Shopify, Etsy, etc.) or scrolls to the featured products section.
- On mobile, hamburger toggle opens a slide-down menu.

#### 3.3 Hero (`#hero`)

A full-width visual banner that sets the brand tone. This is about lifestyle and aspiration, not product specs.

```html
<section id="hero" class="hero">
  <div class="hero-overlay"></div>
  <div class="container hero-content">
    <p class="hero-eyebrow">[Season/Collection Name — e.g., "Autumn Collection 2026"]</p>
    <h1 class="hero-title">[Brand statement — e.g., "Handcrafted Leather Goods for the Modern Adventurer"]</h1>
    <p class="hero-subtitle">[One-line USP or tagline]</p>
    <div class="hero-actions">
      <a href="#featured" class="btn btn-primary">Shop the Collection</a>
      <a href="#story" class="btn btn-secondary">Our Story</a>
    </div>
  </div>
</section>
```

- Full viewport height with a lifestyle background image (product in context, flat-lay, or atmospheric brand shot).
- Dark overlay for text contrast.
- H1 is the brand statement — what you make and who it is for.
- Eyebrow text for the current collection or season (optional).
- Two CTAs: primary (Shop) and secondary (Our Story).

#### 3.4 Featured Products (`#featured`)

A curated grid of 3-6 hero products. These are the products the brand wants to highlight — bestsellers, new arrivals, or signature pieces.

```html
<section id="featured" class="featured">
  <div class="container">
    <h2 class="section-title">Featured</h2>
    <p class="section-subtitle">Our most loved pieces.</p>

    <div class="product-grid">
      <a href="[product-url]" class="product-card" target="_blank" rel="noopener">
        <div class="product-image-wrap">
          <img src="assets/products/product-1.jpg" alt="[Product Name] — [brief description]" loading="lazy">
          <span class="product-badge">New</span>
          <!-- Optional badges: "New", "Bestseller", "Sale" -->
        </div>
        <div class="product-info">
          <h3 class="product-name">[Product Name]</h3>
          <p class="product-description">[One-line description]</p>
          <p class="product-price">
            <span class="price-current">$[Price]</span>
            <!-- <span class="price-original">$[Original Price]</span> -->
          </p>
        </div>
      </a>
      <!-- Repeat for 3-6 products -->
    </div>

    <div class="featured-cta">
      <a href="[shop-url]" class="btn btn-outline" target="_blank" rel="noopener">View All Products</a>
    </div>
  </div>
</section>
```

- **Product cards**: Each card is a link to the product on the external store (Shopify, Etsy, etc.). Image, name, one-line description, and price.
- **Grid layout**: 1 column mobile (2 per row for small cards), 2 tablet, 3 desktop. Consistent image aspect ratios (4:5 portrait or 1:1 square).
- **Badges**: Optional "New", "Bestseller", or "Sale" badge in the top-left corner of the image.
- **Prices**: Show current price. If on sale, show original price with a strikethrough and the sale price.
- **"View All Products"** button links to the external store.

#### 3.5 Product Categories (`#categories`)

Category tiles with lifestyle images. These link to category pages on the external store or act as anchor navigation on the page.

```html
<section id="categories" class="categories">
  <div class="container">
    <h2 class="section-title">Collections</h2>

    <div class="category-grid">
      <a href="[category-url]" class="category-tile" target="_blank" rel="noopener">
        <div class="category-image-wrap">
          <img src="assets/categories/category-1.jpg" alt="[Category Name] collection" loading="lazy">
        </div>
        <div class="category-label">
          <h3>[Category Name]</h3>
          <span class="category-count">[X] products</span>
        </div>
      </a>
      <!-- Repeat for each category (3-6 categories) -->
    </div>
  </div>
</section>
```

- **Tile layout**: Large image tiles with a text overlay. 1 column mobile, 2 tablet, 3 desktop. Vary sizes for visual interest (first tile spans 2 columns on desktop).
- **Images**: Lifestyle photos that represent the category, not product cutouts. Warm, aspirational.
- **Hover effect**: Subtle zoom on the image and a slightly more opaque overlay.
- Each tile links to the corresponding category on the external store.

#### 3.6 Brand Story (`#story`)

Tell the brand's story. Why it exists, who makes it, what makes it different.

```html
<section id="story" class="story">
  <div class="container story-grid">
    <div class="story-content">
      <h2 class="section-title">Our Story</h2>
      <p class="story-text">[2-4 paragraphs about the brand — founding story, mission, what makes the products special, sourcing/craft, values]</p>

      <div class="story-values">
        <div class="value-item">
          <h3>[Value 1 — e.g., Handcrafted]</h3>
          <p>[Brief explanation]</p>
        </div>
        <div class="value-item">
          <h3>[Value 2 — e.g., Sustainable]</h3>
          <p>[Brief explanation]</p>
        </div>
        <div class="value-item">
          <h3>[Value 3 — e.g., Australian Made]</h3>
          <p>[Brief explanation]</p>
        </div>
      </div>
    </div>
    <div class="story-images">
      <img src="assets/brand/founder.jpg" alt="[Founder Name] in the workshop" loading="lazy" class="story-img-primary">
      <img src="assets/brand/process.jpg" alt="[Process — e.g., Hand-stitching leather]" loading="lazy" class="story-img-secondary">
    </div>
  </div>
</section>
```

- Two-column layout: text left, images right on desktop. Stacked on mobile.
- Brand values displayed as a small grid (2 or 3 items) — one word + brief explanation each.
- Images should show the people, the process, or the raw materials. Behind-the-scenes sells the story.
- This section differentiates the brand. It should feel personal and authentic.

#### 3.7 Newsletter Signup (`#newsletter`)

An email capture section with an incentive (discount, early access, etc.).

```html
<section id="newsletter" class="newsletter">
  <div class="container newsletter-content">
    <h2 class="section-title">[Join the [Brand] Community]</h2>
    <p class="newsletter-lead">[Get [X]% off your first order, plus early access to new collections and exclusive offers.]</p>

    <form class="newsletter-form" action="#" method="POST" novalidate>
      <div class="newsletter-input-group">
        <label for="newsletter-email" class="visually-hidden">Email address</label>
        <input type="email" id="newsletter-email" name="email" placeholder="Enter your email" required>
        <button type="submit" class="btn btn-primary">Subscribe</button>
      </div>
      <p class="newsletter-note">No spam. Unsubscribe anytime.</p>
      <span class="form-error" aria-live="polite"></span>
    </form>
  </div>
</section>
```

- Centred layout with a distinct background (primary colour with white text, or a full-width image background).
- Inline form: email input + submit button on the same row. On mobile, stack vertically.
- Clear incentive: "Get 10% off" or "Early access to new collections".
- "No spam" reassurance below the form.
- Add a `TODO` comment noting this needs a backend (Mailchimp, ConvertKit, etc.) or form service.

#### 3.8 Contact & Social (`#contact`)

Contact information, physical store details (if applicable), and social media links.

```html
<section id="contact" class="contact">
  <div class="container contact-grid">
    <div class="contact-info">
      <h2 class="section-title">Get in Touch</h2>

      <div class="contact-detail">
        <h3>Email</h3>
        <a href="mailto:[email]">[hello@brandname.com]</a>
      </div>

      <div class="contact-detail">
        <h3>Phone</h3>
        <a href="tel:[phone]">[Formatted Phone Number]</a>
      </div>

      <!-- Physical store (optional) -->
      <div class="contact-detail">
        <h3>Visit Our Store</h3>
        <address>
          <p>[Street Address]</p>
          <p>[City, State Postcode]</p>
        </address>
        <p class="store-hours">[Mon-Sat 10am-5pm | Sun 11am-4pm]</p>
        <a href="https://maps.google.com/?q=[encoded address]" class="directions-link" target="_blank" rel="noopener">Get Directions</a>
      </div>

      <!-- Where to buy online -->
      <div class="contact-detail">
        <h3>Shop Online</h3>
        <div class="shop-links">
          <a href="[shopify-url]" target="_blank" rel="noopener" class="shop-link">Shopify Store</a>
          <a href="[etsy-url]" target="_blank" rel="noopener" class="shop-link">Etsy Store</a>
          <!-- Add any other channels -->
        </div>
      </div>
    </div>

    <div class="contact-social-panel">
      <h3>Follow Us</h3>
      <p class="social-lead">See our latest creations and behind-the-scenes.</p>

      <div class="social-grid">
        <a href="[instagram-url]" target="_blank" rel="noopener" class="social-link social-instagram">
          <!-- Instagram SVG icon -->
          <span>Instagram</span>
        </a>
        <a href="[facebook-url]" target="_blank" rel="noopener" class="social-link social-facebook">
          <!-- Facebook SVG icon -->
          <span>Facebook</span>
        </a>
        <a href="[tiktok-url]" target="_blank" rel="noopener" class="social-link social-tiktok">
          <!-- TikTok SVG icon -->
          <span>TikTok</span>
        </a>
        <a href="[pinterest-url]" target="_blank" rel="noopener" class="social-link social-pinterest">
          <!-- Pinterest SVG icon -->
          <span>Pinterest</span>
        </a>
      </div>

      <!-- Instagram feed preview (optional) -->
      <div class="instagram-preview">
        <div class="insta-grid">
          <img src="assets/brand/insta-1.jpg" alt="Instagram post" loading="lazy">
          <img src="assets/brand/insta-2.jpg" alt="Instagram post" loading="lazy">
          <img src="assets/brand/insta-3.jpg" alt="Instagram post" loading="lazy">
          <img src="assets/brand/insta-4.jpg" alt="Instagram post" loading="lazy">
          <img src="assets/brand/insta-5.jpg" alt="Instagram post" loading="lazy">
          <img src="assets/brand/insta-6.jpg" alt="Instagram post" loading="lazy">
        </div>
        <a href="[instagram-url]" target="_blank" rel="noopener" class="instagram-follow">Follow @[handle]</a>
      </div>
    </div>
  </div>
</section>
```

- Two-column layout: contact info left, social right on desktop. Stacked on mobile.
- **Instagram is the primary social channel** for most retail brands — give it prominence. Include a mini-grid of recent Instagram photos if the user provides them.
- **Where to buy**: Clear links to external stores (Shopify, Etsy, Amazon, etc.). These are the actual conversion points.
- Physical store address + hours if applicable.
- Social links displayed as large, labelled buttons (not just tiny icons in a footer).

#### 3.9 Footer

```html
<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <p class="footer-name">[Brand Name]</p>
      <p class="footer-tagline">[Tagline]</p>
    </div>
    <div class="footer-links">
      <div class="footer-col">
        <h4>Shop</h4>
        <a href="[shop-url]" target="_blank" rel="noopener">All Products</a>
        <a href="[category-1-url]" target="_blank" rel="noopener">[Category 1]</a>
        <a href="[category-2-url]" target="_blank" rel="noopener">[Category 2]</a>
      </div>
      <div class="footer-col">
        <h4>Info</h4>
        <a href="#story">Our Story</a>
        <a href="#contact">Contact</a>
        <!-- <a href="#">Shipping & Returns</a> -->
      </div>
      <div class="footer-col">
        <h4>Follow</h4>
        <a href="[instagram-url]" target="_blank" rel="noopener">Instagram</a>
        <a href="[facebook-url]" target="_blank" rel="noopener">Facebook</a>
        <a href="[tiktok-url]" target="_blank" rel="noopener">TikTok</a>
      </div>
    </div>
    <div class="footer-legal">
      <p>&copy; [Year] [Brand Name]. All rights reserved.</p>
    </div>
  </div>
</footer>
```

### 4. CSS Architecture

Mobile-first with breakpoints at 768px and 1024px.

```css
/* ============================================
   Design Tokens
   ============================================ */
:root {
  /* Colours — Clean & Product-Forward */
  --color-primary: #111827;         /* Near-black */
  --color-background: #ffffff;      /* Pure white */
  --color-surface: #f9fafb;         /* Off-white */
  --color-text: #111827;            /* Near-black */
  --color-text-muted: #6b7280;      /* Grey-500 */
  --color-accent: #111827;          /* Same as primary — retail is product-led, not accent-led */
  --color-accent-hover: #374151;
  --color-accent-brand: #[user-chosen]; /* Brand accent — used sparingly */
  --color-hero-overlay: rgba(0, 0, 0, 0.35);
  --color-border: #e5e7eb;
  --color-white: #ffffff;
  --color-sale: #dc2626;            /* Red for sale prices */
  --color-badge-new: #059669;       /* Green for "New" badges */
  --color-badge-sale: #dc2626;      /* Red for "Sale" badges */
  --color-badge-best: #2563eb;      /* Blue for "Bestseller" badges */

  /* Typography — Modern & Clean */
  --font-heading: 'Manrope', system-ui, sans-serif;
  --font-body: 'DM Sans', system-ui, sans-serif;

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  --space-section: 8rem;

  /* Sizing */
  --container-max: 1200px;
  --nav-height: 64px;
  --border-radius: 8px;
  --border-radius-lg: 16px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
}

/* ============================================
   Reset & Base
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; scroll-padding-top: var(--nav-height); }
body {
  font-family: var(--font-body);
  color: var(--color-text);
  background: var(--color-background);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; height: auto; display: block; }
a { color: inherit; text-decoration: none; }
ul { list-style: none; }

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-sm);
}
@media (min-width: 768px) {
  .container { padding: 0 var(--space-md); }
}

/* Visually hidden (for accessible labels) */
.visually-hidden {
  position: absolute;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

/* ============================================
   Key Patterns
   ============================================ */

section { padding: var(--space-xl) 0; }
@media (min-width: 768px) { section { padding: var(--space-section) 0; } }

.section-title {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-xs);
  text-align: center;
}
.section-subtitle {
  text-align: center;
  color: var(--color-text-muted);
  margin-bottom: var(--space-lg);
  font-size: 1.1rem;
}

/* Announcement bar */
.announcement-bar {
  background: var(--color-primary);
  color: var(--color-white);
  text-align: center;
  padding: 0.5rem var(--space-sm);
  font-size: 0.85rem;
  position: relative;
}
.announcement-bar a { text-decoration: underline; }
.announcement-close {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: var(--color-white);
  font-size: 1.2rem;
  cursor: pointer;
}

/* Hero */
.hero {
  position: relative;
  min-height: 85vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: var(--color-white);
  background: url('assets/hero.jpg') center/cover no-repeat;
}
.hero-overlay {
  position: absolute; inset: 0;
  background: var(--color-hero-overlay);
}
.hero-content { position: relative; z-index: 1; max-width: 700px; }
.hero-eyebrow {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  margin-bottom: var(--space-xs);
  opacity: 0.9;
}
.hero-title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: var(--space-sm);
}

/* Product grid */
.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-sm);
}
@media (min-width: 768px) {
  .product-grid { gap: var(--space-md); }
}
@media (min-width: 1024px) {
  .product-grid { grid-template-columns: repeat(3, 1fr); }
}
.product-card {
  display: block;
  text-decoration: none;
  color: inherit;
  transition: transform var(--transition-base);
}
.product-card:hover { transform: translateY(-4px); }
.product-image-wrap {
  position: relative;
  overflow: hidden;
  border-radius: var(--border-radius);
  margin-bottom: var(--space-xs);
  background: var(--color-surface);
}
.product-image-wrap img {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  transition: transform var(--transition-base);
}
.product-card:hover .product-image-wrap img { transform: scale(1.03); }
.product-badge {
  position: absolute;
  top: var(--space-xs);
  left: var(--space-xs);
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  color: white;
  background: var(--color-badge-new);
}
.product-badge.sale { background: var(--color-badge-sale); }
.product-badge.bestseller { background: var(--color-badge-best); }
.product-name {
  font-family: var(--font-heading);
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.2rem;
}
.product-description {
  font-size: 0.85rem;
  color: var(--color-text-muted);
  margin-bottom: 0.2rem;
}
.product-price { font-weight: 600; }
.price-original {
  text-decoration: line-through;
  color: var(--color-text-muted);
  margin-left: 0.5rem;
  font-weight: 400;
}
.price-current.on-sale { color: var(--color-sale); }
.featured-cta {
  text-align: center;
  margin-top: var(--space-lg);
}

/* Category tiles */
.category-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-sm);
}
@media (min-width: 768px) {
  .category-grid { grid-template-columns: repeat(2, 1fr); }
  .category-tile:first-child { grid-column: span 2; }
}
@media (min-width: 1024px) {
  .category-grid { grid-template-columns: repeat(3, 1fr); }
  .category-tile:first-child { grid-column: span 1; }
}
.category-tile {
  position: relative;
  display: block;
  overflow: hidden;
  border-radius: var(--border-radius-lg);
  aspect-ratio: 16 / 9;
}
@media (min-width: 768px) {
  .category-tile { aspect-ratio: 3 / 2; }
}
.category-image-wrap {
  position: absolute; inset: 0;
}
.category-image-wrap img {
  width: 100%; height: 100%;
  object-fit: cover;
  transition: transform var(--transition-base);
}
.category-tile:hover .category-image-wrap img { transform: scale(1.05); }
.category-label {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  padding: var(--space-md) var(--space-sm);
  background: linear-gradient(transparent, rgba(0,0,0,0.7));
  color: white;
}
.category-label h3 {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
}
.category-count { font-size: 0.85rem; opacity: 0.8; }

/* Brand story */
.story-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
  align-items: center;
}
@media (min-width: 768px) {
  .story-grid { grid-template-columns: 1fr 1fr; }
}
.story-content .section-title { text-align: left; }
.story-text {
  font-size: 1.05rem;
  line-height: 1.8;
  margin-bottom: var(--space-md);
}
.story-values {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-sm);
}
@media (min-width: 768px) {
  .story-values { grid-template-columns: repeat(3, 1fr); }
}
.value-item h3 {
  font-family: var(--font-heading);
  font-weight: 700;
  margin-bottom: 0.25rem;
}
.value-item p { font-size: 0.9rem; color: var(--color-text-muted); }
.story-images {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-sm);
}
.story-img-primary {
  grid-row: span 2;
  border-radius: var(--border-radius-lg);
  object-fit: cover;
  height: 100%;
}
.story-img-secondary {
  border-radius: var(--border-radius-lg);
  object-fit: cover;
}

/* Newsletter */
.newsletter {
  background: var(--color-primary);
  color: var(--color-white);
  text-align: center;
}
.newsletter .section-title { color: var(--color-white); }
.newsletter-lead {
  font-size: 1.1rem;
  margin-bottom: var(--space-md);
  opacity: 0.9;
}
.newsletter-form { max-width: 500px; margin: 0 auto; }
.newsletter-input-group {
  display: flex;
  gap: 0;
  border-radius: var(--border-radius);
  overflow: hidden;
}
.newsletter-input-group input {
  flex: 1;
  padding: 0.875rem 1rem;
  border: none;
  font-family: var(--font-body);
  font-size: 1rem;
  min-width: 0;
}
.newsletter-input-group .btn {
  border-radius: 0;
  white-space: nowrap;
  background: var(--color-accent-brand, #374151);
}
@media (max-width: 480px) {
  .newsletter-input-group {
    flex-direction: column;
    border-radius: var(--border-radius);
  }
  .newsletter-input-group input {
    border-radius: var(--border-radius) var(--border-radius) 0 0;
  }
  .newsletter-input-group .btn {
    border-radius: 0 0 var(--border-radius) var(--border-radius);
  }
}
.newsletter-note {
  font-size: 0.8rem;
  margin-top: var(--space-xs);
  opacity: 0.7;
}

/* Contact grid */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
}
@media (min-width: 768px) {
  .contact-grid { grid-template-columns: 1fr 1fr; }
}
.contact-detail { margin-bottom: var(--space-md); }
.contact-detail h3 {
  font-weight: 600;
  margin-bottom: 0.25rem;
}

/* Social links */
.social-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-sm);
  margin: var(--space-md) 0;
}
.social-link {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  font-weight: 500;
  transition: all var(--transition-fast);
}
.social-link:hover {
  background: var(--color-surface);
  border-color: var(--color-text);
}

/* Instagram preview grid */
.insta-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4px;
  margin: var(--space-sm) 0;
  border-radius: var(--border-radius);
  overflow: hidden;
}
.insta-grid img {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.875rem 2rem;
  border-radius: var(--border-radius);
  font-family: var(--font-heading);
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all var(--transition-fast);
  text-align: center;
  border: none;
}
.btn-primary {
  background: var(--color-primary);
  color: var(--color-white);
}
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-secondary {
  background: transparent;
  color: var(--color-white);
  border: 2px solid var(--color-white);
}
.btn-secondary:hover { background: var(--color-white); color: var(--color-text); }
.btn-outline {
  background: transparent;
  color: var(--color-primary);
  border: 2px solid var(--color-border);
}
.btn-outline:hover { border-color: var(--color-primary); }
.btn-lg { padding: 1rem 2.5rem; font-size: 1.1rem; }

/* Footer */
.footer {
  background: var(--color-surface);
  padding: var(--space-lg) 0 var(--space-md);
}
.footer-inner {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .footer-inner { grid-template-columns: 2fr 3fr; }
}
.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-sm);
}
.footer-col h4 {
  font-family: var(--font-heading);
  font-weight: 700;
  margin-bottom: var(--space-xs);
}
.footer-col a {
  display: block;
  padding: 0.2rem 0;
  color: var(--color-text-muted);
  font-size: 0.9rem;
}
.footer-col a:hover { color: var(--color-text); }
.footer-legal {
  grid-column: 1 / -1;
  padding-top: var(--space-md);
  border-top: 1px solid var(--color-border);
  font-size: 0.85rem;
  color: var(--color-text-muted);
}
```

### 5. JavaScript (script.js)

Implement the following in vanilla JS (no frameworks):

1. **Smooth scroll** — handled by CSS `scroll-behavior: smooth`, but add JS fallback for anchor clicks with offset for the sticky nav (and announcement bar if visible).
2. **Mobile menu toggle** — toggle `nav-open` class on body, update `aria-expanded`.
3. **Navbar scroll effect** — add `scrolled` class to `#navbar` when `scrollY > 50`, adding a subtle shadow.
4. **Announcement bar dismiss** — on close button click, hide the announcement bar and adjust the scroll offset. Store dismissal in `sessionStorage` so it stays hidden on scroll back.
5. **Newsletter form validation** — validate the email field on submit. Check email format with a regex. Show inline error message. On valid submission, show a success message (since there is no backend). Add a `TODO` comment noting this needs a Mailchimp/ConvertKit integration.
6. **Scroll reveal** — use `IntersectionObserver` to add `.revealed` class to sections as they enter the viewport. CSS handles the animation (fade-up).

### 6. Deploy

```bash
# Via Waymaker CLI
cd website-retail
waymaker push

# Or via MCP tool
# Use host_app_upload with all files
```

---

## Conversational Path

### Step 1: Gather Business Details

Ask the user these questions in order (skip any they've already answered):

**Essential (ask first):**

1. What is your brand or shop name?
2. What do you sell? (e.g., "Handmade candles", "Sustainable fashion", "Artisan chocolate")
3. Share your featured products (3-6). For each I need: name, one-line description, price, and an image URL or file.

**Content (ask next):**

4. What are your product categories or collections? (e.g., "Bags, Wallets, Accessories")
5. Tell me your brand story — why you started, what makes your products special, your values or mission. 2-4 paragraphs.
6. Where can people buy your products? (Shopify store URL, Etsy store URL, physical store address, or other)
7. Do you have a newsletter incentive? (e.g., "10% off your first order", "Early access to new collections") What email platform do you use? (Mailchimp, ConvertKit, etc.)
8. Do you have a physical store? If so, what is the address and opening hours?
9. What are your social media profiles? (Instagram, Facebook, TikTok, Pinterest — provide handles or URLs)

**Optional (ask last):**

10. Do you have a current promotion or announcement for the top bar? (e.g., "Free shipping over $99", "Summer Sale — 20% off")
11. Do you have brand values to highlight? (e.g., "Handcrafted", "Sustainable", "Australian Made" — 2-3 with brief explanations)
12. Do you have lifestyle or behind-the-scenes photos for the brand story section?
13. Do you have recent Instagram photos I can feature? (6 images for a mini-grid)
14. Do you have a brand accent colour? The default is a clean black/white palette, but I can add your brand colour.
15. What is your phone number and email address?

### Step 2: Build the Website

Using the information gathered, build the complete website:

1. **Create `index.html`** with all 6 sections populated with the user's content. Fill in the Organization and Product structured data (JSON-LD) with real product details and brand info. Link product cards to their external store URLs.
2. **Create `styles.css`** with the complete design token system and responsive layout from the IDE path above. Adjust the brand accent colour if provided. Product images should have consistent aspect ratios (4:5 portrait is standard for retail).
3. **Create `script.js`** with all interactive features — mobile menu, announcement bar dismiss, newsletter validation, scroll effects.
4. Use placeholder text for any content the user hasn't provided yet (mark with `<!-- TODO: Replace with actual content -->` comments).
5. Ensure all product cards link to the correct external store URLs (Shopify, Etsy, etc.). These are the actual conversion points.
6. If the user does not have a promotion, remove the announcement bar.
7. If the user does not have a physical store, remove the store address section and adjust the contact layout.

### Step 3: Deploy

```
Use MCP tool: host_app_upload
Files: index.html, styles.css, script.js, plus any asset files
App name: "[brand-slug]" or custom name
```

Confirm the live URL with the user. Walk through each section:
- Does the hero image and brand statement capture the right tone?
- Are all featured products accurate (names, descriptions, prices, images)?
- Do product cards link to the correct store URLs?
- Do category tiles link correctly?
- Does the brand story feel authentic?
- Does the newsletter form display the right incentive?
- Are all social media links correct (especially Instagram)?
- Is the physical store address and hours correct (if applicable)?

---

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | `#111827` (near-black) |
| Background | `#ffffff` (white) |
| Surface | `#f9fafb` (off-white) |
| Accent/CTA | `#111827` (same as primary — product-forward) |
| Brand Accent | User's brand colour (used sparingly) |
| Text | `#111827` (near-black) |
| Text Muted | `#6b7280` (grey) |
| Font Headings | Manrope (sans-serif) — alt: DM Sans |
| Font Body | DM Sans (sans-serif) |

**Note on colour**: Retail websites are deliberately muted in their chrome — the products provide the colour. The palette is mostly black, white, and grey. The user's brand accent colour is used sparingly (newsletter section background, badges, hover states) so the products remain the visual focus.

## Technical Requirements

- Semantic HTML5 (`nav`, `main`, `section`, `footer`, `article`, `address`)
- Mobile-first CSS (375px base, 768px tablet, 1024px desktop)
- Compressed images, lazy loading for product images and below-the-fold content
- Consistent product image aspect ratios (4:5 portrait or 1:1 square)
- `tel:` links for phone numbers
- Proper heading hierarchy (one `h1` brand statement, logical `h2`-`h4`)
- Alt text on all images with product-specific descriptions
- Product + Organization structured data (JSON-LD) for SEO
- Smooth scroll navigation with offset for sticky nav and announcement bar
- Product cards linking to external store (Shopify, Etsy, etc.) with `target="_blank"`
- Newsletter email capture form with validation
- Announcement bar with dismiss functionality
- Instagram-prominent social links
- No dependencies — vanilla HTML, CSS, JS only
- No render-blocking resources — fonts loaded with `display=swap`

## Acceptance Criteria

- [ ] All 6 sections present and populated (hero, featured products, categories, brand story, newsletter, contact & social)
- [ ] Mobile responsive (375px through 1024px+)
- [ ] Featured product cards display name, description, price, and image with consistent aspect ratios
- [ ] Product cards link to the correct external store URLs (open in new tab)
- [ ] Category tiles display with lifestyle images and link to the correct URLs
- [ ] Brand story section includes founding story and brand values
- [ ] Newsletter form validates email input and shows success/error states
- [ ] Announcement bar is dismissible and stays hidden in the session
- [ ] Social media links are prominent (especially Instagram)
- [ ] Instagram preview grid displays if photos provided
- [ ] Sticky nav with "Shop Now" CTA
- [ ] Page loads < 3 seconds
- [ ] Semantic HTML with proper heading hierarchy
- [ ] Product + Organization structured data is valid (test at https://validator.schema.org/)
- [ ] Deploy succeeds to Waymaker Host

## Complexity Advisory

Both build paths work well for website blueprints. Websites are single-phase builds with straightforward HTML/CSS — conversational and IDE paths produce equivalent results.
