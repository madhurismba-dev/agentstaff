# Win AI answers with mentions, not tricks

Brands get cited in ChatGPT, Perplexity, Google AI Overviews and AI Mode, Gemini, Claude and Copilot through three things. They must be **retrievable** by each engine's underlying search index. They must be **talked about on third-party sites** that AI already trusts: YouTube, editorial "best X" lists, review sites, Reddit, LinkedIn and news. And they need **focused, answer-first, current pages** with concrete data. The tactics sold as "AI-specific" (llms.txt, schema as a citation lever, content chunking, Reddit upvote buying) have null or negative evidence in the best 2026 data. The main competitor, AEO Engine (aeoengine.ai), shows the money is real. It reports about **$190K MRR from 64 clients** (Stripe-verified on TrustMRR) on published tiers of **$1,597 to $10,000/month**. It wins leads with almost no visible paid advertising, using programmatic content, self-ranking listicles, wire press releases, a podcast and a free "AEO report." Its weak points are exploitable: no independent reviews, inconsistent case-study numbers, contradictory guarantee language, and a dependence on self-promotional listicles that AI engines devalued sharply in 2026. The recommended play is the opposite of the content-volume model. Build an honest-measurement, off-site-heavy AEO practice aimed at B2B SaaS and fintech. Prove it first on BillVerge with a frozen baseline and a 90-day before/after, then sell a ladder that runs from a free snapshot through a $2,500–$4,500 paid audit to $2,500–$7,500/month retainers. One caveat governs the BillVerge plan. Web snippets describe BillVerge as a **finance-ops request/helpdesk tool, not billing software**. The founder must confirm the category before any prompt set or competitor list is locked, because every downstream choice depends on it.

## Every number here came through a keyhole

This report rests on weaker evidence than a normal desk study, and the reader should know exactly how. The research session's network allowlist blocked direct page reads for most target hosts: aeoengine.ai, TrustMRR, Clutch, billverge.com, Ahrefs, Seer, Google Search Central, Profound, G2 Learn and every Reddit thread. It also blocked the Meta, Google and LinkedIn ad libraries. **All findings come from search-engine result summaries and snippets of the cited pages**, not full reads. Figures should be spot-checked on the live pages before they go into client-facing material.

The second caveat is about who produced the evidence. Nearly every large AEO study was produced by a company that sells AEO tools or services: Ahrefs, Semrush, Profound, Seer, Peec, AirOps, Muck Rack, Stacker, G2 and First Page Sage. Almost all of them are correlational. Where this report cites such a figure it is marked **(vendor)**, and agency or founder self-reports are marked **(self-reported)**. No independently verified, controlled before/after study of a full AEO program was found.

## Six engines, four indexes, one shared brand list

Each assistant answers by retrieving from a search index and then re-ranking. Being in the right index is the precondition for everything else.

**ChatGPT** uses a hybrid approach. It pulls from Google SERPs, Bing SERPs, its own index and third-party APIs, then re-ranks, and **83% of the results it chose did not appear in Google's results** for the same fan-out queries ([Ahrefs](https://ahrefs.com/blog/is-chatgpt-really-powered-by-google/), vendor). Position inside ChatGPT's own retrieval matters enormously: the top retrieved result had a **58% chance of citation versus 14% at position 10**, while domain authority and backlinks showed no positive correlation ([AirOps × Kevin Indig](https://www.airops.com/research/the-fan-out-effect-what-happens-between-a-query-and-a-citation), vendor). OpenAI's documentation is explicit that sites blocking **OAI-SearchBot "will not be shown in ChatGPT search answers"**, and that GPTBot, the training crawler, is a separate control ([OpenAI](https://developers.openai.com/api/docs/bots)). Conflating the two bots is a common and costly mistake.

**Google AI Overviews and AI Mode** use "query fan-out," issuing multiple related searches across subtopics, and are governed by normal Googlebot directives ([Google Search Central](https://developers.google.com/search/docs/appearance/ai-features)). Overlap with classic rankings is shrinking: Ahrefs found about **76% of AIO citations came from the top 10 in mid-2025, versus about 38% later** ([Ahrefs](https://ahrefs.com/blog/ai-overview-citations-top-10/), vendor).

**Claude** retrieves largely through **Brave Search**. One study found 87.8% of retrieved URLs in Brave's top 10 versus 45.6% for a Google control ([CompleteSEO](https://completeseo.com/claude-web-search-runs-on-brave/)), and a July 2026 re-run found 79.2% overlap ([Xponent21](https://xponent21.com/insights/claude-web-search-brave-turbopuffer/)). Claude searched the web on only 36.6% of prompts, against about 90% for ChatGPT ([Search Engine Land](https://searchengineland.com/claude-visibility-brave-search-rankings-480053), Profound data).

**Perplexity** runs its own index of 200B+ URLs built by PerplexityBot ([SEJ](https://www.searchenginejournal.com/how-perplexity-actually-picks-sources/581025/)).

**Copilot** is grounded in Bing. Bing Webmaster Tools now ships an **AI Performance report** showing Copilot citations, grounding queries and citation share ([Bing](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview); [Bing, June 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare)).

No primary documentation was found on how the Gemini app's grounding differs from AI Mode.

| Engine | Primary retrieval backend | Indexing task that matters |
|---|---|---|
| ChatGPT | Hybrid: Google + Bing + own index, re-ranked | Allow OAI-SearchBot; Bing indexing + IndexNow; rank for fan-out sub-queries |
| Google AIO / AI Mode / Gemini | Google index with query fan-out | Googlebot access, Search Console; Googlebot renders JS |
| Claude | Mostly Brave Search | Confirm the site is indexed on search.brave.com; allow ClaudeBot |
| Perplexity | Own 200B+ URL index | Allow PerplexityBot |
| Copilot | Bing | Bing Webmaster Tools, IndexNow, AI Performance report |

Two rendering facts cut across engines. **None of the major AI crawlers execute JavaScript**: GPTBot, OAI-SearchBot, ChatGPT-User and ClaudeBot fetch JS files but do not run them. Client-rendered single-page sites are therefore effectively invisible to them, while Googlebot does render ([Vercel](https://vercel.com/blog/the-rise-of-the-ai-crawler)).

The engines also cite different URLs but converge on the same brands. Ahrefs found ChatGPT, AI Mode and AIO "largely mention the same brands" (**correlation 0.779**) even though their cited URLs differ ([Ahrefs](https://ahrefs.com/de/blog/ai-brand-visibility-correlations/), vendor). That is the most important strategic fact in this report. Engine-specific URL tactics are fragile, while off-site brand presence carries across all six.

## Off-site mentions beat backlinks, schema and llms.txt

The strongest correlates of AI brand visibility live off the brand's own website. In Ahrefs' 75,000-brand study, **branded web mentions correlated 0.664** with AI Overview visibility, branded anchors 0.527 and branded search volume 0.392. **Backlinks scored only about 0.22**, and **26% of brands had zero AIO mentions** ([Ahrefs](https://ahrefs.com/blog/ai-overview-brand-correlation/), vendor, correlational). A December 2025 follow-up found **YouTube mentions were the single strongest correlate (~0.737)** across ChatGPT, AI Mode and AIO ([Ahrefs](https://ahrefs.com/de/blog/ai-brand-visibility-correlations/), vendor). Correlation strength varies by engine: it is about 0.7 for AIO, about 0.4 for Perplexity and only about 0.1 for ChatGPT, which keeps ChatGPT the hardest engine to move with mentions alone.

Muck Rack's analysis of 25M+ cited links found **84% of ChatGPT, Claude and Gemini citations came from earned sources and 0.3% from paid or advertorial** ([MarTech](https://martech.org/ai-visibility-depends-on-who-writes-about-your-brand/), vendor; "earned" is defined broadly). Foundation and AirOps found only about **10% of LLM citations pointed to brand-owned domains** across 50 brands ([Foundation](https://foundationinc.co/lab/foundation-marketing-airops-report), vendor). The only quasi-causal test found was Stacker × Scrunch. Stories hosted only on a brand's domain were cited 8% of the time, versus **34% when syndicated to third-party news sites**, though the authors call the study limited ([Stacker](https://stacker.com/blog/how-earned-media-distribution-expands-ai-visibility-first-look-at-citation-lift), vendor).

On-page work still matters, but the winning pattern is narrower than "write more." Kevin Indig found **44.2% of ChatGPT citations come from the first 30% of a page**, that focused shorter pages beat "ultimate guides" across 815K query-page pairs, and that original research earns **3.3x more citations** ([Growth Memo](https://www.growth-memo.com/p/shorter-focused-content-wins-in-chatgpt); [Growth Memo](https://www.growth-memo.com/p/why-most-original-data-never-gets)). The Princeton GEO paper found that adding statistics and quotations lifted visibility by up to roughly 40%. It was tested on 2023-era engines, though, so treat it as directional ([arXiv](https://arxiv.org/abs/2311.09735)).

Freshness is rewarded, but Seer found that freshness is "manufactured by updates, not new publishing." More than a quarter of "fresh" cited pages were 2+ years old and had been updated ([Seer](https://www.seerinteractive.com/insights/study-content-recencys-impact-on-ai-visibility-in-2026), vendor).

"Best X" listicles remain a major citation format, but the bar has risen. Seer saw ChatGPT listicle citations declining in 13 of 16 industries. Pages with 5–8 options were losing citations, while those with **10–20 options, pros/cons, pricing and a current-year date** were gaining ([Seer](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom), vendor).

Several popular tactics fail the evidence test:

| Tactic | 2026 evidence | Verdict |
|---|---|---|
| llms.txt | No measurable citation effect across ~300K domains ([SE Ranking](https://seranking.com/blog/llms-txt/)); 97% of domains with one got zero requests ([Optimizely](https://www.optimizely.com/field-notes/articles/does-llms-txt-work/)) | Near no-op; cheap hygiene at most |
| JSON-LD schema as a citation lever | 1,885 treated pages vs 4,000 controls: no major uplift, AIO −4.6% ([Ahrefs](https://ahrefs.com/blog/schema-ai-citations/), vendor) | Keep for rich results and entity clarity; do not sell as AEO |
| Backlinks / DR | ~0.22 correlation ([Ahrefs](https://ahrefs.com/blog/ai-overview-brand-correlation/)); none found ([AirOps](https://www.airops.com/research/the-fan-out-effect-what-happens-between-a-query-and-a-citation)) | Secondary |
| Chunking / LLM-only pages | Google's Danny Sullivan called chunking manipulation ([PPC Land](https://ppc.land/googles-new-guide-for-ai-search-what-seo-really-needs-now/)) | Avoid |
| Self-ranking "best X" listicles | ChatGPT citations of one brand's self-promo lists fell 98% in 2026 ([Aloha](https://www.aloha.digital/insights/self-promotional-listicles-ai-visibility-study/)); Google appears to penalize them ([Coalition](https://coalitiontechnologies.com/blog/self-promotion-listicles-for-ai-seo)) | Declining and risky |
| "Rank #1 in ChatGPT" tracking | <1 in 100 repeat runs return the same list ([Search Engine Land](https://searchengineland.com/ai-recommendation-lists-rarely-repeat-study-468076)) | Measure frequency, not rank |

### Measure mention frequency across repeated runs

Because answers rarely repeat, the credible KPI is **share of voice**: how often a brand appears across a fixed prompt set, with each prompt run several times per engine. The order in which brands appear is noise ([SparkToro via SEJ](https://www.searchenginejournal.com/ai-recommendations-change-with-nearly-every-query-sparktoro/566242/)). Forbes notes that a move from 8% to 11% citation share is indistinguishable from noise ([Forbes](https://www.forbes.com/sites/jasongoldberg/2026/08/17/ai-visibility-numbers-are-unreliable-measure-them-anyway/)). Report wide bands, not decimal points.

GA4 added a native **"AI Assistant" channel in May 2026**. It is not retroactive, and some AI traffic lands in Direct, so pair it with a custom regex channel group ([SEJ](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/)). AIO and AI Mode clicks are not separable from Organic Search in GA4.

Conversion claims for AI referral traffic conflict sharply:

| Source | Finding |
|---|---|
| Siege Media, 78 sites | Median AI-to-organic conversion ratio of **1.26x**, the most transparent 2026 figure ([Siege Media](https://www.siegemedia.com/?p=45564)) |
| Microsoft Clarity | About 3x ([Clarity](https://clarity.microsoft.com/blog/ai-traffic-converts-at-3x-the-rate-of-other-channels-study/)) |
| INFORMS, 973 ecommerce sites | ChatGPT referrals convert *worse* than Google ([INFORMS](https://pubsonline.informs.org/doi/full/10.1287/mksc.2025.0489)) |

Sell conversion quality at roughly 1.2–1.3x organic, not the viral 3–23x figures.

## AEO Engine sells volume at a published price and markets itself with the playbook

### Who they are and what they earn

AEO Engine (aeoengine.ai) describes itself as a human-managed AEO agency and "Service-as-a-Software" platform. It was founded by **Vijay C. Jacob** (CEO, previously ProductScope AI), with **Dan Ashburn** as co-founder and CMO. It markets itself as a NYC/Portugal consultancy, while its legal entity, AEO Engine LLC, sits in Manvel, Texas ([Crunchbase](https://www.crunchbase.com/organization/aeo-engine); [AEO Engine PR](https://aeoengine.ai/pr); [About](https://aeoengine.ai/about)).

No funding rounds were found. TrustMRR's Stripe-verified listing shows about **$190,113 MRR across 64 active subscriptions**, up from roughly $70–80K earlier in 2026 ([TrustMRR](https://trustmrr.com/startup/aeo-engine.md); [sofarbot](https://www.sofarbot.com/stories/aeo-engine-vijay-jacob-80601-mrr-verified)). That implies an average of roughly **$3K per client per month** (inferred). Self-reported claims include "$1.5M ARR in 9 months," "50+ brands" and "920% average AI-traffic growth" ([SaaS Distribution](https://saasdistribution.io/startups/aeo-engine), self-reported).

### What they sell

| Tier | Price/month | Reported deliverables |
|---|---|---|
| Growth | $1,597 | 30 articles, 3–5 backlinks, up to 150 tracked prompts, quarterly PR |
| Scale | $2,997 | 60 articles, 6–10 backlinks, up to 300 prompts, monthly PR |
| Dominate 1 / 2 / 3 | $5,000 / $8,000 / $10,000 | Adds podcast production, deeper tracking, account leadership |

Sources: [TrustMRR](https://trustmrr.com/startup/aeo-engine.md), [Pricing page](https://aeoengine.ai/pricing), [dupple](https://dupple.com/learn/best-geo-and-aeo-agencies), [goblinkly](https://goblinkly.com/blogs/best-aeo-agency-b2b-saas).

An earlier tier set (Local $797 / Growth / Aggressive) appears on third-party blogs, which suggests the company dropped its entry tier and added high-ACV tiers ([noteworthybrands](https://noteworthybrands.blogspot.com/2026/05/top-9-aeo-agencies-in-2026-whos.html)).

Contract terms conflict across sources. The company says Growth and Scale are month-to-month with 90-day rolling Dominate tiers, while reviewers describe a 90-day initial term. Guarantee language also conflicts. The site has a section titled "How We Guarantee Results," while its own FAQ and blog say no one can guarantee ChatGPT recommendations ([Best practices](https://aeoengine.ai/best-practices-2026); [blog](https://aeoengine.ai/blog/the-best-agencies-to-get-your-ecommerce-products-recommended-by-chatgpt-and-how-to-pick-one)).

### How the funnel works

The homepage promises to make the brand "the answer in AI Overviews, ChatGPT, and Google," positions against monitoring-only SaaS ("the team handles execution, not just monitoring"), and claims a cap of five new clients per month. It has two CTAs: **"Run Your Free AEO Report"** and **"Book a Strategy Call"** ([Homepage](https://aeoengine.ai/); [Schedule call](https://aeoengine.ai/schedule-call)).

The free report covers visibility, crawler access, schema, citation gaps and competitor mentions across four engines, and is delivered by email ([AEO report](https://aeoengine.ai/aeo-report)). It is surrounded by a free-tools hub: an AI Visibility Checker, an AI Citation Planner, a downloadable framework and embeddable widgets ([Tools](https://aeoengine.ai/aeo-tools)).

The inferred funnel runs from a programmatic or listicle page (or an AI answer citing them), to the free report and email capture, to an emailed upsell, to a strategy call with a live audit, and finally to a published-price tier.

### Where the leads come from

No paid advertising was found, but the ad libraries could not be checked. That finding is unverified and needs a manual look at the [Meta Ad Library](https://www.facebook.com/ads/library/?q=aeo%20engine) and the [Google Ads Transparency Center](https://adstransparency.google.com/?domain=aeoengine.ai). A third-party teardown estimates the channel mix ([SaaS Distribution](https://saasdistribution.io/startups/aeo-engine), estimate, not company data):

| Channel | Estimated share |
|---|---|
| Programmatic SEO/AEO | 35% |
| High-ticket sales funnel | 25% |
| PR wire and founder authority | 20% |
| Free tools | 10% |
| AI-crawler optimization | 10% |

The observable tactics are aggressive self-citation engineering. They include a March 2026 wire release titled "The 5 Best Answer Engine Optimization Solutions for 2026: AEO Engine Leads the Field" ([openPR](https://www.openpr.com/news/4421077/the-5-best-answer-engine-optimization-solutions-for-2026-aeo)) and a "#1 AEO consultant in NYC" award that the company then amplified ([AEO Engine PR](https://aeoengine.ai/pr/named-top-aeo-consultant-nyc-2026)). Listicles ranking AEO Engine first appear on its own blog, on a sister domain ([ugcengine.ai](https://ugcengine.ai/blog/best-aeo-agencies)), on Blogspot, and on a Ghost blog framed as "Reddit reviews" that shows no Reddit threads ([aeo-magazine](https://aeo-magazine.ghost.io/9-best-best-ai-seo-agency-reddit-reviews-2026-1cf536796490/)).

The remaining channels are:
- A podcast launched in March 2026, hosted by "Aria Chen," likely an AI persona (inferred) given the company sells "AI Podcast Automation" ([openPR](https://www.openpr.com/news/4431823/aeo-engine-launches-aeo-engine-ai-search-podcast-first-show)).
- Founder LinkedIn milestone posts.
- The public TrustMRR revenue badge, which itself functions as social proof.

### Where they are exposed

The reputation layer is thin. The Clutch profile has **zero reviews**, and no AEO Engine-specific G2 or Trustpilot page or genuine Reddit thread was found ([Clutch](https://clutch.co/profile/aeo-engine)). Case-study numbers disagree with each other: Smartish appears as 2,802 AI citations and $338K attributed revenue on one page, and as 61 AIO citations plus 38 ChatGPT mentions on another ([Case studies](https://aeoengine.ai/case-studies); [blog](https://aeoengine.ai/blog/do-aeo-services-deliver-results)). The main distribution tactic, self-ranking listicles, is the one whose effect collapsed in 2026.

The market around them has a clear structure. First Page Sage reports a **median GEO/AEO retainer of $6,850/month**, up 66% since early 2024 ([First Page Sage](https://firstpagesage.com/reports/geo-aeo-pricing-statistics/), vendor survey). Established agencies (First Page Sage at $6–12K, Omniscient around $10K, NoGood reportedly above $20K, iPullRank at $12–30K+) mostly hide prices. AEO Engine and Growth Marshal (about $1,927, self-published) own the **$1.6K–$3K published, month-to-month band**, and productized offers sit below $650 ([aeogeo.services](https://aeogeo.services/packages/)).

The opening for a new entrant is not a lower price. It is **verifiable results, vertical depth, and an off-site/PR capability** that a 30–60-articles-a-month model does not emphasize.

## Practitioners call it 80% SEO and watch Reddit swing

### The consensus view

Practitioners converge on a deflating consensus. A roundup of Reddit opinion reports that the top-voted view treats GEO as largely the same work that ranks on Google, at roughly 80% overlap. Skeptics there say many tools just wrap generic AI queries ([Sort The Clicks](https://sorttheclicks.com/ai-seo-reddit/), secondary roundup; no Reddit thread could be opened directly). Nathan Gotch puts AI visibility at about 80% "standard best practice SEO." He uses YouTube for top-of-funnel content and the website for the middle and bottom of the funnel ([Ekamoira](https://www.ekamoira.com/spotlight/ai-search-optimization/LNOqXYSCtrE)).

Google's position is similar. Danny Sullivan says "good SEO is good GEO" ([Search Engine Land](https://searchengineland.com/google-danny-sullivan-seo-for-ai-is-still-seo-466368)), and Lily Ray warns that several popular GEO tactics are already treated as spam and that scaling them risks penalties ([PPC Land](https://ppc.land/lily-ray-what-the-seo-industry-is-getting-dangerously-wrong-about-ai-search/)). Ethan Smith of Graphite offers the most actionable lever set: **landing pages, YouTube videos and authentic Reddit comments** ([Lenny's Podcast](https://podcasts.apple.com/us/podcast/the-ultimate-guide-to-aeo-how-to-get-chatgpt-to/id1627920305?i=1000726747353)).

### Reddit is a hedge, not a foundation

Reddit is the clearest cautionary tale. Its share of ChatGPT citations crashed in September 2025, and crashed again to **0.52% by August 2026, an 86% drop**, which moved Reddit's stock ([Axios](https://axios.com/2026/08/20/chatgpt-reddit-citations-geo-strategy); [G2](https://learn.g2.com/reddit-chatgpt-citations)).

Reddit remains heavily cited elsewhere. Semrush still measured Reddit in 31.5% of prompts across engines in May 2026 ([Search Engine Land](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138), vendor), and the two figures measure different things. The lesson is volatility, not irrelevance.

Reddit itself told AdExchanger that **"there is no guarantee that what is on Reddit will make its way into LLMs, and we question the legitimacy of any provider suggesting they can"** ([AdExchanger](https://www.adexchanger.com/daily-news-roundup/thursday-04062026/)). Disclosed founder participation is the only safe mode. A negative "don't use X" thread can rank for the brand name and flow into ChatGPT answers, so monitoring belongs in the scope ([Sitebulb](https://sitebulb.com/resources/guides/reddit-is-no-longer-just-a-nerd-forum-its-an-ai-visibility-lever/)).

### What the case studies actually show

The case studies with the strongest standing are first-party SaaS disclosures:

| Company | Reported result | Evidence type |
|---|---|---|
| Vercel | ChatGPT referred about **10% of new signups**, up from about 1% six months earlier ([Vercel](https://vercel.com/blog/how-were-adapting-seo-for-llms-and-ai-search)) | First-party |
| Ahrefs | AI search was **0.5% of traffic but 12.1% of signups** ([Ahrefs](https://ahrefs.com/blog/ai-search-traffic-conversions-ahrefs/)) | Single company |
| Tally | **$2M to $3M ARR in about four months**, attributed to AI search ([Growth Unhinged](https://www.growthunhinged.com/p/traffic-is-no-longer-reliable)) | Founder-reported |
| Ramp (fintech) | AP-category AI visibility **3.2% to 22.2%**, built on segment-specific AP software pages and a multi-vendor comparison page ([Profound](https://www.tryprofound.com/customers/ramp)) | Vendor-reported, unaudited |

Agency case studies tout 2,000–8,000% traffic gains from tiny bases. One reports 1 to 43 sessions in 30 days as a "4,200%" increase ([Avante](https://avantevisibility.com/blog/geo-case-study-42x-ai-search-traffic-in-30-days), self-reported). Client reports should lead with signups and pipeline, not percentage growth.

## Sell an honest-measurement ladder priced at the market median

### Pricing benchmarks

Market data clusters consistently. One-time audits run **$1,500–$5,000**, with free or $500–$1,500 "lite" audits used as lead magnets. SMB retainers run $1,500–$3,000, mid-market $3,000–$8,000, and enterprise $8,000–$35,000 ([Fuel Online](https://fuelonline.com/ai-seo-geo/ai-seo-pricing-aeo-geo-cost-2026/); [HubSpot](https://blog.hubspot.com/marketing/how-much-does-aeo-cost); [Loudmink](https://loudmink.ai/blog/aeo-audits-as-lead-magnet)). Fuel Online argues that offers under about $1,500/month are almost always rebranded SEO. Agencies report that 68% sell AEO as a monthly retainer ([First Page Sage](https://firstpagesage.com/reports/geo-aeo-pricing-statistics/), vendor).

### The recommended ladder

The ladder below is a synthesis, not a sourced benchmark. It deliberately avoids competing with AEO Engine on article volume. Each rung buys a defined measurement scope plus off-site work, because off-site work is where the evidence points.

| Rung | Price | What the client gets | Purpose |
|---|---|---|---|
| AI Visibility Snapshot | Free | 10–15 buyer prompts × 4–6 engines, competitor gap ("who AI recommends instead of you"), 5-minute Loom + 1-page PDF | Lead magnet; opens the call |
| AEO Audit & 90-Day Roadmap | $2,500–$4,500 one-time (credited to retainer if signed within 30 days) | 50–100 prompts × 6 engines × 3 runs; crawler/robots/rendering/index audit (Google, Bing, Brave); citation-source gap list; fan-out content map; entity cleanup list | Paid entry; qualifies budget |
| Foundation retainer | $2,500–$3,500/mo, 90-day initial term then monthly | 100–150 tracked prompts, 4–6 focused answer-first pages/mo (comparison, alternatives, use-case, refreshed "best X"), review-platform program, 5–10 listicle/editorial pitches, monthly SOV report with ranges | Core SMB/startup offer |
| Authority retainer | $5,000–$7,500/mo | 300+ prompts, 8–12 pages/mo, data-led digital PR with syndication, YouTube program (owned + creator), community/Reddit monitoring, biweekly reporting, QBR | Mid-market; priced at the ~$6,850 median |
| Enterprise / multi-brand | $10,000+/mo | Multiple markets/brands, original research report per quarter, dedicated strategist | Upmarket |
| Optional performance kicker | 10–15% bonus | Paid only on pre-agreed SOV-range targets measured over many runs | Differentiator without guarantees |

Tooling costs make the margins work. Otterly runs $29–$489/month, Peec from about $95, Scrunch $300–$1,000, the Semrush AI Toolkit about $99 per domain, and Profound's agency plan about $399 per client ([Scrunch](https://scrunchai.com/pricing); [RankSpot](https://www.rankspot.ai/blog/ai-visibility-tools-pricing); [Rework](https://resources.rework.com/tools/aeo-ai-visibility/best-aeo-tools-for-agencies-2026)). A lean stack of a tracker, existing SEO data, free Bing and Google webmaster tools and an LLM subscription costs about **$300–$700/month**. That keeps tooling under 5% of retainer revenue past about 10 clients. Vendor pricing changed repeatedly in 2026, so verify before quoting.

### Contract guardrails

Contracts should exclude guaranteed citations, guaranteed placements and Reddit volume promises. Reddit's own statement and the SparkToro volatility data make any guarantee indefensible, and AEO Engine's contradictory guarantee copy shows how badly that reads. Report on three layers ([Fastlook](https://fastlook.co/resources/how-to-report-aeo-to-clients)):
1. **Visibility**: mention-rate and SOV bands per engine.
2. **Traffic**: GA4 AI Assistant plus custom-channel sessions, and Bing AI Performance citations.
3. **Pipeline**: conversions, plus a "How did you hear about us?" field with an AI option.

## The agency site should prove what it sells

### Page structure

The agency's own website is its first case study, and the Kaus AI finding is the reason to build it carefully: **66% of tracked GEO/AEO agencies received zero AI citations over 28 days** ([Kaus AI](https://kaus-ai.com/geo-visibility-gap-report/), vendor). Being visibly cited for "best AEO agency for B2B SaaS" is itself the sales pitch.

| Page | Content and job |
|---|---|
| Home | One-line positioning ("AEO for B2B SaaS and fintech, measured honestly"); live SOV chart from the BillVerge case; CTA "Get your free AI Visibility Snapshot" |
| Free Snapshot | Short form (domain, 3 competitors, 5 buyer questions) → Loom within 48 hours |
| Services | Audit, Foundation, Authority, Enterprise, each with deliverables and exclusions |
| Pricing | Published ranges (a differentiator, since most agencies hide prices) |
| Case studies | BillVerge first: same-prompt screenshots day 0 vs day 90, SOV bands per engine, assets shipped, attributed pipeline |
| Methodology | How prompts are chosen, runs per prompt, why rank isn't reported, what isn't guaranteed |
| Industry pages | B2B SaaS, fintech/finance-ops, ecommerce |
| Research | A quarterly original data study (e.g., "Which SaaS brands AI recommends in 20 categories") built to earn citations and press |
| Comparison/FAQ | "AEO vs SEO," "AEO agency vs AEO software," "How much does AEO cost" (answer-first, current-year) |
| About | Real founder credentials, LinkedIn, consistent entity description |

### Technical requirements

All key content must be **server-rendered HTML**. robots.txt must allow OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot, Googlebot and Bingbot. Submit the site to Bing Webmaster Tools with IndexNow, verify it in Search Console, and check its Brave indexing.

### Lessons from AEO Engine

AEO Engine's model is worth copying in three places: the free-report hook, the published pricing, and the tools hub. Its self-ranking listicles and "Reddit review" pages are not worth copying. Peec found that self-promotional listicles make up only about 4% of ChatGPT citations, against 10–11% in AI Mode and Perplexity ([Peec](https://peec.ai/blog/self-promotional-listicles-analysis-from-232k-citations), vendor). One study found AI still recommended a competitor in 24.3% of answers that cited a self-promo list ([SearchLabs](https://www.searchlabs.com/citation-vs-recommendation-ai-search/)). Earn placement on third-party "best AEO agency" lists instead ([Discovered Labs](https://discoveredlabs.com/blog/6-best-aeo-agencies-for-b2b-saas-companies-2026-ranked); [Breaking B2B](https://www.breakingb2b.com/blog/best-aeo-agency)).

## Lead generation runs on the competitor-gap screenshot

The dominant hook across the category is a concrete screenshot: **"ChatGPT recommends your three competitors, not you."** Agency guides recommend running buyer prompts live on a 30-minute call, producing a branded gap report, and closing toward a paid audit ([Indexly](https://indexly.ai/blog/how-to-start-an-ai-seo-agency-in-2026-tools-services-pricing/); [Loudmink](https://loudmink.ai/blog/how-agencies-can-sell-aeo)). Vendors claim 40–60% audit-to-call conversion versus 2–5% for cold email, with no methodology given ([AEOlens](https://aeolens.ai/for-agencies), vendor).

Demand is modest but rising. "Generative engine optimization" is searched about 4,400 times a month in the US (+35% YoY), "aeo agency" about 590 and "generative engine optimization agency" about 390 ([99visibility](https://www.99visibility.com/blog/geo-keyword-trends-2026)). No AEO-specific CPCs were found. Adjacent "SEO agency" terms cost about **$20–$110 per click** ([RankWithLinks](https://rankwithlinks.com/the-best-keywords-for-an-seo-company/)), so paid search is a small, high-intent supplement rather than the engine.

The channel plan below follows the evidence and is ordered by expected return for a new agency:

| Channel | Execution | Notes |
|---|---|---|
| Founder-led LinkedIn + outbound Snapshots | 3 posts/week documenting the BillVerge experiment in public; 20 personalized Snapshots/week to B2B SaaS and fintech marketing leads (Loom + score, AEOlens-style hook) | LinkedIn is cited in 13–14% of ChatGPT and AI Mode responses ([Semrush via SEL](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)) |
| Original research | One quarterly data study pitched to trade press and newsletters | The First Page Sage model: its pricing report is widely cited |
| YouTube | Short teardown videos ("What ChatGPT says about [category]") | YouTube mentions are the top visibility correlate |
| Partnerships | White-label or referral deals with web-design and SEO agencies that lack AEO capability | White-label demand exists ([Posirank](https://posirank.com/blog/top-5-white-label-aeo-geo-partners-for-web-design-agencies)) |
| Paid tests | Google Search on "aeo agency," "geo agency," "chatgpt seo agency" at a capped $1–2K/month; LinkedIn ads to VP Marketing / Head of SEO at 50–500-employee SaaS | Offer the Snapshot, not a call |
| Reviews | Clutch and G2 reviews from the first 3–5 clients in month one | Directly exploits AEO Engine's zero-review gap |

Ad angles are inferences to be tested, not proven copy: "See who ChatGPT recommends instead of you," and "Your AI share of voice in 48 hours." Avoid "search is dying" fear pitches. Gartner's forecast of a 25% drop in search volume by 2026 did not materialize, and leaning on it costs credibility ([FutureFactors](https://futurefactors.ai/gartner-search-traffic-drop-prediction-2026-reality/)). Frame AEO as defending and extending the search budget, which is where the money is actually coming from ([Tom Riley](https://tom-riley.co.uk/blog/geo-statistics/)).

## BillVerge's 90 days double as the agency's proof

### Confirm the category first

Public information on BillVerge is thin. Search snippets of billverge.com describe **ticketing and helpdesk capabilities with a "Finance & Accounting Teams" focus**: request routing, a portal and SLA tracking ([BillVerge](https://billverge.com/home/), snippet only). A LinkedIn post, whose URL was not retrievable, frames it as one place for finance ops teams to track, triage and close every incoming request. The name suggests billing software, so **the founder must confirm the category before week 1 ends**.

If BillVerge is a finance helpdesk, it competes in AI answers with Hiver, HappyFox, Xelix Helpdesk, Datarails Desk, Auditoria, Freshservice and Zendesk ([Hiver](https://hiverhq.com/teams/finance-operations); [Xelix](https://xelix.com/platform/helpdesk); [Datarails](https://www.datarails.com/products/desk)). That is a far less crowded sub-category than AP automation, where BILL, Ramp, Tipalti and Stampli dominate ([G2 Learn](https://learn.g2.com/best-accounts-payable-automation-software)). If it is billing or invoicing, swap the set to Chargebee, Stripe Billing, Maxio, Versapay and HighRadius. The mechanics below are category-agnostic.

### Starting position

No G2, Capterra or BBB footprint was found ([G2 billing category](https://www.g2.com/categories/billing?page=8)), and searches for the name surface Billforge, Billfire, HyperVerge and BILL ([Billforge](https://www.billforge.com/)). **Entity disambiguation is therefore a day-one task.** The expected baseline is near-zero share of voice, which is exactly what makes a credible before/after.

Ramp's case study is the format to emulate. It reported AI visibility as a category percentage and rank, before and after, achieved with segment pages and a multi-vendor comparison page ([Profound](https://www.tryprofound.com/customers/ramp), vendor). Buyer research in B2B software skews to third-party sources. G2 claims **22.4% influence on software queries** ([G2](https://learn.g2.com/your-buyers-are-using-ai-to-find-software.-heres-what-theyre-trusting), vendor), and Foundation puts Reddit at about 21%, YouTube about 13% and LinkedIn about 13% of third-party B2B SaaS citations ([Foundation](https://foundationinc.co/lab/state-of-b2b-ai-discovery), vendor). The plan therefore weights review platforms and off-site placement over owned blogging.

### The 90-day plan

| Phase | Actions | Outputs |
|---|---|---|
| **Days 0–14: Baseline and foundations** | Founder confirms category and one-line descriptor. Build 50 prompts in 5 buckets: "best" (e.g., "best AP helpdesk software," "help desk for finance teams"); problem/how-to ("how to stop vendor payment-status emails flooding the AP inbox"); alternatives/vs ("Hiver alternatives for finance"); integrations ("AP helpdesk that integrates with NetSuite/QuickBooks/BILL"); entity ("what is BillVerge"). Run each 3× on ChatGPT, Perplexity, AIO/AI Mode, Gemini, Claude and Copilot; screenshot and log cited URLs. Fix robots.txt (allow OAI-SearchBot, PerplexityBot, ClaudeBot; decide on GPTBot separately), server-side rendering, Bing WMT + IndexNow, Brave indexing check. Build consistent profiles (LinkedIn, Crunchbase, G2, Capterra, Product Hunt) with an identical descriptor. Set up the GA4 AI channel and a "How did you hear about us?" field with an AI option. | Frozen baseline (SOV bands, cited-source list); citation-gap target list |
| **Days 15–45: Owned bottom-funnel pages** | Ship one definitional hub ("What is finance request management / an AP helpdesk"), 4 use-case pages, 4 vs/alternatives pages, one honest "Best AP helpdesk tools 2026" list with 10+ options including competitors, pricing, and current-year date, 6 integration pages, a public pricing page and an FAQ. Answer in the first 30% of each page with concrete numbers. Launch a G2/Capterra review drive (target 25+ reviews within platform rules). | ~18 focused pages; review velocity |
| **Days 46–75: Off-site authority** | Pitch 15–25 authors of the third-party lists that the baseline showed AI citing. Do disclosed founder participation in r/Accounting-type AP-inbox threads, post 8 founder LinkedIn posts, publish 4 YouTube how-tos/demos, and secure Atlanta ecosystem press and finance-ops podcast/newsletter appearances. | 20+ third-party pages mentioning BillVerge |
| **Days 76–90: Data and proof** | Publish "State of Finance Ops Requests" (survey of 100+ AP/controller leaders or anonymized product data, e.g., vendor emails per invoice, SLA times) and syndicate it to news sites (the Stacker lift mechanism). Re-run the full prompt panel identically. Write the case study. | Before/after case study; reusable audit template |

### KPIs and targets

The KPIs to report are:
1. Share-of-voice band on tracked prompts.
2. Number of prompts with a mention or citation.
3. Third-party pages mentioning BillVerge.
4. Review count.
5. AI-referral sessions and conversions.
6. Self-reported AI attribution on demos.
7. Branded-search trend.
8. Whether "what is BillVerge" returns a correct description.

The judgment-based targets are **10–20% SOV on niche prompts, 20+ third-party mentions and 25+ reviews**. No reliable data documents time-to-citation for a new domain, so these targets are not sourced. Expect Perplexity and AI Mode to move first and ChatGPT last, given the engine-level correlation differences above.

### Packaging the case study

The case study should show:
- the same prompts, screenshotted on day 0 and day 90, per engine;
- the SOV band chart;
- the asset list;
- pipeline attributed through the "How did you hear about us?" field.

Even a modest, honestly measured result becomes the agency's homepage proof. It also becomes the template for the paid audit sold to external clients, starting with other B2B SaaS and fintech startups in the founder's network.

## Conclusion

The evidence reframes AEO from a technical optimization into a **distribution and reputation discipline with a measurement layer**. Engines cite different URLs but name the same brands. That makes being talked about on YouTube, review sites, editorial lists and news the only lever that carries across all six assistants. Engine-specific hygiene (OAI-SearchBot, Bing/IndexNow, Brave, server rendering) is table stakes that many sites still fail. The agency opportunity follows directly. AEO Engine proved that published, productized pricing can reach about $190K MRR without visible ads, but it built that on content volume and self-citation tactics the engines began discounting in 2026. A newcomer that sells verifiable share-of-voice ranges, third-party placement and original research, and that refuses guarantees, occupies a position the incumbent cannot easily copy without contradicting its own marketing.

The single highest-leverage move is to run BillVerge as a public, honestly measured experiment. That turns the founder's own startup into the proof asset, the content engine (LinkedIn, YouTube, research) and the sales demo at once. It cannot start until two unknowns are resolved: what category BillVerge actually competes in, and a live baseline that this research could not run. Both are week-one tasks, and every target in this report should be re-checked against live pages before it goes into client-facing material.
