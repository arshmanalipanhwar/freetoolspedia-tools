# FreeToolsPedia Stage 2 Fix Pack — 13 Dec 2026

Sources: `audit-2026-12-13.md`, `stage1-fix-pack-2026-12-13.md`, live crawl 13 Dec 2026 (homepage, sitemap-pages.xml = 40 pages = 36 tools + 4 trust, robots.txt), latest theme backup XML in `~/workspace/browser_downloads/` (Header1 / Blog1 includables inspected). **NOT published.** Parent/browser agent implements in stages, backup first, in-place theme edits only, never gallery re-apply / full-template replace, never change a tool URL.

Stage 1 already live (do not redo): Privacy/About/Terms/Contact renamed+rewritten, homepage `<title>` conditional, broken merge/split/rotate links fixed, Copyright→Text Similarity Checker rename (URL kept), OG banner. Stage 2 = categories, H1, sitemap/robots, 270+ blogspot links, More-tools trim, FAFSA verdict.

**Order of implementation (one save at a time, verify live after each):**
1. Robots custom text (§4) — settings only, lowest risk.
2. Categories: chips + `data-cat` remap (§1) — one theme save.
3. Category pages (§2) — 8 new Blogger Pages, then nav/sidebar links.
4. H1 fix (§3) — separate theme save, rollback ready.
5. Blogspot links + More-tools trim (§5+§6) — page-body edits in batches of 4–5 pages.
6. FAFSA: no change now (§7).

---

## 1. Categories — 8 categories, every tool in exactly one

### 1.1 Mapping (36 tools, counts verified)

| data-cat | Label | Count | Tools (slug) |
|---|---|---|---|
| `money` | Money & Budget | 12 | 503020-budget-calculator, grocery-budget-calculator-free-usda, loan-calculator, mortgage-calculator, tip-calculator, invoice-generator, medical-bill-calculator, rent-increase-checker, childcare-vs-working-calculator, marketplace-fee-calculator, snap-benefits-calculator, fafsa-sai-calculator |
| `savings` | Savings | 4 | 52-week-savings-challenge-calculator, 100-envelope-challenge-calculator, emergency-fund-calculator, compound-interest-calculator-with |
| `tax` | Tax | 2 | no-tax-on-tips-calculator, side-hustle-tax-calculator |
| `pdf` | PDF | 3 | jpg-to-pdf, compress-pdf, merge-split-rotate-pdf |
| `image` | Image | 3 | image-converter, image-compressor, us-passport-photo-maker |
| `ai` | AI | 4 | ai-image-generator, ai-background-remover, speech-to-text, ai-caption-generator |
| `everyday` | Everyday | 5 | bmi-calculator, age-calculator, high-school-gpa-calculator, final-grade-calculator, dim-weight-calculator |
| `text` | Text | 3 | copyright-match-tool (Text Similarity Checker), qr-code-generator, password-generator |

Total 12+4+2+3+3+4+5+3 = **36 ✓**. Notes: FAFSA sits in Money & Budget (aid money; no Education category in Mahnoor's list). DIM Weight in Everyday (shipping/selling helper). Passport Photo in Image (it is a photo tool). Emergency Fund + Compound in Savings (not Money) — homepage card currently has emergency=`money`, compound=`money`; both change to `savings`.

### 1.2 What changes in the theme (exact)

Current live state (verified): chips are All / money / savings / everyday / text ("Text & Files"); 4 category cards with same `data-filter` values; filter JS (theme line ~5259) is generic — it compares card `data-cat` to chip `data-filter`, counts visible cards for the status line. **No JS change needed** for new categories; only HTML chips/cards + card `data-cat` values.

**(a) Replace the chips block** (inside `<div aria-label='Filter tools by category' class='mt-filters' …>`, theme ~line 3429) with:

```xml
<div aria-label='Filter tools by category' class='mt-filters' role='group'>
  <button aria-pressed='true' class='mt-filter-chip mt-active' data-filter='all' type='button'>All</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='money' type='button'>Money &amp; Budget</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='savings' type='button'>Savings</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='tax' type='button'>Tax</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='pdf' type='button'>PDF</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='image' type='button'>Image</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='ai' type='button'>AI</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='everyday' type='button'>Everyday</button>
  <button aria-pressed='false' class='mt-filter-chip' data-filter='text' type='button'>Text</button>
</div>
```

**(b) Category cards** (`.mt-cats`, theme ~line 3466): expand 4 cards → 8, same markup pattern, `data-filter` = data-cat value. Keep the existing 4 cards' text but fix two stale lines: Everyday card currently mentions QR/password (now Text) — replace its `<p>` with `BMI, age, GPA, final grades and shipping weight — quick answers for everyday questions.`; Text & Files card becomes Text with `<p>Compare two texts, make QR codes and generate strong passwords.</p>`. Add 4 new cards:

```xml
<div aria-label='Tax - show tools' class='mt-cat-card' data-filter='tax' role='button' tabindex='0'>
  <span class='mt-cat-icon'>🧾</span>
  <h3>Tax</h3>
  <p>Tips and overtime deduction, and how much side-hustle income to set aside for taxes.</p>
  <span class='mt-cat-link'>Tools List &#8594;</span>
</div>
<div aria-label='PDF - show tools' class='mt-cat-card' data-filter='pdf' role='button' tabindex='0'>
  <span class='mt-cat-icon'>📄</span>
  <h3>PDF</h3>
  <p>Turn photos into a PDF, shrink a PDF to an exact size, and merge, split or rotate pages.</p>
  <span class='mt-cat-link'>Tools List &#8594;</span>
</div>
<div aria-label='Image - show tools' class='mt-cat-card' data-filter='image' role='button' tabindex='0'>
  <span class='mt-cat-icon'>🖼</span>
  <h3>Image</h3>
  <p>Convert, resize and compress images, and make a US passport photo at home.</p>
  <span class='mt-cat-link'>Tools List &#8594;</span>
</div>
<div aria-label='AI - show tools' class='mt-cat-card' data-filter='ai' role='button' tabindex='0'>
  <span class='mt-cat-icon'>🤖</span>
  <h3>AI</h3>
  <p>Generate images and captions, remove photo backgrounds and turn speech into text.</p>
  <span class='mt-cat-link'>Tools List &#8594;</span>
</div>
```

Check `.mt-cats` CSS grid handles 8 cards (likely 4-col desktop → 2 rows; if it is `grid-template-columns:repeat(4,1fr)` it wraps fine; mobile check 2-col/1-col). Do not change CSS unless cards overflow.

**(c) Card `data-cat` remap** — edit each homepage `.tool-card` opening tag. Only these cards change value (all others already correct):

| Card | From | To |
|---|---|---|
| Emergency Fund Calculator | money | savings |
| Compound Interest Calculator | money | savings |
| Merge, Split and Rotate PDF | text | pdf |
| Image Compressor | text | image |
| AI Image Generator | text | ai |
| AI Background Remover | text | ai |
| Speech to Text | text | ai |
| AI Caption Generator | text | ai |
| JPG to PDF | text | pdf |
| Compress PDF | text | pdf |
| Image Converter and Resizer | text | image |
| No Tax on Tips Calculator | money | tax |
| Side Hustle Tax Calculator | money | tax |
| US Passport Photo Maker | text | image |
| QR Code Generator | everyday | text |
| Password Generator | everyday | text |
| DIM Weight Calculator | text | everyday |

17 card edits. Verify after save by clicking every chip; expected status counts: All 36, Money & Budget 12, Savings 4, Tax 2, PDF 3, Image 3, AI 4, Everyday 5, Text 3. Also test search still resets to All and category click scrolls to grid (existing JS). **Grid safety:** cards live inside `.tool-grid` ending right before `<p class='mt-no-results'>` — do not add/remove any `</div>` in the card list (13 Dec grid break was exactly that).

---

## 2. Category pages plan

8 new Blogger **Pages** (Pages, not Posts — same as tools). Short title first to force the slug, then full title + search description. Body: NO H1 (theme post-title becomes H1 after §3), intro 2–3 sentences, then tool list as cards/links with one-line descriptions, then 2–3 sentence closing + link home. Reuse `.tool-grid`/`.tool-card` markup from homepage cards so styling is automatic (`.post-body .tool-grid` CSS already exists). Copy each tool's homepage card HTML, **without** `data-cat` (harmless if left, but cleaner without).

| Slug (short title to type first) | Full title | Search description (≤150c) |
|---|---|---|
| money-budget-tools | Money & Budget Calculators - Free \| FreeToolsPedia | Free money and budget calculators: 50/30/20 budget, loans, mortgage, medical bills, rent, SNAP and more. No sign-up. |
| savings-tools | Savings Calculators & Challenges - Free \| FreeToolsPedia | Free savings tools: 52-week and 100-envelope challenges, emergency fund and compound interest calculators. |
| tax-tools | Tax Calculators 2026 - Free \| FreeToolsPedia | Free 2026 tax calculators: no tax on tips and overtime, and side-hustle tax set-aside for 1099 income. |
| pdf-tools | Free PDF Tools - Convert, Compress, Merge \| FreeToolsPedia | Free PDF tools with no upload: JPG to PDF, compress PDF to an exact size, merge, split and rotate PDF pages. |
| image-tools | Free Image Tools - Convert & Compress \| FreeToolsPedia | Free image tools: convert and resize JPG, PNG and WebP, compress to a target size, US passport photo maker. |
| ai-tools | Free AI Tools - Image, Caption, Speech \| FreeToolsPedia | Free AI tools: image generator, caption generator, background remover and speech to text. No sign-up. |
| everyday-tools | Everyday Calculators - BMI, Age, GPA \| FreeToolsPedia | Free everyday calculators: BMI, age, high school GPA, final grade and shipping dimensional weight. |
| text-tools | Text Tools - Similarity, QR, Password \| FreeToolsPedia | Free text tools: text similarity checker, QR code generator and strong password generator, in your browser. |

Intro copy (simple English, honest AI privacy line on AI page):
- Money & Budget: "Plan your pay, bills and big costs with free calculators that run in your browser. No sign-up, no download — enter your numbers and get a clear answer."
- Savings: "Small amounts add up. Use these free savings challenges and calculators to set a goal and watch it grow week by week."
- Tax: "Free estimators for 2026 US tax questions. They are planning estimates, not tax advice — check important figures with a tax professional."
- PDF: "Convert, shrink and organize PDF files without uploading them. Your files stay on your own device."
- Image: "Convert, resize and compress images in your browser, or make a passport photo at home. No upload, no watermark."
- AI: "Free AI tools with no sign-up. The image and caption generators send your prompt to a free AI service, so never type private information. Background remover and speech to text run in your browser."
- Everyday: "Quick answers for health, school and shipping questions — free, instant and in your browser."
- Text: "Simple text tools that run in your browser: compare two texts, make a QR code, or generate a strong password."

Linking: (1) homepage category cards — keep click-to-filter behaviour, do NOT turn cards into page links (filter is the tested UX); instead add one line under `.mt-cats`: `Browse by category: <a href='/p/money-budget-tools.html'>Money & Budget</a> · …` with all 8 (crawlable links). (2) Nav PageList1: replace the 2 tool links (50/30/20, 52-Week) with Money & Budget, Savings, PDF, AI category links; keep Home, About, Contact, Privacy, Terms. Edit via Blogger Layout → Page List widget (safer than theme JSON). (3) Sidebar LinkList1 "Free Tools" (all 36): trim to 8 category links + 6 popular tools (audit #9) — do this only after category pages are live and verified. (4) Each tool page More-tools box gets a final line: `More in <a href='/p/<category>-tools.html'><Category></a>` (added during §6 batch edits).

Publish category pages one at a time, verify live, then submit each URL in Search Console (within quota) + Bing. Sitemap-pages.xml picks them up automatically.

---

## 3. H1 fix — exact theme conditional approach

Verified current state: every page has exactly one H1 = "FreeToolsPedia" from Header1 widget (`super.title` includable, hidden by CSS because logo replaces it, `imagePlacement=REPLACE`); tool/trust name is `<h3 class='post-title entry-title'>` in Blog1 `postTitle` includable (theme ~line 4473); homepage hero is `<h2 class='mt-hero-title'>` (line 3414); snippeted post titles are H3 (keep — homepage post list must not become H1).

Three edits, **one theme save**, backup first:

**Edit A — Header1 title includable** (theme ~line 3320, inside `<b:widget id='Header1'>`). Replace:

```xml
<b:includable id='title'>
  <div>
    <b:class cond='data:this.imagePlacement == "REPLACE"' name='replaced'/>
    <b:include name='super.title'/>
  </div>
</b:includable>
```

with (site name as plain div, never H1, same hidden-when-replaced behaviour):

```xml
<b:includable id='title'>
  <div class='site-title'>
    <b:class cond='data:this.imagePlacement == "REPLACE"' name='replaced'/>
    <a expr:href='data:blog.homepageUrl'><data:this.title/></a>
  </div>
</b:includable>
```

Risk check: if Blogger rejects `data:this.title` in this widget context, fallback is literal text `FreeToolsPedia` inside the link (brand name is fixed). Visual must be unchanged (logo still shows, title still hidden via `.replaced`).

**Edit B — Blog1 `postTitle` includable** (theme ~line 4473; the one with `entry-title` class — do NOT touch the two `snippetedPostTitle` H3s). Replace:

```xml
<b:includable id='postTitle' var='post'>
  <a expr:name='data:post.id'/>
  <b:if cond='data:post.title != ""'>
    <h3 class='post-title entry-title'>
      <b:if cond='data:post.link or (data:post.url and data:view.url != data:post.url)'>
        <a expr:href='data:post.url'><data:post.title/></a>
      <b:else/>
        <data:post.title/>
      </b:if>
    </h3>
  </b:if>
</b:includable>
```

with conditional H1 on single item (tool page, trust page, welcome post), H3 in lists:

```xml
<b:includable id='postTitle' var='post'>
  <a expr:name='data:post.id'/>
  <b:if cond='data:post.title != ""'>
    <b:if cond='data:view.isSingleItem'>
      <h1 class='post-title entry-title'><data:post.title/></h1>
    <b:else/>
      <h3 class='post-title entry-title'>
        <b:if cond='data:post.link or (data:post.url and data:view.url != data:post.url)'>
          <a expr:href='data:post.url'><data:post.title/></a>
        <b:else/>
          <data:post.title/>
        </b:if>
      </h3>
    </b:if>
  </b:if>
</b:includable>
```

CSS: `.post-title` already styled (28px, line 2687) so look is unchanged; add nothing. If `data:view.isSingleItem` is rejected, fallback condition: `data:view.isPost or data:view.isPage`.

**Edit C — Homepage hero** (line 3414): `<h2 class='mt-hero-title'>Free Online <span class='mt-blue'>Tools</span> for Every Need</h2>` → `<h1 class='mt-hero-title'>Free Online <span class='mt-blue'>Calculators &amp; Tools</span> for Everyday Tasks</h1>`. `.mt-hero-title` CSS (42px) already controls size — no visual change beyond wording. Also fix the false privacy line in the same homepage block while here (audit/Stage 1 truth): feature card "Every calculation happens in your browser. We collect nothing." → "Most tools run in your browser. AI image and caption tools send your prompt to a free AI service." and hero sub "Instant answers, right in your browser" is acceptable for calculators but change to "Instant answers, no sign-up needed." to be safe.

Result: homepage H1 = hero headline; tool/trust/post pages H1 = page title; lists keep H3; exactly one H1 per page; no H1 inside tool bodies (existing rule ✓). Verify live: homepage, one tool (loan), one trust (privacy), welcome post, one category page — view-source count `<h1` = 1 each, correct text, layout/logo/cards unchanged, search+filter still work. Rollback: restore backup XML.

Do NOT combine this save with §1 categories save.

---

## 4. Sitemap / robots — exact text

Current live robots.txt (verified 13 Dec): Mediapartners-Google allow-all, `Disallow: /search`, `Disallow: /share-widget`, only `Sitemap: …/sitemap.xml` (1 post). `sitemap-pages.xml` (40 pages) missing.

Blogger → Settings → Crawlers and indexing → **Enable custom robots.txt: ON** → paste exactly:

```
User-agent: Mediapartners-Google
Disallow:

User-agent: *
Disallow: /search
Disallow: /search?*
Disallow: /share-widget
Allow: /

Sitemap: https://www.freetoolspedia.com/sitemap.xml
Sitemap: https://www.freetoolspedia.com/sitemap-pages.xml
```

Notes: keep the Mediapartners-Google block (AdSense crawler). No `Disallow: /p/` ever (tools live there). Homepage is in neither Blogger sitemap — platform limit, do not fake a sitemap file; internal links + category pages + GSC Request Indexing cover discovery. After save: open https://www.freetoolspedia.com/robots.txt and verify both Sitemap lines; then Search Console (domain property freetoolspedia.com) → Sitemaps → resubmit `sitemap.xml` and `sitemap-pages.xml`; Bing Webmaster → same two. Report "submitted", never "indexed".

---

## 5. Old blogspot links — exact replacement strategy

Live recount 13 Dec (after Stage 1): **291 occurrences** of `mydailytoolbox.blogspot.com` across 23 tool pages (audit said 270; difference = recount method/Stage 1 timing — use per-page counts below as the work list). Newer pages (13 USA/top-3 tools + trust pages) are already clean (0).

Per-page counts (work list):
- 18 each: invoice-generator, image-compressor, merge-split-rotate-pdf
- 17 each: compound-interest-calculator-with, qr-code-generator
- 15 each: high-school-gpa-calculator, emergency-fund-calculator, password-generator, age-calculator, tip-calculator, final-grade-calculator, mortgage-calculator, bmi-calculator, loan-calculator
- 11 each: ai-caption-generator, speech-to-text, ai-background-remover, ai-image-generator
- 6 each: copyright-match-tool, 100-envelope-challenge-calculator
- 4 each: grocery-budget-calculator-free-usda, 503020-budget-calculator, 52-week-savings-challenge-calculator

Strategy — combine with §6 so each page is opened **once**:
1. In Blogger Page editor → HTML view → find/replace in that page body:
   - `https://mydailytoolbox.blogspot.com/` → `https://www.freetoolspedia.com/`
   - `http://mydailytoolbox.blogspot.com/` → `https://www.freetoolspedia.com/` (if any)
   - `mydailytoolbox.blogspot.com` (bare, e.g. in JSON-LD `url`) → `www.freetoolspedia.com`
   - `MyDailyToolbox` → `FreeToolsPedia` (body text/alt/schema name; check sentence still reads right)
   - `/p/compound-interest-calculator-with-withdrawals.html` → `/p/compound-interest-calculator-with.html` (broken slug, audit #2)
   - `/p/copyright-match-tool.html` link **text** "Copyright Match Tool" → "Text Similarity Checker" (URL unchanged)
2. Then trim that page's More-tools box per §6 mapping (this alone deletes most of the 15–18 links per page).
3. Publish, open live page, confirm: tool still works (one real calculation), no blogspot string in view-source, More-tools = 4–6 links + category line.
4. Batches of 4–5 pages, highest count first: Batch 1 invoice/image-compressor/merge-pdf/compound/qr; Batch 2 gpa/emergency/password/age/tip; Batch 3 final-grade/mortgage/bmi/loan/ai-image; Batch 4 ai-bg/speech/caption/copyright/envelope; Batch 5 grocery/503020/52-week. Report per batch; do not claim all 291 gone until recount = 0.
5. Also check sidebar LinkList1 + footer HTML1 widget for blogspot hrefs (theme-level; fix in Layout widgets, not page bodies). Welcome post body likewise (retitle already done Stage 1; check links).
6. Source files in `~/workspace/blogger-tools/*-publish.html` for these older tools should be updated to match after each batch, so a future re-publish does not reintroduce blogspot links.

---

## 6. More-tools lists — trim to 4–6 related per tool

Rule: replace each page's long More-tools list with the 5 related tools below (same category first, then nearest neighbour category), all links `https://www.freetoolspedia.com/p/<slug>.html`, link text = short tool name, no self-link, plus final category line (§2). Keep existing box heading/CSS classes; only swap the `<li>`/`<a>` items. USA 10 tools: their lists are already short — only remove self-links (medical-bill, fafsa, marketplace, dim-weight noted at publish) and add category line; align to mapping below where easy.

| Tool | Related 5 (slugs) |
|---|---|
| 503020-budget-calculator | grocery-budget-calculator-free-usda, emergency-fund-calculator, 52-week-savings-challenge-calculator, loan-calculator, snap-benefits-calculator |
| grocery-budget-calculator-free-usda | 503020-budget-calculator, snap-benefits-calculator, tip-calculator, emergency-fund-calculator, 100-envelope-challenge-calculator |
| loan-calculator | mortgage-calculator, 503020-budget-calculator, compound-interest-calculator-with, emergency-fund-calculator, tip-calculator |
| mortgage-calculator | loan-calculator, rent-increase-checker, 503020-budget-calculator, emergency-fund-calculator, compound-interest-calculator-with |
| tip-calculator | 503020-budget-calculator, grocery-budget-calculator-free-usda, loan-calculator, side-hustle-tax-calculator, no-tax-on-tips-calculator |
| invoice-generator | marketplace-fee-calculator, side-hustle-tax-calculator, dim-weight-calculator, 503020-budget-calculator, qr-code-generator |
| medical-bill-calculator | snap-benefits-calculator, childcare-vs-working-calculator, 503020-budget-calculator, emergency-fund-calculator, fafsa-sai-calculator |
| rent-increase-checker | mortgage-calculator, 503020-budget-calculator, loan-calculator, childcare-vs-working-calculator, emergency-fund-calculator |
| childcare-vs-working-calculator | 503020-budget-calculator, medical-bill-calculator, side-hustle-tax-calculator, snap-benefits-calculator, emergency-fund-calculator |
| marketplace-fee-calculator | invoice-generator, dim-weight-calculator, side-hustle-tax-calculator, qr-code-generator, image-compressor |
| snap-benefits-calculator | grocery-budget-calculator-free-usda, 503020-budget-calculator, medical-bill-calculator, childcare-vs-working-calculator, fafsa-sai-calculator |
| fafsa-sai-calculator | final-grade-calculator, high-school-gpa-calculator, 503020-budget-calculator, snap-benefits-calculator, loan-calculator |
| 52-week-savings-challenge-calculator | 100-envelope-challenge-calculator, emergency-fund-calculator, compound-interest-calculator-with, 503020-budget-calculator, grocery-budget-calculator-free-usda |
| 100-envelope-challenge-calculator | 52-week-savings-challenge-calculator, emergency-fund-calculator, compound-interest-calculator-with, 503020-budget-calculator, tip-calculator |
| emergency-fund-calculator | 503020-budget-calculator, 52-week-savings-challenge-calculator, 100-envelope-challenge-calculator, compound-interest-calculator-with, grocery-budget-calculator-free-usda |
| compound-interest-calculator-with | emergency-fund-calculator, 52-week-savings-challenge-calculator, 100-envelope-challenge-calculator, loan-calculator, mortgage-calculator |
| no-tax-on-tips-calculator | side-hustle-tax-calculator, tip-calculator, 503020-budget-calculator, snap-benefits-calculator, childcare-vs-working-calculator |
| side-hustle-tax-calculator | no-tax-on-tips-calculator, invoice-generator, marketplace-fee-calculator, 503020-budget-calculator, childcare-vs-working-calculator |
| jpg-to-pdf | compress-pdf, merge-split-rotate-pdf, image-converter, image-compressor, us-passport-photo-maker |
| compress-pdf | jpg-to-pdf, merge-split-rotate-pdf, image-compressor, image-converter, invoice-generator |
| merge-split-rotate-pdf | jpg-to-pdf, compress-pdf, image-converter, image-compressor, invoice-generator |
| image-converter | image-compressor, jpg-to-pdf, us-passport-photo-maker, ai-background-remover, compress-pdf |
| image-compressor | image-converter, jpg-to-pdf, ai-background-remover, us-passport-photo-maker, compress-pdf |
| us-passport-photo-maker | image-compressor, image-converter, ai-background-remover, jpg-to-pdf, compress-pdf |
| ai-image-generator | ai-caption-generator, ai-background-remover, image-converter, image-compressor, speech-to-text |
| ai-background-remover | ai-image-generator, image-compressor, image-converter, us-passport-photo-maker, ai-caption-generator |
| speech-to-text | ai-caption-generator, ai-image-generator, copyright-match-tool, ai-background-remover, qr-code-generator |
| ai-caption-generator | ai-image-generator, speech-to-text, copyright-match-tool, ai-background-remover, qr-code-generator |
| bmi-calculator | age-calculator, medical-bill-calculator, grocery-budget-calculator-free-usda, final-grade-calculator, snap-benefits-calculator |
| age-calculator | bmi-calculator, final-grade-calculator, high-school-gpa-calculator, password-generator, qr-code-generator |
| high-school-gpa-calculator | final-grade-calculator, fafsa-sai-calculator, age-calculator, 503020-budget-calculator, copyright-match-tool |
| final-grade-calculator | high-school-gpa-calculator, fafsa-sai-calculator, age-calculator, bmi-calculator, copyright-match-tool |
| dim-weight-calculator | marketplace-fee-calculator, invoice-generator, image-compressor, qr-code-generator, side-hustle-tax-calculator |
| copyright-match-tool | ai-caption-generator, speech-to-text, password-generator, qr-code-generator, final-grade-calculator |
| qr-code-generator | password-generator, copyright-match-tool, invoice-generator, ai-caption-generator, dim-weight-calculator |
| password-generator | qr-code-generator, copyright-match-tool, age-calculator, ai-caption-generator, invoice-generator |

When routine's 5 pending tools publish (word-counter, percentage, unit-converter, sleep, lcm-hcf — 404 at audit, not in sitemap 13 Dec), slot them: word-counter→Text, percentage→Everyday, unit-converter→Everyday, sleep→Everyday, lcm-hcf→Everyday; update counts/chips verification and swap word-counter into copyright/qr More-tools. Do not pre-link them before they are live.

---

## 7. FAFSA 2027-28 — official research verdict (13 Dec 2026)

**Officially published:** Federal Student Aid released the **2027–28 Student Aid Index (SAI) and Pell Grant Eligibility Guide** (Version 1, June 2026; announced 12 June 2026, APP-26-08) with updated SAI worksheets/tables, and the 2027–28 FSA Handbook chapters. 2027–28 FAFSA uses **2025 tax year** data. SAI formulas A/B/C and poverty-guideline Pell eligibility percentages are in that guide.
- Guide PDF: https://fsapartners.ed.gov/sites/default/files/2026-06/2728StudentAidIndexSAIandPellGrantEligibilityGuide.pdf
- Announcement: https://fsapartners.ed.gov/knowledge-center/library/electronic-announcements/2026-06-12/availability-2027-28-student-aid-index-sai-and-pell-grant-eligibility-guide

**NOT officially published:** the **2027–28 maximum (and minimum) Pell Grant dollar amount**. It depends on FY2027 appropriations, not yet enacted as of 11–13 Dec 2026 reporting; proposals seen ($7,395 keep / $7,445 raise) are bills, not law — **do not use either as the 2027–28 figure**. Current official maximum remains **2026–27: $7,395** (minimum $740), which is what our page uses and labels.

**Decision:** Do NOT relabel the calculator "2027-28" yet. Keep title/content "2026-27" honest. Two safe options:
1. **Wait (recommended):** update in one go when FSA announces 2027–28 Pell amounts (expected early 2027, based on prior cycle) — then rebuild tables from the official guide + announced max, retest worked examples.
2. **Partial now:** add one honest line to the page: "The 2027–28 FAFSA uses 2025 tax returns. The 2027–28 maximum Pell Grant has not been announced yet, so this estimator uses the official 2026–27 figures." No number changes.
Never present $7,395/$7,445 as the announced 2027–28 maximum.

---

## 8. Browser-agent checklist (in order)

1. Robots custom text (§4) → verify /robots.txt → resubmit both sitemaps GSC+Bing.
2. Theme backup → categories chips/cards/data-cat (§1) → verify chip counts 36/12/4/2/3/3/4/5/3 + search.
3. Publish 8 category pages (§2) one by one → homepage browse-by-category link line → nav update → sidebar trim.
4. Theme backup → H1 edits A+B+C (§3) → verify 1×H1 on home/tool/trust/post/category, layout unchanged.
5. Blogspot+More-tools batches (§5+§6), 4–5 pages/batch, live-test each tool, recount blogspot = 0 at end.
6. FAFSA: option 2 line only, or nothing (§7). No 2027-28 relabel.
Report each step live-verified; never claim indexed/ranking; rollback = backup XML restore.
