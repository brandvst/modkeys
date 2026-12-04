# Measuring and Verifying AI Findability: Existing Tools vs. Building Our Own Tester (state as of 4 December 2026)

> **Research method note (read first):** In this session WebFetch could not resolve most vendor and documentation domains (fenn.sh, generative.qa, developers.openai.com, developers.google.com all failed DNS in the sandbox). So every finding below comes from **web search result summaries** (snippets plus the search tool's synthesis), not from full-page reads. URLs are the pages the snippets came from. Many pricing figures come from third-party comparison blogs (Oct–Nov 2026) that **disagree with each other**. Treat every price as "reported, verify on the vendor page before quoting to clients." Where sources conflict, both versions are given.

---

## Q1. Existing AI visibility / GEO tracking tools: prices, engines, location targeting, free options, API, agency features

### Takeaway
The market has split into (a) cheap self-serve trackers (Otterly from $29/mo, Rankscale from about $20/mo, SE Ranking's SE Visible from about $71–89/mo, HubSpot AEO from about $45–50/mo, Peec from about €89–$95/mo), (b) SEO-suite add-ons (Semrush AI Visibility Toolkit $99/mo per domain or user; Ahrefs Brand Radar $50–$699/mo on top of an Ahrefs plan), and (c) enterprise platforms (Profound, Scrunch, Goodie, AthenaHQ) that have moved to custom or $250–$999/mo pricing. None of the sources found confirm **Uganda** as a selectable tracking location. Tools say "50+ countries" (Otterly, Profound) without listing them. For a budget agency in Uganda, the realistic options are a low-tier tracker (Otterly, Rankscale, SE Visible Agency) or building our own, supplemented by the free first-party reports (Google Search Console and Bing Webmaster Tools).

### Cited Findings

**Otterly.AI**
- Tiers reported: Lite $29/mo (15 prompts), Standard $189/mo (100 prompts), Premium $489/mo. Unlimited team members on every plan. — [ai-search-tools.com comparison](https://ai-search-tools.com/guides/ai-visibility-platform-pricing-compared-in-2026-promptwatch-vs-peec-ai-vs-profound-vs-otterly-ai-vs-athenahq-vs-scrunch-what-you-actually-get-per-dollar); [ainora.lt](https://ainora.lt/blog/best-ai-visibility-tracking-tools-2026). Contradicted by one guide that puts Otterly's entry price at about $79/mo — [surmado.com](https://www.surmado.com/blog/best-ai-visibility-tools-2026)
- Engines: one source lists Google AI Overviews, ChatGPT, Perplexity, Microsoft Copilot on core plans. Another lists ChatGPT, AI Overviews, AI Mode, Gemini, Copilot, Claude and Perplexity. The likely explanation is "four included engines, three paid add-ons." — [conbersa.ai](https://www.conbersa.ai/learn/ai-search-monitoring-tools-comparison); [martech.zone](https://martech.zone/best-ai-visibility-tools-peec-vs-profound-vs-otterly-vs-semrush/)
- Countries: "track 50+ countries on every plan" (blog claim; list not verified). — [nathanojaokomo.com](https://nathanojaokomo.com/blog/best-ai-visibility-tools-for-agencies)
- Methodology: Otterly documents that it sends automated queries to the AI engines and processes the responses. It warns that results can differ from a user's manual search because of personalization signals such as memory and location. — [saaslinks.net](https://saaslinks.net/blog/ai-visibility-tools-how-they-work); [subscribepr.com](https://subscribepr.com/blog/ai-visibility-tracking-tools/)
- Agency: "basic, affordable monitoring"; agency-scale use requires a higher plan. — [lighthouselocal.ai](https://www.lighthouselocal.ai/blog/ai-visibility-tools-for-agencies)

**Peec AI**
- Tiers reported: Starter $95 (50 prompts), Pro $245, Advanced $495. Another source quotes "from €89/month." Unlimited seats. — [ai-search-tools.com](https://ai-search-tools.com/guides/ai-visibility-platform-pricing-compared-in-2026-promptwatch-vs-peec-ai-vs-profound-vs-otterly-ai-vs-athenahq-vs-scrunch-what-you-actually-get-per-dollar); [trackmyvisibility.com](https://trackmyvisibility.com/blogs/ai-visibility/best-ai-visibility-tools-for-agencies/)
- Engines: 3 on Starter (ChatGPT, Perplexity, Gemini), up to 6 on higher tiers. Sources disagree, and some list Gemini, Grok and AI Mode with add-ons. — [aipicksy.com](https://aipicksy.com/compare/ai-search-visibility-tools); [openaimaster.ai](https://openaimaster.ai/best-ai-visibility-tools-2026/)
- White-label is reported only on its top ("Comprehensive") tier. — [nathanojaokomo.com](https://nathanojaokomo.com/blog/best-ai-visibility-tools-for-agencies)
- Peec ran the largest API-vs-UI study found (see Q2).

**Profound**
- Pricing changed in late 2026. Earlier: Starter $99/mo, ChatGPT only, 50 prompts; Growth $399/mo was the first multi-engine tier. A source says self-serve buying ended around mid-September 2026. Now: a single custom, credit-based Enterprise plan with API access. Another source says there is a 7-day free trial (50 prompts/day on ChatGPT, Gemini, AI Overviews) followed by custom pricing. — [HubSpot blog: Profound alternatives](https://blog.hubspot.com/marketing/profound-alternatives); [neverdrafts.com](https://www.neverdrafts.com/blog/affordable-profound-alternatives-for-small-businesses-under-100); [essentras.com](https://essentras.com/alternatives/profound)
- Self-reported: "all major engines tracked daily on real front-end data across 50+ countries." Up to nine answer engines on Enterprise. Visibility = responses containing brand ÷ total responses. — [tryprofound.com](https://www.tryprofound.com/blog/best-generative-engine-optimization-tools); [surmado.com](https://www.surmado.com/blog/best-ai-visibility-tools-2026)

**Scrunch AI**
- Starter $250/mo billed annually or $300 month-to-month. Growth $500. Enterprise custom. Per-prompt cost at entry tier is about $0.86 (lowest of the group), vs Peec $1.90, Otterly $1.93, Profound $1.98. — [ai-search-tools.com](https://ai-search-tools.com/guides/ai-visibility-platform-pricing-compared-in-2026-promptwatch-vs-peec-ai-vs-profound-vs-otterly-ai-vs-athenahq-vs-scrunch-what-you-actually-get-per-dollar)
- One source claims Sitecore acquired Scrunch in June 2026. This is **unverified** (single source). — [surmado.com](https://www.surmado.com/blog/best-ai-visibility-tools-2026)

**Semrush AI Visibility Toolkit**
- $99/mo per domain (annual billing), 25 prompts, +50 prompts for $60/mo. A separate $99 license is needed per user. No free trial for the AI Toolkit. — [layer3labs.io](https://www.layer3labs.io/comparisons/semrush-ai-visibility-vs-ahrefs-brand-radar); [omidsaffari.com](https://omidsaffari.com/blog/growth-brand-radar-vs-semrush-ai-visibility-cost-math)
- Location: can be set to a country, state or city. White-label reports are on Semrush's Pro reports. — [therankmasters.com](https://www.therankmasters.com/insights/ai-visibility/best-ai-visibility-tools-white-label-dashboards)

**Ahrefs Brand Radar**
- Two products: Prompt Tracking from $50/mo and AI Visibility Index (578M prompts) from $199/mo, both on top of an Ahrefs plan from $129/mo (Lite). Conflict: ahrefs.com/brand-radar is reported to show $398/mo (select platforms) and $699/mo (all platforms). — [omidsaffari.com](https://omidsaffari.com/blog/growth-brand-radar-vs-semrush-ai-visibility-cost-math); [eseospace.com](https://eseospace.com/blog/ai-visibility-tool-pricing/)

**SE Ranking (SE Visible)**
- SE Visible Basic $89/mo (75 prompts), Core $189 (200), Agency $399 (1,000 prompts). Another source: standalone from $71/mo for 75 prompts, or an AI Search add-on to SE Ranking from $71.20/mo billed annually. — [squirrelscan.com](https://squirrelscan.com/learn/ai-visibility-trackers); [arobis.ai](https://arobis.ai/blog/17-best-ai-visibility-tools)

**HubSpot**
- AI Search Grader (also called AEO Grader): free, no account, one-time visibility score across ChatGPT, Perplexity and Gemini. Scores the brand out of 100 across five dimensions. — [aeolabs.ai HubSpot AEO review](https://www.aeolabs.ai/blog/hubspot-aeo-review); [tryhikoo.com](https://www.tryhikoo.com/en/blog/comparisons/profound-vs-hubspot-aeo-grader/)
- Paid HubSpot AEO tracking: about $45–50/mo (annual) for 25 tracked prompts, 28-day trial (one source). — [aeolabs.ai](https://www.aeolabs.ai/blog/hubspot-aeo-review)

**Goodie AI**
- Conflicting figures: Core $399/mo, Pro $999/mo, agency Growth $275/mo. Or Core $295/mo annual with 110 prompts and a 7-day trial. Or "Goodie Explorer $399." — [rework.com](https://resources.rework.com/tools/aeo-ai-visibility/best-goodie-ai-alternatives); [llmpulse.ai](https://llmpulse.ai/blog/best-ai-visibility-tools/); [jasonburns.co.uk](https://jasonburns.co.uk/blog/ai-visibility-tools-pricing-audit)

**AthenaHQ**
- Unclear: one source says free tier then $295/mo. Another cites "3,600 credits/mo." — [get-ryze.ai](https://www.get-ryze.ai/blog/ai-visibility-tools-pricing-compared-2026); [demandsage.com](https://www.demandsage.com/ai-visibility-tools/)

**Rankscale**
- Credit-based: Essentials about $20/mo ($17 yearly), Pro $99 (or €99, 1,200 credits ≈ 4,800 answers), Pro+ $229, Growth $385 (labelled "Agency's Choice," includes white-label dashboards), Enterprise $780. — [searchmaxxed.com](https://www.searchmaxxed.com/research/ai-visibility-tools); [the-ai-future.com](https://the-ai-future.com/tools/ai-visibility-tracking-tool); [nathanojaokomo.com](https://nathanojaokomo.com/blog/best-ai-visibility-tools-for-agencies)

**Writesonic (GEO)**
- Only found: $50 per extra user on Basic and Growth plans. No separate GEO plan price found. — [get-ryze.ai](https://www.get-ryze.ai/blog/ai-visibility-tools-pricing-compared-2026)

**Other agency-oriented options found**
- AEOTrack: 10 client sites with white-label reports for $249/mo (vendor page). — [aeotrack.io](https://www.aeotrack.io/for-agencies)
- AgencyAnalytics offers AI tracking as an add-on, $25 per 250 credits. AIclicks workspaces each have their own prompts, competitors and countries. — [therankmasters.com](https://www.therankmasters.com/insights/ai-visibility/best-ai-visibility-tools-white-label-dashboards); [aiclicks.io](https://aiclicks.io/solutions/agencies)

**Free first-party reports**
- **Google Search Console** "Search Generative AI performance reports," announced 3 June 2026. Two parts: Generative AI in Search (AI Overviews + AI Mode) and Generative AI in Discover. Data starts 18 May 2026, with no backfill. Launched with impressions. Later coverage says clicks and CTR are broken out, with "AI query groups" and "AI impression share" coming (rollout date unconfirmed). AI Mode follow-up questions count as new queries. AI impressions also remain blended in the main Performance report. — [Google Search Central blog](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports); [Search Engine Roundtable](https://seroundtable.com/google-search-console-generative-ai-data-42650.html); [Search Engine Journal](https://searchenginejournal.com/google-search-console-ai-overviews-ai-mode-clicks/599547/); [SEJ: Google admits reporting inadequate](https://www.searchenginejournal.com/google-admits-search-console-reporting-for-ai-search-is-inadequate/)
- Google is testing an opt-out toggle from AI features (AI Overviews, AI Mode, Discover AI). Google says it is not a ranking signal for classic organic search. — [cmswire.com](https://www.cmswire.com/digital-experience/google-adds-ai-visibility-reports-to-search-console/)
- **Bing Webmaster Tools "AI Performance"**: public preview launched 10 February 2026. Covers Microsoft Copilot, Bing AI summaries and select AI partner integrations, aggregated (you cannot isolate Copilot or identify partners). Metrics: total citations, average cited pages, cited URLs, "grounding queries" that triggered citations, and trend by day (about 3 months back during beta). **No clicks or traffic.** June 2026 update added Intents, Topics, Citation Share and Compare views. Sites can be imported from GSC, and data appears in about 24h. — [Bing blog Feb 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview?utm_source); [Bing blog June 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare); [Search Engine Land](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751); [Practical Ecommerce](https://www.practicalecommerce.com/bings-improved-ai-performance-section)

### Inferences
- For a Ugandan agency, **GSC's AI report and Bing's AI Performance report are the only free sources of first-party AI data**. Both are site-level and work for any country (GSC has country filtering in its standard Performance report; whether the AI report supports it was not confirmed). They should be the backbone of client reporting.
- Cheapest commercial ways to cover about 10 small clients: Otterly Lite ($29 × 10 = $290/mo for only 15 prompts each), SE Visible Agency ($399 for 1,000 prompts ≈ 100 prompts per client), Rankscale credits, or AEOTrack ($249 for 10 sites). All cost far more per client than our own API-based tester would (see Q5), but they include UI-scraped data that we cannot legally or cheaply replicate.
- "50+ countries" claims probably mean proxies or locales in major markets. Uganda (country code UG) probably isn't supported for front-end scraping in most tools. **Ask vendors directly before reselling.** API-based tools can pass `country: "UG"` / `city: "Kampala"` as a location hint (see Q3).
- Reselling a third-party tool's white-label output is feasible with Rankscale Growth, Peec's top tier, Semrush Pro reports or AEOTrack. Self-building gives full branding control.

### Gaps
- No source confirmed Uganda (or any East African country) as a selectable location in any tool.
- **Am I On AI**: no pricing or feature information found in any search.
- Writesonic GEO plan pricing and engines: not found.
- No independent G2 rating data retrieved. Official vendor pricing pages could not be fetched, so all prices are second-hand and **must be re-verified**.
- API access per tool: only Profound (Enterprise) was confirmed to offer an API. Others are unknown.

---

## Q2. Measurement methodology: API vs UI, personalization/location, non-determinism, runs per prompt, prompt panel, metrics

### Takeaway
API answers are **materially different** from what consumers see in the ChatGPT UI. The largest study found a 41% difference in average brand visibility, about 24% brand overlap and 4% source overlap. Answers are also highly non-deterministic: the same brand list repeats on reruns less than 1% of the time. So any tester must (1) disclose that it measures "API with web search" as a proxy, (2) run each prompt multiple times (3–10 runs), and (3) report proportions with confidence intervals aggregated across a prompt panel, not single-answer screenshots.

### Cited Findings
- **API vs UI (largest study):** a Peec-AI-attributed study ran 555 prompts 47 times on each surface (52,170 chats). Average brand visibility differed by 41% between the ChatGPT interface and the API. — [surfer.ai](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results/); [info.link](https://info.link/research/chatgpt-api-vs-ui-do-they-return-the-same-citations)
- Vendor comparisons report about 24% brand overlap and about 4% source (citation) overlap between API and interface. API answers average 406 words vs 743 in the UI. — [paprik.ai](https://paprik.ai/blog/accurate-api-based-ai-visibility-tracking-chatgpt-ui)
- A scraped-data study found the API names more brands per answer (13.8) than the UI (7.9). — [surfer.ai](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results/)
- In a 35-prompt, 10-day test, the API **without web search** surfaced 135 unique brands vs 845 in the ChatGPT UI (84% fewer). — [paprik.ai](https://paprik.ai/blog/accurate-api-based-ai-visibility-tracking-chatgpt-ui)
- **Non-determinism:** a study of 600 volunteers running 12 prompts through ChatGPT, Claude and Google AI surfaces found the same brand-recommendation prompt returned the same brands on reruns less than 1% of the time. — [thrivestack.ai](https://www.thrivestack.ai/research/ai-visibility-tracking-non-determinism)
- A three-run test found 4 of 8 brands appeared in some runs and not others. — [dev.to](https://dev.to/stackedboost/we-ran-the-same-chatgpt-prompt-three-times-in-a-row-here-is-what-changed-349k)
- **Runs per prompt guidance:** BrandGEO recommends 3–5 runs per prompt per provider per day. Another vendor cites 5–10 repeats. A third reports that per-brand detection-rate standard error falls below 0.10 at seven runs. — [brandgeo.co](https://brandgeo.co/blog/why-llm-answers-vary-extract-signal-from-noise); [brandjet.ai](https://www.brandjet.ai/blog/how-accurate-are-ai-visibility-monitoring-tools/)
- Academic: "Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines" (arXiv 2606.20065). Content not retrieved. — [arXiv](https://arxiv.org/pdf/2606.20065)
- **Personalization/location:** Otterly warns that results differ from a user's manual search because of personalization signals such as memory and location. — [saaslinks.net](https://saaslinks.net/blog/ai-visibility-tools-how-they-work)
- **Metric definition (industry norm):** Profound defines visibility as responses including the brand ÷ total responses. — [surmado.com](https://www.surmado.com/blog/best-ai-visibility-tools-2026)

### Inferences
- **Statistics (our own derivation, standard binomial maths):** a per-prompt mention rate from *n* runs has SE = √(p(1−p)/n). At p = 0.5 and n = 7, SE ≈ 0.19 (95% CI ±0.37), so per-prompt rates are very noisy. The vendor "SE < 0.10 at 7 runs" claim only holds for p near 0 or 1, or when aggregated. To get a ±10-point 95% CI on a single prompt you'd need about 96 runs. **Therefore aggregate**: 30 prompts × 5 runs = 150 observations gives SE ≈ 0.04 (±8 pts) for the overall mention rate. Use **Wilson score intervals** (better than normal approximation at small n or extreme p). Flag a month-over-month change as "real" only if the intervals don't overlap, or use a two-proportion z-test or chi-square at α = 0.05. Treat prompts as clusters (runs within a prompt are correlated). For rigour, bootstrap by resampling prompts.
- **Recommended cadence for a budget agency:** 3–5 runs per prompt per engine, run as a batch once a month, or weekly for premium clients. Use a fixed date window so results are comparable.
- **Prompt panel design (recommended, 20–50 prompts per client, tagged by intent):**
  1. **Branded** (5–10): "What is [Brand]?", "Is [Brand] in Kampala legit?", "[Brand] opening hours / prices / reviews". This tests fact accuracy and hallucination.
  2. **Category / local discovery** (10–20): "Best [service] in Kampala", "Affordable [product] supplier in Uganda", "Top [category] near Ntinda". This is the core of findability.
  3. **Comparison** (3–5): "[Brand] vs [Competitor]", "Which is better for X in Uganda: A or B?"
  4. **Problem/jobs-to-be-done** (5–10): "Where can I fix my iPhone screen quickly in Kampala?", "How do I register a company in Uganda? Who can help?"
  5. **Unbranded informational** (optional): topical-authority questions where a client's content could be cited.
  Keep wording stable across months. Version the panel (prompt_version) and never silently edit. Include local language and spelling variants (e.g., Luganda terms, "Kla").
- **Metrics per client (per engine and overall):** mention rate (share of answers naming the brand), recommendation rate (brand in a recommended list), average rank position when listed (1 = first), share of voice (brand mentions ÷ all tracked-brand mentions, including competitors), citation rate (answers citing the client's domain), citation share (client URLs ÷ all cited URLs), sentiment (−1/0/+1 via LLM-judge), accuracy (fraction of branded answers with correct NAP/hours/services, using LLM-judge against a client "fact sheet").
- API-based measurement should be labelled to clients as "**AI model test (API, location hint Uganda)**", not as "what your customers see in ChatGPT." Pair it with GSC and Bing first-party data and GA4 referral traffic as the "real-world" layer.

### Gaps
- No peer-reviewed source found on the optimal number of runs. Best evidence is vendor research.
- No study specific to African or Ugandan queries or local-business recommendations was found. There is also no evidence on how well LLMs cover Kampala SMEs (likely sparse; worth measuring as a selling point).
- The magnitude of the location-hint effect (`user_location`) on answers was not quantified by any source found.

---

## Q3. APIs to build our own tester: pricing, location parameters, ToS

### Takeaway
Per-search fees cluster around **$10–14 per 1,000 searches**: OpenAI web search $10/1k, Claude web search $10/1k, Gemini Google Search grounding $14/1k after 5,000 free/month, and Microsoft Grounding with Bing $14/1k transactions. Perplexity is cheaper at $2.50/1k for its Agent API web_search tool. Token costs come on top. OpenAI's web search supports a `user_location` hint (country/city/region/timezone), which lets us pass `UG` / `Kampala` / `Africa/Kampala`. Scraping consumer apps (ChatGPT UI) conflicts with OpenAI's terms against programmatically extracting Output, so an agency should stay on official APIs.

### Cited Findings
- **OpenAI:** web search tool $10.00 / 1k calls + search content tokens billed at model rates. The legacy web search *preview* tool is $25.00 / 1k calls for non-reasoning models (search content tokens free) and $10 / 1k for reasoning models. — [OpenAI API pricing](https://developers.openai.com/api/docs/pricing); [OpenAI community: web search pricing for reasoning models](https://community.openai.com/t/web-search-pricing-for-reasoning-models/1377274)
- Billing warning: a user reported $40.43 for 462 web-search requests ($0.0875/request, about 3× the list price), because one response can trigger multiple search calls plus search-content tokens. — [OpenAI community: billing higher than expected](https://community.openai.com/t/heads-up-web-search-tool-billing-can-be-higher-than-you-expect-here-s-why/1236954)
- **OpenAI `user_location`:** approximate location fields country (2-letter code), city, region, timezone (IANA, e.g., "Africa/Kampala"). In the Responses API it is a flat object with `type: "approximate"`. In Chat Completions it is nested under `approximate`. Location is a hint for local relevance, not a precise position. — [docs.avalai.ir (OpenAI-compatible doc mirror)](https://docs.avalai.ir/en/guides/tools-web-search); [Upsonic docs](https://docs.upsonic.ai/concepts/tools/model-provider-tools/web-search-user-location)
- **Anthropic Claude:** web search $10 per 1,000 searches plus token costs. Search results count as input tokens in the searching turn and later turns. — [neuraltrust.ai](https://neuraltrust.ai/blog/perplexity-vs-claude-benchmark); [cloro.dev](https://cloro.dev/blog/best-search-api/)
- **Google Gemini:** Grounding with Google Search: 5,000 free search requests/month (shared across Gemini 3.x models), then $14 per 1,000. Not available on the free tier. One prompt may trigger several searches, each billed. An older snapshot showed "1,500 RPD free." Vertex AI pricing is the same ($14/1k after 5,000 free). Grounding with Google Maps is listed with similar structure (unconfirmed). — [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing?hl=fi); [Vertex AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing?hl=sr)
- **Perplexity:** older Sonar pricing was $1/M tokens + $5/$8/$12 per 1k requests by search-context size. Newer sources say Sonar Chat Completions has been replaced by the Agent API: model tokens + `web_search` $0.0025/invocation ($2.50/1k) or Fast Search $0.001 ($1/1k). The standalone Search API costs $5/1k ($1 fast). Perplexity also supports a `user_location` parameter. Sources conflict, so verify. — [Perplexity pricing docs](https://docs.perplexity.ai/docs/getting-started/pricing); [Perplexity web search tool docs](https://docs.perplexity.ai/docs/grounded-llm/responses/tools/web-search); [justinmckelvey.com](https://justinmckelvey.com/blog/perplexity-api-pricing); [websearchapi.space](https://websearchapi.space/blog/perplexity-sonar-api-pricing)
- **Microsoft/Bing:** Bing Search APIs were retired 11 August 2025 and existing instances were decommissioned. The replacement, "Grounding with Bing Search," costs $14 per 1,000 transactions, works only as a tool inside Azure AI agents, and returns a model-written answer rather than raw results. One user question can consume multiple transactions. Reportedly it is being "upgraded to Web IQ" (unverified). — [websearchapi.space](https://websearchapi.space/blog/bing-search-api-pricing); [parallel.ai](https://parallel.ai/articles/bing-api-comparison); [itechguides.com](https://www.itechguides.com/microsoft-killing-bing-search-api-later-this-year-in-ai-shift/)
- **ToS:** OpenAI's consumer Terms of Use include a prohibition on automatically or programmatically extracting data or Output, alongside bans on circumventing rate limits or protective measures. — [OpenAI Terms of Use](https://openai.com/policies/row-terms-of-use/); [openai.com/terms](https://www.openai.com/terms)

### Inferences
- **Engine mapping for our tester:**
  - ChatGPT proxy = OpenAI Responses API + `web_search` tool + `user_location {country:"UG", city:"Kampala", timezone:"Africa/Kampala"}`.
  - Gemini / AI Overviews proxy = Gemini API with `google_search` grounding (returns `groundingMetadata` with source URIs). The free 5,000 requests/month could cover a small agency's entire Gemini volume.
  - Perplexity = Agent API or Sonar with `user_location`.
  - Claude = Messages API + web search tool.
  - Copilot = no cheap direct option (Grounding with Bing requires Azure AI Agents, $14/1k). Use Bing Webmaster AI Performance instead.
- Because of the documented 41% API–UI gap, an optional "manual spot-check" protocol is worth adding: a staff member runs 5 key prompts monthly in logged-out ChatGPT, Gemini and Perplexity from a Kampala connection and screenshots them. That is manual human use, not automated scraping.
- Budget rule of thumb: **≈ $0.01–0.03 per engine-answer** all-in (search fee $0.0025–0.014 + tokens with a small model). Some calls trigger 2–3 searches, so cap `max_uses` / tool calls where the API allows it and log actual usage from the response.

### Gaps
- **Anthropic `user_location` support**: not confirmed by any source in this session. From prior knowledge, Claude's web search tool accepts `user_location` (approximate city/region/country/timezone) and `max_uses`, but verify against Anthropic docs.
- Exact current token prices for OpenAI (GPT-5.x mini/nano), Claude Haiku/Sonnet, Gemini Flash were not retrieved (pricing pages blocked). Cost estimates below therefore use a token-cost assumption range.
- **xAI (Grok) live search pricing, Meta AI API, OpenRouter web-search plugin pricing**: no results returned. These remain unverified.
- Google's and Anthropic's ToS on automated querying of consumer apps were not retrieved. Only OpenAI's clause was confirmed.
- Whether Gemini grounding honours a location hint for Uganda was not confirmed.

---

## Q4. Non-AI technical checks to include

### Takeaway
A credible "findability audit" should test whether AI crawlers can actually fetch the site: robots.txt rules for GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot, Claude-SearchBot, Google-Extended and Bingbot, plus Cloudflare's default AI blocking (on since July 2025). It should also check content without JavaScript, schema, sitemap, GBP and NAP, and speed. Measure real outcomes through server logs and GA4's new "AI Assistant" channel, plus a custom regex group for missed sources like Perplexity. llms.txt is cheap to add but evidence says crawlers almost never read it, so it should be weighted near zero in the score.

### Cited Findings
- **Cloudflare:** on 1 July 2025 Cloudflare began blocking AI crawlers by default for new customers. Existing customers can block with one click. It also launched "Pay Per Crawl" (private beta). Over one million customers had already opted into earlier blocking. — [Cloudflare press release](https://www.cloudflare.com/en-ca/press/press-releases/2025/cloudflare-just-changed-how-ai-crawlers-scrape-the-internet-at-large/); [MIT Technology Review](https://www.technologyreview.com/2025/07/01/1119498/cloudflare-will-now-by-default-block-ai-bots-from-crawling-its-clients-websites/); [Computerworld](https://www.computerworld.com/article/4015341/cloudflare-offers-to-make-ai-pay-to-crawl-websites.html)
- One report says the defaults block training and agent bots while allowing search-indexing crawlers (single secondary source, unverified). — [searchengineland.com](https://searchengineland.com/cloudflare-to-block-ai-crawlers-by-default-with-new-pay-per-crawl-initiative-457708)
- **llms.txt:** of about 38,000 domains with a valid llms.txt, 97% received zero requests for it in May 2026 (Ahrefs). Otterly logged 84 llms.txt requests out of more than 62,100 AI-bot visits. Adoption estimates range from 5.86% (top 10k domains) to 10.13% (300k domains, SE Ranking) to 28% (Ahrefs, upper bound). No major LLM provider officially supports it. Google's May 2026 guide reportedly lists it among tactics not needed for AI Overviews or AI Mode. — [Ahrefs llms.txt study](https://ahrefs.com/blog/llmstxt-study/); [Optimizely](https://www.optimizely.com/field-notes/articles/does-llms-txt-work/); [dev.to adoption data](https://dev.to/searchless_ai/llmstxt-adoption-in-2026-only-586-of-top-sites-use-it-but-early-data-reveals-a-clear-signal-39na)
- **GA4:** Google added an "AI Assistant" default channel group. Sources differ on coverage: one says Google names ChatGPT, Gemini, Claude; another says ChatGPT, Gemini, DeepSeek, Copilot, Grok. Perplexity reportedly still lands in Referral. The channel requires medium `ai-assistant`, so sessions with only a source tag may fall outside it. — [Search Engine Journal: GA4 adds AI Assistant channel](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/); [SEJ: AI Assistant channel undercounts](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133); [Practical Ecommerce](https://www.practicalecommerce.com/new-ga4-channel-tracks-ai-traffic)
- Custom channel group recipe: match on **source only (ignore medium)**, place the rule **above Referral**. GA4 allows max 2 custom channel groups per property. Copilot traffic often arrives via bing.com and looks like search. Example regex: `^(claude\.ai|perplexity\.ai|www\.perplexity\.ai|meta\.ai|you\.com|poe\.com|chatgpt\.com|chat\.openai\.com|gemini\.google\.com|bard\.google\.com|copilot\.microsoft\.com|chat\.deepseek\.com|grok\.com)$` — [SEJ](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133); [orbitmedia.com](https://www.orbitmedia.com/blog/track-ai-traffic-ga4/); [lovesdata.com](https://www.lovesdata.com/blog/how-to-track-ai-traffic-ga4/); [seybold.de](https://seybold.de/en/guide/ai-traffic-google-analytics-4/)

### Inferences
- **Audit checklist and how to test each item:**
  1. **robots.txt AI access:** fetch `/robots.txt` and parse per user-agent (GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, Perplexity-User, ClaudeBot, Claude-SearchBot, Claude-User, Google-Extended, Bingbot, Applebot-Extended, CCBot) with a robots parser. Report allowed or disallowed for each. Search and retrieval bots (OAI-SearchBot, PerplexityBot, Claude-SearchBot, Bingbot) matter most for findability. (The bot list comes from general knowledge, not a source retrieved here; verify UA names against each vendor's crawler docs.)
  2. **Cloudflare/WAF blocking test:** request the homepage with each AI user-agent string and compare status code and body to a normal browser UA. 403, a challenge page or a body-size collapse means blocked. Note that real bots also use published IP ranges, so a UA test is indicative only. Detect Cloudflare from the `server: cloudflare` / `cf-ray` headers and advise checking the "AI Crawl Control" settings.
  3. **Render without JS:** fetch raw HTML (no JS) and check that the business name, services, address, phone and key copy are present in the HTML text. Many AI fetchers don't execute JS.
  4. **Structured data:** extract JSON-LD and validate `LocalBusiness`/`Organization` with name, address, telephone, geo, openingHours, sameAs, plus `FAQPage`/`Product` where relevant.
  5. **sitemap.xml** present, referenced in robots.txt, returns 200.
  6. **llms.txt** presence: report it, but give it near-zero score weight (evidence above).
  7. **Google Business Profile** presence and completeness, and **NAP consistency** across site, GBP, Facebook and directories. Can use the Google Places API (pricing not retrieved; gap) or a manual checklist.
  8. **Page speed:** PageSpeed Insights API (Lighthouse performance score, Core Web Vitals field data where available). PSI field data for small Ugandan sites will often be missing (CrUX threshold).
  9. **Server-log AI crawler detection:** grep access logs for AI UAs and count hits per bot per month. Ideally verify by reverse-DNS or the published IP ranges.
  10. **GA4 AI referrals:** custom channel group "AI Assistants (custom)" using the regex above (source-only match, placed above Referral). Report sessions, engaged sessions and conversions monthly.
  11. **GSC AI report and Bing AI Performance:** pull monthly AI impressions/clicks and Bing citations as first-party proof.

### Gaps
- PageSpeed Insights API quota and cost were not verified in this session. Prior knowledge says it is free with an API key and a generous daily quota; verify.
- The official AI crawler user-agent list per vendor was not retrieved (vendor docs blocked).
- Google Places API pricing for automating GBP checks was not retrieved.
- The exact Cloudflare default per bot category (search vs training) was not verified from Cloudflare docs.

---

## Q5. Suggested architecture, database schema, scoring formula, dashboard/report, monthly cost per client

### Takeaway
A small agency can run its own tester for about **$3–10 per client per month** at a basic tier (about 20 prompts × 3 engines × 3 runs, monthly) and about **$25–60** at a "pro" tier (50 prompts × 4 engines × 5 runs, monthly). This compares with $29–$399+/mo for commercial tools. These are derived estimates from per-search fees of $2.50–$14 per 1,000 plus an assumed token cost. The design is a scheduled batch runner, an LLM-based extractor for mentions, ranks and citations, a technical-audit crawler, and a dashboard and monthly PDF that combine API test results with GSC, Bing and GA4 first-party data.

### Cited Findings (unit costs the estimates are built on)
- OpenAI web search $10/1k calls plus tokens. Actual billing can be about 3× due to multiple searches per response. — [OpenAI pricing](https://developers.openai.com/api/docs/pricing); [OpenAI community](https://community.openai.com/t/heads-up-web-search-tool-billing-can-be-higher-than-you-expect-here-s-why/1236954)
- Claude web search $10/1k plus tokens. — [cloro.dev](https://cloro.dev/blog/best-search-api/)
- Gemini grounding 5,000 free/month, then $14/1k (each search query billed). — [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing?hl=fi)
- Perplexity Agent API web_search $2.50/1k (Fast $1/1k). — [justinmckelvey.com](https://justinmckelvey.com/blog/perplexity-api-pricing)
- Commercial comparison: per-prompt cost at entry tiers about $0.86–$1.98 per tracked prompt per month. — [ai-search-tools.com](https://ai-search-tools.com/guides/ai-visibility-platform-pricing-compared-in-2026-promptwatch-vs-peec-ai-vs-profound-vs-otterly-ai-vs-athenahq-vs-scrunch-what-you-actually-get-per-dollar)
- Runs-per-prompt recommendation 3–5 (to 10). — [brandgeo.co](https://brandgeo.co/blog/why-llm-answers-vary-extract-signal-from-noise)

### Inferences (design proposals; costs are our own calculations)

**Architecture**
- **Stack (budget):** Postgres (Supabase or a $5–10 VPS), a Python or Node worker, a cron or queue scheduler (e.g., GitHub Actions cron, or a VPS cron with a Redis/RQ or BullMQ queue), and a Next.js or simple Laravel dashboard. Monthly PDF via headless Chrome.
- **Jobs:**
  1. `run_panel(client, engine)` runs monthly or weekly. For each prompt × engine × N runs, it calls the API with `user_location` UG/Kampala, a fresh session (no memory), and temperature left at default (to mirror real behaviour). It stores the raw answer text, the citations list, actual search-call count, tokens, cost and model version.
  2. `extract(answer)` uses a cheap LLM with a JSON schema to return the brands mentioned (normalised against client and competitor alias lists), order or rank, whether each is recommended, sentiment, cited URLs and domains, and factual claims about the client. Fuzzy and alias matching runs first, with the LLM as a fallback.
  3. `fact_check(answer, client_fact_sheet)` uses an LLM-judge to compare claims about address, phone, hours, prices and services, and flags hallucinations.
  4. `audit(site)` runs the Q4 checks weekly.
  5. `ingest_first_party` pulls monthly data from GSC (API), Bing Webmaster (API or export) and GA4 (Data API).
  6. `score(client, period)` computes the scores.
  7. `report(client, period)` builds the dashboard snapshot and PDF.

**Database tables (core columns)**
- `clients(id, name, plan, country, city, created_at)`
- `brands(id, client_id, name, aliases[], is_client bool, domain)`: the client brand plus 3–5 competitors.
- `sites(id, client_id, domain, gsc_property, bing_site, ga4_property_id)`
- `fact_sheets(id, client_id, field, value, verified_at)`: name, NAP, hours, services, prices, founding year.
- `prompts(id, client_id, text, intent ENUM[branded,category_local,comparison,problem,informational], language, panel_version, active)`
- `engines(id, provider, model, tool_config jsonb, location jsonb)`
- `runs(id, client_id, period, engine_id, started_at, status, total_cost_usd)`
- `answers(id, run_id, prompt_id, engine_id, replicate_no, model_version, raw_text, search_calls, input_tokens, output_tokens, cost_usd, latency_ms, created_at)`
- `mentions(id, answer_id, brand_id, position_rank, is_recommended, sentiment SMALLINT, snippet)`
- `citations(id, answer_id, url, domain, is_client_domain bool, position)`
- `fact_checks(id, answer_id, field, claimed_value, expected_value, verdict ENUM[correct,incorrect,missing])`
- `audits(id, site_id, run_at, check_name, status ENUM[pass,warn,fail], details jsonb)`
- `first_party_metrics(id, site_id, period, source ENUM[gsc_ai,bing_ai,ga4_ai], metric, value)`
- `scores(id, client_id, period, component, value, ci_low, ci_high)` plus `scores_total`.

**AI Findability Score (0–100) — proposed formula**
- **Visibility (40 pts):** mention rate across non-branded prompts (category, local, problem, comparison), averaged across engines with equal weights. 40 × rate.
- **Prominence (15 pts):** among answers that mention the client, the mean of 1/rank (rank 1 = 1.0, rank 2 = 0.5, …), × 15. Alternatively, share of voice vs tracked competitors × 15.
- **Citation (15 pts):** share of answers citing the client's domain, × 15.
- **Accuracy and sentiment (10 pts):** branded-prompt fact accuracy (correct ÷ checked) × 7, plus share of positive or neutral sentiment × 3.
- **Technical readiness (20 pts):** weighted audit checklist. AI bots allowed and not WAF-blocked: 6. Content in raw HTML: 4. LocalBusiness schema valid: 3. GBP and NAP consistent: 3. Sitemap: 1. Speed: 2. llms.txt: 0–1.
- Report each component with a 95% Wilson CI. Show "Δ vs last month" only when significant; otherwise say "no significant change."
- Show first-party data (GSC AI impressions and clicks, Bing AI citations, GA4 AI sessions) **alongside but outside** the score. These are outcome metrics, while the score is a leading indicator.

**Monthly API cost per client (derived; assumptions shown)**
- Assumption: all-in cost per engine-answer ≈ $0.015–0.04. That is the search fee ($0.0025–0.014, sometimes 2–3 searches) plus tokens (a small/mini model with about 3–8k search-content input tokens; assumed $0.002–0.015) plus extraction and judge calls (about $0.001–0.003). Gemini volume may be free under the 5,000/month allowance.
  - **Lite:** 20 prompts × 3 engines (OpenAI, Gemini, Perplexity) × 3 runs × 1/month = 180 answers → **≈ $3–7/month**.
  - **Standard:** 40 prompts × 4 engines (+ Claude) × 5 runs × 1/month = 800 answers → **≈ $12–32/month**.
  - **Pro (weekly):** 50 prompts × 4 engines × 5 runs × 4.3/month ≈ 4,300 answers → **≈ $65–170/month**. A cheaper alternative is fortnightly runs or weekly runs on only the 15 core prompts.
  - Agency of 20 Lite clients: ≈ 3,600 answers/month ≈ $60–140 in API fees plus about $10–25 hosting.
- **Resale pricing idea** (not sourced; business inference): Ugandan SMEs could pay a monthly "AI Findability Report" fee well above API cost. The free GSC and Bing data plus a one-time technical audit are the low-cost entry product.

**Client dashboard and monthly report contents**
- Headline score with trend and CI. Per-engine mention rate. Share of voice vs named competitors (bar). Top prompts won and lost.
- Example answer excerpts with citations (evidence). Hallucination list with fixes. Technical audit traffic lights.
- GSC AI impressions and clicks, Bing AI citations, GA4 AI-referral sessions and conversions.
- A three-item "next actions" list and a methodology footnote: "API-based tests with Uganda location hint; results differ from personal ChatGPT use; N runs per prompt; 95% CI."

**Limitations to disclose**
- The API ≠ consumer UI (41% visibility difference; about 4% source overlap in the cited study).
- No memory or personalization. Location is a hint only. Model versions change silently (log the model version).
- Non-determinism means small clients will see noisy month-to-month swings.
- Copilot and Meta AI are not directly testable cheaply.
- GSC AI data starts 18 May 2026 and mixes AI Mode into web search. Bing's AI report has no clicks.
- GA4 undercounts AI referrals (stripped referrers, Copilot via bing.com).
- Costs per call can exceed list prices because of multiple searches per response.

### Gaps
- Current per-token prices for cheap models (OpenAI mini/nano, Claude Haiku, Gemini Flash, Perplexity Sonar) were not retrieved, so the token-cost part of the estimate is an assumption range. Recompute with live pricing pages.
- No published benchmark exists for the "AI Findability Score" weights. The weights above are a proposed design, not validated.
- Bing Webmaster Tools API support for the AI Performance data was not confirmed, and it may be UI or export only.
- Whether the GSC Search Analytics API exposes the new generative-AI report dimensions was not confirmed.
