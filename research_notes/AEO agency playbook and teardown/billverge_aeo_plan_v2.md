# BillVerge AEO Plan v2: Month-End Close and Finance-Ops Automation

Research date: 2026-12-01. This version replaces the category work in `billverge_aeo_plan.md`. The founder confirmed that BillVerge is **finance back-office / month-end close automation**, not ticketing or helpdesk software. The generic AEO findings in v1 still apply and are not repeated here: third-party citation share, listicle dominance, Reddit/YouTube/LinkedIn shares, the Ramp/Profound case study, and branded mentions mattering more than backlinks. See v1 for those sources.

Method: I read billverge.com directly with curl and Playwright (Chromium): all 21 sitemap URLs, robots.txt, llms.txt and JSON-LD. Competitor and citation research used web search plus curl on a few listicles. Reddit could not be searched (the search tool blocks reddit.com), and G2 pages came only through search snippets. Vendor-reported numbers are flagged.

---

## 1. billverge.com today: product, messaging, technical readiness

### 1.1 What the site says BillVerge is
- **Category line (title, H1 on /about, Organization schema):** "The operating system for finance back offices." Homepage meta description: "AI agents reconcile Stripe and bank to QuickBooks or Xero, chase invoices, stop duplicate payments and run your close. You approve every entry in Slack. Prices from $29/mo." [billverge.com](https://www.billverge.com)
- **Six products on one data core and one Slack app** ([/products](https://www.billverge.com/products), [/llms.txt](https://www.billverge.com/llms.txt)):

| Product | What it does | Status | Price (founding) |
|---|---|---|---|
| BV Intake | Finance request management in Slack (/bv, email forward), SLAs, approvals by amount, masking of bank details | **Live** | Free for 3 users; $29/mo unlimited |
| BV Recon | Stripe payout + bank + QBO/Xero reconciliation, explains gaps | Early access | $79/mo (1k txns), $199 (5k) |
| BV Exceptions | One queue for recon breaks, with owners, aging and suggested fixes | Early access | Included |
| BV Payables Guard | Duplicate invoice/payment detection, vendor bank-change alerts before the pay run | Early access | $69/mo (300 bills), $149 |
| BV Collect | Cash application, remittance reading, drafted follow-ups | Early access | $149/mo, $299 |
| BV Close | Close checklist tied to live recon status, flux analysis, drafted variance commentary, period lock, late-entry detection | Early access | $149/mo per entity |
| BillVerge OS | All six | n/a | $499/mo; $899 for 2x volume |

- **ICP stated on the homepage:** "2 to 20 person finance teams at $5M to $100M companies", QuickBooks Online and Xero first. Homepage table: "Enterprise close software, minus the enterprise", BillVerge vs "typical enterprise close suite" (vendor unnamed). [billverge.com](https://www.billverge.com)
- **Integrations:** Slack and Gmail are live. Stripe, bank CSV, QBO and Xero are in early access. **NetSuite is planned for 2027.** SOC 2 Type I is planned for 2027. [/integrations](https://www.billverge.com/integrations), [/security](https://www.billverge.com/security)
- **Origin story is public:** "BillVerge started as a Slack ticketing tool for finance teams. That product is now BV Intake." [/about](https://www.billverge.com/about). That history is why older search snippets described BillVerge as a helpdesk.
- **Proof:** none yet. The site shows no customer names, logos, testimonials or case studies ("We do not publish customer names or metrics without permission"), and all product figures are labelled example data.

**Verdict on positioning.** The site has already moved away from ticketing. Across all 21 pages the word "ticket" appears twice and "helpdesk" never appears. The gaps are elsewhere (next section).

### 1.2 Gaps between the current messaging and close-automation positioning
1. **The category noun is invented, and buyers don't search for it.** "Operating system for finance back offices" is not a phrase buyers type or AI engines group vendors under. The terms that are used are *month-end close software*, *financial close software* (G2's category name), *close automation*, *account reconciliation software*, and *AI accounting agents*. The homepage H1 ("Export. VLOOKUP. Tie out. Chase. Approve.") contains none of them, and the phrase "month-end close" appears only once on the homepage.
   - **Fix:** keep the brand line, and add a plain entity sentence in the H1/subhead, Organization `description`, llms.txt, and every profile. Suggested: *"BillVerge is month-end close and reconciliation automation for finance teams on QuickBooks Online and Xero."*
2. **The flagship for AEO (Close) is in early access. Only Intake, the former ticketing product, is live.** If AI engines learn "BillVerge = Slack finance requests" first, the old helpdesk framing comes back.
   - **Fix:** lead every entity description with close/reconciliation. Describe Intake as "the intake layer of the close", not as a standalone category.
   - Keep the honest "early access" labels. They protect accuracy-sensitive prompts like "is BillVerge available now?"
3. **No comparison, alternatives, glossary or checklist content.** /compare, /vs/*, /customers and /solutions all return 404. The guides cover only Stripe reconciliation (3 articles). Competitors own those formats (section 3).
4. **The ICP and price advantage is real but hidden behind an unnamed foil.** The "typical enterprise close suite" table should become named, fair comparison pages (BillVerge vs FloQast, Numeric, BlackLine).
   - Published pricing is a citable differentiator. FloQast, BlackLine, Adra, Ledge and Nominal publish no prices. Numeric publishes only its Essentials tier.
5. **No persona language.** "Controller" appears once in the whole site (on /demo). No pages target controllers, accounting managers, fractional CFOs or outsourced accounting firms, and there is no QBO→NetSuite "outgrowing" content.
6. **No third-party entity footprint.** A web search for "BillVerge" returns only BILL, BillGO and other look-alikes ([search run 2026-12-01]). Organization schema has no `sameAs`, `founder`, `foundingDate` or `address`. The v1 note that the company is Atlanta-based appears nowhere on the site.
7. **A stale indexed URL.** `/home/` (the old helpdesk page that search snippets quoted) now returns 308 → `/home` → **404**. Make it a 301 to `/` or `/products/close`, then re-request indexing.
8. **Pricing-page extraction risk.** /pricing shows a struck-through "Contact sales for pricing" above the H1. Text-only crawlers drop the strikethrough and may read "Contact sales for pricing" as a fact. Remove it or render it as an image or aria-hidden.

### 1.3 Technical AEO readiness: strong
| Check | Result |
|---|---|
| Redirect | `billverge.com` → 301 → `https://www.billverge.com/` (canonical www) |
| robots.txt | `User-Agent: *` gets `Allow: /` with app paths disallowed. **Explicit allow groups** for Googlebot, Bingbot, GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Google-Extended and Applebot. Disallows like `/close` and `/recon` match only app routes; `/products/close` stays crawlable. [robots.txt](https://www.billverge.com/robots.txt) |
| Crawler UA test | GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and Googlebot UAs all get HTTP 200 (no WAF blocking) |
| Sitemap | 21 URLs with lastmod dates. [sitemap.xml](https://www.billverge.com/sitemap.xml) |
| llms.txt | Present, accurate and detailed, including prices and live/early-access status. [llms.txt](https://www.billverge.com/llms.txt) |
| Rendering | Next.js SSR/static (`x-nextjs-cache: HIT`). curl HTML contains 90–99% of rendered words on every page, so content is **server-rendered**, not JS-only |
| Titles/meta | Unique, descriptive titles and metas on all pages (e.g. "BV Close: month-end close software and checklist") |
| Schema | Organization + WebSite sitewide. FAQPage on the homepage, product pages and pricing. SoftwareApplication + Offer/UnitPriceSpecification on product pages. Article on guides. BreadcrumbList. All JSON-LD is present in raw HTML |
| OG tags | Present (og:image 1200x630) |
| Missing | `sameAs` and founder data in Organization; author/Person schema on guides (no bylines); `dateModified` visibility on guides; no comparison or ItemList content |

**Takeaway:** the technical foundation is better than most funded competitors' and needs only the small fixes above. The constraint is **content coverage and off-site presence**, not crawlability.

---

## 2. Category and competitors

### 2.1 Which category to claim
AI engines and listicles group this space under **"financial close software" / "month-end close software"**. The close-*management* vs close-*automation* split is a common framing. CFO Shortlist describes FloQast as close management (checklists and sign-offs around Excel reconciliations) and says most alternatives are close automation. [CFO Shortlist](https://www.cfoshortlist.com/reports/floqast-alternatives); Ramp's FAQ uses the same split. [Ramp](https://ramp.com/blog/floqast-alternatives)

**Recommended claim:** *"Close automation for QuickBooks Online and Xero teams (with Stripe)."* That gives three nested prompt territories:
1. **Head (contested):** month-end close software, close automation software, financial close software.
2. **Body (winnable in 90 days):** close automation for QuickBooks/Xero; FloQast/Numeric alternatives for small teams; affordable close software; close software with published pricing; Slack-based close.
3. **Wedge (already partly owned):** Stripe payout reconciliation, duplicate payment detection for QBO/Xero, cash application for QBO/Xero.

The free Payout Reconciler and the existing guides are the entry point.

### 2.2 Competitor map, ranked by relevance to BillVerge's ICP (2–20 person teams, $5M–$100M, QBO/Xero)

| Tier | Vendor | Segment / ledger | Pricing transparency | Comparison/alternatives content they publish |
|---|---|---|---|---|
| **A: head-to-head** | **Numeric** | AI close for startups→mid-market; QBO, NetSuite and others | Partial: Essentials ~$30/user/mo published; Growth and Enterprise quote-only ([Numeric pricing](https://www.numeric.io/pricing); [Toolradar](https://toolradar.com/tools/numeric/pricing)); Vendr median ~$15k/yr ([Vendr](https://www.vendr.com/marketplace/numeric)) | Very heavy: "15 Best Financial Close Software" (ranks itself #1) ([Numeric](https://www.numeric.io/blog/financial-close-software)), Numeric vs FloQast ([link](https://numeric.io/compare/numeric-vs-floqast)), BlackLine alternatives ([link](https://www.numeric.io/blog/blackline-competitors-top-blackline-alternatives)), FloQast pricing/reviews/alternatives posts ([link](https://numeric.io/blog/floqast-pricing)), Rillet vs Campfire ([link](https://www.numeric.io/blog/rillet-vs-campfire)), QBO integration page ([link](https://www.numeric.io/integrations/quickbooks)) and a close checklist template ([link](https://www.numeric.io/template/month-end-close-checklist-template)). **The AEO benchmark to beat.** |
| A | **FloQast** | Mid-market close management (Excel-centric); 3,500+ teams per CFO Shortlist | Quote-only. Third-party estimates: ~$12k–$50k/yr, Vendr median ~$24k, SMB average ~$43k (SpendHound) ([Numeric on FloQast pricing](https://numeric.io/blog/floqast-pricing); [SpendHound](https://www.spendhound.com/marketplace/floqast-pricing); [Vendr](https://www.vendr.com/marketplace/floqast)) | Competitor pages (e.g. [FloQast vs Numeric](https://www.floqast.com/competitors/floqast-vs-numeric)), a checklist template ([FloQast](https://www.floqast.com/blog/month-end-close-checklist)) and an AI variance-analysis guide ([link](https://floqast.com/blog/the-caos-guide-to-ai-powered-variance-analysis)) |
| A | **Ramp (Ramp Stack)** | Spend platform moving into close | Bundled | "FloQast alternatives" (Ramp Stack ranked #1), "Numeric alternatives", Numeric vs FloQast vs Ramp Stack ([Ramp](https://ramp.com/blog/floqast-alternatives); [Ramp](https://ramp.com/blog/numeric-alternatives); [Ramp](https://ramp.com/blog/numeric-vs-floqast-vs-ramp-stack)) |
| A | **QBO/Xero close and review tools: Xenett, Double, Booke AI, Docyt, Truewind** | QBO/Xero; mostly sold to bookkeeping/accounting firms (Truewind is partly a managed service) | Mostly published: Double ~$10/client/mo, Booke $129–$799/mo, Docyt ~$99/entity/mo (third-party figures) ([Rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-accounting-2026); [Capterra Xenett](https://www.capterra.com/p/10036069/Xenett/)) | Light. Their lists are mostly about bookkeeping-firm workflows ([Xero AI close guide](https://www.xero.com/us/guides/ai-month-end-close/); [ScaleXP](https://www.scalexp.com/blog/ai-month-end-close-for-xero-and-quickbooks-what-gets-automated-and-what-doesnt/)) |
| A (wedge) | **Stripe↔ledger sync: Synder, PayTraQer, Webgility** | Stripe→QBO/Xero | Published | Own the "reconcile Stripe in QuickBooks" SERP ([Synder](https://synder.com/blog/how-to-reconcile-stripe-payments-in-quickbooks/); [Webgility](https://www.webgility.com/blog/stripe-reconciliation)) |
| **B: adjacent "replace the ledger"** | **Puzzle, Digits, Rillet, Campfire, DualEntry** | AI-native GL/ERP for startups | Puzzle/Digits published; Rillet/Campfire quote-only | Very heavy listicle publishers: Puzzle's "financial close automation software for startups" ranks itself #1 ([Puzzle](https://puzzle.io/blog/financial-close-automation-software-startups)); DualEntry's "12 best month-end close software" ranks itself #1 ([DualEntry](https://www.dualentry.com/blog/best-month-end-close-software)); ERP Research's AI-native ERP roundup ([link](https://erpresearch.com/en-us/ai-native-erp)) |
| B | **Ledge** | Agentic AI close; Tel Aviv; ~$9M seed (NEA) ([CB Insights](https://www.cbinsights.com/company/ledge/financials)) | None found | "FloQast vs Numeric: what finance leaders say" ([Ledge](https://www.ledge.co/content/floqast-vs-numeric-what-finance-leaders-and-controllers-say)) |
| B | **Nominal** | Agentic close for mid-market/enterprise multi-entity; $20M Series A 2025 (Next47, Workday Ventures) ([CFO Dive](https://www.cfodive.com/press-release/20250709-nominal-secures-20m-series-a-to-power-financial-operations-with-ai-agents-1/)) | None found ([Capterra](https://www.capterra.com/p/10030234/Nominal/)) | BlackLine alternatives, Numeric vs FloQast ([Nominal](https://nominal.so/blog/blackline-alternatives); [Nominal](https://nominal.so/blog/numeric-vs-floqast/)) |
| B | **Trintech Adra** (mid-market) / **Cadency** (enterprise) | Reconciliation-heavy mid-market and enterprise | Quote-only ([ERP Research](https://erpresearch.com/erp-add-ons/financial-close/adra-by-trintech/pricing)) | G2 badge PR; claims to outrank BlackLine/FloQast on G2's Fall 2026 Financial Close report (vendor claim) ([Trintech](https://www.trintech.com/g2-financial-close-grid-report-europe-2026/)) |
| B | **NetSuite (Intelligent Close Manager, Autonomous Close)** | Native ERP close; NetSuite 2026.1–2026.2 AI close features | n/a | Oracle content ([NetSuite](https://www.netsuite.com/portal/products/erp/financial-management/finance-accounting/financial-close-management/intelligent-close-manager.shtml)) |
| **C: enterprise foil (for "alternatives" prompts only)** | **BlackLine** | Enterprise; reported $50k+ to $250k+/yr | Quote-only | "BlackLine vs the competition" ([BlackLine](https://www.blackline.com/blackline-vs-competition)); mid-size page ([link](https://www.blackline.com/midsize-organization)) |
| C | Workiva, OneStream, HighRadius, SkyStem ART, Redwood, CCH Tagetik | Enterprise/SEC/consolidation | Quote-only | Appear in G2 Learn and CFO Shortlist lists |
| **D: FP&A suites that also sell close** | Datarails, Planful, Prophix, Vena, Cube | FP&A-first; mid-market | Mostly quote-only | Publish "best month-end close software" lists that rank themselves ([Datarails](https://www.datarails.com/blog/best-month-end-close-software/); [Vena](https://www.venasolutions.com/blog/best-financial-close-software)). **Low relevance to the BillVerge ICP**, but they occupy listicle slots |
| **E: AP adjacency (Payables Guard)** | BILL, Stampli, Tipalti, Ramp, Spendesk | AP automation | Mixed | Spendesk lists itself in its "12 best month-end close software" list ([Spendesk](https://www.spendesk.com/blog/best-month-end-close-software/)). Tipalti "best AI tools for finance" ([Tipalti](https://tipalti.com/blog/ai-finance-tools/)) |

**Most relevant for startups/SMB/mid-market:** Numeric (the clearest head-to-head competitor), FloQast (the incumbent everyone compares against), Ramp Stack (bundled threat), Xenett/Double/Booke/Docyt (QBO/Xero-native, but firm-oriented), and Synder (Stripe wedge). Puzzle, Rillet, Campfire and DualEntry compete for the same "startup close" prompts by replacing the ledger. BillVerge's answer is "keep QuickBooks/Xero".

### 2.3 G2 category presence
- G2's category is **Financial Close** ([g2.com/categories/financial-close](https://www.g2.com/categories/financial-close); mid-market view [link](https://g2.com/categories/financial-close/mid-market)).
- G2 Learn's "8 Best Financial Close Software" lists Workiva, FloQast, BlackLine, Adra, LiveFlow, OneStream, SAP and CCH Tagetik. Numeric and every startup tool are absent. [G2 Learn](https://learn.g2.com/best-financial-close-software)
- G2 has head-to-head pages for FloQast vs Numeric, BlackLine vs FloQast, and BlackLine vs Numeric ([g2 FloQast vs Numeric](https://www.g2.com/compare/floqast-vs-numeric); [g2 BlackLine vs Numeric](https://g2.com/compare/blackline-blackline-financial-close-management-vs-numeric)).
- G2's discussion thread "Top tools for automating the month-end close process?" is a citation target that names FloQast and Numeric. [G2 discussion](https://www.g2.com/discussions/top-tools-for-automating-the-month-end-close-process)
- Other relevant G2 categories for BillVerge: **Account Reconciliation**, **Accounts Receivable / Cash Application**, **AP Automation**, **AI Accounting Agents**.
- Reported ratings: DualEntry 4.9 (122 reviews), Rillet 5.0 (75) ([ERP Research](https://erpresearch.com/en-us/ai-native-erp)).
- **BillVerge has no G2 or Capterra listing.**

### 2.4 Pricing transparency: BillVerge's sharpest citable fact
- In the core close set, only Numeric publishes a price, and only for its Essentials tier.
- FloQast, BlackLine, Adra, Ledge and Nominal are quote-only. Third-party estimates for FloQast start around $12k/yr.
- BillVerge publishes **$149/mo per entity** for Close and $499/mo for the full OS.
- **AEO implication:** prompts like "how much does close software cost", "affordable FloQast alternative" and "close software with transparent pricing" are where BillVerge can be the *only* vendor with a concrete answer. Third-party cost content (Numeric's FloQast-pricing post, SpendHound, Vendr, Layer3 Labs, Coefficient) is cited for these prompts today ([Layer3](https://www.layer3labs.io/guides/floqast-pricing-guide); [Coefficient](https://coefficient.io/month-end-close/floqast-pricing)).

---

## 3. Buyer prompt set (50) and likely citation targets

Columns: the prompt; **who shows up / is cited today** (from web search on the same topic, 2026-12-01, as a proxy for what AI engines retrieve); **BillVerge asset to win it**. Baseline mention rate for BillVerge is assumed **0%** (no third-party footprint; the brand search returns look-alikes). This must be confirmed with live engine runs in week 1.

### A. Category / "best" (10)
| # | Prompt | Sources/brands surfacing now | BillVerge asset |
|---|---|---|---|
| 1 | best month-end close software | G2 Learn (Workiva, FloQast, BlackLine, Adra, LiveFlow…), DualEntry, Spendesk, Datarails, Vena, Cube, GuideFlow, SourceForge ([G2](https://learn.g2.com/best-financial-close-software); [DualEntry](https://www.dualentry.com/blog/best-month-end-close-software); [Spendesk](https://www.spendesk.com/blog/best-month-end-close-software/); [GuideFlow](https://www.guideflow.com/blog/financial-close-software)) | Own list (P11) + listicle inclusion |
| 2 | best close automation software | CFO Shortlist, Numeric, Ramp | P11, P1 |
| 3 | best financial close software for small business | Software Advice SMB page ([link](https://softwareadvice.com/financial-close/small-business)), SourceForge for-startup ([link](https://sourceforge.net/software/financial-close/for-startup/)) | P11, directory listings |
| 4 | best close software for startups | Puzzle, Numeric, Rillet/Campfire guides ([Puzzle](https://puzzle.io/blog/financial-close-automation-software-startups)) | P11, P13 |
| 5 | best month-end close software for QuickBooks Online | Xero/QBO-native tools, Numeric QBO page, Canopy (firms) ([Canopy](https://getcanopy.com/blog/best-close-automation-software-accounting-firms/)) | P6 |
| 6 | best close software for Xero | Xero guide, ScaleXP, Xenett | P7 |
| 7 | AI tools for month-end close | Rework "13 agents", FitSmallBusiness, Xero guide ([Rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-accounting-2026)) | P12 |
| 8 | best AI agents for finance operations | The CFO Club, Sana, Tipalti, Activepieces, Rework ([CFO Club](https://thecfoclub.com/tools/best-finance-ai-agent/)) | /agents rewrite + listicle pitch |
| 9 | best account reconciliation software for small business | Slashdot/SourceForge, Airwallex, vendor lists | P8 |
| 10 | affordable FloQast alternative / close software with transparent pricing | Numeric FloQast pricing post, Vendr, SpendHound | P3, /pricing |

### B. Problem / how-to (12)
| # | Prompt | Sources now | Asset |
|---|---|---|---|
| 11 | how to speed up month-end close | Journal of Accountancy, NetSuite, BILL, Ramp, Planful, CFO.com benchmark (top quartile ≤4.8 days) ([JofA](https://www.journalofaccountancy.com/issues/2018/mar/streamline-month-end-close.html); [Ramp](https://ramp.com/blog/cut-monthly-close-time); [CFO.com](https://www.cfo.com/accounting-2/2018/03/metric-month-cycle-time-monthly-close/)) | P14 |
| 12 | month-end close checklist (template) | FloQast, Rippling, Numeric, Financial Cents, Jetpack Workflow, Baker Tilly, Vena, HighRadius ([FloQast](https://www.floqast.com/blog/month-end-close-checklist); [Rippling](https://www.rippling.com/resources/month-end-close-checklist); [Financial Cents](https://financial-cents.com/resources/articles/month-end-close-checklist/)) | P15 (+ QBO and Xero variants) |
| 13 | month-end close checklist for QuickBooks Online | Intuit blog, PeopleManagingPeople ([Intuit](https://quickbooks.intuit.com/r/bookkeeping/month-end-close/)) | P15a |
| 14 | how long should month-end close take | CFO.com, Ramp | P14, P20 (data report) |
| 15 | how to automate account reconciliations | Numeric, FloQast, vendor blogs | P8 |
| 16 | how to reconcile Stripe payouts in QuickBooks | Synder, Webgility, Tipalti, **BillVerge guide exists** | Existing guide (refresh + video) |
| 17 | why doesn't my Stripe payout match my bank deposit | **BillVerge guide exists**, Stripe docs | Existing guide |
| 18 | how to do flux analysis / write variance commentary | Numeric, FloQast, the-cfo.io, Stacks ([the-cfo.io](https://the-cfo.io/2026/05/05/the-future-of-flux-analysis-from-ledger-checking-to-strategic-insight/)) | P16 |
| 19 | how to prevent duplicate vendor payments | FitSmallBusiness, Stripe, QuickBooks community, GetApp ([FSB](https://fitsmallbusiness.com/accounting/duplicate-payment-prevention/)) | P17 |
| 20 | how to lock a closed period in QuickBooks/Xero | Intuit/Xero help | P15a/b section |
| 21 | how to manage close in Slack / stop chasing close tasks | (thin; no clear owner) | P18 (BillVerge can own it) |
| 22 | continuous close / close during the month | NetSuite, Deloitte, PwC ([PwC](https://www.pwc.com/us/en/services/consulting/finance-accounting-transformation/library/how-controllers-move-beyond-the-close-with-ai.html)) | P14 section |

### C. Comparisons (10)
| # | Prompt | Sources now | Asset |
|---|---|---|---|
| 23 | FloQast vs Numeric | FloQast, Numeric, G2, TrustRadius, CFO Shortlist, Ramp, Ledge, Nominal, Toolradar, PeerSpot, DOKKA, beancount.io (~25 results) ([CFO Shortlist](https://www.cfoshortlist.com/reports/floqast-vs-numeric); [Ramp](https://ramp.com/blog/numeric-vs-floqast-vs-ramp-stack)) | P4 (three-way, honest) |
| 24 | BillVerge vs FloQast | none | P1 |
| 25 | BillVerge vs Numeric | none | P2 |
| 26 | FloQast vs BlackLine | Numeric, G2, Datarails, Sensiba ([Sensiba](https://sensiba.com/resources/insights/blackline-vs-floqast/)) | P5 |
| 27 | Numeric vs Xenett / close tools for QBO compared | thin | P6 table |
| 28 | close software vs AI-native ERP (Rillet/Campfire/Puzzle) – keep QuickBooks or switch? | Numeric "Rillet vs Campfire", DualEntry, ERP Research | P13 |
| 29 | Synder vs BillVerge / Stripe reconciliation tools compared | Synder, Webgility, Slashdot ([Slashdot](https://slashdot.org/software/reconciliation/for-stripe/)) | P9 |
| 30 | FloQast vs Ramp Stack vs Numeric | Ramp | P4 |
| 31 | BlackLine vs Adra | G2 compare ([G2](https://www.g2.com/compare/adra-suite-vs-blackline)) | P5 mention only |
| 32 | Ledge vs Numeric / Nominal vs Numeric | Nominal, Ledge blogs | P4 appendix |

### D. Alternatives (7)
| # | Prompt | Sources now | Asset |
|---|---|---|---|
| 33 | FloQast alternatives (for small teams) | Ramp, CFO Shortlist, Numeric "5 best alternatives", Toolradar ([CFO Shortlist](https://www.cfoshortlist.com/reports/floqast-alternatives); [Numeric](https://www.numeric.io/blog/5-best-alternatives-to-floqast)) | P3 |
| 34 | BlackLine alternatives for mid-market | Numeric, Capterra, Gartner Peer Insights, TrustRadius, Slash, Kognitos, CFO Shortlist, Nominal, ChatFin, US Tech Automations, Pilot/Meridian ([Capterra](https://www.capterra.com/p/114268/Finance-Controls-Automation/alternatives/); [Meridian](https://meridian.pilot.com/blog/blackline-alternatives)) | P5 |
| 35 | Numeric alternatives | Ramp, Pilot/Meridian ([Meridian](https://meridian.pilot.com/blog/numeric-alternatives)) | P2 + P3 |
| 36 | Synder alternatives | Synder's own pages | P9 |
| 37 | cheaper alternative to FloQast for QuickBooks | thin | P3, P6 |
| 38 | Trintech Adra alternatives | DOKKA pricing guide ([DOKKA](https://dokka.com/trintech-pricing/)) | P5 section |
| 39 | Excel/Google Sheets close checklist alternative | Jira template, Manifest.ly | P15 CTA |

### E. Integrations / stack (6)
| # | Prompt | Sources now | Asset |
|---|---|---|---|
| 40 | close automation for QuickBooks Online | Numeric QBO page, Intuit | P6 |
| 41 | close automation for Xero | Xero guide, Xenett, ScaleXP | P7 |
| 42 | close automation for NetSuite | NetSuite ICM, Houseblend, Rand Group, Numeric, FloQast ([Houseblend](https://www.houseblend.io/articles/pdfs/netsuite-autonomous-close-automation-limits-0f3b76e23afc3cfa.pdf)) | **Don't claim support (planned 2027).** Publish P19 "QuickBooks→NetSuite: when to switch, and the close checklist for each", with an honest status line |
| 43 | Stripe reconciliation with QuickBooks/Xero | Synder, Webgility, PayTraQer, Stripe docs, BillVerge guides | P9 + free tool |
| 44 | close checklist in Slack / Slack app for accounting team | thin | P18 |
| 45 | duplicate payment detection for QuickBooks/Xero | GetApp filters, Intuit help | P17 |

### F. Persona (5)
| # | Prompt | Sources now | Asset |
|---|---|---|---|
| 46 | tools for a controller at a small company | Software Advice, Cube, Rho, Tipalti, generic lists ([Cube](https://www.cubesoftware.com/blog/best-finance-software)) | P10 |
| 47 | first controller at a startup: what to set up | thin; Kruze, Brex podcast | P10 |
| 48 | tech stack for a 3-person finance team on QuickBooks | Kruze ([Kruze](https://kruzeconsulting.com/blog/best-accounting-software-for-startups/)), Rho | P10 |
| 49 | tools for fractional CFOs / outsourced accounting firms to close clients' books | Canopy, Financial Cents, Double, Xenett | P10b (firm partner page) |
| 50 | how should an accounting manager use AI in the close (safely) | FloQast CAO guide, EY/PwC, Xero | /agents rewrite + P12 |

### Recurring citation targets (to pitch, get listed on, or out-answer)
- **Vendor listicles that rank themselves first:** Numeric, Ramp, DualEntry, Puzzle, Spendesk, Datarails, Vena, Cube, Nominal, DOKKA, ChatFin. These are not pitchable, but they are beatable with a more honest, more complete list. Seer's finding from v1: lists with 10–20 options are gaining citations.
- **Independent or semi-independent publishers (pitchable):** CFO Shortlist ([link](https://www.cfoshortlist.com/reports/best-financial-close-software)), The CFO Club ([link](https://thecfoclub.com/tools/best-financial-close-software/)), G2 Learn ([link](https://learn.g2.com/best-financial-close-software)), GuideFlow, Toolradar ([link](https://toolradar.com/compare/floqast-vs-numeric)), ERP Research ([link](https://erpresearch.com/erp-add-ons/financial-close/floqast-vs-numeric)), Rework resources, FitSmallBusiness, TechnologyAdvice, beancount.io blog ([link](https://beancount.io/blog/2026/10/14/floqast-vs-blackline-vs-numeric-small-business-close-guide)), US Tech Automations, Pilot/Meridian buying guides.
- **Directories/review sites:** G2 (Financial Close, Account Reconciliation), Capterra/GetApp/Software Advice (one Gartner Digital Markets listing feeds all three), TrustRadius, SourceForge/Slashdot, PeerSpot, Toolradar, the QuickBooks App Store, the Xero App Store, and the Stripe App Marketplace ([Stripe accounting integrations](https://docs.stripe.com/stripe-apps/accounting-software-integrations)).
- **Communities:** r/Accounting, r/bookkeeping, r/FPandA, r/QuickBooks, r/smallbusiness (not verifiable in this session because search blocks reddit.com), the G2 discussions thread, the QuickBooks Community, Xero Community, Controllers Council ([link](https://controllerscouncil.org/tag/financial-close-automation/)).
- **Podcasts/newsletters:** Controllers Classified by Brex ([link](https://www.brex.com/resources/controllers-classified/season-2/episode-05.md)), Incoming Statements ([link](https://www.buzzsprout.com/2449964/episodes/17816677-automation-trust-and-the-future-of-controllership)), Agent CFO (ChatFin), CFO Dive / CFO.com, Accounting Today, CPA Practice Advisor, Journal of Accountancy. Mostly Metrics, Secret CFO and CFO Brew did not surface in search; verify by hand.

---

## 4. Rewritten 90-day AEO plan (designed to produce a sellable case study)

**Case-study thesis:** "A pre-revenue close-automation startup went from 0% to X% AI share-of-voice on 50 buyer prompts in 90 days, starting with a technically clean site and no third-party footprint." The before/after needs to be measurable and screenshot-able. Keep the prompt set frozen from day 0.

**Ground rules (accuracy is a sales asset):**
- Every page states live vs early-access status, as the site already does. Never claim NetSuite support or SOC 2.
- Comparison pages must be fair: include where the competitor wins, and date-stamp them.
- No fake reviews and no astroturfed Reddit accounts. Founder posts under her own name, disclosed.

### Days 0–14: baseline and entity foundations
1. **Freeze the 50-prompt panel** (section 3). Run each prompt 3x on ChatGPT (search on), Perplexity, Google AI Overviews/AI Mode, Gemini, Claude and Copilot. Log mention (y/n), position, cited URLs and sentiment. Use a tracker (Profound, Peec, Otterly or the Semrush AI toolkit) plus manual screenshots. Add 5 entity prompts: "what is BillVerge", "is BillVerge a helpdesk", "BillVerge pricing", "BillVerge reviews", "who founded BillVerge".
2. **Site fixes (one sprint):**
   - Add the plain category sentence to the H1 subhead, Organization `description`, og:description and the top of llms.txt.
   - 301 `/home` and `/home/` → `/`.
   - Remove the struck-through "Contact sales for pricing" text.
   - Add Organization `sameAs` (LinkedIn, Crunchbase, G2, Capterra, Product Hunt, X, YouTube), `founder` (Person with LinkedIn), `foundingDate` and `address` (Atlanta, if correct).
   - Add author bylines + Person schema + visible "Updated" dates on guides.
   - Change the "Why BillVerge" nav anchor into a real `/why-billverge` page.
3. **Profiles, all with the identical one-line descriptor:** LinkedIn company page (rewrite away from "ticketing"), Crunchbase, G2 (claim in **Financial Close** + Account Reconciliation + AR/Cash Application), Capterra/GetApp/Software Advice, TrustRadius, Product Hunt "coming soon", SourceForge, and Toolradar (submit listing + published pricing).
   - App marketplaces: **QuickBooks App Store**, **Xero App Store**, **Slack Marketplace**, **Stripe App Marketplace**. Each marketplace is high-authority, and each is a natural fit for one product.
4. **Analytics:** GA4 channel group for AI referrers (chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai); a "How did you hear about us?" field with an "AI assistant" option on /demo and signup; UTM conventions.

### Days 15–45: owned bottom-funnel pages (ship 16)
Every page is answer-first: a 40–60-word direct answer, a comparison table, an FAQ with FAQPage schema, a dated "last verified" line, and an internal link to /products/close and the free Payout Reconciler.

| ID | URL (proposed) | Target prompts |
|---|---|---|
| P1 | /compare/billverge-vs-floqast | 24, 33, 37, 10 |
| P2 | /compare/billverge-vs-numeric | 25, 35 |
| P3 | /alternatives/floqast-alternatives-small-finance-teams (10–15 options incl. Numeric, Ramp Stack, Adra, Xenett, Double, BlackLine, BillVerge; with known/estimated pricing) | 33, 37, 10 |
| P4 | /compare/floqast-vs-numeric-vs-ramp (neutral three-way, BillVerge as "if you're on QBO/Xero") | 23, 30, 32 |
| P5 | /alternatives/blackline-alternatives (mid-market and small-team sections) | 26, 31, 34, 38 |
| P6 | /solutions/month-end-close-quickbooks-online | 5, 13, 27, 40 |
| P7 | /solutions/month-end-close-xero | 6, 41 |
| P8 | /guides/automate-account-reconciliations (bank, Stripe, card, clearing accounts) | 9, 15 |
| P9 | /compare/stripe-reconciliation-tools (Synder, PayTraQer, Webgility, Stripe apps, BillVerge Recon, manual clearing account) | 29, 36, 43 |
| P10 | /for/controllers (+ P10b /for/accounting-firms if firms become a channel) | 46–49 |
| P11 | /guides/best-month-end-close-software (15 tools, segmented by team size and ledger, with pricing column and honest "best for") | 1–4 |
| P12 | /guides/ai-month-end-close (what AI can and can't do; approvals; controls) | 7, 8, 50 |
| P13 | /guides/keep-quickbooks-or-switch-erp (QBO/Xero + close layer vs Rillet/Campfire/Puzzle/DualEntry vs NetSuite) | 4, 28 |
| P14 | /guides/how-to-speed-up-month-end-close (benchmarks: CFO.com 4.8 days top quartile; day-by-day plan) | 11, 14, 22 |
| P15 | /templates/month-end-close-checklist (free Google Sheet/Excel, no email gate) + P15a QBO and P15b Xero variants | 12, 13, 20, 39 |
| P16 | /guides/flux-analysis-variance-commentary (examples + template) | 18 |
| P17 | /guides/prevent-duplicate-vendor-payments-quickbooks-xero | 19, 45 |
| P18 | /guides/run-month-end-close-in-slack | 21, 44 |
| P19 | /guides/quickbooks-to-netsuite-close (honest: NetSuite connector planned 2027) | 42 |

Also:
- Expand `/guides` into hubs for Close, Reconciliation and Payables, and update llms.txt to list every new page.
- Add an **ItemList** schema to P3, P5, P9 and P11.
- Each vs page should be refreshed quarterly. AI engines favour recent `dateModified`.

### Days 30–75: off-site authority (where roughly 90% of citations come from)
1. **Reviews:** target **25+ G2 reviews and 15+ Capterra reviews**, from Intake users (live), early-access Recon/Close users, and Payout Reconciler users who opt in. Use G2's sanctioned review campaigns only.
   - Aim to qualify for a G2 Financial Close or Account Reconciliation grid placement (even "High Performer – Small Business") in the next report cycle.
2. **Listicle inclusion: 25 pitches**, prioritising independent publishers that already rank for prompts 1–10 and 33–35:
   - CFO Shortlist (request evaluation for the close and FloQast-alternatives reports)
   - The CFO Club (best financial close, best finance AI agents)
   - Toolradar, ERP Research (financial-close add-ons), GuideFlow, Rework AI-agents lists, FitSmallBusiness (AI accounting), TechnologyAdvice
   - Pilot/Meridian buying guides, beancount.io, US Tech Automations, SourceForge/Slashdot category placement
   - Ramp and Spendesk are long shots (competitors)
   - Accounting-firm-oriented lists (Canopy, Financial Cents) if firms become a channel
   - Lead every pitch with **published pricing + QBO/Xero focus + free tool**. Those are the facts that make BillVerge a distinct entry.
3. **Data report (draft by day 60, publish by day 75):** "The Small-Team Close Report 2027". Survey 100+ controllers and accounting managers at $5M–$100M companies (via LinkedIn, Controllers Council, QBO/Xero communities), plus anonymised Payout Reconciler stats (e.g. average Stripe payout gap and causes). Pitch it to CFO Dive, CFO.com, Accounting Today, CPA Practice Advisor, Journal of Accountancy and Controllers Council. Data reports earn the branded mentions that correlate with AI visibility (Ahrefs, in v1).
4. **Communities:** the founder answers 2–3 questions a week in r/Accounting, r/bookkeeping, r/QuickBooks and r/FPandA, and in the QuickBooks and Xero communities, about Stripe payout mismatches, close checklists and duplicate payments. Link to the free tool or guides only when they directly answer the question, and disclose affiliation. Also answer the G2 discussion "Top tools for automating the month-end close process?"
5. **Podcasts and LinkedIn:**
   - Pitch Controllers Classified (Brex), Incoming Statements, Agent CFO, and accounting-tech shows, with the angle "AI agents that never post without approval".
   - Founder posts on LinkedIn twice a week: close tips, checklist excerpts, data teasers.
   - 6 YouTube/Loom walkthroughs: Stripe payout recon in QBO, the same in Xero, month-end close checklist in QBO, flux commentary, duplicate payment check, close in Slack. Embed each on its guide page with VideoObject schema.
6. **Marketplaces:** publish QuickBooks App Store, Xero App Store, Slack Marketplace and Stripe App Marketplace listings as each connector exits early access. Get the first reviews on each.

### Days 76–90: re-measure and package
- Re-run the frozen panel (same engines, 3 runs each) at day 45 and day 90.
- Write the case study: before/after SOV per engine and prompt group, screenshot pairs, cited-URL list (which BillVerge pages and third-party pages got cited), assets shipped with dates, and attributable sessions/demos/signups.
- Turn the process into the agency's audit template (the technical checklist in section 1.3 + prompt-panel method + page templates).

### KPIs and targets (judgement-based; no reliable public time-to-citation benchmarks exist for new domains)
| KPI | Day 0 (expected) | Day 90 target |
|---|---|---|
| Mention rate, full 50-prompt panel (any engine) | ~0% | 15–20% |
| Mention rate, groups C+D+E (comparison/alternatives/integration) | ~0% | 30%+ |
| Mention rate, group A (head category) | 0% | 5–10% (stretch) |
| Prompts where a billverge.com URL is cited | 0–2 (Stripe guides) | 15+ |
| Entity accuracy ("what is BillVerge" answered as close/recon automation, not helpdesk/BILL) across 6 engines | likely 0/6 | 5/6 |
| Third-party pages mentioning BillVerge | ~0 | 20+ (incl. ≥5 listicles) |
| G2 / Capterra reviews | 0 / 0 | 25 / 15 |
| Marketplace listings live | 0 | 3–4 |
| AI-referral sessions/month (GA4 channel) | baseline | 10x baseline, with conversion rate reported |
| Self-reported "AI assistant" on demo/signup forms | n/a | ≥15% of demos |
| Free Payout Reconciler runs/month | baseline | track; this is the top-of-funnel proof point |
| Branded search impressions (GSC "billverge") | baseline | trend up |

**What makes it sellable:**
- The Ramp/Profound format from v1: one narrow category, before/after visibility %, rank among named competitors, and a short list of shipped assets.
- The honest extra: BillVerge started technically clean, so the case study isolates the effect of **content coverage + off-site mentions**. That is exactly what an agency sells.

---

## Gaps and caveats
- Live AI-engine prompt runs were not possible here. Section 3's "sources now" uses web-search results as a proxy for retrieval, so the week-1 baseline must confirm them.
- Reddit could not be searched (reddit.com is blocked for the search tool), so community citation share for these prompts is unverified.
- G2 grid positions came only from snippets and vendor PR (e.g. Trintech's Fall 2026 claims). Competitor pricing is mostly third-party estimates (Vendr, SpendHound, Toolradar); Numeric's $30/user figure comes from aggregators citing its pricing page.
- Facts about BillVerge come from billverge.com as of 2026-12-01. Customer count, funding and team are not public. The Atlanta location comes from earlier notes, not the site.
- The 90-day targets are judgement-based.
