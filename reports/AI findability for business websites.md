# Make AI Assistants Recommend Your Clients' Businesses

As of December 2026, moving a Ugandan business from "AI doesn't know us" to "AI recommends us" does not depend on secret files or special AI pages. It comes down to four ordinary jobs, done thoroughly and kept consistent. **First, open the doors:** let the AI search crawlers and agents in, and serve server-rendered HTML with every important fact in plain text. **Second, state one identity everywhere:** the same name, address, phone, prices and licence numbers on the website, in its JSON-LD, on Google Business Profile, on Bing Places and in directories. **Third, answer buyers' real questions on the site,** answer first, with prices in tables, and keep those pages updated. **Fourth, earn corroboration elsewhere:** reviews, local press, sector listings and third-party "best of" articles. Most assistants answer local and commercial questions by **searching live**: Gemini, AI Overviews and AI Mode use Google's index and Maps, Copilot uses Bing, and ChatGPT uses its own mixed index. Live retrieval is therefore the lever a small business controls. Getting into a model's built-in memory takes many months of wide coverage and should never be promised. The agency's interactive web systems are a real advantage when the formulas, rate tables and worked examples behind each tool sit in the HTML. That turns them into the specific, numeric facts AI answers quote, and the same tools convert the shrinking number of visitors who still click through. Honest timelines are: technical fixes in week one, correct answers about the brand in 2–8 weeks, first category mentions in 2–4 months, and regular recommendations in 4–12 months, with no guarantees. Measure with the free first-party reports (Search Console's AI report, Bing's AI Performance report, GA4's AI channel) plus your own API-based prompt tester, which costs roughly **$3–30 per client per month** in API fees. Commercial trackers cost $29–$400+ per month, and none of them confirm Uganda as a tracking location.

> **How to read the evidence.** Most numbers below come from search-result summaries of vendor studies (Ahrefs, Semrush, Seer, BrightLocal, Peec and others). These vendors sell AI-visibility tools, and their studies are correlational. Primary vendor documentation could often not be fetched directly during research. Figures marked "reported" or "vendor" are directional. Re-check prices and product dates on the vendor's own page before quoting them to a client. No study found covered African or Ugandan businesses specifically.

## AI recommends what it can retrieve and corroborate, not what it remembers

An assistant can know about a business in two ways. **Parametric memory** is what the model absorbed in training, and it only changes when the model is retrained. **Retrieval** is what the assistant finds by searching at the moment it answers. Brand *mentions* in answers tend to come from training data, while *citations* (linked sources) come from live retrieval ([Search Engine Land](https://searchengineland.com/blocking-ai-training-bots-impact-503441)). Retrieval matters most for a small business. A scoping review of brand-visibility audits found that brand mentions in retrieval-augmented systems fell to about **3% when the brand's own domain wasn't retrieved, against 91–100% when it was** ([Research Square](https://www.researchsquare.com/article/rs-11390685/v1)). ChatGPT does not search on every question. Ahrefs found only about **14.4% of logged-out ChatGPT responses triggered a web search**, with about 1.6 sub-queries each ([Ahrefs](https://ahrefs.com/blog/query-fan-out-chatgpt/)). An unknown Kampala business therefore appears only when the assistant searches, or when the person uses a search-first product such as AI Overviews, AI Mode, Perplexity or Copilot. Built-in memory lags reality by roughly 6–18 months. Research shows a model's effective knowledge often trails its stated cutoff ([arXiv "Dated Data"](https://arxiv.org/abs/2403.12958v2)). For a resort or lender, memory is a long-term side effect of being mentioned widely, not a deliverable.

Each assistant draws on a different source, which is why one checklist has to cover several platforms:

| Assistant | Where it gets business information (Dec 2026) | What the business must do |
|---|---|---|
| Google AI Overviews and AI Mode | Ordinary Googlebot index. Google says no special files or markup are needed; the page just has to be indexed and eligible for a snippet ([Google](https://developers.google.com/search/docs/appearance/ai-features)). Structured data is "cleaned, filtered, and turned into indexed entities" that ground AI Mode, per Google conference slides ([SEJ](https://www.searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308/)) | Be indexed, rank, keep schema and Business Profile accurate |
| Gemini | Grounding with Google Search and Google Maps (places, reviews, photos, addresses, hours) ([Leads Now AI quoting Google](https://leadsnow.ai/google-business-profile-ai-citations-gemini/)) | Complete, verified Google Business Profile with reviews |
| ChatGPT | OAI-SearchBot index plus a mix of sources. How much it relies on Bing is contested: Ahrefs suggests a hybrid, and others find little overlap with Bing ([Ahrefs](https://ahrefs.com/blog/is-chatgpt-really-powered-by-google/); [SEL](https://searchengineland.com/chatgpt-retrieval-stack-index-cache-pages-485036)). Local business cards now come mostly from Yelp, under a July 2026 licensing deal ([Axios](https://axios.com/2026/07/23/yelp-reviews-chatgpt-geo-partnership)) | Allow OAI-SearchBot and ChatGPT-User; rely on website, directories and press, since Yelp barely covers Uganda |
| Microsoft Copilot | Bing index. Microsoft says Bing and Copilot share a crawling and ranking foundation ([eSEOspace](https://eseospace.com/blog/bing-webmaster-tools-indexnow-ai-search/)) | Bing Webmaster Tools, IndexNow, Bing Places |
| Perplexity | PerplexityBot index plus Perplexity-User live fetches | Allow both; check Cloudflare doesn't challenge them |
| Claude | Claude-SearchBot index plus Claude-User live fetches ([Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)). Its web search provider is not confirmed | Allow both |
| Meta AI (WhatsApp, Facebook, Instagram) | Google and Bing search integration ([Techpoint Africa](https://techpoint.africa/news/meta-ai-enables-google-bing-searches/)). Available in Uganda since April 2024 ([TechCrunch](https://techcrunch.com/2024/04/11/whatsapp-trials-meta-ai-chatbot-in-india-more-markets)) | Same web and listing signals as Google and Bing |
| Siri / Apple | Applebot crawler; Apple Business listings | Low priority except for tourism |

Client size changes the job. For a telecom like MTN, the models already know the brand. The work is **accuracy at product level**: current bundle prices, USSD codes, branch hours, and each product page being the source the assistant quotes. For Farm Resort Kachiri, Bosika Resort or a new lender, the work is **existence and corroboration**: being indexed, being on the map, and being named by other sites.

## Open the doors: access, rendering and agent-readiness

### Ten user agents must get a 200 response, not a 403

Every major vendor now splits its bots into three roles: a training crawler, a search crawler, and a fetcher that acts when a user asks. Blocking training crawlers costs almost nothing in AI search. Blocking search crawlers or user fetchers removes the business from those assistants. OpenAI states that OAI-SearchBot controls ChatGPT search inclusion, GPTBot is training-only, and ChatGPT-User "may not" follow robots.txt because a person started the request. Robots.txt changes take about **24 hours** to reach ChatGPT search ([OpenAI](https://developers.openai.com/api/docs/bots)). Anthropic warns that blocking Claude-User or Claude-SearchBot "may reduce visibility" in Claude's answers ([Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)). Google-Extended is the one training token to treat with care: secondary sources report that it also controls grounding in Gemini apps ([nohacks.co](https://nohacks.co/blog/ai-user-agents)).

| User agent | Owner | Role | Default for a business that wants leads |
|---|---|---|---|
| Googlebot | Google | Search, AI Overviews, AI Mode | Allow (essential) |
| Bingbot | Microsoft | Bing, Copilot | Allow (essential) |
| OAI-SearchBot | OpenAI | ChatGPT search index | Allow (essential) |
| ChatGPT-User | OpenAI | Fetches pages when a user asks | Allow |
| Claude-SearchBot / Claude-User | Anthropic | Search index / user fetch | Allow |
| PerplexityBot / Perplexity-User | Perplexity | Index / user fetch | Allow |
| Applebot | Apple | Siri, Spotlight | Allow |
| Meta-ExternalFetcher | Meta | User-requested fetch | Allow |
| GPTBot, ClaudeBot, CCBot, Meta-ExternalAgent, Applebot-Extended | Various | Training | Allow by default; opting out is a business choice |
| Google-Extended | Google | Training token, reportedly also Gemini grounding | Allow unless there is a strong reason not to |

A visibility-first robots.txt looks like this. Several `User-agent` lines may share one rule group. A bot named in its own group ignores the `*` group, so repeat any Disallow lines there if needed.

```txt
User-agent: Googlebot
User-agent: Bingbot
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
User-agent: Applebot
User-agent: Meta-ExternalFetcher
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
Allow: /

User-agent: *
Disallow: /checkout
Disallow: /account
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://www.example.ug/sitemap.xml
```

**Robots.txt is rarely the real blocker; the CDN is.** Cloudflare changed its defaults on **15 September 2026**. On new zones and all free-plan zones, the Training and Agent crawler categories are blocked by default on pages that carry ads, while Search crawlers stay allowed ([shattered.io](https://shattered.io/cloudflare-ai-crawler-default-20-bots-2026/); [TechCrunch](https://techcrunch.com/2026/07/01/cloudflares-new-policy-pushes-ai-companies-to-pay-for-publishers-content/)). Cloudflare also replaced its "Block AI Bots" control with **"Disallow AI Training"**, which refuses training without blocking search. Choosing plain **"Block"** still stops Googlebot, Bingbot and Applebot outright ([SEJ](https://www.searchenginejournal.com/cloudflare-lets-sites-disallow-ai-training-without-blocking-googlebot/589559/); [PPC Land](https://ppc.land/cloudflare-drops-planned-googlebot-block-for-sites-refusing-ai-training/)). Perplexity has not been a Cloudflare Verified Bot since August 2025, so Bot Fight Mode can challenge it ([SEJ](https://www.searchenginejournal.com/cloudflare-delists-and-blocks-perplexity-from-crawling-websites/552899/)). Some managed WordPress hosts also block AI bots by default ([Search Engine Land](https://searchengineland.com/managed-wordpress-blocking-ai-bots-476510)), as do security plugins like Wordfence and Sucuri, Vercel and Netlify firewalls, and AWS WAF. The fix on Cloudflare: set Search = Allow and Agent = Allow, and set Training to Allow or "Disallow AI Training", never "Block". Turn off Bot Fight Mode challenges for verified bots, and test from outside with each user-agent string, expecting HTTP 200. User-agent strings can be spoofed, so true verification means matching log IPs against the vendors' published lists (openai.com/searchbot.json, claude.com/crawling/bots.json and similar). The open-source `ai-bot-access` tool automates both checks ([GitHub](https://github.com/codevibe-technology/ai-bot-access)).

### AI crawlers read the first HTML response, not what JavaScript builds later

The largest study of crawler behaviour (Vercel and MERJ, December 2024) found that **none of the major AI crawlers execute JavaScript**. That covers GPTBot, ClaudeBot, PerplexityBot and Meta's bots. GPTBot downloaded JS files in 11.5% of requests and ClaudeBot in 23.8%, but neither ran them. Only Googlebot (and therefore Gemini) and Applebot render pages ([searchviu](https://www.searchviu.com/en/guides/ai-crawlers-javascript-rendering/)). The study is two years old, but no vendor has announced a change since. A React or Vite single-page app that ships an empty `<div id="root">` is therefore invisible to ChatGPT, Claude and Perplexity crawlers.

| Stack | What to do |
|---|---|
| Vite / React SPA | Move to server-side rendering or static generation (Astro, Vike, vite-ssg) or prerender every route at build time |
| Next.js | App Router with Server Components, SSG/ISR; no content fetched in client `useEffect` |
| WordPress, Webflow, Wix | Server-rendered by default. Check that tabs, accordions, sliders and "load more" widgets put text in the initial HTML |
| Any | JSON-LD, title, meta and canonical emitted server-side, not injected by Google Tag Manager |

The test takes one minute: `curl -A "GPTBot" https://site/page | grep "price"`, or view source (not DevTools). If prices, services, hours or FAQs aren't in the raw HTML, AI crawlers don't see them.

### Sitemaps, Search Console, Bing Webmaster Tools and IndexNow are the plumbing

Every site needs an XML sitemap listed in robots.txt and submitted to both Google Search Console and Bing Webmaster Tools. `lastmod` should change only when content really changes. **IndexNow** instantly notifies Bing, Yandex, Seznam, Naver, Yep and others about changed URLs; Google does not support it ([Wikipedia](https://en.wikipedia.org/wiki/IndexNow)). WordPress gets it through the IndexNow plugin, Yoast or Rank Math, and Cloudflare offers it through Crawler Hints. A Next.js deploy can POST changed URLs to `api.indexnow.org`. Bing Webmaster Tools matters more than Bing's search share suggests. Since February 2026 it is the only free report showing which of your pages AI cites (Copilot and partners), covered in the measurement section.

### Build pages that machines can parse and quote

No AI vendor publishes a separate page-quality spec. Microsoft's guidance is blunt: "present critical details in HTML", and "there's no secret sauce that guarantees selection in AI answers" ([Microsoft Advertising](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers)). The build rules below are consensus practice rather than vendor requirements:

| Area | Rule |
|---|---|
| Structure | One `<h1>`, logical h2/h3 headings, `<main>`, `<nav>`, `<article>`, `<footer>` landmarks |
| Facts | Prices, hours, service areas, fees and FAQs in text or real `<table>` elements, never only in images or PDFs |
| PDFs | Every menu, rate card or brochure PDF gets an HTML twin page |
| URLs | One stable, crawlable URL per service, product, room type or loan product. No `#/` hash routing |
| Canonicals | Self-referencing canonical, hreflang where multilingual, no leaked `noindex` from staging |
| Access | No logins, cookie walls or full-screen popups over key facts. No third-party iframe booking widget without fallback text |
| Speed | Fast server response (under ~600 ms), small pages, no redirect chains, correct 404/410 codes |
| Contacts | Phone, email, WhatsApp and address as text with `tel:`, `mailto:` and `wa.me` links |

### Agent-readiness: make forms usable, and run most protocols as experiments

AI agents now act on websites, but the landscape is changing fast. OpenAI discontinued the ChatGPT Atlas browser on **9 August 2026** ([Notebookcheck](https://www.notebookcheck.net/ChatGPT-Atlas-ends-on-August-9-Here-s-how-to-save-your-data.1358764.0.html)). It also removed ChatGPT agent mode and replaced it with **ChatGPT Work**, which can use a cloud browser "to complete steps on supported websites" ([OpenAI Help](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)). Browser agents read the **accessibility tree**: native buttons, links, labels and form fields. A `div` with a click handler gives them nothing to work with ([NoHacks](https://nohacks.co/blog/how-ai-agents-see-your-website)). Accessibility experts recommend native semantic HTML over piling on ARIA attributes ([Adrian Roselli](https://adrianroselli.com/2025/10/openai-aria-and-seo-making-the-web-worse.html)).

| Agent layer | Status, Dec 2026 | Action for a Ugandan SME |
|---|---|---|
| Schema.org JSON-LD | Real, widely used | Do it (next section) |
| Agent-operable forms (`<form>`, `<label for>`, `name`, `autocomplete`, native input types, text confirmations, stable thank-you URL) | Real; this is how cloud browsers act | Do it on every enquiry, quote and booking form |
| Invisible bot protection instead of image CAPTCHAs | Real. Web Bot Auth lets agents sign requests ([coronium.io](https://www.coronium.io/blog/web-bot-auth-verifiable-ai-agents-2026)) | Use Turnstile or reCAPTCHA v3, honeypots and rate limits |
| WebMCP (`navigator.modelContext`) | Chrome origin trial from Chrome 149, extended to 162. On by default in no browser. "Almost nobody calls the tools" ([richdevtools](https://richdevtools.com/articles/web/webmcp-origin-trial); [tobira.ai](https://blog.tobira.ai/webmcp-adoption-2026/)) | Experiment only on quote and booking engines |
| MCP on CMS platforms | WordPress 6.9 / WooCommerce, Wix and Webflow ship MCP servers, mostly for the site owner's own AI to edit the site ([clinkbill](https://clinkbill.com/blog/agentic-commerce-merchant-stack-cms)) | Useful to the agency internally, not a visibility lever |
| NLWeb (Microsoft) | Adoption flat through mid-2026 ([presenc.ai](https://presenc.ai/research/nlweb-adoption-2026)) | Skip |
| Agentic checkout (Google UCP, OpenAI ACP) | UCP checkout only for approved merchants with products eligible in the US, Canada and Australia ([Google Merchant Help](https://support.google.com/merchants/answer/16837055?hl=en)). Reports conflict on whether OpenAI's Instant Checkout ended in March 2026 ([digitalapplied](https://www.digitalapplied.com/blog/agentic-commerce-standards-ucp-acp-ap2-2026-merchant-guide)) | Not available in Uganda; keep product data clean for later |
| llms.txt | Google says it does not use it ([SEJ](https://www.searchenginejournal.com/google-says-llms-txt-is-purely-speculative-for-now/577576/)). 97% of ~38,000 domains got zero requests for it in May 2026 ([Ahrefs](https://ahrefs.com/blog/llmstxt-study/)). No study shows a citation effect | Optional 30-minute extra, generated from the fact sheet; never a substitute for HTML |

## One identity, stated identically everywhere

### Schema markup is entity hygiene, not a citation hack

The evidence on structured data is mixed, but the mechanism is now clear. Ahrefs tracked 1,885 pages that added JSON-LD between August 2025 and March 2026, against matched controls. It found **no meaningful citation gain** in Google AI Mode or ChatGPT ([Ahrefs](https://ahrefs.com/blog/schema-ai-citations/)). In a searchVIU experiment, none of five AI systems used schema when fetching a page. ChatGPT and Gemini picked up a price shown in visible HTML but not one that existed only in JSON-LD ([SERP Werker](https://www.serptwerker.com/schema-markup-gives-ai-assistants-nothing-plain-text-doesnt/)). Google, though, describes markup being turned into indexed entities that ground AI Mode ([SEJ](https://www.searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308/)). Bing's Fabrice Canel says schema helps Copilot's LLMs understand content ([Search Engine Land](https://searchengineland.com/microsoft-bing-copilot-use-schema-for-its-llms-453455)). The supported chain is **markup → search engine's entity index → AI answer**. The unsupported chain is "the LLM reads your JSON-LD live". One non-peer-reviewed study found the exception that matters: pages with **Product or Review schema carrying concrete, populated attributes** were cited more often ([SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6284518)). The practical rule: mark up the entity and the offers fully and accurately, and put every marked-up fact in visible text too.

Google stopped showing FAQ rich results for all sites on **7 May 2026** ([SEJ](https://www.searchenginejournal.com/google-drops-faq-rich-results-from-search/574429/)), after removing HowTo rich results in 2023. FAQPage markup is still valid schema.org and can stay where a visible FAQ exists, but it no longer earns anything in Google. Google's guidance on business reviews is to put them on About or Testimonials pages, and its policy makes **self-serving review stars** (aggregateRating on your own LocalBusiness) ineligible ([Google](https://developers.google.com/search/blog/2019/09/making-review-rich-results-more-helpful)).

| Layer | Where | What to include |
|---|---|---|
| Entity | Home page `@graph` | Organization or the most specific LocalBusiness subtype with a stable `@id` (e.g. `https://example.ug/#org`); `name`, `legalName`, `alternateName`, `url`, `logo`, `telephone`, `email`, `address` (with `addressCountry: "UG"`), `geo`, `hasMap`, `openingHoursSpecification`, `areaServed`, `paymentAccepted` ("Cash, MTN Mobile Money, Airtel Money, Visa"), `foundingDate`, `founder`, `identifier` (URSB registration number, regulator licence), `sameAs` (GBP/Maps, Facebook, LinkedIn, Instagram, TripAdvisor) ([Google Organization docs](https://developers.google.com/search/docs/appearance/structured-data/logo)) |
| Website | Home page | `WebSite` node with `publisher` pointing to the org `@id` |
| Offers | Service, room, package and loan pages | `Offer` with numeric `price` and `priceCurrency: "UGX"`, or `UnitPriceSpecification` with `unitText` ("per night", "per month"), plus `validFrom`/`validThrough` and `availability` |
| Content | Inner pages | `BreadcrumbList`; `BlogPosting` with a named `Person` author; `Event` for real dated events; `FAQPage` only where the Q&A is visible |

| Client type | Most specific schema pattern |
|---|---|
| Resort or lodge | `Resort` / `Hotel` (LodgingBusiness) with `checkinTime`, `amenityFeature`, `numberOfRooms`, and `HotelRoom` offers priced per night in UGX |
| Loan company or SACCO | `FinancialService` (or `BankOrCreditUnion` for deposit-takers) with `LoanOrCredit` offers: `amount` range, `loanTerm`, `interestRate`, `annualPercentageRate`, `requiredCollateral` ([schema.org](https://schema.org/LoanOrCredit)) |
| Telecom or ISP | `Corporation` for the company, `LocalBusiness` for each service centre, `Service` + `AggregateOffer` for bundles. schema.org appears to have no telecom subtype (not re-verified) |
| Agency or professional firm | `ProfessionalService` with `Service` offers and price ranges |
| Shop | `Store` + `Product`/`Offer` per item; Google Merchant Center feed where the country is supported (Uganda eligibility not verified) |

Lending is a "Your Money or Your Life" category. Rates, fees and collateral in markup must match the visible disclosures exactly. Validate with Google's Rich Results Test and validator.schema.org. Generate JSON-LD from the same CMS fields as the visible text so the two never drift apart.

Outside schema, **NAP discipline** (name, address, phone) holds the entity together. Use one phone format (+256 7XX XXX XXX), one address string, and `geo` coordinates to make up for informal Ugandan addressing. Use the exact URSB certificate name as `legalName`. Before publishing a registration number, confirm the company is still active: URSB deregistered **37,702 companies** in July 2026 ([EY](https://taxnews.ey.com/news/2026-1564-uganda-registration-services-bureau-deregisters-37702-companies)). Don't rely on OpenCorporates for Ugandan firms; its Uganda data was last updated in 2021 ([OpenCorporates](https://knowledge.opencorporates.com/knowledge-base/ug/)). Wikidata is not for most SMEs. Its rules say "do not create Items for promotional purposes", and items without serious independent references get deleted ([Wikidata](https://www.wikidata.org/wiki/Wikidata:Items)).

### Write pages that answer first and quote well

Kevin Indig's analysis of ChatGPT citations found **44.2% of citations come from the first 30% of a page**. Cited text was nearly twice as likely to use definitive language (36.2% vs 20.2%), and **78.4% of question-related citations came from headings** ([Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483)). The Princeton/IIT GEO benchmark found that citing sources, adding quotations and adding statistics raised visibility in generative answers by up to 40% in the best case, while keyword stuffing did not help ([arXiv](https://arxiv.org/abs/2311.09735)). That was a lab benchmark, not a field test with small businesses. Google and ChatGPT split a question into several sub-searches ("query fan-out"). Google advises covering follow-up questions on strong pages rather than making a page per query variation ([Google](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)).

| Page element | What it looks like on a loan product page |
|---|---|
| Answer-first summary (1–3 sentences) | "Example Credit's SME Business Loan lends UGX 1M–50M for 3–24 months to Kampala businesses trading at least 6 months, at 3.5% per month on a reducing balance." |
| Question headings | Who qualifies? What documents do I need? How long does approval take? Can I repay with Mobile Money? |
| Self-contained sections | Each names the business and place instead of "we", so a quoted paragraph still makes sense |
| Tables | Rates, fees, terms; room rates by season; bundle prices |
| Evidence | Licence number, dated statistics, named sources, first-hand photos and case examples |
| Named expert | Author or reviewer with credentials (important for finance and health) |
| Summary or FAQ at the end | Short recap of key facts |

### A blog is optional; updated money pages are not

No evidence was found that a blogging schedule drives AI citations. Freshness does correlate with citations, especially in ChatGPT and AI Overviews. Seer's 2026 study of 47,097 citations concluded that **freshness comes mainly from updating existing pages, not from publishing new ones** ([Seer Interactive](https://www.seerinteractive.com/blog/study-content-recencys-impact-on-ai-visibility-in-2026)). Ahrefs relays John Mueller's warning against changing dates without changing content ([Ahrefs](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/)). Tell clients the blog is a container for useful answers: price explainers ("What does a weekend at a Lake Victoria resort cost in 2026?"), requirement guides ("Documents needed for a business loan in Uganda"), comparisons, local guides and regulation explainers. Two to four genuinely useful posts a month is plenty; that figure is a judgment, not a tested number. The non-negotiable is a **quarterly review of money pages** (services, prices, locations, FAQs) with real changes and a visible "last updated" date.

### Legitimate "live" sections versus thin daily posts

A daily-updated section is legitimate when it reflects real changes on a **stable URL**. Google's scaled-content-abuse policy targets mass-produced pages without added value, whether written by AI, automation or people ([Google](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)).

| Client | Legitimate frequently-updated section | Not legitimate |
|---|---|---|
| Resort | Availability and seasonal rates, events calendar, menu of the day | A new AI-written "why visit us" post every day |
| Loan company | Current rates and fees table, branch hours, promotions with end dates | Daily "loan tips" spun from the same text |
| Telecom | Bundle prices, network or outage status, current promotions | Machine-translated duplicate bundle pages per town |
| Agency or shop | Stock and price list, weekly roundup with real commentary | Doorway pages for every suburb |

### The "hidden section" idea: what is allowed and what is cloaking

The asker's idea of sections "not seen by the public" needs a straight answer. **Showing bots content that humans can't see is cloaking.** That covers user-agent-sniffed pages, CSS-hidden text, and noindex "AI pages" full of claims that appear nowhere else. Google's spam policies prohibit it, and Googlebot feeds AI Overviews and AI Mode ([Conductor](https://www.conductor.com/academy/aeo-cloaking/)). Google's John Mueller reportedly called separate markdown pages for AI "a stupid idea", and Bing's Fabrice Canel reportedly called it cloaking ([365iwebdesign](https://www.365iwebdesign.co.uk/news/2026/02/08/google-markdown-ai-stupid-idea-discovery-files/)). The legitimate version is a machine-readable layer in which **every fact is also public**:

| Allowed (machine-readable, same facts as the visible site) | Not allowed (cloaking or deception) |
|---|---|
| robots.txt, XML sitemap, RSS/JSON feeds | Different text served to AI user agents |
| JSON-LD that mirrors visible content | Schema with prices, ratings or claims not on the page |
| llms.txt linking to public pages | Hidden "AI-only" pages with extra claims |
| Product or merchant feeds | Keyword text hidden with CSS |
| A public, documented JSON price or quote API | Fake reviews or ratings in markup |
| Serving the same content as markdown at the same URL via `Accept: text/markdown` (e.g. Cloudflare Markdown for Agents; one blog's view that it isn't cloaking, untested by Google policy) | Markdown files that drift from the HTML |
| A public "Company facts / press kit" page that isn't in the main menu but is linked from the footer and sitemap (inference: an ordinary public page) | The same page set to noindex and stuffed with unverified claims |

### Comparison pages work but are a fading, risky tactic

"Best X" lists were the most prominent page type among ChatGPT sources in Ahrefs' December 2025 study, including lists where the publisher ranked itself first ([Ahrefs](https://ahrefs.com/de/blog/best-lists-research/)). A July 2026 Ahrefs experiment found self-promotional lists helped a **new** brand get mentioned but barely moved a known one. It also found AI may cite your list and then recommend a competitor from it ([Ahrefs](https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/)). Listicle citations in ChatGPT declined into 2026 ([Seer](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom)). Peec, a vendor, advises against self-promotional lists because of reputational and algorithmic risk ([Peec](https://peec.ai/blog/self-promotional-listicles-analysis-from-232k-citations)). An honest comparison page is defensible: clear criteria, accurate facts about real competitors, disclosure that you are one of the options, and placing yourself first only for the use case you genuinely fit ("best for conferences"). Getting into *other people's* lists is worth more.

### English first, Swahili for regional reach, Luganda for people

Google brought AI Overviews and AI Mode to **Kiswahili and 12 other African languages in March 2026**; Luganda was not among them ([HapaKenya](https://hapakenya.com/2026/03/09/google-brings-ai-overviews-and-ai-mode-to-kiswahili-12-other-african-languages/)). A multilingual retrieval study found models prefer citing English sources, more strongly when the alternative is a lower-resource language like Swahili ([arXiv](https://arxiv.org/pdf/2509.13930v2)). Make English the most complete version. Add properly translated Swahili pages with hreflang for clients selling to Kenyan or Tanzanian customers or tourists. Use Luganda for trust and human readers, not for AI citation, and never as thin machine translation.

## Off-site signals decide who gets recommended

Being findable is on-site work. Being recommended depends mostly on what other sources say. In Ahrefs' study of 75,000 brands, **branded web mentions correlated with AI Overview visibility at 0.664, against 0.218 for backlinks**. Brands in the top quartile for mentions averaged 169 AI Overview mentions, against 14 in the next quartile ([Ahrefs](https://ahrefs.com/blog/ai-overview-brand-correlation/)).

### Google Business Profile is a separate project, not a checkbox

GBP feeds Gemini, AI Mode, AI Overviews and Maps, and Google is the dominant search engine in Uganda, so the profile is the single most important off-site asset. Treat it as its own deliverable with its own checklist. Google recommends **video verification** where offered. It works for storefront, service-area and hybrid businesses, and the video should show signage, the location and proof of management such as business documents ([Google](https://support.google.com/business/answer/7107242?hl=en)). Postcard verification is probably unreliable with informal Ugandan addresses (an inference). Prepare signage, a URSB certificate or trading licence, and branded invoices before filming. Google retired the public Q&A section in December 2025 and replaced it with Gemini-powered **"Ask Maps"**, which answers from profile data, reviews and the business website ([Search Engine Roundtable](https://www.seroundtable.com/google-maps-qa-feature-ask-40594.html)). As of March 2026 Ask Maps ran only in the US and India ([slashpost](https://slashpost.ai/blogs/google-business-profile/google-business-profile-qa-removed-2026)), so its direct effect in East Africa is small for now. The same data still feeds Gemini. Whitespark's expert survey puts GBP signals at about 32% of local-pack weight and reviews at about 20%, and for the first time includes an AI-visibility category ([w3marketinghub](https://w3marketinghub.com/seo/local-seo-ranking/)).

| GBP step | Detail |
|---|---|
| Claim and verify | Video verification ready; same name as signage and URSB certificate |
| Categories | Most specific primary category, plus relevant secondary categories |
| Services and products | Every service with a description and UGX price where possible |
| Hours | Regular and special hours (holidays, Christmas) |
| Contacts | Phone, website, WhatsApp click-to-chat link, booking link |
| Photos | Exterior with signage, interior, team, products; refreshed monthly |
| Posts | Offers and events at least monthly |
| Reviews | Systematic ask after every sale; reply to every review |
| Old Q&A content | Move to a website FAQ page |

### Bing Places, Apple Business and the listings layer

Bing Places, relaunched in October 2025 ([Bing](https://blogs.bing.com/search/October-2025/Introducing-the-New-Bing-Places-for-Business-Built-for-Business-Owners,-Powered-by-Research)), can import a Google profile ([Whitespark](https://whitespark.ca/guides/the-ultimate-guide-to-your-bing-places-listing/)). It is cheap insurance for Copilot and possibly ChatGPT; that Bing Places controls Copilot appearance is a vendor claim, not Microsoft documentation. Apple Business (formerly Business Connect) lists Uganda, but notes that Brand and Location Management is "not available in all countries" ([Apple](https://support.apple.com/en-ca/guide/business/feature-availability-axmef1c47twq/web)). Claim it for tourism clients serving iPhone-carrying foreign visitors, and treat it as low priority otherwise. The claim that Foursquare supplies most of ChatGPT's local results traces to a 50-prompt study. An August 2026 test of about 2,880 prompts found Yelp in **95.8%** of ChatGPT's local business cards and Foursquare essentially absent ([Steady Demand](https://www.steadydemand.com/?p=4927)). Yelp has little East African coverage. ChatGPT's Ugandan local answers therefore probably lean on websites, TripAdvisor, Booking.com, directories and news. In BrightLocal's older US study, business websites made up 58% of ChatGPT's local sources ([BrightLocal](https://www.brightlocal.com/learn/local-seo/uncovering-chatgpt-search-sources/)). Data consistency is a real problem: a SOCi index found only 68% of business contact information on ChatGPT and Perplexity matched the Google Business Profile ([BrightLocal/SOCi](https://www.brightlocal.com/research/local-ai-visibility-study/)).

### Reviews: volume, recency and text, earned honestly

Local Falcon found that **81.3% of small businesses with 1,000+ reviews in the Google Maps top 3 were recommended by AI, against 18.8% with no reviews** ([Local Falcon](https://www.localfalcon.com/research/the-state-of-local-ai-search-report)). BrightLocal's 2026 survey (US adults) found 68% only use businesses rated 4+ stars and 74% want reviews from the last three months ([elev8operations](https://www.elev8operations.com/guides/ai-search-statistics-for-local-businesses-2026)). Ask Maps uses review text, so reviews that mention the specific service and place ("boat transfer at Lake Bunyonyi") give AI more to quote. Google prohibits reviews "influenced by a payment, discount, free goods or services, or any other benefit" ([Google](https://support.google.com/contributionpolicy/answer/16597558)). Review gating (asking only happy customers) also breaches policy, and the US FTC's 2024 rule allows penalties for fake reviews ([FTC](https://www.ftc.gov/node/86717)). In Uganda that means: **never offer airtime, mobile money or discounts for reviews**. Ask every customer by WhatsApp with the review link or QR code, and reply to all reviews, including the bad ones.

### Mentions, press and community

Across engines, Reddit, YouTube, LinkedIn and Wikipedia are among the most-cited domains ([Search Engine Land on Peec](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)). The mix varies sharply between engines: YouTube appeared in 76% of AI Overview answers and 0% of ChatGPT answers in one 257-question test ([Babel42](https://babel42.io/research/ai-assistants-citations-2026)). In Whitespark's expert survey, appearing in third-party **"best of" lists** ranks as the top AI-visibility factor for local businesses ([w3marketinghub](https://w3marketinghub.com/seo/local-seo-ranking/)). Realistic sources for a Ugandan SME are listed below; their specific weight in AI answers is unmeasured.

| Client type | Priority listings and mention sources |
|---|---|
| All | Google Business Profile → Bing Places → Facebook Page, LinkedIn, Instagram/TikTok/YouTube if active → yellow.ug, Cybo, AllBusiness.africa → local press (Daily Monitor, New Vision, Nile Post, ChimpReports) |
| Resorts, lodges, tour operators | TripAdvisor, Booking.com, SafariBookings, Uganda Tourism Board and AUTO member lists, travel bloggers' "best lodges" posts, YouTube walkthroughs; Apple Business |
| Loan companies, SACCOs | Regulator listings (UMRA, Bank of Uganda), Facebook reviews, Trustpilot where relevant, business press |
| Telecoms, ISPs | UCC licensee lists, tech press, Reddit (r/Uganda, r/Kampala) with disclosed affiliation |
| Shops | Jumia and Jiji seller pages, Google Merchant Center if eligible, Facebook |
| Agencies | Clutch-style directories, LinkedIn, case studies co-published with clients, speaking and press |

Meta AI inside WhatsApp is probably the assistant many Ugandans touch most, although no usage data was found. WhatsApp Business profiles are not indexed, so the WhatsApp number and a click-to-chat link must appear on the website, GBP and directories.

## Web systems turn hidden pricing into quotable facts

The agency's interactive tools are a real differentiator, but pitch them honestly. Evidence that tools earn **links and traffic** is fairly strong. Ahrefs profiles calculator pages such as a NerdWallet calculator estimated at about 289,000 organic visits a month ([Ahrefs](https://ahrefs.com/blog/website-calculators/)). Omni Calculator grew from about 20,000 to over 18 million monthly visits ([Google publisher story](https://google.co.cr/ads/publisher/stories/omni_calculator)). Evidence on **conversion** is weak. The much-repeated "interactive content converts 2x" figure comes from a 2014 vendor-sponsored survey of 185 marketers' perceptions: 70% said interactive content converts well, against 36% for passive content ([Upland](https://uplandsoftware.com/kapost/resources/blog/interactive-content-conversions/)). One calculator-building agency self-reports 7–12% conversion for good tools against 1–2% for generic forms ([Zedeum](https://www.zedeum.com/en/blog/interactive-tool-lead-generation)). No study directly shows that tool pages get cited more by AI. The plausible path is indirect: tools earn mentions and links, which correlate with AI visibility. A tool's explained results also give AI exactly the numeric answer it wants: "a 3-night package at X costs from UGX…". Most Ugandan SMEs don't publish prices, so a transparent estimator stands out for both humans and machines. A USP claim that rests on no contested statistic: *"Every site ships with a working tool that answers the buyer's money question (price, eligibility, availability) and captures the lead or payment in the same place, and AI can read and quote it."*

### Build every tool for people and machines at once

| # | Build rule | Why |
|---|---|---|
| 1 | Server-rendered explainer above the tool: what it does, inputs, the formula in words, current rates and fees, "last updated" date | Non-JS crawlers understand and quote it |
| 2 | Worked-example table in HTML (e.g. "UGX 5,000,000 at 24% p.a. over 12 months → monthly instalment UGX…") | Gives AI concrete, quotable numbers |
| 3 | Shareable result URLs (`/loan-calculator?amount=5000000&months=12`) rendered server-side; canonical to the base page; noindex parameter variants except a few curated examples | Agents and people can share and revisit results without creating thin pages |
| 4 | Native `<form>`, `<label>`, `<input type="number">`, `<select>`, `<button>`; results announced with `aria-live` | Screen readers and browser agents can operate it |
| 5 | Works with JavaScript off: the form submits to a server-rendered result | Crawlable, agent-usable, and suits low-end phones |
| 6 | Optional documented JSON endpoint (`/api/quote?...`); optional WebMCP registration as an experiment | Progressive enhancement, never the only path |
| 7 | Schema: Offer/PriceSpecification for packages, Service or LoanOrCredit, FAQPage for the visible explainer | Ties tool facts to the entity |
| 8 | Human handoff on every result: "Pay deposit by MoMo", "Book", "Send this quote on WhatsApp" (prefilled with the result URL) | Converts the visit |
| 9 | The public price table and the tool read from **one database** | The AI-visible numbers never go stale |
| 10 | WCAG 2.2 AA: targets at least 24×24 px ([W3C](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)); errors described in text; INP ≤ 200 ms ([web.dev](https://web.dev/articles/inp)) | Accessible, fast and agent-friendly |

### Industry catalogue

| Industry | Core systems | AI-legible companion page | Uganda touches |
|---|---|---|---|
| Loans, SACCOs, microfinance | Loan calculator (flat vs reducing balance), eligibility checker, repayment schedule, "how much can I borrow?" reverse calculator | Formula, rates and fees table, worked UGX examples, licence disclosure | Flat vs effective annual rate side by side; MoMo repayment steps; WhatsApp to loan officer with amount and term prefilled |
| Resorts, hotels, lodges, tour operators | Availability calendar, package builder (room + meals + activities + transfers), season and residency price estimator (EA resident / non-resident), conference quote, group booking | Rate card (season × room × residency), inclusions and exclusions, sample itineraries with prices | UGX and USD; MoMo, Airtel or card deposit; park fees and gorilla permits as line items |
| Telecoms, ISPs | Bundle finder, plan comparison, coverage checker by district, data-usage estimator | Bundle table with price, validity and fair-use rules; MB-per-hour assumptions | USSD code beside each bundle; MoMo purchase; low-data mode |
| Schools, training | Term fees calculator, admissions checklist, scholarship estimator, visit booking | Fee schedule per class and term, requirements, term dates | SchoolPay/MoMo references; instalment simulator; WhatsApp to bursar |
| Clinics, labs, pharmacies | Appointment booking, price estimator (consult + tests), insurer coverage checker | HTML price list, accepted insurers, hours | MoMo deposit to confirm; minimal health data |
| Real estate | Mortgage and rent-vs-buy calculators, property finder, price-per-acre estimator, viewing booking | Area price guides (UGX per decimal or acre), dated bank rates | Mailo / freehold / leasehold explainer; WhatsApp per listing |
| Restaurants, caterers | Menu ordering, table booking, catering quote by headcount, delivery fee by zone | HTML menu with prices (never only PDF or image) | WhatsApp order summary; MoMo payment |
| Agencies, professional services | Project cost estimator, ROI calculator, proposal builder, discovery-call booking | Price ranges and cost drivers, sample packages | Deposit and instalment options; WhatsApp with estimate ID |
| Retail, e-commerce | Product finder quiz, bundle builder, stock-by-branch checker, loyalty and coupons | Product pages with Offer schema in UGX | MoMo checkout, cash on delivery, boda delivery estimator |
| Transport, logistics | Delivery cost by zone and weight, tracking, vehicle hire quote | Rate table by zone and weight band | District and town dropdowns instead of free-text addresses |
| Construction, hardware | Materials estimator (bricks, cement, bars per m²), house cost estimator, BOQ upload | Dated unit-cost tables | Price-volatility disclaimer |
| NGOs | Donation impact calculator, recurring giving | Cost-per-outcome table | MoMo and international cards; USD/EUR/GBP display |

### Uganda plumbing: Mobile Money, WhatsApp, UGX and weak connections

Mobile money is the transaction layer. Uganda had **62.1 million registered and 39.1 million active mobile money accounts** in September 2026, handling about 911 million transactions that month ([Daily Monitor](https://www.monitor.co.ug/uganda/business/markets/mobile-money-accounts-hit-62m-but-23m-go-three-months-without-transacting--5677234)). The MTN MoMo Open API offers Collections ("Request to Pay") and Disbursements with OAuth 2.0 ([McTaba](https://mctaba.com/learn/uganda/flutterwave-vs-easypay-vs-momo-api-uganda)), and Airtel Money runs a separate API with its own onboarding ([McTaba](https://www.mctaba.com/learn/uganda/airtel-money-api-integration-uganda)). Aggregators such as Pesapal and Flutterwave put MTN, Airtel and cards behind one API. Flutterwave's Ugandan mobile money fee is reported at about 3% ([Trophy Developers](https://www.trophydevelopers.com/blog/payment-gateways-in-uganda); verify current pricing). Direct integration pays off only at high volume. Mobile money is **asynchronous**: the customer approves with a PIN on their phone. Every payment flow therefore needs a "pending → confirmed by webhook → receipt" state, a timeout and retry, and a manual "I've paid, reference #" fallback. WhatsApp handoffs use `https://wa.me/2567XXXXXXXX?text=...` with the full international number and no leading zero. Meta caps prefilled text at 140 characters for QR and short links, and the user must still press send ([WhatsApp FAQ](https://whatsapp.com/faq/en/general/26000030); [Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/qr-codes)). Display UGX as whole shillings ("UGX 1,250,000") and store integers. Show USD for tourism and NGO clients using a dated, admin-set rate. Keep pages light for cheap Android phones. The January 2026 election internet shutdown disrupted data and mobile money ([TechAfrica News](https://techafricanews.com/?p=77924)), so a WhatsApp or phone fallback is resilience, not decoration.

### Self-serve discounts need server-side rules and a real admin panel

Coupons and package builders attract abuse. Stripe's guidance: one promotion per **verified** identity (a phone number suits Uganda), rate-limited code validation, protection against stacking and code guessing, and credit released only after a real purchase ([Stripe](https://stripe.com/resources/more/promo-abuse)). Calculate all prices and discounts on the server. Use high-entropy single-use codes, per-code and per-phone caps, expiry dates and maximum-discount caps. The server, never the browser, decides spin-to-win prizes. Keep an audit log of who created each code, and use OTP for high-value offers. The admin panel is part of the USP, because non-technical staff must manage prices, seasons, residency rates, blackout dates, bulk coupon generation, redemption reports, exchange rates and role-based access without a developer. Every price change should regenerate the public HTML price table and the JSON-LD automatically.

## Test findability with free first-party data and your own tester

### Commercial trackers are priced for Western agencies and silent on Uganda

| Tool | Reported entry price (verify on vendor page) | Notes |
|---|---|---|
| HubSpot AEO / AI Search Grader | Free one-off score; paid tracking ~$45–50/mo for 25 prompts ([aeolabs](https://www.aeolabs.ai/blog/hubspot-aeo-review)) | Good free sales demo |
| Rankscale | ~$20/mo Essentials; $385 Growth with white-label ([searchmaxxed](https://www.searchmaxxed.com/research/ai-visibility-tools)) | Credit-based |
| Otterly.AI | $29/mo Lite (15 prompts); $189 Standard (100); $489 Premium. One source says ~$79 entry ([ai-search-tools.com](https://ai-search-tools.com/guides/ai-visibility-platform-pricing-compared-in-2026-promptwatch-vs-peec-ai-vs-profound-vs-otterly-ai-vs-athenahq-vs-scrunch-what-you-actually-get-per-dollar)) | Claims 50+ countries; list unverified |
| SE Ranking SE Visible | $71–89/mo (75 prompts); Agency $399 (1,000 prompts) ([squirrelscan](https://squirrelscan.com/learn/ai-visibility-trackers)) | Most prompts per dollar for agencies |
| Peec AI | ~$95 or €89/mo (50 prompts); white-label on top tier | Largest API-vs-UI study |
| Semrush AI Visibility Toolkit | $99/mo per domain, 25 prompts ([layer3labs](https://www.layer3labs.io/comparisons/semrush-ai-visibility-vs-ahrefs-brand-radar)) | City-level location setting |
| Ahrefs Brand Radar | From $50/mo on top of a $129 Ahrefs plan; other reports say $398–699 ([omidsaffari](https://omidsaffari.com/blog/growth-brand-radar-vs-semrush-ai-visibility-cost-math)) | Conflicting prices |
| AEOTrack | $249/mo for 10 client sites, white-label ([aeotrack](https://www.aeotrack.io/for-agencies)) | Agency-shaped |
| Scrunch, Goodie, AthenaHQ, Profound | $250–$999/mo or custom enterprise ([HubSpot](https://blog.hubspot.com/marketing/profound-alternatives)) | Out of SME budget |

No source confirmed Uganda or any East African country as a selectable tracking location. Ask any vendor directly before reselling its output.

### Free first-party data is the backbone of client reporting

| Source | What it shows | Limits |
|---|---|---|
| Google Search Console, "Generative AI in Search" report (announced 3 June 2026) | AI Overviews and AI Mode impressions, with clicks and CTR added later ([Google](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports); [SEJ](https://searchenginejournal.com/google-search-console-ai-overviews-ai-mode-clicks/599547/)) | Data starts 18 May 2026, no backfill; AI Mode follow-ups count as new queries |
| Bing Webmaster Tools, AI Performance (preview since 10 Feb 2026; June update) | Citations in Copilot, Bing AI summaries and partners; cited URLs; grounding queries; citation share, intents, topics ([SEL](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751); [Bing](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare)) | Citations only, no clicks; sampled; no ChatGPT, Gemini or Perplexity |
| GA4 "AI Assistant" default channel | AI referral sessions and conversions ([SEJ](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/)) | Undercounts; Perplexity may land in Referral and Copilot looks like Bing search ([SEJ](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133)) |
| Server or CDN logs; Cloudflare AI Crawl Control | Which AI bots actually visit, and what status codes they receive | Verify IPs against vendor lists |

Fix the GA4 undercount with a custom channel group placed **above Referral** that matches on source only:

```txt
^(claude\.ai|perplexity\.ai|www\.perplexity\.ai|meta\.ai|you\.com|poe\.com|chatgpt\.com|chat\.openai\.com|gemini\.google\.com|copilot\.microsoft\.com|chat\.deepseek\.com|grok\.com)$
```

Also check one Search Console setting. Google added a control that lets sites opt out of generative AI features ([Google](https://blog.google/products-and-platforms/products/search/new-opportunities-control-and-insights-for-website-owners/)), and opted-out sites get no AI impressions. Make sure no client has switched it on by accident.

### Your own tester: architecture, data, scoring, prompts and costs

Two facts shape the design. First, **API answers differ from what consumers see**. A Peec-attributed study of 52,170 chats found a 41% difference in average brand visibility between the ChatGPT interface and the API ([Surfer](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results/)). Vendor comparisons report only about 24% brand overlap and 4% source overlap ([paprik.ai](https://paprik.ai/blog/accurate-api-based-ai-visibility-tracking-chatgpt-ui)). Second, **answers are highly non-deterministic**: the same recommendation prompt returned the same brands on reruns less than 1% of the time ([ThriveStack](https://www.thrivestack.ai/research/ai-visibility-tracking-non-determinism)). The tester must therefore run each prompt several times (3–5 per engine; [BrandGEO](https://brandgeo.co/blog/why-llm-answers-vary-extract-signal-from-noise)), report rates with confidence intervals aggregated across a prompt panel, and label itself as "AI model test (API, Uganda location hint)", not "what your customers see". Scraping the consumer ChatGPT app conflicts with OpenAI's terms, which prohibit programmatically extracting Output ([OpenAI](https://openai.com/policies/row-terms-of-use/)). Stay on official APIs and add a small **manual spot-check**: a staff member runs five key prompts monthly in logged-out ChatGPT, Gemini and Perplexity from a Kampala connection and saves screenshots.

| Engine to test | API route | Reported search fee | Location hint |
|---|---|---|---|
| ChatGPT (proxy) | OpenAI Responses API + `web_search` | $10 per 1,000 calls + tokens ([OpenAI](https://developers.openai.com/api/docs/pricing)) | `user_location` country UG, city Kampala, timezone Africa/Kampala ([Upsonic docs](https://docs.upsonic.ai/concepts/tools/model-provider-tools/web-search-user-location)) |
| Gemini / AI Overviews (proxy) | Gemini API with Google Search grounding | 5,000 free/month, then $14 per 1,000 ([Google](https://ai.google.dev/gemini-api/docs/pricing?hl=fi)) | Not confirmed |
| Perplexity | Agent API `web_search` | ~$2.50 per 1,000 ([justinmckelvey](https://justinmckelvey.com/blog/perplexity-api-pricing)) | `user_location` supported |
| Claude | Messages API + web search tool | $10 per 1,000 + tokens ([cloro.dev](https://cloro.dev/blog/best-search-api/)) | Believed supported; verify |
| Copilot | Grounding with Bing via Azure AI Agents only | $14 per 1,000 ([websearchapi.space](https://websearchapi.space/blog/bing-search-api-pricing)) | Use Bing Webmaster AI Performance instead |
| Meta AI | No practical API | n/a | Manual spot-check |

Budget for surprises. One OpenAI user was billed about **3× list price** because a single response triggered several searches plus search-content tokens ([OpenAI community](https://community.openai.com/t/heads-up-web-search-tool-billing-can-be-higher-than-you-expect-here-s-why/1236954)). Cap tool uses and log actual cost per call.

**Architecture.** Postgres (Supabase or a $5–10 VPS), a Python or Node worker on a cron or queue, a Next.js or Laravel dashboard, and PDFs rendered with headless Chrome. Seven jobs:

1. `run_panel` calls each engine for every prompt × N runs, with a fresh session and the location hint.
2. `extract` uses a cheap LLM with a JSON schema to pull out the brands named, their rank, whether each is recommended, sentiment and cited URLs. Alias matching runs first.
3. `fact_check` compares claims about the client against the fact sheet.
4. `audit` runs weekly technical checks.
5. `ingest_first_party` pulls Search Console, Bing and GA4 data.
6. `score` computes the scores.
7. `report` builds the dashboard and PDF.

| Table | Key columns |
|---|---|
| `clients` | id, name, plan, country, city |
| `brands` | id, client_id, name, aliases[], is_client, domain (client plus 3–5 competitors) |
| `sites` | id, client_id, domain, gsc_property, bing_site, ga4_property_id |
| `fact_sheets` | id, client_id, field, value, verified_at (the single source of truth: NAP, hours, prices, licences) |
| `prompts` | id, client_id, text, intent (branded / category_local / comparison / problem / informational), language, panel_version, active |
| `engines` | id, provider, model, tool_config, location |
| `runs` | id, client_id, period, engine_id, status, total_cost_usd |
| `answers` | id, run_id, prompt_id, replicate_no, model_version, raw_text, search_calls, tokens, cost_usd |
| `mentions` | id, answer_id, brand_id, position_rank, is_recommended, sentiment, snippet |
| `citations` | id, answer_id, url, domain, is_client_domain, position |
| `fact_checks` | id, answer_id, field, claimed_value, expected_value, verdict |
| `audits` | id, site_id, run_at, check_name, status, details |
| `first_party_metrics` | id, site_id, period, source (gsc_ai / bing_ai / ga4_ai), metric, value |
| `scores` | id, client_id, period, component, value, ci_low, ci_high |
| `listings` *(suggested addition)* | id, client_id, platform, url, name, phone, address, verified, last_checked (NAP tracking across GBP, Bing, directories) |
| `review_snapshots` *(suggested addition)* | id, client_id, platform, count, rating, captured_at |
| `interventions` *(suggested addition)* | id, client_id, date, type, url, note (so charts show what was done before a change) |

**AI Findability Score (0–100), a proposed and unvalidated weighting:**

| Component | Points | Calculation |
|---|---|---|
| Visibility | 40 | Mention rate across non-branded prompts, averaged across engines |
| Prominence | 15 | Mean of 1/rank when mentioned, or share of voice against tracked competitors |
| Citation | 15 | Share of answers citing the client's domain |
| Accuracy and sentiment | 10 | Branded fact accuracy × 7, plus positive-or-neutral share × 3 |
| Technical readiness | 20 | Bots allowed and not WAF-blocked 6; content in raw HTML 4; valid entity schema 3; GBP and NAP consistent 3; speed 2; sitemap 1; llms.txt 0–1 |

The statistics matter for honest reporting. A per-prompt mention rate from 7 runs at p = 0.5 has a 95% interval of about ±37 points, so single prompts are noise. Aggregating 30 prompts × 5 runs (150 observations) narrows it to about ±8 points. Use Wilson score intervals, and call a month-on-month change real only when the intervals don't overlap or a two-proportion test passes. Otherwise report "no significant change". Keep Search Console, Bing and GA4 figures beside the score, not inside it: they are outcomes, and the score is a leading indicator.

**Prompt panel (20–50 per client, wording frozen and versioned):**

| Intent | Count | Examples for a resort client |
|---|---|---|
| Branded | 5–10 | "What is Farm Resort Kachiri?", "Is Bosika Resort good for a family weekend?", "[Brand] prices / opening hours / reviews" |
| Category and local | 10–20 | "Best resort near Kampala for a weekend", "Affordable conference venue in Wakiso", "Resorts with a pool near Entebbe" |
| Comparison | 3–5 | "[Brand] vs [Competitor] for a company retreat" |
| Problem / job to be done | 5–10 | "Where can I take 30 staff for a team-building day near Kampala?" |
| Informational | optional | "How much does a weekend getaway near Kampala cost?" |

**Estimated monthly API cost per client** (derived from the fees above, assuming $0.015–0.04 per engine-answer including extraction):

| Tier | Volume | Estimated API cost per month |
|---|---|---|
| Lite | 20 prompts × 3 engines × 3 runs, monthly (180 answers) | ~$3–7 |
| Standard | 40 prompts × 4 engines × 5 runs, monthly (800 answers) | ~$12–32 |
| Pro | 50 prompts × 4 engines × 5 runs, weekly (~4,300 answers) | ~$65–170 |
| Agency of 20 Lite clients | ~3,600 answers + hosting | ~$70–165 total |

The client dashboard should show:
- the headline score with its trend and confidence interval;
- mention rate per engine;
- share of voice against named competitors;
- prompts won and lost;
- real answer excerpts with their citations;
- a list of wrong facts (hallucinations) with fixes;
- technical audit traffic lights;
- Search Console AI impressions, Bing citations and GA4 AI sessions;
- three next actions;
- a plain methodology footnote.

## Realistic timelines, and why Ugandan businesses should start now

The only controlled timing experiment found used Semrush's own high-authority blog. Semrush published 81 new pages and checked them daily for 30 days. **Google AI Mode cited 36% within 24 hours**, but its count peaked in week one and then fluctuated. **ChatGPT search rose steadily to 42% by day 30**, which means more than half the pages were still uncited by ChatGPT after a month ([Semrush](https://www.semrush.com/blog/how-fast-do-ai-search-platforms-cite-new-content/)). A new Ugandan domain will be slower. Google's Mueller says indexing takes "several hours to several weeks" ([Search Engine Land](https://searchengineland.com/google-on-how-long-it-takes-for-seos-to-be-indexed-and-ranked-349998)), and that new sites need extra time before Google understands their value ([Search Engine Roundtable](https://www.seroundtable.com/google-new-sites-time-value-42489.html)). Vendor case studies, all self-reported, cluster around first citations in 2 weeks to 3 months (Perplexity first, ChatGPT later) and steady visibility around 6 months. One benchmark calls under 60 days "unrealistic for most programs" ([Presenc.ai](https://presenc.ai/research/geo-case-studies-benchmark-2026); [Averi](https://www.averi.ai/learn/the-definitive-guide-to-geo-get-cited-by-ai-in-2026)). No case study covered an African SME.

| Milestone | Timeframe | What the agency does | What the client should expect |
|---|---|---|---|
| 1. Doors open | Week 0–1 | Bot and CDN access, server rendering, sitemap, Search Console, Bing Webmaster Tools, IndexNow, entity schema, fact sheet | Site crawlable; nothing visible in AI yet |
| 2. On the map | Weeks 1–4 | GBP verified and complete, Bing Places, core directories, social profiles aligned, first web system live | Core pages indexed (new domains may take longer); brand shows on Google and Maps |
| 3. AI knows the facts | Weeks 2–8 | About, Services, Pricing and FAQ pages answer-first; review engine running | "What is [Brand]?" and "[Brand] prices" answered correctly with the site cited, often in AI Mode and Perplexity first (not guaranteed) |
| 4. First recommendations | Months 2–4 | Press and association mentions, third-party lists, comparison content, review growth | Occasional appearance for "best [service] in [town]" prompts |
| 5. Regular recommendation | Months 4–12 | Monthly money-page updates, mentions, reviews, tool improvements | Regular inclusion for local or niche queries; broad national categories may take over 12 months |
| 6. Built-in memory | 6–18+ months, if ever | Sustained coverage across many sites | Model "knows" the brand without searching; a side effect, never a deliverable |

The case for starting now rests on the global trend more than on current Ugandan volume. ChatGPT reportedly reached about 900 million weekly users by February 2026 ([FirstPromoter](https://firstpromoter.com/blog/ai-search-statistics)); a reported 1.2 billion figure is unconfirmed ([Superlines](https://www.superlines.io/articles/chatgpt-statistics)). Clicks are shrinking. Pew found users clicked a traditional result on 8% of searches with an AI summary against 15% without one ([Pew](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)). Ahrefs measured a 58% lower click-through rate for the top result when an AI Overview appears (December 2025 data) ([Ahrefs](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/)). Direct AI referrals are still only about **0.3–1% of site traffic** ([SEO Turtle](https://seoturtle.com/seo-insights/ai-search-engine-market-share-chatgpt-google-gemini); [FirstPromoter](https://firstpromoter.com/blog/ai-search-statistics)). Local discovery is shifting fastest: BrightLocal's 2026 survey found **45% of consumers used AI tools for local recommendations, up from 6%**, though the sample is likely US/UK ([DesignRush on BrightLocal](https://news.designrush.com/ai-local-business-discovery-website-strategy)).

Uganda is earlier on the curve. The country has **11.6 million internet users (21.8% penetration)** ([DataReportal](https://datareportal.com/reports/digital-2027-uganda)). Microsoft estimated generative AI use at **6.8% of Ugandans aged 15–64** in H2 2025, against 8.7% in Kenya in Q1 2026 ([Citizen Digital](https://www.citizen.digital/tech/kenya-leads-ai-use-in-east-africa-but-still-below-global-average-microsoft-n375744)). Among Kenyan internet users, GWI found 58.6% used ChatGPT in the past month ([Tech-Hub Kenya](https://tech-hubkenya.com/kenya-leads-world-in-ai-adoption-as-businesses-deepen-use-of-technology/)). The honest pitch to clients: the people already asking AI are the valuable ones, such as tourists, the diaspora, corporate buyers, NGOs and urban professionals, and the competition for AI answers in Uganda is still thin. Clicks are falling everywhere, so the visits that do arrive must convert through tools, WhatsApp and mobile money.

## Productize it: set up once, maintain on a rhythm, and encode it in two skills

### What happens once and what repeats

| Rhythm | Tasks |
|---|---|
| **Once per site (setup, weeks 0–4)** | Client intake and fact sheet; baseline audit and prompt-panel test (before screenshots); robots.txt and CDN/WAF configuration; server-rendering check; entity and offer JSON-LD; sitemap, Search Console, Bing Webmaster Tools, IndexNow; GA4 AI channel group; GBP claim and verification; Bing Places import; Apple Business (tourism clients); directory and social NAP alignment; review-request system (WhatsApp template + QR); first web system with AI-legible companion page; optional llms.txt and facts page; client training session |
| **Weekly** | Automated technical audit (bot access, raw HTML, schema validity, status codes); check log or Cloudflare analytics for 403s to AI bots; reply to new reviews; publish live updates (rates, availability, events); GBP post when there is news |
| **Monthly** | Prompt-panel run and score; Search Console AI, Bing AI Performance and GA4 AI ingest; hallucination fixes (correct the source page, GBP or directory); one or two money-page improvements; one or two outreach actions (press, association, list inclusion); GBP photo refresh; client report with three next actions |
| **Quarterly** | Full money-page review with real updates and "last updated" dates; NAP sweep across all listings; competitor set and prompt panel review (new version, old one archived); robots and user-agent list refresh; web-system usage review and improvement |
| **Yearly** | Original data piece (e.g. "Average weekend getaway cost near Kampala 2027") on a fixed URL; schema and platform-policy refresh; renewal and next-year plan |

A simple three-tier offer fits this rhythm (deliverables only; set UGX prices yourself, well above the $3–30 API cost):

| Tier | Includes |
|---|---|
| **Foundation** (one-off) | Audit, fixes, schema, GBP, Bing, listings, fact sheet, one web system, baseline report |
| **Growth** (monthly) | Weekly audit, monthly panel and report, review engine, money-page updates, GBP posts |
| **Authority** (monthly, premium) | Growth plus outreach and press, comparison and original-data content, weekly panel on core prompts, more web systems |

The client has responsibilities too, and these belong in the contract: asking every customer for a review, sending price changes the same day, supplying photos, and approving facts. Most stalled projects stall on these.

### Skill 1: "ai-findability" (one invocation per website, then maintenance mode)

The core design choice is a **single client fact sheet** (YAML or JSON) that generates everything else: visible fact blocks, JSON-LD, llms.txt, GBP and directory copy, and the tester's fact-check answers. Consistency then becomes automatic rather than a matter of discipline.

```txt
ai-findability/
  SKILL.md                 # triggers, modes (setup | maintain | audit-only), workflow, guardrails
  references/
    crawler-access.md      # user-agent table, robots.txt template, Cloudflare/WAF steps, IP lists
    rendering-checks.md    # raw-HTML tests per stack (WordPress, Next.js, Vite, Wix, Webflow)
    schema-templates/      # resort.json, lender.json, telecom.json, agency.json, shop.json, content.json
    content-patterns.md    # answer-first page anatomy, question headings, live-section rules, blog guidance
    offsite-playbook.md    # GBP checklist, Bing Places, Apple Business, directories by industry, review ethics
    uganda-specifics.md    # NAP format, URSB/regulator identifiers, local press list, languages
    cloaking-rules.md      # allowed vs forbidden machine-readable layers
    prompt-panels.md       # panel templates per industry, versioning rules
    client-promises.md     # approved timeline table and wording; banned claims
    report-template.md     # monthly report layout and methodology footnote
  scripts/
    audit.py               # robots parse per UA, UA fetch status, raw-HTML fact check, JSON-LD extract/validate, sitemap, headers
    build_jsonld.py        # fact sheet → JSON-LD graph
    build_llms_txt.py      # fact sheet + sitemap → llms.txt
    nap_check.py           # compare listings table against fact sheet
  assets/
    fact-sheet.template.yaml
    intake-questionnaire.md
    review-request-whatsapp.txt
```

SKILL.md should run the setup workflow in this order:
1. Intake: build the fact sheet and get client sign-off.
2. Baseline audit and baseline prompt run.
3. Fix access.
4. Fix rendering.
5. Generate and validate schema.
6. Content gaps per money page.
7. Off-site checklist with GBP as a separate tracked task.
8. Measurement setup.
9. Write the client report and timeline.

Maintenance mode re-runs the audit, diffs the fact sheet against the live site and listings, and proposes this month's changes. The skill also needs hard guardrails:
- never write cloaked or hidden content;
- never mark up self-serving review stars;
- never suggest incentivized reviews;
- never promise rankings or timelines beyond the approved table;
- flag every third-party statistic as needing verification before it goes in client copy.

### Skill 2: "web-systems" (AI-legible interactive tools)

```txt
web-systems/
  SKILL.md                 # when to use, discovery questions ("what is the buyer's money question?"), build workflow
  references/
    catalogue.md           # industry table: tools, companion page, Uganda touches
    build-spec.md          # the 10 build rules: server-rendered explainer, worked examples, result URLs, no-JS path, schema
    accessibility.md       # WCAG 2.2 AA form checklist, INP budget, tap targets
    payments-uganda.md     # MoMo/Airtel/aggregator patterns, async payment states, receipts, fallbacks
    whatsapp-handoff.md    # wa.me format, 140-char prefill, result-URL pattern
    pricing-admin.md       # data model for prices/seasons/residency/coupons, admin panel must-haves
    coupon-controls.md     # server-side rules, per-phone caps, stacking, audit log
    agent-readiness.md     # form semantics, CAPTCHA alternatives, optional JSON API and WebMCP experiment
  templates/
    loan-calculator/       # server + minimal JS, EMI formula, flat vs reducing, schedule table
    package-builder/       # resort/tour: room + meals + activities + transfers, residency pricing
    bundle-finder/         # telecom/ISP usage estimator
    quote-estimator/       # agency/construction generic estimator
  scripts/
    price_table_from_db.*  # regenerates public HTML price table + JSON-LD from the same data
    test_no_js.*           # verifies each tool returns a result with JavaScript disabled
```

### What to systemize and track

Systemize anything that repeats across clients: the intake questionnaire, fact-sheet schema, audit script, JSON-LD generators, prompt-panel templates, review-request messages, report template and the tool templates. Track a small set of numbers per client every month: AI Findability Score with its confidence interval; mention rate and share of voice per engine; citation rate; fact accuracy and the open-hallucination count; technical audit pass rate; Search Console AI impressions and clicks; Bing AI citations; GA4 AI sessions and conversions; GBP views, calls and direction requests; review count, average rating and reviews in the last 90 days; number of consistent listings; web-system usage, completions and the leads or payments they produced; and the interventions log. Across the agency, track time per setup, cost per client, renewal rate, and which interventions preceded score changes. That last item becomes your own evidence base, which no vendor study can give you for Uganda.

## What the plan must guard against

| Risk | Why it matters | What to do |
|---|---|---|
| Promising rankings or "AI will recommend you" | AI answers vary per run and user; nobody can guarantee inclusion; vendor "40% in 45 days" stories are best cases | Sell the milestone table, the measurement method and controllable work; never guarantee positions |
| Quoting unverified statistics | Much GEO data is vendor marketing with undisclosed methods; some widely repeated claims are wrong (e.g. "Foursquare powers ChatGPT local") | Cite sources, say "reported", and re-check before using in client copy |
| Cloaking and hidden AI pages | Spam-policy violation that endangers Google visibility and trust | Use only the allowed machine-readable layers; every fact public |
| Fake, incentivized or gated reviews | Breaches Google policy; review removal and profile suspension risk; illegal in some markets | Ask everyone; no airtime, MoMo or discounts for reviews |
| Self-serving review stars and inaccurate schema | Ineligible under Google policy; wrong loan rates in markup are a trust and regulatory risk | Generate schema from the fact sheet; no aggregateRating on your own business |
| Cloudflare "Block", Bot Fight Mode, host or plugin blockers | Can silently block AI agents or even Googlebot and Bingbot | Weekly user-agent fetch test plus log check; set "Disallow AI Training" if opting out |
| JavaScript-only sites and GTM-injected schema | Invisible to ChatGPT, Claude and Perplexity crawlers | SSR, SSG or prerender; server-side JSON-LD |
| Prices only in images, PDFs or iframes | Unquotable | HTML tables generated from the admin database |
| Opting out of Google AI features or Google-Extended by accident | Search Console opt-out removes AI impressions; Google-Extended reportedly affects Gemini grounding | Check both settings at setup |
| Thin daily AI posts and machine-translated pages | Scaled-content-abuse policy | Live data on stable URLs; real translations with hreflang |
| Scraping consumer AI apps for the tester | Conflicts with OpenAI's terms | Official APIs plus manual spot-checks |
| Treating API results as "what customers see" | 41% visibility gap between API and UI | Label reports clearly; pair them with first-party data |
| Stale entity data (closed branches, old phones, deregistered company) | AI repeats wrong facts; SOCi found 32% of AI contact info mismatched GBP | Quarterly NAP sweep; confirm URSB status |
| Wikidata or Wikipedia for small firms | Promotional items get deleted; conflict-of-interest rules | Only with independent coverage and a disinterested editor |
| Overinvesting in llms.txt, WebMCP, NLWeb or MCP endpoints | No proven visibility effect; experimental | Treat them as cheap extras or experiments after the fundamentals |
| Customer data in web systems (IDs, income, health) | Privacy and security exposure | Collect the minimum; secure storage; consent; check obligations under Uganda's data-protection law |
| Coupon and spin-wheel abuse | Leaked codes in WhatsApp groups, multiple SIMs, client-side price tampering | Server-side rules, per-phone caps, audit logs |
| Connectivity shocks | The 2026 election shutdown disrupted data and mobile money | Phone and WhatsApp fallbacks; a manual payment reference path |
| Assuming US features exist in Uganda | Ask Maps, Yelp, UCP checkout and some Apple features are not available or not confirmed | Check availability per feature before selling it |

## Conclusion

The most useful idea for this agency is that **AI findability is a consistency problem before it is a content problem**. Assistants reward businesses whose facts agree across the website, its markup, Google, Bing, directories, reviews and the press, and they hedge or hallucinate when those sources disagree. An agency that stores each client's facts once and generates the site copy, schema, listings text, price tables and tester checks from that single record has built something hard for competitors to copy. That is the real core of the "ai-findability" skill. The second idea is that the web systems USP and AI visibility are the same project. Ugandan SMEs rarely publish prices or eligibility rules, and AI answers favour exactly those specific, numeric, current facts. A loan calculator or package builder whose formula, rate card and worked examples are server-rendered on a stable page is at once a conversion tool, a linkable asset and a quotable source.

Honest measurement is the third advantage. Commercial trackers don't cover Uganda, and API results differ from what users see, so an agency that reports first-party data, its own tests with confidence intervals, and a plainly stated method will earn more trust than one selling screenshots. Over time, the interventions log across many Ugandan clients becomes the evidence this report could not find: real data on how long it takes, and what works, for East African businesses.
