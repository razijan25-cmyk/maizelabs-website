# Maize Labs Website — Style Guide (`STYLE_GUIDE.md`)

All pages on **maizelabs.com** (hosted on Firebase Hosting via `public/`) MUST follow this guide so every article, FAQ, and legal page matches `public/index.html`.

## 1. Core Rules for AI & Editors
1. **Always link `/styles.css`** and the **Inter** Google Font (`400;500;600;700;800`).
2. **Never add custom `<style>` blocks or inline `style="..."` attributes** on content pages (`privacy.html`, `terms.html`, `myfin-faq.html`, guides, or articles).
3. **Never change fonts or introduce off-brand colors** (no `#2563eb` / `#1e3a8a` royal blue). Use only the tokens defined in `public/styles.css`.
4. **Always include the shared Header (`.site-header`) and Footer (`.site-footer`)** so navigation stays identical across every page.
5. **For Urdu or Arabic pages**, set `lang="ur" dir="rtl"` (or `lang="ar" dir="rtl"`) on `<html>` and load `Noto Nastaliq Urdu` or `Cairo` only if needed alongside `/styles.css`.
6. **Whenever adding a new public page**, add its URL to `public/sitemap.xml` (once created) and include `<meta name="description">` and `<link rel="canonical">`.

## 2. Visual Tokens (Defined in `public/styles.css`)
- **Font:** `Inter` (`--font-sans`)
- **Primary Headings / Ink:** `#0A2540` (`--ink-primary`)
- **Body Text:** `#425466` (`--ink-body`)
- **Muted Text:** `#697386` (`--ink-muted`)
- **Brand Accent:** `#5459E8` (`--accent`) with `#F3F4FE` (`--accent-soft`)
- **Surfaces:** `#FFFFFF` (`--surface-primary`) and `#F6F8FB` (`--surface-muted`)
- **Borders:** `#E6EBF1` (`--border-color`)

## 3. Reusable HTML Page Template (Guides, FAQs, Legal)
Copy this exact structure for every new page in `public/`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PAGE TITLE — Maize Labs</title>
  <meta name="description" content="Concise 140-155 character SEO summary." />
  <link rel="canonical" href="https://maizelabs.com/PAGE-SLUG" />
  <link rel="icon" type="image/png" href="/assets/myFinPlayicon.png" />
  <link rel="apple-touch-icon" href="/assets/myFinPlayicon.png" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="/styles.css?v=5" />
</head>
<body>

  <!-- Header -->
  <header class="site-header">
    <div class="site-header-inner">
      <a href="/" class="brand-link" id="header-brand">
        <img src="/assets/myFinPlayicon.png" alt="myFin logo" class="brand-logo" width="34" height="34" />
        <span class="brand-name">myFin</span>
      </a>

      <nav class="site-nav-links" aria-label="Primary navigation">
        <a href="/#features" class="nav-link" id="nav-features">Features</a>
        <a href="/myfin-faq" class="nav-link" id="nav-faq">FAQ</a>
        <a href="/monthly-home-budget-guide" class="nav-link" id="nav-budget-guide">Budget Guide</a>
        <a href="/privacy" class="nav-link" id="nav-privacy">Privacy</a>
      </nav>

      <div class="site-header-cta">
        <a href="https://play.google.com/store/apps/details?id=com.maizelabs.myfin" target="_blank" rel="noopener" class="btn-primary" id="header-cta">
          Get the app
        </a>
      </div>
    </div>
  </header>

  <main class="page-main">
    <div class="breadcrumb">
      <a href="/">&larr; Back to Maize Labs</a>
    </div>

    <article class="article-card prose">
      <span class="eyebrow">Category Label</span>
      <h1>Page Heading</h1>
      <p class="page-meta">Updated: Month DD, YYYY</p>

      <p>Introductory paragraph...</p>

      <h2>Section Heading</h2>
      <p>Section content...</p>

      <!-- Optional callout -->
      <div class="note-box">
        <strong>Tip:</strong> Short helpful highlight.
      </div>
    </article>

    <!-- Include on guides & FAQ pages (optional on legal pages) -->
    <section class="cta-banner">
      <h2>Track expenses &amp; ledgers offline with myFin</h2>
      <p>100% ad-free personal budgets, business khata, and construction project tracking with instant PDF &amp; CSV reports.</p>
      <a href="https://play.google.com/store/apps/details?id=com.maizelabs.myfin" target="_blank" rel="noopener" class="btn-light">
        Download on Google Play
      </a>
    </section>
  </main>

  <!-- Footer -->
  <footer class="site-footer">
    <div class="site-footer-inner">
      <div>&copy; 2026 Maize Labs</div>
      <div class="footer-links">
        <a href="/privacy">Privacy Policy</a>
        <a href="/terms">Terms of Service</a>
        <a href="/myfin-faq">FAQ</a>
        <a href="/monthly-home-budget-guide">Budget Guide</a>
        <span class="footer-contact">Contact: <a href="mailto:wazirlabs.dev@gmail.com">wazirlabs.dev@gmail.com</a></span>
      </div>
    </div>
  </footer>

</body>
</html>
```

## 4. Available Component Classes
- `.article-card.prose` — Standard white rounded container with consistent `h1`, `h2`, `h3`, `p`, `ul`, `ol`, and `code` styles.
- `.eyebrow` — Small Indigo pill label above `<h1>`.
- `.note-box` — Soft Indigo callout box for tips or highlights.
- `.faq-list` + `<details class="faq-item"><summary>Question</summary><p>Answer</p></details>` — Matching accordion items.
- `.cta-banner` + `.btn-light` — Dark Slate-900 Google Play download block.
