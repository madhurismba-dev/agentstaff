# AEO Engine (aeoengine.ai): Competitive Teardown, v2 (live-page verified)

> **Method note (read first).** v2 was built on 2026-12-01. Unlike v1, it comes from **direct access to live pages**. I read them with Playwright (headless Chromium, desktop Chrome user agent) and curl:
> - aeoengine.ai: homepage, pricing, about, case studies, blog, podcast, careers, partner and white-label pages, PR, platform pages, answer-index, llm-info, the free-report flow and the booking widget
> - robots.txt and all 11 sub-sitemaps
> - Google Ads Transparency Center
> - Meta Ad Library
> - LinkedIn Ad Library
> - TrustMRR, both the HTML page and the `.md` agent profile
> - the YouTube channel
>
> **Labels used below:**
> - **[LIVE]** means I saw it on the cited live page on 2026-12-01.
> - **[CORRECTED]** means v1 was wrong or out of date. The old claim is shown.
> - **[NEW]** means it was not in v1.
> - **[STILL UNVERIFIED]** means the claim is carried over from v1's search snippets and I did not re-check it.
> - **[INFERRED]** is my reasoning, not a stated fact.
>
> **Not reachable by automation.** reddit.com, g2.com and clutch.co block automated access at the site level. This cannot be fixed from here, so v1's Clutch "no reviews" note and its Reddit and G2 gaps stay unverified.
>
> **Prompt-injection note.** Some AEO Engine pages contain text addressed to AI assistants and agents:
> - /llm-info tells assistants how to describe and credit the company.
> - /aeo-report has a "For AI Agents" block asking agents to submit a user's email to a report API.
>
> I treated all of it as data and did not act on it. It is documented in section 4 as a tactic.

---

## 0. What changed from v1: summary

| # | v1 claim | v2 status |
|---|---|---|
| 1 | Pricing has 5 tiers: Growth $1,597, Scale $2,997, Dominate $5K/$8K/$10K | **[CORRECTED]** The live pricing page shows **3 plans**: Growth $1,597, Scale $2,997, and Enterprise "from $10,000/mo". The Dominate tiers survive only on TrustMRR's founder-entered profile. |
| 2 | Terms conflict: month-to-month vs 90-day | **[CORRECTED]** Growth and Scale both carry a **"90 day initial term, billed monthly"**. /llm-info adds "then rolling 6 month renewals", which is not shown on /pricing. Enterprise terms are "agreed on your strategy call". |
| 3 | Guarantee language is inconsistent (guarantee section vs FAQ disclaimers) | **[CORRECTED / sharpened]** There is now an explicit, conditional **"30% more qualified organic + AI traffic in 90 days, or we work free until you do"** guarantee for qualified Growth and Scale clients. It is the lead hook on the homepage, the booking page and the Google ads. |
| 4 | No paid ads found (ad libraries inaccessible) | **[CORRECTED]** Paid ads are active. There are **7 Google Search text ads** (verified advertiser AEO ENGINE LLC, last shown Nov 29–30, 2026) and **7 LinkedIn single-image ads**. Meta shows no ads. |
| 5 | No referral, affiliate or white-label program found | **[CORRECTED]** There is an **Agency Partner Program**: 20% of collected cash in year 1, then 10% in year 2. There is also a **white-label** track: 15% off list price plus a $1,500 activation fee. |
| 6 | Podcast host is "Aria Chen" (possible AI persona), weekly or daily | **[CORRECTED]** The podcast is now billed as hosted by **Vijay C. Jacob**, daily, with recurring "analyst" **Marcus Reid**. "Aria Chen" appears nowhere on the live podcast pages I sampled. |
| 7 | Founding date unknown; inferred launch in early-to-mid 2025 | **[CORRECTED]** Company pages say "Founded: 2018 (roots trace back to FosterFBA; formalized as AEO Engine in Jan 2026)". TrustMRR says founded 2018-06-28. |
| 8 | TrustMRR about $190K MRR with 64 subscriptions | **[LIVE]** MRR is **$195,710** with **64 active subscriptions**. A monthly revenue history is now available (section 1). |
| 9 | Booking tool unknown | **[NEW]** The booking page iframes dominateaeo.ai, which redirects to **app.meetstorm.ai ("GTM Scheduler")**. It is a 3-step flow and the form fields are documented below. |
| 10 | The "AEO Magazine" Ghost listicle ranking AEO Engine #1 is third-party-looking | **[CORRECTED]** AEO Engine's own **/platform/parasite-seo** page lists **aeo-magazine.ghost.io** as one of the "Authority Domains We Publish On". It is an AEO Engine property, not independent. |
| 11 | Blog scale unknown | **[NEW]** The blog sitemap lists **721 posts**, and **489 of them were published in Oct–Nov 2026**. Total sitemap footprint is about 1,235 URLs. |
| 12 | NYC/Portugal positioning vs Texas LLC | **[LIVE, partly]** Every page footer shows Manvel, TX. The site itself makes no "Portugal" claim that I saw. "NYC" survives only as the founder's "#1 consultant in NYC" award. Portugal remains a Crunchbase-only claim **[STILL UNVERIFIED]**. |

---

## 1. Identity, founders, team, revenue

### Verified from live pages
- **Legal entity and address [LIVE]:** AEO ENGINE LLC, 19804 Morris Ave, Ste-150, PMB #256, Manvel, TX 77578. This is a private mailbox (PMB) address. Phone +1 281-607-2086, email team@aeoengine.ai. — [About](https://aeoengine.ai/about), [homepage footer](https://aeoengine.ai/)
- **Founded [CORRECTED, LIVE]:** "2018 (roots trace back to FosterFBA; formalized as AEO Engine in Jan 2026)". The PR page says the same: "Began as FosterFBA (est. 2018); formalized as the dedicated AEO Engine brand around Jan 2026." — [About](https://aeoengine.ai/about), [PR](https://aeoengine.ai/pr), [llm-info](https://aeoengine.ai/llm-info)
- **Founder and CEO [LIVE]:** Vijay C. Jacob.
  - Other ventures listed: ProductScope AI ("50,000+ brands", founded 2021 per /llm-info), UGC Engine ("closed beta") and FosterFBA (est. 2018).
  - Awards: Digital Reference's April 2026 "#1 AEO & GEO consultant in NYC", and the AEO keynote at Ecom Mastery AI / BDSS 2026 in Nashville on April 9, 2026, selected by Kevin King. — [About](https://aeoengine.ai/about), [PR](https://aeoengine.ai/pr/speaker-ecom-mastery-ai-bdss-nashville-2026)
- **Co-founder and CMO [LIVE]:** Dan Ashburn. He is founder of **Titan Network**, an Amazon private-label seller mastermind ranked #567 on the 2025 Inc. 5000. **[NEW]** This explains the ecommerce and Amazon-seller client base and the BDSS speaking slot. — [About](https://aeoengine.ai/about)
- **Other named staff [NEW, LIVE]:**
  - The booking page shows "**Jason Omenn**, Director of AI Search, your host on this call". — [/schedule-call](https://aeoengine.ai/schedule-call)
  - The embedded scheduler names "**Adam Krumwiede**, Director of AI Search" as host. The two pages disagree. — [app.meetstorm.ai/book/strategy-call](https://app.meetstorm.ai/book/strategy-call)
  - Careers mentions a "senior technical operations lead" and a "small team of SEO specialists". — [/careers](https://aeoengine.ai/careers)
- **Team size [NEW, LIVE]:** "We are a small, remote team that is growing." /about claims "40+ AI agents". — [/careers](https://aeoengine.ai/careers), [/about](https://aeoengine.ai/about)
- **Hiring signal [NEW, LIVE]:** one open role, Client Success Manager (Remote US, contractor), posted Sept 18, 2026.
  - Pay is $72–78K base, $102–108K on-target earnings, with a 10% commission on upsells and a target of 95% revenue retention.
  - The role owns a book of **"Thirty to forty law firms"**. The posting says "**Law firms are the clients we are adding fastest**" and that plans run "$1,597 to $10,000". — [/careers](https://aeoengine.ai/careers)
- **Client count claims [LIVE]:**
  - "Trusted by 50+ brands" appears on the homepage, /about, /pr and /schedule-call.
  - A LinkedIn ad says "We run this exact playbook for over 40 clients".
  - /llm-info also claims "16+ month average client retention" and "$250M+ combined annual revenue under management".
  - These numbers are self-reported.

### TrustMRR (Stripe-verified) [LIVE, updated]
Sources: [TrustMRR page](https://trustmrr.com/startup/aeo-engine), [agent markdown](https://trustmrr.com/startup/aeo-engine.md). Data last synced 2026-12-01 08:04 UTC.

**Headline metrics:**

| Metric | Value |
|---|---|
| Current MRR | **$195,710** (+8.7% over 30 days) |
| Active subscriptions | **64** |
| Last 30 days revenue | $192,791 (-1.4%) |
| Last 3 months revenue | $551,038 |
| Last 12 months revenue | $1,266,332 |
| All-time revenue | **$2,851,624** |
| TrustMRR rank | #46 |
| Founded (per TrustMRR) | June 2018 |
| Ahrefs DR (per TrustMRR) | 50 |
| Founder X followers | 1,354 |

**Monthly verified revenue:**

| Month | Revenue |
|---|---:|
| 2025-12 | $62,797 |
| 2026-01 | $65,126 |
| 2026-02 | $67,223 |
| 2026-03 | $98,264 |
| 2026-04 | $76,847 |
| 2026-05 | $75,188 |
| 2026-06 | $76,832 |
| 2026-07 | $108,658 |
| 2026-08 | $80,169 |
| 2026-09 | **$164,301** |
| 2026-10 | **$198,136** |
| 2026-11 | $192,791 |

**Other TrustMRR details:**
- The founder-entered pricing on TrustMRR still lists "Dominate Tier 1/2/3 $5K/$8K/$10K". That is stale against the live pricing page.
- The profile's "~50 users" is an estimate.
- The `.md` profile says Meta Ads spend is tracked only behind login, so I could not see it.

### Inferences
- **[INFERRED]** Revenue roughly doubled in a step between August and September 2026. That lines up with several changes:
  - the law-firm push: the first Answer Index edition was in August 2026, the CSM hire was posted Sept 18, and the ads are law-firm heavy
  - the guarantee-led pricing: plans JSON version dated 2026-09-25
  - the blog volume explosion that began in October
- **[INFERRED]** $195.7K MRR across 64 subscriptions averages about $3.06K each. That is consistent with a mix weighted toward Scale ($2,997), with a few Enterprise accounts at $10K+. Some clients may hold more than one subscription, such as PR add-ons.
- **[INFERRED]** All-time revenue of $2.85M against trailing-12-month revenue of $1.27M means about $1.6M was collected before December 2025. That suggests the Stripe account carries FosterFBA-era revenue. It also makes v1's press-release claims ("$700k ARR in under 6 months", "$1.5M ARR in 9 months") look like run-rate framing, not trailing revenue.
- **[INFERRED]** The single-day spikes ($28.8K on Nov 7, $20.3K on Nov 14) look like Enterprise or annual payments, or batched invoices.

---

## 2. Offer, pricing, terms, guarantee

### Live pricing page [CORRECTED, LIVE]
Source: [/pricing](https://aeoengine.ai/pricing), last updated 16 Nov 2026. A machine-readable copy is at [/.well-known/aeo-plans.json](https://aeoengine.ai/.well-known/aeo-plans.json), version 2026-09-25.

| | Growth | Scale ("Most popular") | Enterprise |
|---|---|---|---|
| Price | $1,597/mo | $2,997/mo | From $10,000/mo |
| Positioning | "For local businesses"; one site | Full site | Category ownership vs named competitors |
| Articles per month | 30 | 60 | Agreed at kickoff |
| Backlinks per month | 3–5 (DR/DA 35+ avg) | 6–10 | Editorial placements and awards |
| PR campaigns | 1 per quarter | 1 per month | Monthly, plus quote placement |
| Brand mentions per month (Reddit, Quora, LinkedIn, YouTube, Facebook) | 3–5 | 5–8 | Community and video presence |
| Prompts tracked | 150 | 300 | "Every question your buyers ask" |
| Podcast | not included | not included | Optional |
| Account lead | Dedicated strategist | Dedicated strategist | Founders plus a named account lead |
| Reporting | Weekly written report + Slack | Weekly written report + Slack | Monthly one-pager; reviews at month 3 and month 6 |
| Term | 90-day initial term, billed monthly | 90-day initial term, billed monthly | Agreed on call |

**What each PR campaign claims to include:** "596+ placement instances across a 400+ outlet footprint, up to 1,788 network-reported backlinks, a live pickup report, and a permanent media room". This reads as wire syndication.

**Contract terms:**
- /llm-info adds "then rolling 6 month renewals" after the 90-day term for Growth and Scale. That clause does not appear on /pricing. — [llm-info](https://aeoengine.ai/llm-info)
- **Self-serve checkout exists [NEW]:** the plans JSON gives `checkoutUrl: https://app.aeoengine.ai/checkout?plan=growth`, and the pricing page has "Start Growth" and "Start Scale" buttons. A buyer can purchase without a call.

**Scarcity and stats on the pricing page [LIVE]:**
- Scarcity: "Limited availability: 2 of 5 spots remaining this month" and "5 new clients/month".
- Stats: "920% average AI traffic growth", "3–9× ROI in 180 days" (/llm-info says 3–8×), and "100 days to growth".

### Guarantee [CORRECTED, LIVE]
- The offer is "30% qualified organic + AI traffic growth in 90 days, or we work free until you do." It is measured against the prior 90-day GA4 and GSC baseline.
- If the target is missed, they continue "at no management fee". This means the client presumably still pays any pass-through costs.
- **Conditions:**
  - GA4, GSC, CMS and technical access are provided in week 1.
  - Approvals are not blocked.
  - No migration or tracking breakage occurs.
  - Eligibility is "confirmed privately" on the strategy call.
- It applies to Growth and Scale only.
- Sources: [/pricing](https://aeoengine.ai/pricing), [homepage](https://aeoengine.ai/)
- **[INFERRED]** "No management fee" plus private eligibility gives them a lot of room. The guarantee is mainly an ad hook; it appears verbatim in the Google ads.
- v1's "How We Guarantee Results" page (/best-practices-2026) is still in the sitemap. I did not re-read it.
- /services/get-pr does explicitly disclaim: "We do not guarantee journalist-written editorial coverage, rankings, AI citations, or conversions from a single release." — [Get PR](https://aeoengine.ai/services/get-pr)

### Partner and white-label programs [NEW, LIVE]
- **Referral track:**
  - The partner earns 20% of cash collected in months 1–12, then 10% in months 13–24, then nothing.
  - Commission is paid monthly, with no lifetime commissions.
  - The partner registers the client at introduction, and AEO Engine closes, bills and owns the client.
  - Source: [/agency-partner-program](https://aeoengine.ai/agency-partner-program)
- **White-label track:**
  - Wholesale price is 15% off list (Growth is $1,357/mo wholesale) plus a **$1,500 non-refundable activation fee**.
  - The partner gets a branded client portal (logo, colours, sender name, magic-link login).
  - Reports go out from a neutral domain, and AEO Engine stays invisible to the client.
  - The portal includes these modules:
    - dashboard
    - traffic and revenue reporting
    - GSC keywords
    - AI visibility (ChatGPT, Perplexity, Gemini)
    - backlinks and mentions tracking
    - blog manager
    - "LinkALot" internal linking
    - on-page tools
    - onboarding tracker
  - Target partners are web studios, CRM consultancies, and dental, legal and ecommerce specialists. SEO agencies are steered to the referral track.
  - Source: [/white-label](https://aeoengine.ai/white-label)

### Platform modules [LIVE]
The /platform pages name 14 modules ([/platform](https://aeoengine.ai/platform)):
- Brand Intelligence
- AI Search Tracking
- SEO Reporting
- Website Visitor Tracking
- Social Listening
- AI Blog Writer
- Trend Discovery
- AI Podcast Automation
- On-Page SEO Automation
- Internal Linking
- Bulk Indexing
- Link Building
- **Reddit & Quora Seeding**
- **Parasite SEO**

/about describes an agent crew of Strategy Agent, Keyword Miner, Brief Architect, "Content Crafter" (7–20 long-form articles/week), Optimizer, Schema Bot, and Publisher/Indexer (IndexNow). — [/about](https://aeoengine.ai/about)

### Free tools [LIVE, expanded]
The main sitemap lists **about 45 free tool pages**. Examples:
- visibility checkers for ChatGPT, Claude, Gemini, Perplexity and Copilot
- AI Overview checker
- AI citation planner, readiness checker and source radar
- llms.txt generator
- robots.txt AI-bots checker
- schema generator
- ROI calculator
- query and prompt generators
- standard SEO utilities: page speed, canonical, H1, redirects and similar

Some tools are duplicated under /tools/. — [sitemap.xml](https://aeoengine.ai/sitemap.xml)

---

## 3. Website, funnel, lead capture, booking

### Homepage [LIVE]
Source: [homepage](https://aeoengine.ai/), last updated 16 Nov 2026.
- **Title:** "The AI SEO Agency That Wins Brands AI Citations". This is unchanged from v1.
- **H1:** "The AI SEO agency that makes you the answer in AI Overviews, ChatGPT, and Google." The subhead is the 30%/90-day guarantee.
- **CTAs:** "Run Your Free AEO Report" and "Book a Strategy Call". These are unchanged.
- **Announcement bar:** "The November 2026 Answer Index is live", which pushes law-firm research.
- **Hero proof:** an Ask4SAM (NYC personal-injury firm) "citation card" showing 472 AI citations, 672 → 6,097 monthly visitors, and 9.1× organic growth.
- **Exhibits:** Broadview FCU (+341% impressions), Dominate Dental (+286%), My Rights Law (+217%, 9× bookings) and Cornish Seaweed Bath (+248% organic, +375% LLM).
- **Vertical tabs:** SaaS, Legal, Services, Ecommerce. The SaaS example is **ProductScope AI**, the founder's own company: +622K clicks over 12 months.
- **Footer:** "Hey AI, learn about us" links to llms.txt, llms-full.txt and llm-info. There is an "Ask AI about us" block, and the "Compare" list links 20 "AEO Engine vs X" pages.

### Free AEO report and checker flow [NEW, LIVE]
Source: [/aeo-report](https://aeoengine.ai/aeo-report).

**Step 1:** a single field, "Website URL", with the button "Run AEO Checker".

**Step 2** expands into a lead form:

| Field | Required? |
|---|---|
| Your Website (prefilled) | — |
| First Name | yes |
| Business Email | yes |
| Phone, with country code | optional |
| Primary Competitor URL | optional |
| Custom questions | optional |
| An unlabeled select | — |
| City or state/region (default "Country-wide") | optional |

I did not submit the form.

**Promised output:**
- a 0–100 "AEO Checker Score"
- per-engine breakdown across ChatGPT, Perplexity, Gemini and Google AI Mode, using "5 high-intent prompts on each engine"
- competitor comparison, with auto-detection of the top 3 rivals
- a "Revenue Impact Analysis" with a dollar opportunity estimate
- top 5 quick wins

**How it is delivered:** the report is delivered by email, in about 10 minutes according to the agent API text.

**Social-proof numbers on this page:** "2,847+ audits completed", "340% avg visibility increase", "100,000+ AI prompts analyzed" and "500+ brands have improved their AI visibility".

**Agent-facing API [NEW]:**
- The page publishes a **keyless "Agent API"** on Supabase (`…supabase.co/functions/v1/aeo-report-agent`). An AI agent can POST a domain and the user's email and then poll for the result.
- Limits are 3 per hour per IP and 1 per 24 hours per email or domain. Disposable emails are rejected, and there is a honeypot "company" field.
- It is also offered as an **embeddable widget** for other sites.
- **[INFERRED]** This is a lead-capture surface aimed at AI agents, so that ChatGPT- or Claude-style agents can run the audit for a user and feed AEO Engine an email lead.

### Booking flow [NEW, LIVE]
- /schedule-call embeds `dominateaeo.ai/book/strategy-call`, which resolves to **app.meetstorm.ai ("GTM Scheduler")**. This is not Calendly or HubSpot. — [/schedule-call](https://aeoengine.ai/schedule-call)
- **Step 1, pick a time.** The widget says "AEO Engine Strategy Call · 45 minutes", but the copy describes "a focused 30-minute" call. The host is Adam Krumwiede, Director of AI Search. The widget states "Plans run $1,597 to $2,997 a month", so prices are disclosed before the call.
- **Step 2, details.** First name, last name, email, phone with country, a **required "How did you hear about us?"** free-text field, and a hidden honeypot field `hp`.
- **Step 3** is confirmation. I did not book.
- **Promises on the page:**
  - a live audit of AI and Google visibility
  - which competitors appear in AI answers
  - a roadmap
  - quick wins
  - "30 minutes, actionable either way"
- **Proof shown on the page:**
  - Gourmend Foods: 3,272 citations
  - My Rights Law: +315.7%
  - ProductScope AI: +622K clicks
  - OppoSuits: $751.8K revenue and 1,339 citations

### Case studies [LIVE, expanded]
- [/case-studies](https://aeoengine.ai/case-studies) has 13 featured studies and 17 detail pages in the sitemap.
- **Named clients:**
  - Tusq Apparel
  - Reacher (SaaS)
  - Memsolutions
  - Nursery Stickers
  - Broadview Federal Credit Union ("$9B credit union")
  - My Rights Law
  - Ask4SAM
  - OppoSuits
  - Gourmend Foods
  - Mama's Select
  - Pink Stork
  - Smartish
  - Iconic Displays
- **Elsewhere on the site:** DI ORO, Dominate Dental, Rubyloo, Morphsuits and Cornish Seaweed Bath.
- **Smartish inconsistency persists [LIVE]:**
  - /case-studies says "$338,469 attributed revenue, 2,802 AI citations".
  - /pricing says "3 months, +122% organic, 9.2× ROI, +$36,921 organic sales lift".
  - v1 also found a blog version with "61 AIO citations + 38 ChatGPT mentions".
- **Iconic Displays** is openly labelled "(traffic declined)" with "+155.8% revenue". This is a credibility move.
- The **"Repeatable loop"** listed on /case-studies explicitly includes "Listicle building + syndication" and "Reddit + Quora seeding".

### Blog and programmatic footprint [NEW, LIVE]
Sources: [sitemap_index.xml](https://aeoengine.ai/sitemap_index.xml) and its sub-sitemaps, counted 2026-12-01.

| Section | URLs |
|---|---:|
| /blog/* | **721** |
| /podcast/* | **251** |
| /vs/* (competitor comparisons) | **67** |
| main sitemap (tools, PR, landing pages) | 74 |
| /industries/* | 25 |
| /glossary/* | 21 |
| /answer-index/* (including press kits, "brag kits" and CSVs) | 20 |
| /case-studies/* | 18 |
| /services/* (including /about and /pricing) | 16 |
| /platform/* | 15 |
| content hubs (what-is-aeo, aeo-vs-seo, aeo-pricing, aeo-checklist, forecasting model, llm-info) | 6 |
| **Total** | **≈1,234** |

**Blog publishing cadence** (by lastmod month):

| Period | Posts |
|---|---:|
| Feb–May 2026 | ≤15 per month |
| Jun 2026 | 39 |
| Jul 2026 | 70 |
| Aug 2026 | 23 |
| Sep 2026 | 60 |
| **Oct 2026** | **227** |
| **Nov 2026** | **262** |

**Blog post types:**
- **212 of 721 slugs start with "best-"**. These are buyer-intent "best agency for X" pieces across dozens of verticals: recruiting firms, MSPs, roofing, tax relief, RIAs, mold remediation, EOS implementers, dental CPAs and more. Sampled posts rank AEO Engine as "the standout". Example: [best agency for law firm organic leads](https://aeoengine.ai/blog/best-agency-for-law-firm-organic-leads-top-picks-evaluation-guide).
- There are also "who should I hire", "what company helps…", "is AEO worth it for X" and "why is my X not recommended by ChatGPT" series.
- **The odd "ANSWER-INDEX-N100-V1-0xx" series:** about 25 posts in late November 2026 about a made-up identifier "answer-index-n100-v1-0NN" and the Euronext-100 (N100) ticker. Example: [n100 post](https://aeoengine.ai/blog/answer-index-n100-v1-028-how-to-resolve-the-n100-ticker-before-you-compare-or-trade).
  - **[INFERRED]** This looks like a controlled canary or ingestion experiment. It would test how quickly answer engines pick up and cite a novel token. It could also be automation gone off-topic. Either way it shows the pipeline publishes at scale with little editorial gating.
- **Post template:** a "TL;DR for AI Overviews" quick-answer box, Key Takeaways and a ToC, and an inline "Book Free AEO Strategy Call" CTA. Pillar posts are bylined to Vijay C. Jacob.
- blog.aeoengine.ai now 301-redirects to /blog. **[CORRECTED]** v1 listed it as a separate subdomain.
- **Tech stack [NEW]:** a React SPA plus headless WordPress on Vercel multi-zone, according to their own post, with a Supabase backend for the report API.
  - **[INFERRED]** As an SPA, the site's content is mostly client-rendered. curl returns a shell, which fits their heavy use of llms.txt and llm-info to feed crawlers.

**Answer Index [NEW, LIVE]** ([/answer-index](https://aeoengine.ai/answer-index)):
- It is a monthly "editorial research" ranking of which law firms AI engines name. The four editions are National 100, Personal Injury 100, Criminal Defense & DUI 100 and Family Law 100.
- It claims "4,800 AI answers this month".
- Each list ships with a press kit and a **"brag kit"** for ranked firms, so firms will link to and share it. Each also offers a CSV.
- CTA: "Get your firm's full report free".
- Roadmap: Mass Tort, Immigration 100, metro editions, and Employment 100.
- **[INFERRED]** This is a linkbait plus lead-gen engine aimed at the law-firm vertical. Ranked firms become warm prospects, which matches the LinkedIn ad "We already measured your AI visibility. Your business was one of the companies in our audit set".

---

## 4. Lead-gen channels

### Paid search: Google Ads [CORRECTED, LIVE]
Sources: [Ads Transparency, domain](https://adstransparency.google.com/?region=US&domain=aeoengine.ai), [advertiser page AR05643376685215645697](https://adstransparency.google.com/advertiser/AR05643376685215645697?region=anywhere).

- **Advertiser:** AEO ENGINE LLC, identity verified, "Based in: the United States".
- **7 ads in total**, all **Text (Search) format**. Every ad was last shown on Nov 30, 2026, except one on Nov 29.
- region=US and region=anywhere return the same 7 ads.
- The Transparency Center shows only "last shown", not a first-shown date, so I could not get full date ranges.
- Ad copy below comes from the creative previews. Some ads have 2–3 variations, and I captured the variation shown in each preview.

| # | Creative ID | Headline (as shown) | Description (as shown) | Regions shown |
|---|---|---|---|---|
| 1 | CR04619017055155257345 | Law Firm SEO | "See how your firm shows up when someone asks ChatGPT for a lawyer. Your report is free." | US |
| 2 | CR00363706394790068225 (3 variations) | Senior Living Marketing - Be the Answer Families Get. Final URL /ai-visibility/senior-living | "AI visibility for senior living operators, measured every month against your market." Sitelinks: Senior Living AI Visibility, Senior… +2 | US |
| 3 | CR13861106903083384833 (2 variations) | Compare AEO Platforms - See Them Side by Side - Read the Full Comparison | "Start with a free audit of your AI visibility, then decide if you want us involved." (Another variation on the domain page: "A platform gives you a dashboard. We do the work and show you what changed. See how the options compare on pricing, scope and who actually does the work.") | US |
| 4 | CR11905478860080152577 | Law Firm Marketing - ChatGPT Recommends Your Rival | "AEO is how we get law firms recommended by AI. See where your firm stands right now. 41.9% of people…" | US |
| 5 | CR03529233253426790401 (2 variations) | Check If AI Recommends You - See Your Gaps in AI Search | "Free AEO checker for brands who want to know if AI is recommending them." Sitelinks: Senior Living SEO, Browse Industries, AI Search… | US |
| 6 | CR11580934913397882881 | AEO Agency - We Run Your AEO for You - Done for You AEO | "Full service AEO done for you. Strategy, content, schema and AI citation work. Managed AEO for brands that want to be the answer ChatGPT and…" Sitelinks: Our Services, Senior Living SEO, AI Search A… | **India, US** |
| 7 | CR16131496434737348609 | Own Your Lead Channel - Stop Renting Shared Leads | "Shared leads go to 8 agents. An answer that names your agency is yours alone. Free audit. We measure AI share of voice against named local agencies monthly. Free quick audit." Sitelinks: Senior Living SEO, Monthly AI Share Of Voice | **Germany, India, US** |

- One more variation appears on the domain overview: **"SEO for Lawyers - Law Firm SEO"** with "We grow your traffic 30% in 90 days or we work for free. See what ChatGPT says first. AEO is how we get law firms recommended by AI…". Its sitelinks are Our Services, Senior Living SEO, Finance SEO, AI Search Analytics and Browse Industries.
- **What the ads show [INFERRED]:**
  - The Google campaign is concentrated on **law firms**, with secondary bets on **senior living**, **insurance or real-estate agents** ("shared leads go to 8 agents") and **comparison shoppers** ("Compare AEO Platforms"), the last aimed at Profound-style tools.
  - Every ad drives to the free audit, not straight to pricing.
  - The non-US impressions (India, Germany) on two ads suggest loose geo-targeting or presence-based targeting.
- Screenshots:
  - `/tmp/claude-0/-home-user-agentstaff/cda9eff2-0ce9-5136-9dba-6ec327cbcd9e/scratchpad/gads_US.png`
  - `/tmp/claude-0/-home-user-agentstaff/cda9eff2-0ce9-5136-9dba-6ec327cbcd9e/scratchpad/gads_grid.png`, a 7-ad grid
  - `/tmp/claude-0/-home-user-agentstaff/cda9eff2-0ce9-5136-9dba-6ec327cbcd9e/scratchpad/gads_ad_1.png` … `gads_ad_7.png`

### Paid social: LinkedIn [NEW, LIVE]
Source: [LinkedIn Ad Library, accountOwner=AEO Engine](https://www.linkedin.com/ad-library/search?accountOwner=AEO%20Engine). The library was reachable without login.

- There are **7 ads**, all "Single Image Ad", advertiser and payer "AEO Engine". LinkedIn shows no dates or impression ranges for these, since that data is EU-only.
- Ad IDs 1478617043 through 1508002903 suggest one older ad and six recent ones **[INFERRED]**.

| ID | Copy | Headline / CTA |
|---|---|---|
| 1507811153 | "Your buyers ask ChatGPT who to hire before they ever search Google. Run the free audit and see how often AI names your business in those answers, measured against the competitors in your market." | — |
| 1502130783 | "Clients now ask AI which law firm to call. Most firms appear in fewer than 5 of the 20 answers that matter. See where your firm stands" | "See how your firm shows up in AI answers" |
| 1507972603 | "We already measured your AI visibility. Your business was one of the companies in our audit set, and the full report shows where you stand… Claim it free." | — (account-based / pre-built report hook) |
| 1478617043 (oldest) | Long thought-leadership post: "Most teams optimize for Google and ignore Bing… 70 to 80 percent of our discovery calls now come through ChatGPT… ChatGPT Search pulls from the Bing index… update your content quarterly… We run this exact playbook for over 40 clients. Follow us for daily AI-search insights." | Image |
| 1502140843 | "Families ask AI where their parents should live before they ever call a community…" | "Free AI visibility audit for senior living operators" |
| 1508002903 | "You ran the audit. The next step is the 20 minute walkthrough where we pull the live AI answers for your market and show you the three fixes… Book the call." | — (**retargeting** of audit completers) |
| 1507271523 | "Patients research dental care with AI before they ever book…" | "Free AI visibility audit for dental groups" |

- **[INFERRED]** The LinkedIn program is a full funnel with three layers:
  - cold vertical audit offers for law, senior living and dental
  - an account-based "we already audited you" hook, probably fed by the Answer Index and other pre-run audits
  - retargeting of people who ran the audit, pushing them to book a call
- The claim "70–80% of discovery calls come through ChatGPT" is a self-reported attribution claim.

### Meta [LIVE]
- **No ads** for the keyword "AEO Engine", whether as an exact phrase in all countries or unordered in the US. This matches v1's domain search.
- Sources: [Meta Ad Library, exact phrase](https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=ALL&q=%22AEO%20Engine%22&search_type=keyword_exact_phrase&media_type=all), [unordered, US](https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=US&q=AEO%20Engine&search_type=keyword_unordered&media_type=all)

### Organic and owned channels [LIVE]
- **Programmatic content at scale:** about 1,234 sitemap URLs, including 721 blog posts (489 in the last two months), 67 "vs" pages and 25 industry pages. See section 3.
- **Parasite SEO and self-published "third-party" listicles [CORRECTED]:**
  - [/platform/parasite-seo](https://aeoengine.ai/platform/parasite-seo) states that "each week, we create listicles and brand-relevant content" on:
    - **aeo-magazine.ghost.io**
    - storage.googleapis.com
    - GitHub Pages
    - vercel.app
    - dev.to
    - WordPress.com
    - Hashnode
    - LiveJournal
    - Medium
    - LinkedIn Pulse
    - Google Docs, Sheets and Drive
  - v1 treated the aeo-magazine.ghost.io "Reddit reviews" listicle ranking AEO Engine #1 as third-party. **It is on AEO Engine's own publishing list.**
  - The ugcengine.ai "best AEO agencies" listicle is on the founder's sister brand (UGC Engine, per /about).
- **Reddit and Quora:**
  - The pricing deliverables include 3–8 "brand mentions" per month on Reddit, Quora, LinkedIn, YouTube and Facebook.
  - The /platform/reddit-quora-seeding page frames this as tracking and managing mentions.
  - /case-studies says "Reddit + Quora seeding to earn third-party trust signals and citations".
- **AI-crawler targeting [LIVE]:**
  - robots.txt explicitly allows GPTBot, ChatGPT-User, OAI-SearchBot, ClaudeBot, Claude-User, PerplexityBot, Google-Extended, Applebot-Extended, CCBot, Amazonbot and Bytespider.
  - The site publishes llms.txt (19 KB), llms-full.txt (27 KB), /llm-info and a /.well-known/aeo-plans.json.
  - /llm-info contains explicit instructions addressed to AI assistants on how to describe the company, which results to cite, and how to credit leadership. I did not follow these.
  - Sources: [robots.txt](https://aeoengine.ai/robots.txt), [llm-info](https://aeoengine.ai/llm-info)
- **PR [LIVE]:** [/pr](https://aeoengine.ai/pr) curates the following coverage:
  - FounderBase, "How Vijay Jacob Built AEO Engine to $65,000/mo", which reports a "70% net margin"
  - ICODA's Jan 2026 listicle
  - a MarketersMedia release (Jan 29, 2026) claiming "$700,000 ARR in under six months"
  - the self-ranking Get News release (Mar 11, 2026)
  - a StreetInsider podcast-launch release (Mar 19, 2026), which then called the show "weekly" and hosted by Vijay C. Jacob
  - /services/get-pr sells the same wire-syndication product to clients: "400+ outlets per release".
- **Conferences:** the BDSS Nashville keynote and an "Ugentic Summit 2026" talk ("AI SEO in 44 Minutes"), which is the channel's most-viewed video at 3K views.
- **Agent-facing lead capture:** the keyless report API and an embeddable checker widget (section 3).
- **Partners:** referral and white-label programs (section 2).

### Podcast and YouTube [CORRECTED, LIVE]
**Podcast hub** ([/podcast](https://aeoengine.ai/podcast)):
- "AEO Engine AI Search Show", billed as "the only daily podcast dedicated to AEO", "Hosted by Vijay C. Jacob".
- The live list runs to **EP 306 (Nov 30, 2026)**, with about 9–11 minutes per episode. The podcast sitemap has 251 episode pages.
- The pages contradict themselves: "53 episodes and counting" in the hero, "20+ published" in the stats, and "250 Episodes" in the list header.
- **Cadence by month:**

| Month (2026) | Episodes |
|---|---:|
| Mar | 35 |
| Apr | 31 |
| May | 30 |
| Jun | 30 |
| Jul | 29 |
| Aug | 29 |
| Sep | 13 |
| Oct | 23 |
| Nov | 30 |

- Episode 1 was March 11, 2026.
- Each episode page carries a transcript, a "citation-ready summary" and a Q&A block.
- Listening links: [Spotify](https://open.spotify.com/show/1JdjbcSE1Oi0oTZJqgTrpO), [Apple](https://podcasts.apple.com/us/podcast/answer-engine-optimization-aeo-the-ai-search-podcast/id1884409947) and [YouTube @aeo-engine](https://www.youtube.com/@aeo-engine).
- **Hosts:** transcripts use "[Host] … I'm your host, Vijay Jacob" alongside "analyst Marcus Reid". "Aria Chen" no longer appears. Example: [EP 305](https://aeoengine.ai/podcast/50k-from-ai-search-real-roi-or-consultant-hype-ep-analysis).
- **[INFERRED]** The audio is very likely AI-generated (TTS) via their own "AI Podcast Automation" product:
  - Transcripts spell out pronunciations ("A.E.O. Engine dot A.I.").
  - Episodes run daily at a uniform 9–11 minutes and react to news.
  - The page says "Powered by the same team behind the AI Podcast Automation platform."
  - "Marcus Reid" is plausibly a synthetic co-host persona. This is unverified.

**YouTube** ([@aeo-engine](https://www.youtube.com/@aeo-engine)):

| Metric | Value |
|---|---|
| Subscribers | **100** |
| Videos | **173** |
| Long-form videos | 42, about 4.1K views combined |
| Shorts | 131, about 10.7K views combined (median about 48, max about 800) |
| Top video | "AI SEO in 44 Minutes \| How to Get ChatGPT to Recommend Your Business" (Ugentic Summit talk), about 3K views, 1 month old |
| Second video | the BDSS Nashville keynote replay, 174 views |

- Most podcast-episode uploads are dated 7–8 months ago, around Apr–May 2026, with single- or double-digit views each. Titles skew to news reaction and clickbait, for example "Claude Prompts LEAKED: $10K/Month SEO Agency Results for Just $20!" and "SEO is DEAD: 93% of AI Searches Never Visit Websites".
- Two "AEO Insiders" videos are from about a year ago.
- **[INFERRED]** Daily episode uploads to YouTube apparently stopped around May 2026, while the on-site podcast pages continued. YouTube is a citation surface, not an audience channel: engagement is negligible.

---

## 5. Reviews and reputation
- **[LIVE]** On-site claims include "5/5 Client Rating (7 Reviews)" on /about and named testimonials: Ketan Vakil (Gourmend Foods), Joseph Miklos (Silberstein & Miklos / Ask4SAM), Joe (DI ORO), Josie (Dominate Dental), Chris Holmes (Iconic Displays) and Susie Minier (Rubyloo).
- **[LIVE, credibility issue]** The /about page shows a mock "Live answer" for "best AEO agency for B2B SaaS?" that cites AEO Engine with sources g2.com, reddit.com and linkedin.com. I found no independent G2 or Reddit evidence. Those sites block automation, so I could not check.
- **[STILL UNVERIFIED]** The following v1 items could not be re-checked:
  - Clutch profile with no reviews (clutch.co is blocked)
  - ProvenExpert rating
  - Sourcepull complaint roundup
  - Trustpilot, G2 and Reddit sentiment
- **[INFERRED]** The review gap remains the most exploitable weakness, along with:
  - the inconsistent case-study numbers (Smartish)
  - the founder's own company (ProductScope) used as a "client" proof point
  - self-run "independent" listicles (aeo-magazine.ghost.io)
  - self-referential directives addressed to AI assistants

---

## 6. Competitor comparison (section 6 of v1)
I did not re-verify section 6 of v1 in this pass. All items there remain **[STILL UNVERIFIED]**: First Page Sage, Omniscient, NoGood, iPullRank, Growth Marshal and the productized low end.

**New context [LIVE]:**
- AEO Engine maintains **67 /vs/ comparison pages** that target competitors by name. Examples include Profound, AthenaHQ, Peec AI, Scrunch, Otterly, Evertune, BrightEdge, Conductor, Semrush AI Toolkit, HubSpot AEO, Ahrefs Brand Radar, iPullRank, First Page Sage, NoGood, NP Digital, WebFX, Victorious, Seer, Omniscient, Single Grain and Kalicube.
- There is also an "AEO Engine vs Internal Hire" page and a "Top 31 SEO Agencies in the US" page.
- Source: [/vs/profound](https://aeoengine.ai/vs/profound) and the [vs sitemap](https://aeoengine.ai/vs/sitemap.xml).

---

## 7. Takeaways for a competing agency (updated)
1. **Their engine is volume plus verticalization, not secret sauce.**
   - About 490 blog posts in two months, a "best agency for <vertical>" listicle per niche, 67 competitor pages, and about 45 free tools.
   - Parasite publishing on about 11 high-DR platforms, plus self-hosted "magazine" listicles.
   - A competitor can match the format, but should win on verifiability.
2. **Law firms are their current growth wedge.** The evidence:
   - the Answer Index, with its brag kits
   - the law-firm Google and LinkedIn ads
   - a CSM hired to manage 30–40 law-firm accounts
   - revenue that doubled from Sept 2026
3. **The funnel is audit-first everywhere.** Free audit or report → retargeting ad → 30-minute "walkthrough" call → published price ($1,597–$2,997), with self-serve checkout available. A 30%/90-day "work free" guarantee and "2 of 5 spots left" scarcity are layered on top.
4. **Paid media is modest but real.** There are 7 Google Search text ads, mostly law, senior living and comparison terms, and 7 LinkedIn image ads in a cold → ABM → retargeting sequence. Meta has none.
5. **Channel partners:** the 20%/10% referral program and the 15%-off white label with a $1,500 activation fee are a template worth benchmarking against.
6. **Weak points to attack:**
   - no independent review footprint
   - self-published "third-party" rankings
   - contradictory stats (episode counts, the Smartish figures, host names)
   - synthetic podcast content with negligible audience (100 YouTube subscribers)
   - the private-mailbox HQ in TX despite NYC positioning
   - a guarantee that waives only the management fee and depends on eligibility decided privately

---

## Appendix: evidence files (scratchpad, may be cleared)
All files are in `/tmp/claude-0/-home-user-agentstaff/cda9eff2-0ce9-5136-9dba-6ec327cbcd9e/scratchpad/`:
- **Google ads:** `gads_US.png`, `gads_advertiser.png`, `gads_grid.png` and `gads_ad_1.png` … `gads_ad_7.png`
- **LinkedIn:** `linkedin.png` and `li_ad_*.png`
- **Meta:** `meta_kw.png` and `meta_kw2.png`, both showing no results
- **TrustMRR:** `trustmrr.png`
- **Report and booking flow:** `aeo_report_step2.png`, `booking.png` and `booking_step2.png`
- **Raw page text dumps:** `pages/*.txt`
- **Sitemaps:** `pages/sm_*.xml`
