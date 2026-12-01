# AEO / GEO Ranking Tactics: What Measurably Moves AI Citations and Brand Mentions (as of Dec 2026)

Method note: Direct page fetches of ahrefs.com, seerinteractive.com and developers.google.com were blocked by this session's network allowlist, so the findings below come from web-search result summaries of those pages and from secondary coverage (Search Engine Land/Journal, SE Roundtable, etc.). Exact figures should be spot-checked against the primary pages before they go into client-facing material. Most studies are run by vendors that sell AEO tools or services (Ahrefs, Semrush, Profound, Seer, Muck Rack, Stacker), and nearly all of them are correlational.

## 1. How each engine retrieves and chooses sources (index, fan-out)

### Takeaway
Every major engine uses retrieval-augmented generation on top of a search index: ChatGPT mixes Google, Bing and its own sources and then re-ranks; Google AIO/AI Mode use Google's index with query fan-out; Claude mostly uses Brave; Perplexity uses its own index. Being retrievable (crawlable, indexed, ranking for the *fan-out sub-queries*) is a precondition. But citation overlap with classic top-10 rankings is falling, so ranking alone is not enough.

### Cited Findings
**ChatGPT**
- Ahrefs (118,931 fan-out queries) concludes ChatGPT "likely uses a hybrid approach" that retrieves from Google SERPs, Bing SERPs, its own index and third-party search APIs, then applies its own re-ranking. 83.39% of ChatGPT's chosen results do not appear in Google's results for the same fan-out queries. — [Ahrefs: Is ChatGPT Really Powered by Google?](https://ahrefs.com/blog/is-chatgpt-really-powered-by-google/)
- Ahrefs studied 15M queries on how ChatGPT runs query fan-out. An earlier short-tail analysis found fan-out citations match only 6.82% of Google's top 10. — [Ahrefs: How ChatGPT Does Query Fan-Out](https://ahrefs.com/blog/query-fan-out-chatgpt/)
- Grow & Convert (100 buying-intent prompts): only 27% of cited sources ranked on Google for ChatGPT's fan-out queries, and 23% on Bing. Only about 40% appeared anywhere in the first 10 pages of either engine. — [Grow & Convert fan-out SERP study](https://www.growandconvert.com/ai/fan-out-query-serp-study/)
- NP Digital (July 2025, 800 responses): about 55% of ChatGPT citations were Google-powered and about 45% Bing-powered. This is older and the method is unclear. — [Neil Patel](https://neilpatel.com/marketing-stats/google-vs-bing-chatgpt-search-sources/)
- ChatGPT's shopping carousel: in 43,000+ products, Search Engine Land found "very strong evidence" that ChatGPT sources carousel products from organic Google Shopping results (83% per the headline). — [Search Engine Land](https://searchengineland.com/new-finding-chatgpt-sources-83-of-its-carousel-products-from-google-shopping-via-shopping-query-fan-outs-470723)
- Retrieval rank inside ChatGPT's own web results matters a lot. In an AirOps × Kevin Indig study, the top-position result had a 58% chance of citation, falling to 14% at position 10. DA and backlinks showed no positive correlation with citation. — [AirOps: The Fan-Out Effect](https://www.airops.com/research/the-fan-out-effect-what-happens-between-a-query-and-a-citation)
- OpenAI documents that OAI-SearchBot governs inclusion in ChatGPT search. Sites that block it "will not be shown in ChatGPT search answers" (navigational links are the exception), and robots.txt changes take about 24 hours to apply. ChatGPT-User fetches are user-initiated and "robots.txt rules may not apply." GPTBot covers training and is a separate control. OAI-AdsBot is limited to ad validation. — [OpenAI crawler docs](https://developers.openai.com/api/docs/bots)

**Google AI Overviews / AI Mode / Gemini**
- Google's "AI features and your website" doc says AI Overviews and AI Mode "may use a 'query fan-out' technique — issuing multiple related searches across subtopics and data sources." Access is controlled through standard Googlebot robots.txt directives. — [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features)
- Unverified: ppc.land reports that Google's July 2026 guidance says llms.txt, content chunking and rewriting text for AI do nothing because Search ignores them. I could not confirm this on Google's page (fetch blocked). — [ppc.land](https://ppc.land/ai-mode/)
- Google's VP of Product for Search, Robby Stein, has described AI Mode as splitting a question into subtopics and running them in parallel. — [SEJ](https://www.searchenginejournal.com/query-fan-out-technique-in-ai-mode-new-details-from-google/542385/); [Aleyda Solis on fan-out](https://www.aleydasolis.com/en/ai-search/google-query-fan-out/)
- Overlap between AIO citations and the top 10 is shrinking. Ahrefs reports that about 76% of AIO citations came from the top 10 in July 2025, versus about 38% in its update. — [Ahrefs: 38% of AIO citations pull from top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/)
- Ahrefs separately reports that only 12% of AI citations are in Google's top 10, and that 28.3% of ChatGPT's top 1,000 cited pages have no Google ranking at all. — [eMarketer summary](https://www.emarketer.com/content/ai-citations-leave-top-search-rankings-behind-youtube-gains-influence); [Ahrefs AI search overlap](https://ahrefs.com/blog/ai-search-overlap/)

**Claude**
- Anthropic added Brave Search to its subprocessor list in March 2025. Simon Willison found Claude's citations exactly matched Brave's results. — [TechCrunch](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/); [Simon Willison](https://simonwillison.net/2025/mar/21/anthropic-use-brave/)
- CompleteSEO (2026, 1,481 queries over 10 weeks): 87.8% of URLs Claude retrieved were in Brave's top 10, against 45.6% for a Google control. — [CompleteSEO](https://completeseo.com/claude-web-search-runs-on-brave/)
- Xponent21's July 2026 re-run of 400 queries found 79.2% overlap. Anthropic's subprocessor list also names turbopuffer under "Web Search," and its role in citations is unknown. — [Xponent21](https://xponent21.com/insights/claude-web-search-brave-turbopuffer/)
- Claude used web search on 36.6% of prompts versus about 90% for ChatGPT, and its citations overlapped with ChatGPT's in only 8% of cases (Profound data via Search Engine Land). — [Search Engine Land](https://searchengineland.com/claude-visibility-brave-search-rankings-480053)

**Perplexity**
- Perplexity says it runs its own index of more than 200B URLs. PerplexityBot builds the index, and Perplexity-User handles user-initiated fetches and generally does not follow robots.txt. Whether it supplements with Bing or Google APIs is disputed and undocumented, and Perplexity does not publish its ranking method. Secondary sources describe about 10 pages fetched and 4–5 cited per query (third-party, unverified). — [SEJ: How Perplexity actually picks sources](https://www.searchenginejournal.com/how-perplexity-actually-picks-sources/581025/); [LLM Pulse](https://llmpulse.ai/blog/how-perplexity-works/)

**Microsoft Copilot**
- Copilot is grounded in Bing. Bing Webmaster Tools launched "AI Performance" in public preview on Feb 10, 2026, showing citations across Copilot, Bing AI summaries and partner integrations: total citations, cited pages, grounding queries and trends, but no clicks. In June 2026 it added Intents, Topics, Citation Share and Compare. Microsoft says IndexNow helps AI systems reference the current version of a page. — [Bing blog Feb 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview); [Bing blog June 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare); [Search Engine Land](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751)

**Cross-engine**
- Ahrefs (Dec 2025, 75K brands): ChatGPT, AI Mode and AIO "largely mention the same brands" (output overlap correlation 0.779), even though their *cited URLs* differ. — [Ahrefs brand visibility correlations](https://ahrefs.com/de/blog/ai-brand-visibility-correlations/)

### Inferences
- Optimize for the fan-out sub-queries (comparisons, "best X for Y," pricing, alternatives, reviews), not just the head term. Pages that rank for the long tail of sub-queries get pulled in.
- Engine-specific indexing hygiene matters: Bing (with IndexNow) for ChatGPT and Copilot, Google for AIO, AI Mode and Gemini, Brave for Claude (check that the site is indexed on search.brave.com), and PerplexityBot access for Perplexity.
- Brand *mentions* converge across engines while *URL citations* diverge. That makes off-site entity presence the most portable lever.

### Gaps
- No primary documentation on how Gemini app grounding differs from AI Mode, or on Copilot's selection logic beyond the Bing index.
- No public confirmation of how much ChatGPT relies on Google versus Bing in late 2026. Studies conflict, and the numbers vary with sample and period.

## 2. What large studies say drives citations

### Takeaway
The strongest correlates of AI *brand visibility* are off-site: branded web mentions, YouTube mentions and branded search demand. Backlinks and DR correlate weakly. On-page, the evidence favors focused, fresh, front-loaded, answer-first content with concrete data (stats, original research, comparisons), and comprehensive listicles with current-year dates for "best X" queries. Schema and llms.txt show no measurable lift in the best 2026 data.

### Cited Findings
**Off-site / entity signals**
- Ahrefs (May 2025, 75K brands, AIO): branded web mentions correlate most strongly (0.664), followed by branded anchors (0.527) and branded search volume (0.392). DR (about 0.25–0.33) and backlinks (about 0.10–0.22) correlate weakly, and the page versions give inconsistent numbers. 26% of brands had zero AIO mentions. Correlation is not causation. — [Ahrefs AIO brand correlation](https://ahrefs.com/blog/ai-overview-brand-correlation/)
- Ahrefs (Dec 2025 follow-up): YouTube mentions had the strongest correlation with AI visibility (~0.737) across ChatGPT, AI Mode and AIO. — [Ahrefs](https://ahrefs.com/de/blog/ai-brand-visibility-correlations/); [eMarketer](https://www.emarketer.com/content/ai-citations-leave-top-search-rankings-behind-youtube-gains-influence)
- In Ahrefs' own tracking, assistants linked to Ahrefs only about 10% of the time when mentioning it in AIO and up to about 50% in Perplexity. Mentions and links are separate outcomes. — [Ahrefs AI citations vs impressions](https://ahrefs.com/blog/ai-citations-vs-impressions-study)

**Content format and structure (Princeton GEO, Indig, Seer)**
- Princeton/IIT GEO paper (Aggarwal et al., KDD '24, older, tested on GPT-3.5-based engines and Perplexity): GEO methods boost visibility "up to 40%." Quotation Addition gave about +22% on position-adjusted word count, Statistics Addition up to about +37% on Perplexity, and adding citations to sources also helped. Keyword stuffing did not help. Search Engine Land cautions this does not guarantee results in Google's AI. — [arXiv 2311.09735](https://arxiv.org/abs/2311.09735); [SEJ summary](https://www.searchenginejournal.com/researchers-show-how-to-rank-in-ai-search/504260/); [Search Engine Land](https://searchengineland.com/generative-engine-optimization-framework-introduced-research-paper-435855)
- Kevin Indig/Growth Memo: 44.2% of ChatGPT citations come from the first 30% of a page. Cited text is about twice as likely to contain a question (18% vs 8.9%). In 815K query-page pairs, focused shorter pages beat "ultimate guides." First-party research is rare but earns 3.3x more citations, mostly benchmark-style comparisons on measurable specs. Indig also says there is "no universal formula": signals vary by vertical. — [Growth Memo: shorter focused content](https://www.growth-memo.com/p/shorter-focused-content-wins-in-chatgpt); [Growth Memo: original data](https://www.growth-memo.com/p/why-most-original-data-never-gets); [Growth Memo: science of how AI picks sources](https://www.growth-memo.com/p/the-science-of-how-ai-picks-its-sources); [Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483)

**Freshness**
- Seer (2026, 7,683 cited pages): LLMs reward freshness, but the freshness is "manufactured by updates, not new publishing." More than a quarter of "fresh" cited pages were first published 2+ years earlier. Perplexity was the most forgiving of older evergreen content, and Gemini varied by industry. — [Seer: Content recency study](https://www.seerinteractive.com/insights/study-content-recencys-impact-on-ai-visibility-in-2026)

**Listicles / "best X" pages**
- Seer (2026, 2M ChatGPT citations): listicles were 16.6% of citations, but ChatGPT listicle citations are declining (~30% MoM per the headline) in 13 of 16 industries. Pages published 2020–2025 were purged, while pages with "2026" on the page grew. Declining listicles listed 5–8 options, and growing ones listed 10–20 with numbered lists, pros/cons and pricing sections. — [Seer: The listicle window is closing](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom)
- Lily Ray (via Search Engine Land): across 80 prompts that triggered an AI Overview, self-promotional listicles were cited 323 times, and these "self-serving" listicles still recommend competitors 69% of the time. — [Search Engine Land](https://searchengineland.com/google-ai-overviews-cite-self-serving-listicles-recommend-competitors-480573)
- Ahrefs ads data: after ChatGPT ads launched, citations on brand queries fell 41% before recovering by March, favoring product sites and reviews over educational blogs. This comes from secondary coverage. — [Built In](https://builtin.com/articles/chatgpt-ads-changing-ai-search)

**Source-type share (Reddit, YouTube, Wikipedia, LinkedIn, review sites)**
- Profound (Aug 2024–Jun 2025, ~30M citations, older): Wikipedia was ChatGPT's top source (47.9% of top-10 source share), Reddit was top for Perplexity (46.7%) and Google AIO (21%). — [Profound](https://www.tryprofound.com/blog/ai-platform-citation-patterns); [SE Roundtable](https://www.seroundtable.com/chatgpt-sources-39578.html)
- Reddit share is volatile. Semrush saw ChatGPT cite Reddit in about 60% of responses in early Aug 2025, falling to about 10% by mid-Sept 2025. — [G2 analysis](https://learn.g2.com/reddit-chatgpt-citations); [Semrush](https://www.semrush.com/blog/most-cited-domains-ai/)
- Tinuiti × Profound (Q1 2026): "no universal top source." Patterns depend on intent, platform and category, and Reddit share grew at least 73% from Oct 2025 to Jan 2026. — [Search Engine Land](https://searchengineland.com/ai-citation-data-no-universal-top-source-brands-471285)
- Semrush (Jan–Feb 2026, 325K prompts): LinkedIn was cited in 14.3% of ChatGPT Search, 13.5% of AI Mode and 5.3% of Perplexity responses, second only to Reddit. Semrush May 2026 prompt share: Reddit 31.5%, YouTube 29.1%, X 19.0%. — [Search Engine Land](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138); [Worldcom × Semrush report](https://worldcomgroup.com/wp-content/uploads/2026/06/Worldcom-with-Semrush-Report-Where-Trust-Surfaces-2026-Final.pdf)
- Similarweb: Wikipedia and Reddit each account for about 12–13% of US ChatGPT citations. — [Similarweb](https://aisearch.similarweb.com/blog/most-cited-domains-llms/)

**Schema / structured data**
- Ahrefs (May 2026): 1,885 pages added JSON-LD (Aug 2025–Mar 2026), compared with 4,000 controls. There was no major uplift on any platform. AIO citations fell 4.6% relative to controls, and ChatGPT (+2.2%) and AI Mode (+2.4%) were within noise. Caveat: all treated pages were already heavily cited. — [Ahrefs: schema & AI citations](https://ahrefs.com/blog/schema-ai-citations/); [SEJ](https://www.searchenginejournal.com/schema-markup-didnt-move-ai-citations-ahrefs-test/574568/)
- A searchVIU test reportedly found that five AI systems ignored JSON-LD, Microdata and RDFa during live fetches and used only visible HTML. An earlier small (3-page) Search Engine Land test suggested schema quality may matter for AIO, which is weak evidence. — [searchVIU via SEJ](https://www.searchenginejournal.com/schema-markup-didnt-move-ai-citations-in-ahrefs-test/582823/); [Search Engine Land](https://searchengineland.com/schema-ai-overviews-structured-data-visibility-462353)

**llms.txt**
- SE Ranking (~300K domains): 10.13% have llms.txt, with no measurable effect on citations. Removing the variable *improved* their model. — [SE Ranking](https://seranking.com/blog/llms-txt/); [SEJ](https://www.searchenginejournal.com/llms-txt-shows-no-clear-effect-on-ai-citations-based-on-300k-domains/561542/)
- Search Atlas (13,911 domains): adoption does not predict citations once domain authority is controlled for. — [Search Atlas](https://searchatlas.com/blog/limits-of-llms-txt-for-ai-search-citation-study/)
- Ahrefs server logs: 97% of domains with a valid llms.txt got zero requests to it in the study month. Optimizely reviewed four studies and found AI crawlers almost never fetch it. — [Optimizely](https://www.optimizely.com/field-notes/articles/does-llms-txt-work/)
- Conflict: CMSWire claims Anthropic confirmed that Claude respects llms.txt in retrieval, while Pixis says no such confirmation exists. I found no Anthropic documentation confirming it. — [CMSWire](https://www.cmswire.com/customer-experience/is-llms-txt-worth-your-marketing-teams-time/); [Pixis](https://pixis.ai/blog/does-llms-txt-help-ai-citations-what-the-evidence-actually-shows/)

**Rendering / crawlers**
- Vercel/MERJ: none of the major AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot) render JavaScript. They fetch JS files (GPTBot 11.5% of requests, ClaudeBot 23.8%) but do not execute them. GPTBot made 569M requests per month on Vercel's network and Claude 370M. The recommendation is to server-render the main content, metadata and navigation. Googlebot (and thus Gemini/AIO) does render JS. — [Vercel: The rise of the AI crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler)
- Search Engine Land reports that JavaScript-injected links and pages are invisible to AI search. — [Search Engine Land](https://searchengineland.com/javascript-links-pages-invisible-ai-search-485228)

### Inferences
- In priority order, the proven or strongly correlated levers are: (1) be retrievable (crawlable HTML, indexed in Bing, Google and Brave, AI search bots allowed); (2) earn third-party brand mentions, especially YouTube, Reddit, LinkedIn, editorial lists and reviews; (3) publish focused, answer-first pages with concrete numbers, original data and comparisons; (4) keep key pages genuinely updated with current-year dates.
- Schema is still worth doing for classic rich results and entity clarity, but do not sell it as an AI-citation lever. llms.txt is effectively a no-op for citations.
- "Best X" listicles still work, but the bar is rising: they need to be comprehensive (10–20 items), current-year, structured with pros/cons and pricing, and not obviously self-serving.

### Gaps
- No controlled study isolates the causal effect of statistics or quotes on production engines in 2026. The GEO paper predates current engines.
- No reliable public data on page speed or Core Web Vitals as a citation factor. I found no study, so no claims are made here.
- Review-site (G2, Capterra, Trustpilot) share of citations by vertical: no primary 2026 numbers found in this pass.

## 3. Off-site tactics (earned media, listicles, Reddit/Quora, reviews, PR, YouTube)

### Takeaway
Most AI citations go to third-party, non-brand content (roughly 80–90% "earned" in Muck Rack's broad definition). The only quasi-causal test found (Stacker/Scrunch) shows a large lift from distributing stories onto third-party news sites. YouTube and web mentions are the strongest visibility correlates. Reddit and LinkedIn are top-cited domains but are volatile.

### Cited Findings
- Muck Rack (May 2026, 25M+ cited links): 84% of ChatGPT, Claude and Gemini citations came from earned sources and 0.3% from paid or advertorial. "Earned" is broad: journalism, third-party blogs, encyclopedias, government, research and social. An earlier Jul–Dec 2025 analysis found 94% non-paid and 82% earned. — [MarTech](https://martech.org/ai-visibility-depends-on-who-writes-about-your-brand/); [Muck Rack Generative Pulse PDF](https://a.storyblok.com/f/285956001491051/f0e79f943b/muckrack-generativepulse2025-1.pdf)
- Stacker × Scrunch: stories hosted only on the brand domain were cited 8% of the time, versus 34% when also distributed to third-party news sites (a 325% lift). The authors call the study limited. — [Stacker](https://stacker.com/blog/how-earned-media-distribution-expands-ai-visibility-first-look-at-citation-lift)
- 5W PR review: earned media is "one of the largest inputs," but no empirical work assigns causal weight. — [5W PR](https://www.5wpr.com/new/earned-media-and-ai-visibility-in-2026-an-evidence-based-review/)
- YouTube mentions correlate ~0.737 with AI visibility, the strongest factor in Ahrefs' 75K-brand study. — [Ahrefs](https://ahrefs.com/de/blog/ai-brand-visibility-correlations/)
- Reddit, YouTube and LinkedIn are among the top-cited domains across ChatGPT, AI Mode and Perplexity (Semrush). Profound notes Reddit gets cited where it provides direct answers. — [Semrush](https://www.semrush.com/blog/most-cited-domains-ai/); [Profound: Reddit & AI search](https://tryprofound.com/blog/the-data-on-reddit-and-ai-search)
- Self-promotional listicles are heavily cited in AIO (Lily Ray), which means third-party "best X" placements are reachable. Some flag this as a likely future spam target. — [Search Engine Land](https://searchengineland.com/google-ai-overviews-cite-self-serving-listicles-recommend-competitors-480573)

### Inferences
- The off-site plan: (a) get included in the third-party "best X" and comparison lists that AI already cites for target prompts, found by mining citation sources in tracking tools; (b) run digital PR and data-led stories syndicated to news sites; (c) build a YouTube presence through your own channel, creator reviews and comparisons; (d) participate authentically on Reddit and LinkedIn in threads that AI cites, without spam (Reddit's volatility makes it a hedge, not a foundation); (e) keep review profiles and Wikipedia/Wikidata entity data accurate where notability allows.

### Gaps
- No controlled studies found on Quora's current impact. Semrush reported Quora declining in late 2025.
- No quantified data found on review-platform programs (G2 review velocity) and their AI-visibility outcome.

## 4. Measuring AEO (share of voice, prompt sets, GA4, conversion)

### Takeaway
Track *frequency of brand appearance across many runs of a prompt set* (share of voice / mention rate), not "rank." AI answers are highly non-deterministic. Pair this with GA4's native AI Assistant channel (from May 2026) plus a custom regex channel, and Bing's AI Performance report. AI referral traffic is small but usually converts at or above organic, with estimates ranging widely.

### Cited Findings
- SparkToro/Gumshoe (12 prompts, ~2,961 runs): fewer than 1 in 100 repeats returned the same brand list. Ordering is effectively noise, but the *frequency* of a brand's appearance is more stable. Conductor (14K API calls) argues the variance is structured by query intent. — [Search Engine Land](https://searchengineland.com/ai-recommendation-lists-rarely-repeat-study-468076); [SEJ](https://www.searchenginejournal.com/ai-recommendations-change-with-nearly-every-query-sparktoro/566242/); [Conductor](https://www.conductor.com/academy/ai-recommendation-consistency-analysis/)
- GA4 added a native "AI Assistant" default channel (announced May 13, 2026, broadly rolled out by about June 7). It is not retroactive and does not list the platforms it covers. Some AI traffic arrives with no referrer and lands in Direct, so treat the numbers as a floor. A custom channel group (source regex, placed above Referral) applies retroactively. — [SEJ](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/); [SEJ: AI Assistant channel undercounts](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133); [MarTech](https://martech.org/ga4-now-tracks-ai-chatbot-traffic-automatically/)
- Google AIO and AI Mode clicks are reported inside Organic Search and are not separable in GA4. — [search summary of conversion studies](https://searchengineland.com/chatgpt-vs-non-branded-organic-search-conversions-470321)
- Bing Webmaster Tools AI Performance shows Copilot and Bing citation counts, grounding queries and citation share, but no clicks. — [Search Engine Land](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751)
- Traffic scale: ChatGPT sends less than 1% of Google's traffic. — [Search Engine Land](https://searchengineland.com/chatgpt-sends-less-than-googles-traffic-497705)
- Conversion: Siege Media (78 sites, GA4, Jan–May 2026) found a median AI-to-organic conversion ratio of 1.26x, with AI matching or beating organic on 72% of sites. Visibility Labs (94 ecom brands) found ChatGPT converting at 1.81% versus 1.39% for non-brand organic, but $474K versus $32.1M in revenue. Orbit Media (97 B2B sites, 29M visits) found AI leads in conversion rate. Microsoft Clarity reports about 3x. An INFORMS Marketing Science paper (973 ecommerce sites) found ChatGPT referrals converting *worse* than Google, email and affiliate. Seer has a case study as well. — [Siege Media](https://www.siegemedia.com/?p=45564); [Search Engine Land: Visibility Labs](https://searchengineland.com/chatgpt-vs-non-branded-organic-search-conversions-470321); [Orbit Media](https://www.orbitmedia.com/blog/conversion-rates-ai-search/); [Microsoft Clarity](https://clarity.microsoft.com/blog/ai-traffic-converts-at-3x-the-rate-of-other-channels-study/); [INFORMS](https://pubsonline.informs.org/doi/full/10.1287/mksc.2025.0489); [Search Engine Land: LLMs convert worse](https://searchengineland.com/llms-google-referral-conversion-study-463747); [Seer case study](https://www.seerinteractive.com/insights/case-study-6-learnings-about-how-traffic-from-chatgpt-converts)
- Kevin Indig: only about 1% of users click AI citations, so mentions may matter more than clicks. — [BuzzStream interview](https://www.buzzstream.com/blog/kevin-indig-2-podcast/)

### Inferences
- KPI stack: (1) mention rate and share of voice versus competitors across a fixed prompt set, with each prompt run multiple times per engine; (2) citation share (your domain plus the third-party URLs that mention you); (3) sentiment and accuracy of brand descriptions; (4) GA4 AI Assistant plus custom-regex sessions and conversions; (5) Bing AI Performance citations; (6) branded search volume and direct traffic as a halo proxy.
- Report conversion uplift conservatively (about 1.2–1.3x organic per the most transparent 2026 data), not the viral 3–10x figures.

### Gaps
- No standard for prompt-set size or runs-per-prompt with statistically defensible confidence intervals. Vendors vary.
- Google provides no AIO or AI Mode-specific reporting in Search Console (per the search results). Not verified directly because the fetch was blocked.

## 5. Myth vs proven; common mistakes; agency process

### Takeaway
Proven or strongly supported: crawl and render access, index presence in the engine's backend, off-site brand mentions (YouTube, web, earned media), focused answer-first content with data, real updates, and comprehensive current-year comparison content. Myths or unproven: llms.txt, schema as an AI-citation lever, "AI-only" chunked or rewritten pages (per Google), backlinks/DR as primary drivers, and tracking "rank #1 in ChatGPT."

### Cited Findings
- Myth, llms.txt: no effect in ~300K domains, and almost never fetched. — [SE Ranking](https://seranking.com/blog/llms-txt/); [Optimizely](https://www.optimizely.com/field-notes/articles/does-llms-txt-work/)
- Myth, schema as a citation driver: no uplift in the Ahrefs 2026 controlled comparison. — [Ahrefs](https://ahrefs.com/blog/schema-ai-citations/)
- Myth, special LLM-only pages and chunking: Search Engine Land covers LLM-only pages, and ppc.land reports that Google says chunking and AI rewriting do nothing (unverified). — [Search Engine Land](https://searchengineland.com/llm-only-pages-ai-search-467690); [ppc.land](https://ppc.land/ai-mode/)
- Myth, backlinks/DR drive AI visibility: weak correlations (Ahrefs) and no positive correlation (AirOps/Indig). — [Ahrefs](https://ahrefs.com/blog/ai-overview-brand-correlation/); [AirOps](https://www.airops.com/research/the-fan-out-effect-what-happens-between-a-query-and-a-citation)
- Myth, AI rank tracking: answers rarely repeat. — [SparkToro via Search Engine Land](https://searchengineland.com/ai-recommendation-lists-rarely-repeat-study-468076)
- Ahrefs' "AI search myths debunked" coverage. — [SEJ](https://www.searchenginejournal.com/ai-search-myths-debunked-ahrefs-spa/)
- Common mistake, blocking OAI-SearchBot or PerplexityBot (often by conflating them with training bots) removes the site from ChatGPT search answers. — [OpenAI docs](https://developers.openai.com/api/docs/bots)
- Common mistake, client-side-rendered (SPA) content is invisible to AI crawlers. — [Vercel](https://vercel.com/blog/the-rise-of-the-ai-crawler)
- Common mistake, stale or undated listicles and 5–8 item lists are losing citations. — [Seer](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom)
- Common mistake, the "ultimate guide" sprawl underperforms focused pages. — [Growth Memo](https://www.growth-memo.com/p/shorter-focused-content-wins-in-chatgpt)

### Inferences: agency process (synthesized from the evidence above; the structure is my own)
1. **Technical access audit (week 1):** robots.txt allows OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot/Claude-SearchBot, Googlebot and Bingbot, with training bots (GPTBot, Google-Extended) as a separate business decision. Check WAF and CDN bot blocking. Confirm server-rendered HTML for key content. Confirm indexing in Google Search Console, Bing Webmaster Tools (plus IndexNow) and Brave.
2. **Baseline visibility:** build 100–300 prompts across funnel stages (category "best X," "X vs Y," "alternatives to," problem-led, pricing, brand-reputation prompts). Run each multiple times per engine in a tracker (Profound, Semrush, Ahrefs Brand Radar, Peec, Scrunch, etc.). Record mention rate, share of voice versus competitors, sentiment, and *which URLs/domains are cited*.
3. **Citation-source gap analysis:** list the third-party pages (listicles, Reddit threads, YouTube videos, review sites, LinkedIn posts, Wikipedia) cited for target prompts where competitors appear and the client does not. This is the off-site target list.
4. **Fan-out keyword research:** expand each prompt into likely sub-queries (comparisons, specs, pricing, use cases) and check client rankings in Google, Bing and Brave.
5. **On-site content:** focused, answer-first pages for each sub-query. Put the direct answer in the first 30% of the page, with specific stats, original data and benchmarks, quotes and sources, plus comparison and alternative pages and pricing transparency. Maintain a refresh cadence with visible updated dates and current-year content, and keep "best X" pages to 10–20 items with pros/cons and pricing.
6. **Off-site:** outreach for inclusion in cited listicles and reviews, data-led digital PR syndicated to news outlets, YouTube (owned channel plus creator reviews), authentic Reddit and LinkedIn participation, review-platform programs, and entity-consistency cleanup.
7. **Measure monthly:** share-of-voice trend, citation share, GA4 AI Assistant plus custom channel sessions and conversions, Bing AI Performance, and branded search lift. Report directionally (frequency, not rank).

### Gaps
- No published controlled before/after case studies of a full agency AEO program with independent verification. Most case studies are vendor marketing.
- The tracker vendor landscape and pricing were not researched in this pass.
