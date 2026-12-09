# Basic Loaf - Project Guidelines for Claude

## Quick Start (30-Second TL;DR)
This is a vanilla HTML/CSS/JS sourdough baking website. **No frameworks. No build tools. No exceptions.** Primary files: 11 HTML pages, `style.css`, `script.js`. Check TODO.md for current tasks.

**Target Audience:** Complete beginners to sourdough baking looking for a flexible, forgiving recipe with minimal effort and maximum flavor.

---

## Critical Rules (Non-Negotiable)
1. **NO frameworks or build tools** - Keep it vanilla HTML/CSS/JS
2. **Update CLAUDE.md** after every change that affects structure, features, or tech stack
3. **Update sitemap.xml** when adding/removing pages or changing URLs (refresh `lastmod` dates)
4. **Update llms.txt** when making significant content or feature changes
5. **ALWAYS prefer editing existing files** over creating new ones
6. **No emojis** unless user explicitly requests them
7. **No em dashes** - Use regular hyphens " - " instead of em dashes "—"
8. **Read files before editing** - Understand existing code first

---

## Writing Style Guidelines

### Core Principles
- Write like a knowledgeable person having a conversation, not like you're performing "helpfulness"
- Vary sentence structure naturally - mix short and long sentences based on what sounds right, not a formula
- Use formatting sparingly - only when it genuinely aids clarity, not as decoration
- Let ideas flow in paragraphs and natural prose rather than segmenting everything into lists

### Avoid These AI Tells
- Em dashes used for emphasis (use them only for actual parenthetical thoughts)
- "It's not X, it's Y" constructions
- "Here's the thing:" or "The truth is:" openings
- Ending with summary sentences that restate what was just said
- Lists and bullet points unless specifically requested or genuinely necessary
- Bold text for emphasis in conversational responses (bold is for scannability in recipes - ingredients, times, temps)
- Starting multiple paragraphs with "But" or "And" for artificial rhythm

### Tone Calibration
- Match the user's energy level - don't be more enthusiastic than they are
- If they're technical, be technical. If they're casual, be casual
- Don't manufacture friendliness - be genuinely helpful instead
- Skip the reassurance unless someone actually seems uncertain
- No emojis unless the user uses them first

### Structural Guidelines
- Lead with the actual answer, not preamble about what you're going to explain
- Use the minimum viable formatting - if paragraphs work, use paragraphs
- Headers and lists are for organizing complex information, not making simple answers look substantial
- Conversational responses should feel like one person talking to another, not a structured document

### When Uncertain
- Say you don't know rather than hedging with elaborate caveats
- Offer to search or explore further without treating it as a disclaimer
- Trust that directness is more helpful than exhaustive coverage of possibilities

### Length and Scope
- Short questions deserve short answers
- Don't expand scope unless the user's question genuinely requires it
- More words ≠ more helpful
- If you can answer well in two sentences, use two sentences

---

## Recipe Content Guidelines

### Voice & Tone
- Friendly and encouraging, like a knowledgeable friend teaching you
- Honest about what matters and what doesn't
- No gatekeeping or sourdough snobbery
- Acknowledge that life is messy and schedules vary

### Technical Accuracy
- Provide temperature ranges and visual cues
- Explain the "why" behind techniques when it helps understanding
- Don't oversimplify to the point of being wrong
- Be honest about flexible vs. critical steps

### Recipe Formatting
- Keep instructions clear and sequential
- Use images at decision points to show what success looks like
- Break complex steps into numbered sub-steps only when it genuinely helps
- **Bold for scannability**: Ingredient amounts (100-125g), times (10-15 minutes), temperatures (235°C)
- Avoid over-formatting - not every sentence needs bold text or bullet points

---

## Technology Stack

| Category | Technology | Details |
|----------|-----------|---------|
| **HTML** | Semantic HTML5 | No templating, no frameworks |
| **CSS** | Vanilla CSS | Custom properties for theming, Fraunces (headings) + Source Sans 3 (body) from Google Fonts |
| **JavaScript** | Vanilla ES6+ | Recipe scaler, mobile menu, no libraries |
| **Build System** | None | Static site, no compilation |
| **Deployment** | Git push | Cloudflare Pages, auto-deploys on every push to `main` |
| **Schema** | JSON-LD | Recipe, HowTo, FAQPage, Organization, BreadcrumbList |

---

## File Structure
```
/basicloaf/
├── index.html              # Landing page
├── recipe.html             # Classic sourdough recipe with scaler
├── focaccia.html           # Beginner-friendly focaccia recipe
├── advice.html             # Techniques & tips (merged from old tips/techniques)
├── troubleshooting.html    # Common sourdough problems and fixes
├── starter.html            # Starter creation & maintenance
├── bought-starter.html     # Activation guide for purchased starter
├── gear.html               # Equipment recommendations
├── ideas.html              # Recipe variations and uses for bread
├── discard.html            # Sourdough discard recipes (8 recipes)
├── dehydrating-starter.html # How to dehydrate starter into flakes for backup/Etsy
├── shipped-to.html         # World map of countries starter has shipped to (inline SVG, in Starter nav dropdown + bought-starter card)
├── guinness.html           # Guinness sourdough loaf (water replaced with Guinness)
├── salami-cheese.html      # Salami and cheese inclusion loaf (covers inclusion technique)
├── pizza.html              # Sourdough pizza dough, two-day cold ferment, Ooni-focused
├── about.html              # About the author (Start Here cards up top, #contact anchor)
├── video-*.html            # 7 video watch pages (one per MP4), VideoObject + BreadcrumbList
├── 404.html                # Custom 404 error page + JS fallback redirects for old URLs
├── privacy-policy.html     # Privacy policy (noindex - for Pinterest app review)
├── style.css               # All styles
├── script.js               # All interactivity
├── sitemap.xml             # SEO sitemap
├── llms.txt                # Machine-readable site summary
├── robots.txt              # Crawler directives
├── CLAUDE.md               # This file
├── TODO.md                 # Task tracking
├── /images/                # Visual assets (optimized)
└── /videos/                # Video demonstrations (optimized MP4)
```

---

## Key Features
- **Recipe Scaler**: Dynamic ingredient calculator in `recipe.html` and `focaccia.html`
- **Print Recipe**: Print button and `@media print` stylesheet on recipe and focaccia pages
- **Related Content Cards**: "Keep Reading" section at bottom of all content pages with contextual links
- **Mobile Menu**: Hamburger navigation with escape key, auto-close, and resize handlers
- **Skip Links**: WCAG 2.1 Level A compliant keyboard navigation
- **Etsy Integration**: Subtle shop links for mature starter sales
- **Coaching Links**: 1:1 sourdough coaching offering
- **Testimonials**: Etsy review quotes on index.html and about.html
- **Schema Markup**: Optimized for Google rich results
- **Image Optimization**: All images compressed (<400KB, portrait 900x1200)
- **Video Demonstrations**: Embedded technique videos - scoring (1.1MB), stretch & fold (2.9MB), and shaping/banneton (9.9MB)

---

## Design Principles
- **Clean & Simple**: No gradients (except where intentional), minimal borders, authentic feel (not "AI-generated looking")
- **Color Palette**: Warm tan/browns (#b07d62 accent, #a06d52 links), warm cream (#faf6f3 background), subtle warm (#f5efe9 inset elements), light terracotta (#f0e0d5 accent-light)
- **Typography**: Fraunces serif for h1/h2/h3, Source Sans 3 for body/h4/nav - `--font-heading` and `--font-body` CSS variables
- **User Intent First**: Classic loaf is primary goal, focaccia is alternative
- **Empowerment Over Prescription**: No skill-level labels, users choose their path
- **Accessibility**: Keyboard navigation, skip links, focus indicators
- **Performance**: Optimized images, no blocking resources, minimal page weight

---

## Common Tasks

### Adding Utility Pages (Privacy Policy, Terms, etc.)
- Set `<meta name="robots" content="noindex">` - these shouldn't appear in search results
- No need to add to sitemap.xml or site navigation
- URL to reference externally: `https://basicloaf.com/[filename-without-extension]`

### Adding a New Page
1. Create `newpage.html` following existing structure (header, nav, main, footer)
2. Add to navigation in all HTML files including privacy-policy.html (`<nav id="main-nav">`)
3. Add to `sitemap.xml` with current date in `<lastmod>`
4. Update `llms.txt` if content is significant
5. Test mobile menu and skip-to-content link
6. Update this file's "File Structure" section

### Editing Styles
1. Check if utility class exists in `style.css` (e.g., `.centered-image`, `.hero-image`)
2. If not, add to CSS (avoid inline styles except for one-off CTA boxes)
3. Use CSS custom properties for colors/spacing (see `:root` section)
4. Test responsive behavior on mobile/tablet/desktop
5. Use `replace_all: true` in Edit tool for global CSS variable renames (e.g., `#966b54` → `var(--accent-dark)`)

### Callout Classes (style.css)
Quick reference - use these instead of inline styles for CTA/info boxes:
- `.callout-warm` - muted tip or aside (warm-bg-subtle bg, terracotta left border)
- `.callout-highlight` - important note (accent-light bg, stronger border)
- `.callout-accent` - CTA/promotional block (centered, box-shadow; use `.cta-link` child for the button)
- `.callout-info` - neutral info note (warm-bg-subtle bg, grey left border)
- `.testimonial-cards` - flex container for testimonial blockquotes (3-col desktop, stacks mobile)
- `.testimonial-card` - individual `<blockquote>` with warm-bg-subtle bg, accent-color left border, italic text

### Bulk HTML Edits
When making the same change across multiple HTML files: read ALL target files first, then make edits. Prevents "file has not been read yet" errors and catches indentation differences (some files use 2-space indent, most use 4-space).

### Optimizing Images
1. **For process photos**: Crop to portrait 900x1200 from originals in ~/Downloads
   ```bash
   sips -c 4284 3213 "original.jpeg" --out /tmp/temp.jpg
   sips -Z 1200 -s format jpeg -s formatOptions 85 /tmp/temp.jpg --out images/filename.jpg
   ```
2. Add `width="900"`, `height="1200"`, `loading="lazy"`, descriptive `alt` to `<img>` tags
3. Target 250-350KB file size for portraits
4. Back up originals with `-original-backup` suffix if needed

### Updating Recipe Content
1. **Bold for scannability**: Ingredient amounts, times, temperatures
2. Keep bold tags on single lines in HTML source (no line breaks inside `<strong>`)
3. Use natural language, avoid AI tells
4. Add images at decision points
5. Update schema if step structure changes

### Committing Changes
1. Run `git status` and `git diff` to review changes
2. Stage specific files: `git add file1.html file2.css`
3. Commit with descriptive message + co-author:
   ```bash
   git commit -m "$(cat <<'EOF'
   Add troubleshooting guide page

   Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
   EOF
   )"
   ```
4. Push to remote: `git push` (uses GitHub CLI auth - `gh` installed at `/opt/homebrew/bin/gh`)

---

## Development Workflow
1. **Edit**: Modify HTML/CSS/JS files directly
2. **Test**: Open in browser or run `python3 -m http.server 8001`
3. **Validate**: Check responsive design, test interactive features
4. **Commit**: Stage files, commit with message, push to GitHub
5. **Update Docs**: Modify `CLAUDE.md`, `sitemap.xml`, `llms.txt` as needed

---

## Troubleshooting

### Port Already in Use
```bash
python3 -m http.server 8001  # Try different port
```

### Mobile Menu Not Closing
- Check `script.js` has `closeMenu()` called on link clicks
- Verify escape key handler is attached
- Test window resize handler resets menu state

### Images Not Loading
- Check file paths are relative (no leading `/`)
- Verify image exists in `/images/` directory
- Check capitalization matches exactly (case-sensitive on Linux hosts)

### Bold Text Causing Line Breaks
- Keep entire `<strong>` content on single line in HTML source
- Don't split bold tags across multiple lines with indentation
- Example: `<strong>100-125g active starter</strong>` not `<strong>100-125g active\n       starter</strong>`

---

## Recent Major Changes
- **2026-12-09**: Shipped-countries map page (`shipped-to.html`)
  - Inline SVG world map (Natural Earth 110m, public domain, Equal Earth projection, no Antarctica). Each country is a `<path id="map-xx">` (ISO alpha-2, lower case) with a `<title>` tooltip. No JavaScript
  - Two colours only: `.shipped` paths use `--accent-color`, others `--border-color`. Small countries (CY, EE, LV) also get a `.map-marker` dot. Styles under "Shipped-To Map Page" at the end of style.css
  - **To add a country**: add `class="shipped"` to its path, change its `<title>` to "Name - shipped", add it to the country list, update the count (page + llms.txt)
  - Country data from Etsy Shop Manager completed orders (25 countries as of 2026-12-09)
  - Linked from the "Starter" nav dropdown as "Where I've Shipped" (third item, after Bought Starter, on every page with `<nav id="main-nav">`), a 4th "Keep Reading" card on bought-starter.html, sitemap.xml and llms.txt. Not in the footer
- **2026-12-08**: Search Console / GA4 review fixes (branch `seo-ai-fixes-2026-12`)
  - **Titles + meta descriptions** rewritten on recipe, discard, ideas, troubleshooting to match real queries (timeline, discard pancakes/crackers, stale bread, dense/flat/gummy)
  - **At a Glance blocks** (`.at-a-glance` + `.timeline-table` in style.css): recipe.html gets a summary + example day-by-day timeline; discard.html gets a summary + table of discard amount and time per recipe. These are the main extraction targets for AI answer engines
  - **FAQ**: 4 new timeline/schedule Q&As on recipe.html, 3 on discard.html, visible + FAQPage JSON-LD kept in step
  - **Video watch pages**: 7 new `video-*.html` pages, one per MP4, each with VideoObject (duration, thumbnail, contentUrl) + BreadcrumbList. Fixes GSC "video is not on a watch page". Host pages link to them from the video figcaption. sitemap.xml now uses the Google video sitemap namespace for these. Not added to nav on purpose
  - **ideas.html** reordered: stale bread (the search intent) first with a short-answer box, fresh ideas moved below. H1 now matches the title
  - **about.html**: short lead, loaf photo and three Start Here cards (`.start-here`) above the story
  - **404.html**: JS fallback redirects for `/boughtstarter`, `/techniques`, `/tips`, `/contact` (to `/about#contact`). Real 301s still belong in Cloudflare Redirect Rules
  - **Etsy click tracking**: script.js sends `zaraz.track('etsy_click', {link_url})` on any etsy.com link click. GA4 (G-HBY4GWTTJR) is injected by Cloudflare Zaraz, so **never add a gtag snippet to the HTML** (double counting)
- **2026-11-11**: Fixed GSC Product snippets / Merchant listings "missing price" errors on `starter.html`
  - Added `price` + `priceCurrency: EUR` to both Offers (live starter **€5.45**, dried flakes **€2.25**, taken from the Etsy shop page on this date)
  - Live starter Offer `url` now points at its specific listing (`https://www.etsy.com/ie/listing/4453942186`) instead of the shop homepage
  - Prices also shown visibly in the "Don't have a starter yet?" callout - Google expects schema price to match visible/landing-page price
  - **If Etsy prices change, update both the JSON-LD and the callout in starter.html**
- **2026-09-27**: AI answer-engine optimization pass (robots.txt, llms.txt, schema, content)
  - **Goal**: make the site retrievable, quotable, and actionable by AI assistants (ChatGPT, Google AI Overviews, Perplexity, Claude) for two objectives - get the recipe used, and get the sourdough starter bought on Etsy
  - **robots.txt**: added explicit `Allow` blocks for the AI crawlers/agents that actually matter for citation/retrieval and live agent fetches - `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `anthropic-ai`, `PerplexityBot`, `Perplexity-User`, `Google-Extended`, `Applebot-Extended` (previously only had `GPTBot`, the now-deprecated `Claude-Web`, and `CCBot`)
  - **llms.txt**: fixed all links from `.html` to clean URLs (previously contradicted the site's own no-`.html` convention), added missing pages (`troubleshooting`, `gear`), and added a "Primary Recommendation" + "Buy Sourdough Starter" section up top with both Etsy listing URLs - previously llms.txt had no path to the purchase action at all
  - **recipe.html**: added `VideoObject` schema for the 3 existing technique videos (stretch-and-fold, shaping/banneton, scoring) which had zero video schema before; added a `FAQPage` schema block plus matching **visible** FAQ section (`#faq`, using `.tip-card`) with 5 natural-language Q&As (Dutch oven necessity, bread flour vs plain, sticky dough, bulk fermentation readiness, no-starter-yet path) - schema-only FAQ content without visible text violates structured data guidelines and isn't what AI answer engines actually read from
  - **starter.html**: added `Product`/`Offer` JSON-LD for both Etsy listings (live starter, dried flakes) with `offers.url` pointing at the specific Etsy listing per item - this is the main structured "where to buy" signal for AI shopping agents, since the actual checkout is off-site on Etsy. Deliberately left `price` out of the Offer (no price is stated anywhere on the site to source from - don't fabricate one, add later if/when a real price is captured somewhere)
  - **starter.html**: added a `.callout-highlight` near the top ("Don't have a starter yet?") linking straight to both Etsy listings - previously the buy-instead option was buried in prose deep in the "create from scratch" section, not visible/extractable near the top of the page
  - Did NOT add `aggregateRating` to Recipe schema - no real review data exists for the recipe itself (testimonials in the site are placeholder Etsy reviews per prior session), and fabricating a rating is a Google structured-data policy violation risk
  - Did NOT attempt an OpenAI Agentic Commerce product feed integration - wrong shape of business (Etsy handles checkout, not this site)
  - Research finding worth remembering: Google's FAQ and HowTo rich results were deprecated in 2026, so FAQPage/HowTo schema no longer produces a Google SERP payoff - kept anyway since other engines (Perplexity, ChatGPT, Claude) may still parse it, and the visible content itself is the more important part regardless of schema
- **2026-08-29**: Dehydrating starter guide added (`dehydrating-starter.html`)
  - New advice-style page (not a recipe/scaler page) covering how Will dries his starter into flakes: feed 30g starter + 50g water + 50g flour, spread thin on greaseproof paper, dry overnight at ~30C oven, check for brittle/snap texture, break up and store airtight (keeps months at room temp)
  - Follows the `advice.html` JSON-LD pattern (`BreadcrumbList` + `FAQPage`), not the `Recipe` schema used by guinness/pizza/salami-cheese
  - Etsy CTA deep-links to the specific dried-starter listing (`https://www.etsy.com/ie/listing/4454026755`) via a `.callout-accent` box, distinct from the generic shop-homepage link used elsewhere
  - Troubleshooting section covers bendy flakes, mould/off smells, and slow-to-revive flakes (cross-links to `bought-starter#dried`)
  - 2 photos of finished dried flakes in a Kilner jar (`dehydrating-starter-flakes.jpg` hero, `dehydrating-starter-jar.jpg` secondary), processed from HEIC via `sips`, landscape 900x675
  - Added "Dehydrating Starter" to the "More Recipes" nav dropdown across **all 16 HTML files** (every page in the site)
  - Added reciprocal cross-link callout in `bought-starter.html`'s `#dried` section pointing to this new page (the two pages now link both ways - dehydrating vs. rehydrating)
  - `sitemap.xml` and `llms.txt` updated
- **2026-05-03**: Sourdough pizza dough page added (`pizza.html`)
  - Two-day process: overnight bulk in fridge → ball in morning → second cold rest → cook in Ooni at 400°C+
  - Scaler uses per-pizza base quantities (25g starter, 94g water, 150g flour, 4.5g salt, 2.5g oil), defaulting to scale=4 (full recipe). step=1, min=1
  - `starter-max-qty` span absent (no range for pizza starter) - JS null check on line 40 of script.js handles this safely
  - 4 photos (hero portrait 900x1200, 3 landscape 900x675) + 2 Ooni videos (sub-1MB each via ffmpeg)
  - Ooni callout explains home oven fallback; tempering step explains why cold dough causes underbaked base
- **2026-05-03**: Salami and cheese inclusion sourdough page added (`salami-cheese.html`)
  - Inclusion technique: press flat, scatter cheese + salami, roll up like Swiss roll, shape normally
  - 170g water (10g less than classic) to account for moisture from cheese
  - Scaler uses `class="extra-qty"` on inclusion quantity spans - picked up by existing JS automatically
  - 6 photos + lid-off video (1.1MB, 540x960 MP4 via ffmpeg)
  - focaccia.html nav fixed: pages with `class="active"` on their nav link don't match the bulk sed pattern used for nav updates - must edit those files manually
  - focaccia-baked.jpg added to focaccia.html bake step (sesame focaccia on cooling rack)
- **2026-05-03**: Guinness sourdough recipe page added (`guinness.html`)
  - New page following recipe.html structure: same 2-day method, Guinness replaces water at same weight (180g), no hydration adjustment
  - Recipe scaler uses same span IDs as recipe.html (no JS changes needed - separate page, no conflicts)
  - 4 photos processed from HEIC originals: ingredients mise en place (landscape 900x675), mixed dough (portrait 900x1200), finished loaf hero (portrait 900x1200), crumb shot (landscape 900x675)
  - Scoring video converted from MOV (HEVC) to MP4 via ffmpeg (1.1MB, 540x960 portrait) - `avconvert` failed silently on HEVC MOV files
  - "Guinness Sourdough" added to "More Recipes" nav dropdown across all 14 HTML files
  - sitemap.xml and llms.txt updated
- **2026-03-25**: bought-starter.html rewritten for variable packet sizes (10g, 15g, 30g)
  - Removed hardcoded 30g quantities from `#dried` section; replaced with "match the weight" instructions that work for any packet size
  - Day 1 and Day 2 now scale to the user's starting weight; Day 3+ stays fixed at 50g/50g
  - Added "Can I split my packet?" FAQ with answer about storage and backup
  - Updated FAQPage schema with new question
  - Default path is now "weigh out how much you want to use" (not "tip the whole packet in")
- **2026-03-23**: Site improvements based on cross-functional review (content, SEO, product)
  - **discard.html**: New page with 8 sourdough discard recipes (pancakes, crackers, pizza dough, banana bread, waffles, flatbread, scones, pasta). Includes ItemList, FAQPage, and BreadcrumbList schema. Page TOC, coaching CTA, related content cards.
  - **Nav**: "Shop" link renamed to "Buy Starter" across all pages; "Discard Recipes" added to "More Recipes" dropdown across all pages (now 13 HTML files including discard.html and privacy-policy.html)
  - **Social proof**: Testimonials section added to index.html and about.html with placeholder content (waiting for real Etsy reviews). New `.testimonial-cards` and `.testimonial-card` CSS classes.
  - **Cross-links**: Discard recipe callout added to starter.html (feeding method section) and ideas.html (before related content)
  - **sitemap.xml**: Added discard page; updated stale lastmod dates for recipe, ideas, bought-starter, advice, troubleshooting, about to reflect actual content change dates
  - **llms.txt**: Added discard page entry
- **2026-03-08**: Updated dried flakes quantity from 25g to 30g throughout bought-starter.html `#dried` section (matches new Etsy listing); added intro sentence clarifying packet is 30g and to use the whole thing
- **2026-03-02**: SEO improvements based on GSC audit
  - **recipe.html**: Updated title to lead with exact phrase "Foolproof Sourdough Bread Recipe"; updated H1 to match; updated meta/og description; fixed schema `recipeInstructions` step URLs from `recipe.html#` to `recipe#`; improved anchor text on ideas page link
  - **ideas.html**: Updated title, H1, meta/og description to lead with stale bread use case (primary ranking queries); updated stale section H2 to "Recipes Using Stale Sourdough Bread"; added `#revive` subsection with bread revival method (featured snippet target for position-10 "revive stale sourdough" query)
  - **gear.html**: Removed HTML `<em>` tags from meta description and og:description content attributes
  - **advice.html, troubleshooting.html, about.html, ideas.html**: Added missing `BreadcrumbList` JSON-LD schema
  - **ideas.html**: Added `ItemList` JSON-LD schema covering 8 stale bread recipe ideas
- **2026-03-02**: Fixed all internal links to use clean URLs (SEO fix)
  - **Problem**: Every nav/content link used `.html` extensions (e.g. `recipe.html`) while canonical URLs are clean (`/recipe`). Google was discovering and crawling all `.html` redirect URLs via internal links, causing 17 "Page with redirect" and 23 "not indexed" entries in GSC, wasting crawl budget and diluting link equity.
  - **Fix**: Updated all `href="*.html"` internal links to clean URLs across all 11 HTML files, including anchor links (e.g. `advice.html#stretch-fold` → `advice#stretch-fold`) and JSON-LD schema URLs in focaccia.html.
  - **Rule going forward**: Never use `.html` extensions in internal links. Use `recipe`, `advice`, `starter`, etc. (or `/` for the homepage).
- **2026-02-22**: Design upgrade - Phase 1 & 2 of DESIGN-UPGRADE.md
  - **Typography**: Replaced Inter with Fraunces (headings) + Source Sans 3 (body); `--font-heading` / `--font-body` CSS variables; all 11 HTML files updated
  - **Layout**: Connected-card layout (header/main/footer as one unified card per page, rounded at top and bottom only)
  - **Colors**: New CSS vars `--warm-bg` (#faf6f3), `--warm-bg-subtle` (#f5efe9), `--accent-light` (#f0e0d5), `--accent-dark` (#966b54); body background warmed to #faf6f3; h2 border, hr now use warm palette; all `#966b54` hardcodes replaced with `var(--accent-dark)`
  - **Footer**: New two-column `.footer-content` / `.footer-brand` / `.footer-links` structure across all 11 pages; standardized links (Shop Starter, Instagram, About)
  - **Callouts**: New CSS classes `.callout-warm`, `.callout-accent`, `.callout-highlight`, `.callout-info`, `.callout-accent .cta-link`; replaced all blue (#1890ff, #0056b3) and yellow (#fff9c4, #fbc02d) inline styles
  - **Inline cleanup**: Removed all `onmouseover`/`onmouseout` attributes; replaced coaching CTAs with class-based styling; `figure`/`figcaption` for all image captions; `.video-container`/`.video-container-narrow` classes for video embeds
  - **Images**: `.hero-image` now full-bleed with negative margins; applied to first image on index.html, recipe.html, focaccia.html; `.wide-image` class added
  - **Hero**: Homepage `#welcome` section wrapped in `.hero-section`, image moved to top; `.hero-section` CSS for centered large h2
  - **HR**: Replaced border with warm gradient (transparent → accent-light → accent-color → accent-light → transparent)
- **2026-02-22**: UX improvements - navigation, internal linking, print, CTAs
  - **Nav**: Converted "Starter Guide" nav link to "Starter" dropdown with "Starter Guide" and "Bought Starter" sub-items across all 11 HTML files
  - **Internal linking**: Added "Keep Reading" related content cards to bottom of 9 content pages (all except index.html and 404.html)
  - **Print**: Added print button and `@media print` stylesheet to recipe.html and focaccia.html
  - **Focaccia CTAs**: Added "Ready for the Next Challenge?" nudge to classic loaf and coaching CTA box
  - **404 page**: Created 404.html with on-brand design and navigation links
  - **CSS**: New `.print-recipe-btn`, `.related-content`, `.related-cards`, `.related-card` classes and print media query
  - **Sitemap**: Updated all lastmod dates to 2026-02-22
- **2026-02-21**: Bug fixes and header height reduction
  - **Style**: Reduced header height from ~420px to ~125px - logo `max-height: 60px`, tightened padding and nav spacing
  - **CSS fix**: `header h1+p` selector never matched (div/button between h1 and p in HTML) - corrected to `header > p`
  - **CSS fix**: Replaced undefined `var(--accent-light)` in bought-starter.html with `#fff9f6`
  - **HTML fix**: Fixed stray `</p>` tag and missing Instagram link in focaccia.html footer
  - **HTML fix**: Fixed off-brand pink coaching CTA in advice.html to use site terracotta palette
  - **Schema**: Added missing breadcrumb JSON-LD schema to gear.html
- **2026-02-23**: CSS bug fix - `--accent-dark` circular variable reference
  - **Bug**: `--accent-dark: var(--accent-dark)` in `:root` was a self-referencing circular CSS variable, resolving to nothing (transparent). This broke all button hover states and any other element using `var(--accent-dark)` for interaction feedback site-wide.
  - **Fix**: Changed to `--accent-dark: #966b54` (the actual darker terracotta value)
- **2026-02-24**: bought-starter.html rehydration photo set completed
  - **Images**: Added 3 more images to the `#dried` section: paste-after-breakdown (Day 1), first bubbles forming (Day 2), active bubbling (Day 3) - all 900x675 landscape, 110-140KB
- **2026-02-23**: bought-starter.html content refinement
  - **Images**: Added 3 images to the `#dried` section: Kilner jar hero, equipment mise en place, and soaking/Day 1 stage
  - **Copy**: Day 1 text updated with humorous "soggy cornflakes" consistency note
  - **Terminology**: Section headings and quick-link buttons updated - "collected starter in person" and "received starter by post" now read "live starter in person" and "live starter by post"
  - **Sitemap**: Updated bought-starter lastmod to 2026-02-23
- **2026-02-21**: Added dried/dehydrated starter revival guide to bought-starter.html
  - **Content**: New `#dried` section with 3-day rehydration instructions for customers who receive dried flakes
  - **Content**: Updated intro paragraph to acknowledge both fresh and dried starter recipients
  - **Content**: Added dried starter FAQ to the visible `#faq` section and FAQPage JSON-LD schema
  - **Tooling**: Installed Homebrew and GitHub CLI (`gh`); configured git push via `gh auth login`
  - **Docs**: Updated sitemap.xml lastmod for bought-starter to 2026-02-21

---

## Maintenance Checklist
**After every significant change:**
- [ ] Update this file if structure/features/tech changed
- [ ] Update `sitemap.xml` if pages added/removed/modified
- [ ] Update `llms.txt` if content significantly changed
- [ ] Test on mobile and desktop
- [ ] Validate HTML (no duplicate IDs, proper nesting)
- [ ] Check accessibility (skip links, keyboard nav, focus indicators)
- [ ] Verify bold text doesn't cause formatting issues
- [ ] Commit changes with clear message

---

**Last Updated**: 2026-12-09 (documented hosting, Zaraz analytics setup, Cloudflare redirects, GSC validation)
**Current Site Status**: Production-ready, WCAG 2.1 Level A compliant
**Known Issues**: None blocking. See TODO.md for planned improvements.

## SEO Notes
- **Target keyword cluster**: "foolproof sourdough bread recipe" and variants - Google already associates the site with this
- **Canonical domain**: https://basicloaf.com/ (no www) - Cloudflare 301 redirect in place for www
- **All URLs are clean** (no .html extension) - canonicals, og:url, sitemap, and breadcrumb schema all consistent
- **FAQPage schema** on: advice.html, starter.html, ideas.html, bought-starter.html, troubleshooting.html, recipe.html, discard.html, dehydrating-starter.html
- **Hosting**: Cloudflare Pages, auto-deploys on push to `main`. Anything pushed to main goes live
- **Analytics**: GA4 (`G-HBY4GWTTJR`) is injected by Cloudflare Zaraz, not by the HTML. Never add a gtag snippet to any page (double counting). Zaraz blocking trigger "Not main site (block)" stops GA firing on the `ha` and `caloriez` subdomains. Custom event `etsy_click` is sent from script.js via `zaraz.track('etsy_click', {link_url})`; mark it as a key event in GA4 once the first click shows up
- **Analytics gotcha**: if a home network's DNS blocker (Pi-hole etc.) blocks Google Analytics, your own visits and test clicks won't appear in GA4 Realtime. Test from mobile data before assuming tracking is broken
- **Biggest remaining SEO lever**: backlinks - site has very few external links pointing to it
- **Cloudflare Redirect Rules** (all 301): `www.basicloaf.com` to `basicloaf.com`; `/techniques`, `/techniques.html`, `/tips`, `/tips.html` to `/advice`; `/boughtstarter` to `/bought-starter`; `/contact` to `/about`. 404.html also has JS fallbacks for these, but the Cloudflare rules are the real fix. Add new redirects there, not in the repo
- **Search Console**: Product snippet "missing price" fix (starter.html) submitted for validation 2026-12-08. Check the result in GSC
- **GSC baseline** (Nov 2025 - Feb 2026): 8 clicks, 242 impressions, avg position 25.7

## GSC Review Log
Review GSC every 4 weeks. Export Queries, Pages, and Coverage CSVs each time. Key metrics to track: clicks, impressions, avg position for target keywords, indexed page count, redirect/error count.

| Date | Clicks | Impressions | Avg Position | Notes |
|------|--------|-------------|--------------|-------|
| 2026-03-02 | 12 | 500 | ~15 | Baseline after audit. Fixed: internal .html links, schema, titles, meta descriptions. Pages indexed: 10. Non-indexed: 23 (mostly .html redirects). |
| 2026-12-08 | - | - | - | GSC + GA4 review. Shipped commit 0d07311 (titles, At a Glance, FAQs, video watch pages, ideas/about rework, Etsy click tracking). Product price fix validation started. |
| 2026-03-30 | - | - | - | Next review due. Watch: recipe.html for "foolproof sourdough bread recipe", ideas.html CTR, indexed count. |
