# Technical access layer for AI crawlers and AI agents on small-business websites (state as of 4 December 2026)

> **Method and source-quality warning (read first).** This research session ran behind a restricted network allowlist. Direct fetches of most primary sources failed (developers.openai.com, platform.openai.com, developers.google.com, docs.perplexity.ai, blog.cloudflare.com, techcrunch.com, searchenginejournal.com, llmstxt.org all returned "host not allowed"). Only Anthropic's Help Center page and the llms-txt GitHub repo were fetched directly. Everything else comes from web-search result summaries, which mostly drew on secondary SEO and vendor blogs. Treat the claims as indicative. Each one is dated where a date was available, and conflicts are flagged. Before publishing, the report writer should re-verify the high-stakes claims against the primary URLs listed in each section.

---

## 1. Which AI crawler and fetcher user agents exist, what each one does, and which to allow

### Takeaway
Every major vendor now splits its bots into three roles: a training crawler, a search/index crawler and a user-triggered fetcher. A small business that wants AI visibility must allow the search and user-fetch agents (OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Googlebot, Bingbot, Applebot). Blocking training-only agents (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent) is mostly free in terms of search visibility. There is one documented exception: Google-Extended also controls Gemini grounding.

### Cited Findings
**OpenAI**
- **OAI-SearchBot** is OpenAI's search crawler. OpenAI's bots page says it "is used to surface websites in search results in ChatGPT's search features. Please use OAI-SearchBot in robots.txt for managing Search opt outs and automatic crawl." — [OpenAI, Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots) (quoted via search; direct fetch blocked)
- **GPTBot** is the training crawler. Blocking it does not affect ChatGPT search visibility, which runs through OAI-SearchBot. — [icoda.io GPTBot guide](https://icoda.io/blog/gptbot-guide/); [OpenAI bots page](https://developers.openai.com/api/docs/bots)
- **ChatGPT-User** handles user-initiated fetches in ChatGPT and Custom GPTs. OpenAI says "because these actions are initiated by a user, robots.txt rules may not apply." — [OpenAI bots page](https://developers.openai.com/api/docs/bots)
- OpenAI publishes per-bot IP lists at openai.com/searchbot.json, openai.com/gptbot.json and openai.com/chatgpt-user.json. A third-party guide reports that robots.txt changes take about 24 hours to propagate, but this is unverified against OpenAI. Version strings differ between sources (OAI-SearchBot/1.4 in OpenAI's example vs 1.0 elsewhere). Secondary sources also claim an **OAI-AdsBot** crawler was added around April 2026 (unconfirmed). — [OpenAI bots page](https://developers.openai.com/api/docs/bots); [searchengineworld](https://www.searchengineworld.com/tracking-openai-chatgpt-bots-a-fresh-guide-for-webmasters-site-owners-and-seos); [ansvra.com](https://ansvra.com/articles/oai-searchbot-gptbot-and-chatgpt-user-explained/)

**Anthropic** (primary source fetched directly; page "updated over a month ago" as of Dec 2026)
- **ClaudeBot** "collects web content that may contribute to model training". Blocking it signals that future content should be excluded from training. It honours robots.txt and supports the non-standard `Crawl-delay`. — [Anthropic Help Center](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- **Claude-User** fetches pages when a Claude user's question requires it. Blocking it "prevents retrieval of your content for user queries and may reduce visibility in user-directed web search." — [Anthropic Help Center](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- **Claude-SearchBot** crawls to improve search result relevance. Blocking it "prevents indexing for search and may reduce visibility and accuracy in user search results." — same source
- Anthropic says IP blocking "may not work correctly or persistently" and points to **https://claude.com/crawling/bots.json** for source IPs. It also describes a machine-readable "no AI training" preference signal effective **30 October 2026**. Where robots.txt names ClaudeBot, the ClaudeBot rule takes priority for that path. — same source

**Perplexity**
- **PerplexityBot** is the index crawler and is generally described as honouring robots.txt. **Perplexity-User** fetches pages on user request and, by Perplexity's own description, "generally ignores robots.txt rules." — [kitbase.dev](https://kitbase.dev/blog/perplexitybot-explained); [airanked.ai](https://airanked.ai/guides/perplexitybot)
- In August 2025 Cloudflare delisted Perplexity from its Verified Bots programme after accusing it of "stealth crawling" with undeclared user agents. Perplexity called this a "sales pitch" and said the traffic was misattributed (BrowserBase). Sources do not show the verified status being restored. One secondary source cites TollBit's H1-2026 report as saying PerplexityBot ignored explicit robots.txt on 42% of scrapes (single source, unverified). — [Search Engine Journal](https://www.searchenginejournal.com/cloudflare-delists-and-blocks-perplexity-from-crawling-websites/552899/); [ACS Information Age](https://ia.acs.org.au/article/2025/perplexity-accused-of--stealth-crawling--websites.html); [mentionsapi.com](https://mentionsapi.com/blog/perplexitybot)

**Google**
- **Google-Extended** is a robots.txt token, not a separate crawler. Google says it does not affect inclusion or ranking in Google Search. Secondary sources report that Google says it also controls grounding in Gemini Apps, so blocking it may reduce presence in Gemini answers. — [nohacks.co](https://nohacks.co/blog/ai-user-agents); [daily.dev](https://daily.dev/posts/have-it-both-ways-stay-discoverable-in-search-while-disallowing-ai-training-dd2qofcki)
- **Google-Agent** is a newer user-triggered fetcher behind Project Mariner and Google's agent products. Most sources say it generally ignores robots.txt because it acts as the user's proxy, and that Google publishes its IPs in a `user-triggered-agents.json` file. One directory (aicrawlercheck.com) says the opposite, so this is a conflict to verify on developers.google.com. — [TollBit](https://tollbit.com/blog/google-agent-robots-txt/); [suganthan.com](https://suganthan.com/notes/google-agent-crawler/); contradicted by [aicrawlercheck.com](https://aicrawlercheck.com/directory/google-bots/google-agent)
- AI Overviews and AI Mode in Google Search are fed by ordinary **Googlebot**. There is no separate AI search crawler for Google Search, and Google's guidance says no special files are required (see Section 4). — [Google AI features guidance quoted via pixelmojo](https://www.pixelmojo.io/blogs/google-says-you-dont-need-llms-txt)

**Microsoft**
- Microsoft's own guidance says Bing and Copilot share a core crawling, indexing and ranking foundation, so a page Bing can't index may not be citable by Copilot. **Bingbot** is therefore the agent that matters for Copilot. — [eSEOspace summarising Microsoft guidelines](https://eseospace.com/blog/bing-webmaster-tools-indexnow-ai-search/); [Wikipedia: Microsoft Copilot](https://en.wikipedia.org/wiki/Microsoft_Copilot)

**Apple**
- **Applebot** is the real crawler (Siri, Spotlight, Safari suggestions). It can be verified by an IP list plus reverse DNS. **Applebot-Extended** is a robots.txt control token for training and does not crawl, so a request with that UA is spoofed. Sources conflict on whether Apple states it has no effect on search ranking. — [joinmassive.com](https://www.joinmassive.com/blog/ai-crawler-list); [aiola.app](https://aiola.app/crawlers/applebot-extended); [mysites.guru](https://mysites.guru/blog/robots-txt-for-joomla-and-wordpress/)

**Meta and Common Crawl**
- **Meta-ExternalAgent** is described as a training crawler. **Meta-ExternalFetcher** fetches user-requested links and may skip robots.txt. Meta's crawler page lists UA strings but, per the most consistent account, no IP list (disputed). — [joinmassive.com](https://www.joinmassive.com/blog/ai-crawler-list); [ip-trackers.com](https://www.ip-trackers.com/blog/ai-company-ip-ranges)
- **CCBot** is Common Crawl's crawler. Its dataset feeds many LLM training corpora. It now uses dedicated IP ranges with reverse DNS (`*.crawl.commoncrawl.org`) and a feed at index.commoncrawl.org/ccbot.json. — [ip-trackers.com](https://www.ip-trackers.com/blog/ai-company-ip-ranges); [joinmassive.com](https://www.joinmassive.com/blog/ai-crawler-list)

**Product changes that affect which agents visit (2026)**
- **ChatGPT Atlas** (OpenAI's browser) was discontinued on **9 August 2026**, after an announcement on 9 July 2026. — [Notebookcheck](https://www.notebookcheck.net/ChatGPT-Atlas-ends-on-August-9-Here-s-how-to-save-your-data.1358764.0.html); [Prosopo](https://prosopo.io/blog/chatgpt-atlas-discontinued/)
- **ChatGPT agent mode** was removed in early **August 2026**. OpenAI's help pages now direct users to **ChatGPT Work**, "an agent designed for longer, multi-step work", which can use a **cloud browser** "to complete steps on supported websites". — [OpenAI Help: ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex); [OpenAI community thread ~8 Aug 2026](https://community.openai.com/t/agent-mode-missing-across-all-platforms-on-pro-account/1387374)
- Wikipedia's ChatGPT article claims ChatGPT *search* was discontinued in August 2026. No corroboration was found, and other sources treat ChatGPT search as live. **Treat this as unverified.** — [Wikipedia: ChatGPT](https://en.wikipedia.org/wiki/ChatGPT)
- An SEJ "Complete Crawler List for AI User-Agents (Nov 2026)" exists and is the most current consolidated list found, but it could not be fetched. — [Search Engine Journal, Nov 2026](https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/)

### Inferences
- **What blocking each role costs:** blocking training bots costs essentially nothing in AI search citations. Blocking search bots (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Bingbot) removes you from those engines' indexes. Blocking user fetchers (ChatGPT-User, Claude-User, Perplexity-User) breaks "go read this page" requests and agent tasks.
- **Recommendation for a lead-hungry small business:** allow everything. The only partial exception is a business with proprietary content it does not want in training sets, which can disallow GPTBot, ClaudeBot, CCBot, Meta-ExternalAgent and Applebot-Extended. It should be cautious about Google-Extended because of the reported Gemini-grounding effect.
- User-triggered fetchers (ChatGPT-User, Perplexity-User, Google-Agent, Meta-ExternalFetcher) are robots.txt-optional by design. Robots.txt is therefore not a reliable way to block agents, but for visibility that doesn't matter.

### Gaps
- Could not read the primary OpenAI, Google, Perplexity, Apple or Meta crawler pages to confirm exact current UA strings, version numbers and JSON IP-list URLs (network block). The Perplexity IP list URLs were not confirmed by search.
- No first-party confirmation of OAI-AdsBot or of the exact Google-Agent robots.txt behaviour.
- Status of ChatGPT search after August 2026 is unconfirmed by OpenAI sources.

---

## 2. Do AI crawlers execute JavaScript? Implications for React/SPA sites

### Takeaway
The large-scale evidence, Vercel/MERJ (December 2024), found that none of the major AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Meta, Bytespider) execute JavaScript, although they download JS files. Only Googlebot/Gemini and Applebot render. No vendor has announced a change since, so content that exists only after client-side rendering is invisible to ChatGPT, Claude and Perplexity crawlers. SSR, SSG or prerendering is mandatory for AI visibility.

### Cited Findings
- **Vercel + MERJ study (Dec 2024):** no major AI crawler renders JS. GPTBot fetched JS files in 11.50% of requests and ClaudeBot in 23.84%, but neither executed it. The sample was about 569M GPTBot and about 370M ClaudeBot fetches in one month (other sources say ">500M"). Googlebot/Gemini and AppleBot render with a browser-based stage. — [searchviu (39 bots compared)](https://www.searchviu.com/en/guides/ai-crawlers-javascript-rendering/); [FrontierLine](https://frontierline.co.jp/en/blog/ai-crawlers-javascript-rendering/); [searchoptimo 2026](https://searchoptimo.com/blog/do-ai-crawlers-render-javascript)
- **Date caveat:** the study is about two years old. Claude-SearchBot and Claude-User were not part of it, and no newer vendor statement on rendering was found. — [searchoptimo](https://searchoptimo.com/blog/do-ai-crawlers-render-javascript); [averi.ai](https://www.averi.ai/blog/javascript-rendering-gap-ai-crawlers)
- Vercel's recommendation is to put critical content in server-rendered HTML so it is present in the initial response. — [dev.to summary](https://dev.to/andrew517/javascript-rendering-what-ai-crawlers-actually-see-4hi4)

### Inferences
- **Plain HTML / Vite:** a Vite React SPA ships an empty `<div id="root">`. Use `vite-plugin-ssr`/Vike, `vite-ssg`, Astro, or a build-time prerender (e.g., Puppeteer-based prerender of each route) so each URL returns full HTML.
- **Next.js:** use the App Router with Server Components, SSG/ISR (`generateStaticParams`) and server-rendered metadata. Avoid `"use client"` pages that fetch content in `useEffect`.
- **WordPress, Webflow, Wix:** these are server-rendered by default. Check that page builders, tabs, accordions and "load more" widgets put the text in the initial HTML rather than injecting it via JS/AJAX.
- **Quick test:** `curl -A "GPTBot" https://site/page | grep "key phrase"`. Alternatively, view source (not DevTools Elements) or disable JS in the browser. If prices, services, hours or FAQs aren't in the raw HTML, AI crawlers don't see them.
- JSON-LD injected by Google Tag Manager or client JS is also invisible to non-rendering bots. Emit it server-side.

### Gaps
- No 2026 primary study re-testing JS rendering for OAI-SearchBot, Claude-SearchBot or Perplexity was found. Agentic browsers (ChatGPT Work cloud browser, Google-Agent) run full browsers, so they do render. That is inferred from their nature, not documented here.

---

## 3. Cloudflare and other CDNs' default AI-bot blocking and pay-per-crawl

### Takeaway
Cloudflare changed its defaults on **15 September 2026**. Training and Agent crawler categories are blocked by default (on ad-bearing pages, for new zones and all free-plan zones), while Search crawlers stay allowed. A new "Disallow AI Training" option replaced the older "Block AI Bots" toggle. A small business on Cloudflare (free plan especially) can therefore be silently blocking agent fetchers, and any site that clicked the old "Block" option may be blocking Googlebot, Bingbot and Applebot outright.

### Cited Findings
- **July 2025 (superseded):** Cloudflare began blocking AI crawlers by default for new domains and launched **Pay Per Crawl** (HTTP 402). Background context is in the 2026 articles below.
- **Announcement 1 July 2026, effective 15 Sept 2026:** default settings block "mixed-use" crawlers on pages hosting ads. This applies to new customers, new sites by existing customers and all existing free customers. — [TechCrunch 1 Jul 2026](https://techcrunch.com/2026/07/01/cloudflares-new-policy-pushes-ai-companies-to-pay-for-publishers-content/) (via search)
- "Training and Agent category crawlers are blocked by default, while search crawlers remain allowed." — [shattered.io](https://shattered.io/cloudflare-ai-crawler-default-20-bots-2026/); [solangle.com](https://solangle.com/ai-crawler-defaults-2026.html)
- **Reversal of the Googlebot plan:** in July Cloudflare said sites blocking AI training would also block Googlebot, Applebot and Bingbot, because they are mixed-use. On 15 Sept 2026 it instead shipped **"Disallow AI Training"**, available on all plans including free, which refuses training without blocking the Google, Bing and Apple search crawlers. Choosing plain **"Block"** still stops Googlebot, Applebot and Bingbot entirely, including for search. Existing "Block" / "Block on pages with ads" training settings migrate to Disallow AI Training. **Block AI Bots** and **Managed robots.txt** are slated for deprecation. Cloudflare says fewer than 1% of sites block search bots, while 17% block training in some way. — [PPC Land](https://ppc.land/cloudflare-drops-planned-googlebot-block-for-sites-refusing-ai-training/); [Search Engine Journal](https://www.searchenginejournal.com/cloudflare-lets-sites-disallow-ai-training-without-blocking-googlebot/589559/); [Semrush](https://www.semrush.com/blog/cloudfare-blocks-ai-training/); [webhosting.today 11 Sep 2026](https://webhosting.today/2026/09/11/cloudflare-changes-its-crawler-defaults-on-september-15-sites-blocking-ai-training-will-start-blocking-googlebot/)
- **Pay Per Crawl → Pay Per Use:** payment now happens when content generates value rather than per fetch. It is in closed beta with initial partners Ceramic.ai and You.com. — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/7205/cloudflare-ai-crawlers-pay-per-use); [visibility.ai](https://www.visibility.ai/resources/cloudflare-pay-per-use-publisher-deals-what-changes-if-youre-not-paid/)
- **Signed agents / Web Bot Auth:** Cloudflare introduced "signed agents" in Aug 2025 for user-directed agents (first cohort included ChatGPT agent, Goose, Browserbase, Anchor Browser and Cloudflare Browser Rendering). A July 2026 source says signed agents were folded into Verified ("Signed agents are now Verified"). Web Bot Auth (HTTP Message Signatures, RFC 9421, Ed25519) is an IETF Internet-Draft, and Cloudflare, Akamai, AWS and Google have shipped some form of it. — [Cloudflare blog: signed agents](https://blog.cloudflare.com/signed-agents/); [sill.so July 2026](https://sill.so/signals/cloudflare-signed-agents-verified-bots); [webdecoy.com](https://webdecoy.com/blog/signed-agents-web-bot-auth-coming-schism/); [coronium.io](https://www.coronium.io/blog/web-bot-auth-verifiable-ai-agents-2026)
- Perplexity is not a Cloudflare Verified Bot (since Aug 2025), so "allow verified bots" settings don't cover it and Bot Fight Mode can challenge it. — [kitbase.dev](https://kitbase.dev/blog/perplexitybot-explained)
- Cloudflare's **Markdown for Agents** feature (content negotiation, serving markdown at the same URL; claimed ~80% token reduction) exists as of 2026. — [almcorp.com](https://almcorp.com/blog/cloudflare-markdown-for-agents-complete-guide/)

### Inferences
- **How to check on Cloudflare:** open Dashboard → Security → Bots / AI Crawl Control. Check each category (Search, Agent, Training) and each named crawler. Check whether "Block" (not "Disallow AI Training") is selected and whether Bot Fight Mode or Super Bot Fight Mode is challenging verified bots. Look at the AI Crawl Control analytics for 403s or challenges per crawler. Make sure Managed robots.txt is not prepending Disallow rules you didn't intend.
- **Fix for a visibility-seeking SMB:** set Search = Allow and Agent = Allow (ChatGPT-User, Claude-User, Perplexity-User and so on). Set Training to Allow or "Disallow AI Training" as a business choice, never "Block". Add WAF skip rules for verified bots if custom rules exist.
- **Other layers can block too:** Vercel Firewall/Bot protection, Netlify, AWS WAF bot control, Sucuri, Wordfence, hosting-level "bot protection" (e.g., SiteGround, Kinsta), Wix/Squarespace platform settings and WordPress security plugins. All can return 403 or JS challenges to AI bots. Testing must be done from outside with real UA strings, and ideally by checking server/CDN logs for 403/429 responses to those UAs.

### Gaps
- Could not fetch Cloudflare primary docs to confirm exact dashboard labels, or whether the "ads pages only" condition applies to Agent as well as Training. Default behaviour of Akamai, Fastly, Vercel and Netlify for AI bots in 2026 was not researched in depth.

---

## 4. llms.txt and llms-full.txt: spec, adoption, whether providers read it, and whether to ship it

### Takeaway
llms.txt is a markdown index at `/llms.txt` (proposed by Jeremy Howard, 3 Sept 2024). Adoption is moderate, highest among dev-tool and SaaS sites, but crawler log data shows the major AI crawlers almost never request it. Google says explicitly that it does not use llms.txt and that no special AI files are needed. No study shows it increases citations. Ship it only as a cheap, harmless extra (about 30 minutes of work), never as a substitute for crawlable HTML.

### Cited Findings
- **Spec:** an H1 with the site name, a blockquote summary, optional non-heading paragraphs, then zero or more H2 sections of markdown link lists (an "Optional" section can be skipped). It sits at root `/llms.txt` or a subpath. The proposal was published 3 Sept 2024 by Jeremy Howard (Answer.AI). — [parallel.ai](https://parallel.ai/ai/learn/llms-txt); [GreenGeeks](https://www.greengeeks.com/blog/what-is-llms-txt-does-it-work-and-how-to-add-one-to-your-site/)
- **llms-full.txt** concatenates the full content of all linked pages into one markdown file. Its origin is disputed: one source credits Mintlify with Anthropic, later folded into the proposal. — [specification.website](https://specification.website/spec/agent-readiness/llms-full-txt/); [GreenGeeks](https://www.greengeeks.com/blog/?p=52434)
- llmstxt.org now serves a document titled "The /llms.txt file, v2", so a revised version exists, but its changes couldn't be read. The GitHub repo (AnswerDotAI/llms-txt) is still active, with 2.7k stars and 89 open issues as of Dec 2026. — [llmstxt.org/index.md](https://llmstxt.org/index.md); [GitHub AnswerDotAI/llms-txt](https://github.com/AnswerDotAI/llms-txt) (fetched)
- An IETF individual draft, "draft-arsentev-llm-context-discovery-00", addresses LLM context discovery. It is an individual draft, not a standard. — [IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-arsentev-llm-context-discovery-00)
- **Adoption:** a 250-site audit (2026) found a valid llms.txt on about 35% of sites overall: 72% of top B2B SaaS/DevTools sites vs 16% of e-commerce/DTC and 12% of news sites. An SE Ranking study of 300,000 domains reported 10.13% adoption. — [DEV Community 250-site audit](https://dev.to/innflows/the-2026-state-of-ai-crawler-search-readiness-live-audit-of-250-top-websites-across-5-industries-cf5); [limy.ai](https://limy.ai/blog/llms-txt-in-2026-the-full-guide)
- **Crawler requests (evidence against):** Limy's analysis of about 515M bot events found only 408 targeting llms.txt. Ahrefs found that 97% of about 38,000 domains received no request for the file in May 2026. A 12-week, 83-site study found OpenAI's crawler read llms.txt 7 times against 3,990 robots.txt fetches. Meta's crawler was the exception, reading llms.txt more often than robots.txt. — [limy.ai](https://limy.ai/blog/llms-txt-in-2026-the-full-guide); [somethinginc.com](https://somethinginc.com/blog/llms-txt-ai-crawlers-fetch-data/); [geoly.ai](https://www.geoly.ai/blog/does-llms-txt-work)
- **No outcome evidence:** "no public study has demonstrated that adding llms.txt increased AI citations, AI Overview inclusion, or answer-engine traffic." — [geoly.ai](https://www.geoly.ai/blog/does-llms-txt-work)
- **Google:** Google's AI features documentation (llms.txt section added around May–June 2026; dates conflict) says: "You don't need to create new machine readable files, AI text files, markup, or Markdown to appear in Google Search (including its generative AI capabilities)." It says creating llms.txt for other services is fine. Gary Illyes (July 2025) said Google does not support llms.txt and has no plans to. John Mueller compared it to the keywords meta tag, said no AI service has said it uses llms.txt, and said logs show they don't even check for it. Mueller has also reportedly called llms.txt "speculative" and pointed to **WebMCP** as Google's priority. — [Search Engine Journal](https://www.searchenginejournal.com/google-says-llms-txt-is-purely-speculative-for-now/577576/); [pixelmojo](https://www.pixelmojo.io/blogs/google-says-you-dont-need-llms-txt); [TechWyse](https://www.techwyse.com/news/ai-search/google-john-mueller-llms-txt-speculative-webmcp-ai-agents); [llmstxt.studio](https://llmstxt.studio/docs/what-google-says-about-llmstxt)
- **Evidence for:** Google's Chrome **Lighthouse** includes an llms.txt check aimed at agents and browser tools. Wix reportedly generates llms.txt on every site. Coding agents and IDE tools commonly consume llms.txt for developer docs. — [topify.ai](https://topify.ai/blog/llms-txt-google-skip-chrome-audit); [asyntai.com](https://asyntai.com/ai-agent-ready-platforms/)
- **Security angle:** a 2026 arXiv paper evaluates "manifest-assisted retrieval" (llms.txt-style files) and notes evidence gaps and security concerns. — [arXiv 2610.38361](https://arxiv.org/pdf/2610.38361)

### Inferences
- **Verdict for SMBs (Dec 2026):** shipping llms.txt is a low-cost "yes" because it is harmless, Lighthouse checks it, Wix ships it, and some agents or tools may use it. But it should rank below SSR, robots/CDN access, structured data and sitemaps. Do not expect measurable traffic.
- **Keep content consistent:** llms.txt must link only to public pages whose content matches what humans see (see Section 7). Skip llms-full.txt for small sites unless it can be generated automatically, because a stale full-text dump is a liability.

### Gaps
- Could not read the "v2" spec on llmstxt.org to report what changed. No first-party statement from OpenAI, Anthropic or Perplexity on reading llms.txt was found. Anthropic's own docs site publishes one, but that is a publisher use, not a crawler use.

---

## 5. Sitemaps, lastmod, IndexNow, Bing/ChatGPT index relationship, Search Console and Bing Webmaster Tools

### Takeaway
Bing indexing is the confirmed backbone of Microsoft Copilot. The claim that ChatGPT search depends on Bing is widespread but not confirmed by OpenAI. IndexNow (Bing, Yandex, Seznam, Naver, Yep and others, but not Google) is a cheap way to get fresh URLs into Bing quickly. An accurate XML sitemap, Google Search Console and Bing Webmaster Tools (including its AI Performance citations report) are baseline requirements.

### Cited Findings
- Microsoft's webmaster guidance says Bing and Copilot share a core crawling, indexing and ranking foundation. Pages Bing can't index may not be citable in Copilot. — [eSEOspace](https://eseospace.com/blog/bing-webmaster-tools-indexnow-ai-search/)
- **ChatGPT and Bing:** "OpenAI does not name Bing as its search provider", and no first-party source says IndexNow affects ChatGPT. Many SEO blogs nonetheless state that ChatGPT search uses Bing's index. **Treat this as contested.** — [red-engage.com](https://red-engage.com/blog/indexnow-for-chatgpt-visibility); [subscribepr.com](https://subscribepr.com/blog/how-to-get-indexed-on-bing/)
- **IndexNow participants:** Bing, Yandex, Seznam, Naver, Yep, Internet Archive and Amazon. Google does not support it. A vendor blog reports 80M sites using it, 5B URLs per day, and 17% of Bing's clicked URLs coming from IndexNow submissions (early 2026). The older Wikipedia benchmark is 2.5B URLs and 17% (2024). — [meshworld.in](https://meshworld.in/blog/web-dev/seo/indexnow/search-engines-supporting-indexnow/); [Wikipedia: IndexNow](https://en.wikipedia.org/wiki/IndexNow)
- **Bing Webmaster Tools AI Performance report:** launched Feb 2026 as a public preview. It shows when pages are cited as sources in Copilot, Bing AI summaries and select partners, with cited URLs, grounding queries and trends. It counts citations, not clicks, and Microsoft describes the data as sampled. A June 2026 update added Citation Share, Intents, Topics and a Compare view. It does not cover ChatGPT, Perplexity, Google AI Overviews, Claude or Gemini. — [CXL](https://cxl.com/blog/bing-ai-visibility-tracking-webmaster-tools/); [Search Influence](https://www.searchinfluence.com/blog/bing-ai-performance-report-copilot-citations/); [skyhoora.com](https://skyhoora.com/bing-webmaster-tools-ai-performance/)

### Inferences
- **Sitemaps:** publish `/sitemap.xml` (index plus child sitemaps for larger sites), referenced in robots.txt and submitted in GSC and BWT. `<lastmod>` should change only when the main content actually changes. Google has long said it uses lastmod only if it is consistently accurate (pre-2026 Google guidance, not re-verified here). Don't set every lastmod to the build time.
- **IndexNow:** on WordPress, it is available via the official IndexNow plugin, Yoast/Rank Math, or Cloudflare "Crawler Hints". On Next.js/Vite, POST changed URLs to `https://api.indexnow.org/indexnow` from the deploy pipeline with a key file at `/{key}.txt`. Wix and Shopify reportedly handle it natively (unverified here).
- **Setup:** verify the domain property in GSC (DNS TXT) and import it into BWT, which can import from GSC. Submit sitemaps, use URL Inspection and Live Test to see rendered HTML, and check the Bing AI Performance report monthly.

### Gaps
- No first-party OpenAI statement on its search index sources as of Dec 2026. No primary data on whether Perplexity, Claude or Apple use IndexNow. Google Search Console AI Mode/AI Overviews reporting status for 2026 was not researched.

---

## 6. Page quality: speed, semantic HTML, headings, tables, alt text, canonicals, hreflang, logins/popups, PDFs vs HTML

### Takeaway
No AI vendor publishes a separate ranking spec. The practical consensus is that whatever makes the initial HTML fast, complete, semantic and publicly accessible makes it easy for non-rendering, time-limited fetchers to parse and quote. User-triggered fetchers operate under tight time budgets, and content behind logins, interstitials or JS-only widgets is lost.

### Cited Findings
- Google's AI features guidance says the same SEO fundamentals apply and no special markup is needed for AI features. — [pixelmojo quoting Google](https://www.pixelmojo.io/blogs/google-says-you-dont-need-llms-txt)
- Evil Martians' 2026 review lists techniques that work for LLM visibility (server rendering, clean HTML, structured data, sitemaps) versus eight that don't. — [Evil Martians](https://evilmartians.com/chronicles/how-to-make-your-website-visible-to-llms)
- The Practical Ecommerce position is that AI bots don't need separate markdown pages and that well-structured HTML suffices. — [Practical Ecommerce](https://www.practicalecommerce.com/ai-bots-dont-need-markdown-pages)

### Inferences
These are best-practice inferences rather than vendor-documented AI requirements.
- One `<h1>` per page and a logical h2/h3 hierarchy. Use `<main>`, `<article>`, `<nav>`, `<header>` and `<footer>` so boilerplate can be stripped.
- Use real `<table>` elements with `<th>` for prices, opening hours and specs, not images or CSS grids of divs.
- Write descriptive `alt` text, and caption key images. Prices in images are invisible.
- Self-referencing `rel=canonical` on every page. Use `hreflang` pairs for multi-language sites. Use consistent NAP (name, address, phone) in text and in `LocalBusiness` JSON-LD.
- Keep important content (prices, service areas, FAQs, policies) out of logins, cookie walls that block content, full-screen modals, "click to reveal" accordions that load via AJAX, and iframes (e.g., third-party booking widgets with no fallback text).
- Publish an HTML version of anything important that currently lives only in a PDF (menus, price lists, brochures). PDFs are parseable by some bots but harder to chunk, date and link to.
- For speed, server TTFB under about 600ms and small HTML payloads. Avoid 3xx chains and soft-404s. Return correct HTTP status codes, because bots that hit 403/429/5xx drop the page.

### Gaps
- No vendor-published timeout or size limits for GPTBot, Claude-User or Perplexity-User fetches were found. No study quantifying page speed vs AI citation probability was found in this session.

---

## 7. Agent-readiness: NLWeb, MCP, WebMCP, agents.json, commerce protocols, platform features, forms and CAPTCHAs

### Takeaway
As of Dec 2026, the agent layer is real but early and fragmented.
- **Real and adopted:** Schema.org JSON-LD; MCP as a protocol (WordPress/WooCommerce, Wix and Webflow ship MCP servers); Shopify Agentic Storefronts with UCP; Cloudflare/Web Bot Auth agent identity.
- **Experimental:** WebMCP (Chrome/Edge origin trial, not on by default); NLWeb (flat adoption).
- **Retired or changed:** OpenAI Instant Checkout (ended March 2026); ChatGPT agent mode (removed Aug 2026, replaced by ChatGPT Work with a cloud browser).

For a non-Shopify SMB, the practical move is to make the existing human forms and booking flows agent-operable and to expose machine-readable offers. Building custom protocol endpoints is not the priority.

### Cited Findings
**WebMCP**
- WebMCP (`navigator.modelContext`) is a draft from the W3C **Web Machine Learning Community Group**. The spec says it is not a W3C Standard and not on the Standards Track. Chrome's origin trial started in **Chrome 149 (announced 9 June 2026)** and was extended to Chrome 162 (early 2027). Edge also runs an origin trial (start version disputed: 150 vs 153). Firefox and Safari have "No signal". No browser enables it by default. — [richdevtools.com](https://richdevtools.com/articles/web/webmcp-origin-trial); [missiongrowth.io Nov 2026](https://missiongrowth.io/blog/webmcp); [DEV Community compatibility](https://dev.to/ai-agent-economy/webmcp-in-2026-which-browsers-support-navigatormodelcontext-complete-compatibility-status-1oe4)
- Adoption: sites deploy it and it is readable, but "almost nobody calls the tools". — [tobira.ai](https://blog.tobira.ai/webmcp-adoption-2026/)
- Google's Mueller reportedly framed WebMCP, not llms.txt, as the priority for agents. — [TechWyse](https://www.techwyse.com/news/ai-search/google-john-mueller-llms-txt-speculative-webmcp-ai-agents)

**NLWeb (Microsoft)**
- NLWeb launched in 2025. Each instance is an MCP server with `/ask` and `/mcp` endpoints, and it relies on Schema.org data. Early adopters include Shopify, TripAdvisor, Eventbrite, Hearst and O'Reilly. Adoption "flattened" and stayed flat into mid-2026 as agents standardised on MCP directly. The repo has about 6.3K stars. A W3C Community Group launched Oct 2025. — [presenc.ai](https://presenc.ai/research/nlweb-adoption-2026); [Wikipedia: NLWeb](https://en.wikipedia.org/wiki/NLWeb); [genready.ai](https://genready.ai/blog/what-is-nlweb-and-should-your-site-implement-it)
- For a small B2B site, strong Schema.org markup captures most of the benefit today. — [genready.ai](https://genready.ai/blog/what-is-nlweb-and-should-your-site-implement-it)

**MCP on CMS platforms**
- **WordPress/WooCommerce:** MCP shipped with WordPress 6.9 and WooCommerce 10.3 via the MCP Adapter. WooCommerce 11.3 removed the old endpoint. It is described as a developer preview, merchant-side. Agents paying with Stripe Link can buy from WooPayments/Stripe-for-WooCommerce stores. — [clinkbill.com](https://clinkbill.com/blog/agentic-commerce-merchant-stack-cms); [asyntai.com Aug 2026](https://asyntai.com/ai-agent-ready-platforms/)
- **Wix:** Site MCP and llms.txt are reportedly on every site. Wix's MCP server (2025) covers eCommerce, Bookings, Payments, CRM and CMS. — [asyntai.com](https://asyntai.com/ai-agent-ready-platforms/); [clinkbill.com](https://clinkbill.com/blog/agentic-commerce-merchant-stack-cms)
- **Webflow:** MCP 2.0 launched 21 July 2026, free for all users, and MCP 2.1 followed on 21 Sept 2026. These are mainly for building and editing sites, not for visitor agents. — [vezadigital.com](https://www.vezadigital.com/post/framer-mcp-vs-webflow-mcp); [seative.agency](https://www.seative.agency/blog/whats-webflow-ai-site-builder)
- Most platform MCP servers are **admin/build-side** tools (the site owner's AI edits the site). They are not public endpoints for shoppers' agents. — inference from [vezadigital.com](https://www.vezadigital.com/post/framer-mcp-vs-webflow-mcp) and [clinkbill.com](https://clinkbill.com/blog/agentic-commerce-merchant-stack-cms)

**Commerce protocols**
- **ACP (OpenAI + Stripe):** launched Sept 2025. OpenAI **ended Instant Checkout in March 2026**, about six months after launch, with about a dozen live Shopify merchants. The protocol itself continues. — [digitalapplied.com](https://www.digitalapplied.com/blog/agentic-commerce-standards-ucp-acp-ap2-2026-merchant-guide); [honeyb.ai](https://www.honeyb.ai/blog/agentic-commerce-protocols)
- **UCP (Universal Commerce Protocol, Google + Shopify):** announced Jan 2026 at NRF with 20+ partners (Walmart, Target, Etsy). There were 8,000+ verified UCP stores by mid-June 2026, about 99% on Shopify (per a third-party UCP Checker, not an official count). Shopify **Agentic Storefronts** went live for US merchants in March 2026, and agent access became self-serve in June 2026. One guide says Shopify is the only major SaaS commerce platform with live, documented multi-channel agentic storefront enablement as of Sept 2026. — [universalcommerceprotocol.fr](https://universalcommerceprotocol.fr/en/google-shopify-ucp/); [ecorpit.com](https://ecorpit.com/ucp-acp-ap2-agentic-commerce-standards-merchant-guide-2026/); [asyntai.com](https://asyntai.com/ai-agent-ready-platforms/)
- **AP2 (Agent Payments Protocol, Google):** this is the authorisation and mandate layer. It was moved to the **FIDO Alliance** in spring 2026 (date conflict: 28 April vs 26 May 2026) and adds pre-authorised "human-not-present" purchases. The protocols are layered: AP2 handles trust, ACP/UCP handle checkout, Visa/Mastercard handle the rails, and x402 handles micropayments. — [honeyb.ai](https://www.honeyb.ai/blog/agentic-commerce-protocols); [entitled.bananaforscale.biz](https://entitled.bananaforscale.biz/learn/acp-ucp-ap2)

**Agent identity and CAPTCHAs**
- Web Bot Auth lets agents sign requests so sites can verify them instead of relying on user-agent strings. A CAPTCHA proves a human is present, which a user's legitimate agent cannot do, so signing is the intended replacement. Amazon Bedrock AgentCore Browser signs requests automatically. — [zian.ai](https://zian.ai/web-bot-auth-signed-ai-agents/); [phoenix.studio](https://phoenix.studio/blog/ai-agents-captcha-web-2026); [coronium.io](https://www.coronium.io/blog/web-bot-auth-verifiable-ai-agents-2026)
- ChatGPT Work's cloud browser completes steps "on supported websites". — [OpenAI Help](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)

**agents.json and other manifests**
- Various "agentic web" manifests (agents.json, LLMFeed, /.well-known/mcp, terms.txt) are catalogued in community maps, but none has adoption by a major AI provider. — [wellknownmcp.org standards map Feb 2026](https://wellknownmcp.org/en/news/2026-02-15-agentic-web-standards-map-2026-complete-guide); [arXiv terms.txt proposal](https://arxiv.org/pdf/2609.11152)

### Inferences
**Real and actionable now for SMBs (Dec 2026):**
1. Schema.org JSON-LD (`LocalBusiness`/`Organization`, `Service`, `Product` + `Offer` with `price`, `priceCurrency`, `availability`, `OpeningHoursSpecification`, `FAQPage` content in HTML).
2. Forms that a browser agent can operate. That means:
   - a real `<form>` with `<label for>`, `name` and `autocomplete` attributes and correct `type`s (`email`, `tel`, `date`);
   - visible prices and plain-text confirmation pages;
   - stable URLs per service or product;
   - no hover-only or canvas-only controls;
   - a public `mailto:`/`tel:` fallback.
3. Bot protection that verifies signed or verified agents instead of throwing CAPTCHAs on every submit. Use invisible challenges (Turnstile, reCAPTCHA v3) or rate-limiting and honeypots rather than image CAPTCHAs on enquiry forms.
4. Shopify merchants get UCP and Agentic Storefronts "for free". They should enable agentic channels and keep product feeds (Google Merchant Center) accurate.
5. Booking via mainstream platforms (Wix Bookings, Calendly, Square and others) that themselves expose structured or APIs is safer than custom JS widgets.

**Speculative or not worth building for most SMBs yet:** a public NLWeb or MCP server, WebMCP tool registration (origin trial only), agents.json, and direct ACP integration (Instant Checkout is dead). A WebMCP or MCP endpoint is reasonable only for SMBs whose product is a quote or booking engine and who have developer capacity, and should be treated as an experiment.

### Gaps
- No primary-source confirmation (Shopify, Google, FIDO, OpenAI) for the protocol dates and counts. No data on how often agents actually complete bookings or enquiries on SMB sites. No vendor documentation on how the ChatGPT Work cloud browser handles CAPTCHAs or forms. No Google statement found on whether Google-Agent signs requests (one source mentions a "Google-Agent identity standard": [newclawtimes](https://newclawtimes.com/articles/google-agent-cryptographic-identity-standard-project-mariner/), unverified).

---

## 8. Hidden machine-only content and cloaking risk; legitimate machine-facing files

### Takeaway
Serving bots different content from humans (UA-sniffed pages, hidden text, separate "AI-only" pages with claims not on the human site) is cloaking under Google's spam policies, and Bing's Fabrice Canel has called markdown-for-bots cloaking. Legitimate machine-facing layers are robots.txt, XML sitemaps, JSON-LD that mirrors visible content, llms.txt pointing to public pages, product/merchant feeds, RSS/JSON feeds, public APIs, and content negotiation of the *same* content at the same URL.

### Cited Findings
- Google's spam policies prohibit cloaking. One source says this applies to AI Overviews and AI Mode, and that UA-sniffing to serve markdown to AI crawlers is classed as cloaking. — [algoblueprints.com](https://algoblueprints.com/markdown-vs-html-ai-crawlers-google-warning-2026/); [DEV Community](https://dev.to/furqank729/should-you-serve-markdown-to-ai-agents-llmstxt-accept-textmarkdown-and-what-google-actually-53la)
- John Mueller reportedly called creating separate markdown pages for AI "a stupid idea". Bing's Fabrice Canel reportedly called it cloaking. These are secondhand reports, and neither Google nor Microsoft has issued formal policy specifically on markdown-for-agents. — [365iwebdesign Feb 2026](https://www.365iwebdesign.co.uk/news/2026/02/08/google-markdown-ai-stupid-idea-discovery-files/); [automaticbacklinks.com](https://www.automaticbacklinks.com/blog/why-googles-mueller-thinks-serving-markdown-for-bots-is-a-bad-idea-and-what-that-means-for-developers-7179/)
- One view is that content negotiation (`Accept: text/markdown`) of equivalent content at the same URL doesn't violate cloaking policy. This is one blog's opinion, not Google's. Cloudflare's "Markdown for Agents" works this way. — [ekamoira.com](https://www.ekamoira.com/blog/how-to-serve-markdown-to-ai-crawlers-content-negotiation-token-economics-guide); [almcorp.com](https://almcorp.com/blog/cloudflare-markdown-for-agents-complete-guide/)
- Google "has not issued any policy against supplementary AI discovery files" (llms.txt etc.). — [DEV Community](https://dev.to/furqank729/should-you-serve-markdown-to-ai-agents-llmstxt-accept-textmarkdown-and-what-google-actually-53la)
- The "ads for AI agents" episode (TIME's markdown served to agents) shows publishers experimenting with agent-only variants, which is a cautionary tale for divergence. — [sunilpratapsingh.com](https://sunilpratapsingh.com/guides/geo/ads-for-ai-agents-time-markdown)
- Academic work shows "data-void" exploits in web-searching LLMs: hidden or niche pages can manipulate answers, which is why vendors are hostile to bot-only content. — [arXiv 2610.30365](https://arxiv.org/pdf/2610.30365)

### Inferences
- **Rule of thumb:** every fact in a machine-facing file must also be visible to humans on a public page. Don't hide text with CSS for bots, and don't create noindex "AI pages" full of claims not on the site.
- JSON-LD whose values don't match visible content (fake ratings, prices) also risks structured-data manual actions. That is long-standing Google policy, not re-verified here.

### Gaps
- Could not read Google's current spam policy text directly to confirm any 2026 AI-specific wording.

---

## 9. Verifying that an AI bot actually visited

### Takeaway
User-agent strings are trivially spoofed. Verify by matching the source IP against the vendor's published JSON IP list, or by reverse DNS followed by forward DNS confirmation (Googlebot, Bingbot, Applebot, CCBot). Use raw server or CDN logs, because JS analytics (GA4) never sees non-rendering bots.

### Cited Findings
- Published IP lists:
  - OpenAI: openai.com/gptbot.json, /searchbot.json and /chatgpt-user.json ([OpenAI bots page via search](https://developers.openai.com/api/docs/bots)).
  - Anthropic: claude.com/crawling/bots.json ([Anthropic Help Center](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)).
  - Google: a user-triggered-agents.json list covers Google-Agent and other user-triggered fetchers ([TollBit](https://tollbit.com/blog/google-agent-robots-txt/)).
  - Common Crawl: index.commoncrawl.org/ccbot.json plus rDNS `*.crawl.commoncrawl.org` ([ip-trackers.com](https://www.ip-trackers.com/blog/ai-company-ip-ranges)).
  - Applebot: IP list plus DNS ([joinmassive.com](https://www.joinmassive.com/blog/ai-crawler-list)).
- Opt-out tokens (Google-Extended, Applebot-Extended) are not crawlers and never appear in logs. — [nohacks.co](https://nohacks.co/blog/ai-user-agents); [aiola.app](https://aiola.app/crawlers/applebot-extended)
- OpenAI describes a robots.txt marker that appears in the UA when its crawler fetches robots.txt. — [OpenAI bots page via search](https://developers.openai.com/api/docs/bots)
- An open-source tool (codevibe-technology/ai-bot-access) tests robots.txt plus a real request per bot UA, verifies bot IPs and builds access-log reports. — [GitHub](https://github.com/codevibe-technology/ai-bot-access)
- Cloudflare AI Crawl Control and the Bing AI Performance report give dashboard-level evidence of crawls and citations respectively. — [built2winweb.com](https://built2winweb.com/blog/cloudflare-ai-crawl-control/); [CXL](https://cxl.com/blog/bing-ai-visibility-tracking-webmaster-tools/)
- Research on fingerprinting autonomous web agents and on canary tokens to identify AI scrapers shows that undeclared agents exist and that UA-only analysis undercounts them. — [arXiv 2606.20910](https://arxiv.org/pdf/2606.20910); [arXiv 2605.13706](https://arxiv.org/pdf/2605.13706)

### Inferences
- **Log query example:**
  ```bash
  grep -Ei "GPTBot|OAI-SearchBot|ChatGPT-User|ClaudeBot|Claude-SearchBot|Claude-User|PerplexityBot|Perplexity-User|Google-Agent|Bingbot|Applebot|meta-external|CCBot" access.log | awk '{print $1, $9, $7}'
  ```
  Then check each IP against the vendor JSON lists, or run `host <ip>` followed by `host <hostname>` for rDNS bots.
- Look specifically for status 403/429/503 or challenge pages served to these UAs. That is the signature of CDN or WAF blocking.
- On static hosts without logs (GitHub Pages, some Wix/Webflow plans), use the Cloudflare proxy analytics or Vercel/Netlify log drains, or rely on GSC crawl stats, BWT and the Bing AI Performance report.
- For AI referral traffic, use GA4 or server referrers: chatgpt.com, perplexity.ai, claude.ai, copilot.microsoft.com, gemini.google.com. ChatGPT appends `utm_source=chatgpt.com` to many links (known pre-2026 behaviour, not re-verified here).

### Gaps
- Perplexity and Meta IP list URLs were not confirmed. Google's exact JSON file paths (googlebot.json, special-crawlers.json, user-triggered-fetchers.json, user-triggered-agents.json) were not confirmed against developers.google.com.

---

## 10. Concrete developer checklist and example snippets

### Takeaway
In priority order: (1) don't block (robots, CDN, WAF); (2) server-render everything important; (3) structured data that mirrors visible content; (4) sitemaps, GSC and BWT with IndexNow; (5) agent-operable forms and booking; (6) optional llms.txt; (7) verify with logs.

### Cited Findings
- The basis for each item is cited in Sections 1–9 above. The robots.txt directives for ClaudeBot and Crawl-delay come from [Anthropic Help Center](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler). The OAI-SearchBot vs GPTBot split comes from [OpenAI bots page](https://developers.openai.com/api/docs/bots). The Cloudflare "Disallow AI Training" vs "Block" distinction comes from [SEJ](https://www.searchenginejournal.com/cloudflare-lets-sites-disallow-ai-training-without-blocking-googlebot/589559/). The llms.txt format comes from [parallel.ai summary of llmstxt.org](https://parallel.ai/ai/learn/llms-txt).

### Inferences

#### Checklist

**A. Access, before anything else**
- [ ] robots.txt allows the search and user agents: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Googlebot, Bingbot, Applebot, DuckAssistBot.
- [ ] Decide on training bots: GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent. The default recommendation for SMBs seeking visibility is to allow them. Be careful with Google-Extended because it reportedly affects Gemini grounding.
- [ ] Cloudflare: AI Crawl Control → Search = Allow, Agent = Allow. Training = Allow or "Disallow AI Training", **never "Block"**, which also blocks Googlebot, Bingbot and Applebot. Check Bot Fight Mode, custom WAF rules and Managed robots.txt (deprecated).
- [ ] Other WAF, host and plugin bot protection (Wordfence, Sucuri, host "AI bot blocking", Vercel/Netlify firewalls) is not returning 403/429 to these UAs.
- [ ] Test with `curl -A "<UA>" -I https://site/` for each UA, expecting 200. Remember that real verification uses IPs.

**B. Rendering**
- [ ] Every indexable URL returns the full content in the initial HTML (SSR, SSG or prerender). Test with `curl` or view-source.
- [ ] JSON-LD, meta tags and canonical are present in the server HTML, not injected by GTM or client JS.
- [ ] No client-only routes (hash routing `#/`). Each page or service has its own crawlable URL with `<a href>` links.

**C. Understanding**
- [ ] One `<h1>` and a logical heading hierarchy. Use semantic landmarks (`main`, `nav`, `article`).
- [ ] Prices, hours, service areas and FAQs are in text or HTML tables (not images or PDFs only). Write descriptive alt text.
- [ ] JSON-LD for `LocalBusiness` (or a subtype), `Organization`, `Service`/`Product` with `Offer` (`price`, `priceCurrency`, `availability`), `OpeningHoursSpecification`, and `sameAs` profile links. All values must match the visible content.
- [ ] Self-referencing canonical and hreflang pairs where multilingual. NAP is consistent with the Google Business Profile and Bing Places.
- [ ] Important information is not behind a login, interstitial or cookie wall. Content is not in third-party iframes without fallback text.
- [ ] Fast TTFB, no redirect chains, correct 404/410 handling.

**D. Discovery**
- [ ] `/sitemap.xml` with accurate `lastmod`, referenced in robots.txt.
- [ ] Google Search Console: domain property verified, sitemap submitted, URL Inspection live test confirms rendered content.
- [ ] Bing Webmaster Tools: verified (import from GSC), sitemap submitted, AI Performance report checked.
- [ ] IndexNow key file at the root, with pings on publish or update (via plugin, Cloudflare Crawler Hints or a deploy hook).

**E. Agent actions**
- [ ] Enquiry, quote and booking forms use semantic `<form>`, `<label for>`, `name`/`autocomplete` attributes and native inputs. Success and error states appear in text. There is a stable confirmation URL.
- [ ] No hard image CAPTCHA on first submit. Prefer Turnstile, reCAPTCHA v3, honeypots and rate limits. Allow verified or signed agents.
- [ ] Phone, email and address are visible as text (`tel:`/`mailto:` links).
- [ ] E-commerce: accurate product feed (Google Merchant Center). On Shopify, enable Agentic Storefronts/UCP channels. On WooCommerce, keep WooPayments/Stripe current (Link agent payments).
- [ ] Optional/experimental: WebMCP tools (origin trial), an MCP or NLWeb endpoint, Cloudflare Markdown for Agents.

**F. Optional files**
- [ ] `/llms.txt` linking to the key public pages (cheap; no proven effect).
- [ ] RSS/Atom or JSON feed for blog and news. Public price list as an HTML page.

**G. Verify**
- [ ] Monthly log review for AI UAs, with IP verification against the vendor JSON lists. Watch for 4xx/5xx served to bots.
- [ ] Track AI referrals (chatgpt.com, perplexity.ai, claude.ai, copilot.microsoft.com, gemini.google.com) in analytics.

#### Example robots.txt (visibility-first SMB, Dec 2026)
```txt
# Search / answer-engine indexing: allow
User-agent: OAI-SearchBot
User-agent: Claude-SearchBot
User-agent: PerplexityBot
User-agent: Googlebot
User-agent: Bingbot
User-agent: Applebot
User-agent: DuckAssistBot
Allow: /

# User-triggered fetchers (often ignore robots.txt anyway): allow explicitly
User-agent: ChatGPT-User
User-agent: Claude-User
User-agent: Perplexity-User
User-agent: Meta-ExternalFetcher
Allow: /

# Training crawlers: allowed here (business choice).
# To opt out of training while staying visible, change "Allow: /" to "Disallow: /"
# for this group. Think twice about Google-Extended: reportedly also controls Gemini grounding.
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: CCBot
User-agent: Meta-ExternalAgent
User-agent: Applebot-Extended
User-agent: Google-Extended
Allow: /

# Everyone else
User-agent: *
Disallow: /cart
Disallow: /checkout
Disallow: /account
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://www.example.com/sitemap.xml
```
Notes:
- Grouping several `User-agent` lines over one rule set is valid under RFC 9309.
- A crawler obeys only the most specific group matching it. A bot named in its own group ignores the `*` group, so repeat any Disallows there if needed.
- Don't Disallow CSS/JS that Googlebot needs for rendering.

#### Example llms.txt
```markdown
# Example Plumbing Ltd

> Family-run plumbing and heating company serving Leeds and West Yorkshire since 2009. Gas Safe registered (#123456). Emergency call-outs 24/7. Fixed-price quotes.

Opening hours: Mon–Fri 08:00–18:00, Sat 09:00–13:00; emergencies 24/7. Phone: +44 113 000 0000. Email: hello@example.com.

## Services
- [Boiler installation](https://www.example.com/boiler-installation): new combi and system boilers, prices from £1,950 incl. VAT
- [Boiler repair & servicing](https://www.example.com/boiler-repair): annual service £89
- [Emergency plumbing](https://www.example.com/emergency-plumber): call-out fee £95, 2-hour response in Leeds

## Booking and quotes
- [Request a quote](https://www.example.com/quote): online form, reply within 1 working day
- [Book a service](https://www.example.com/book): choose a slot online

## Company
- [About us](https://www.example.com/about)
- [Service areas](https://www.example.com/areas)
- [Reviews](https://www.example.com/reviews)
- [Terms and guarantees](https://www.example.com/terms)

## Optional
- [Blog](https://www.example.com/blog)
```
Every fact in the file must also appear on the linked human-visible pages.

#### Example HTTP headers and server config
```http
# Normal HTML page
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: public, max-age=300, stale-while-revalidate=86400
Link: <https://www.example.com/services/boiler-repair>; rel="canonical"
Vary: Accept-Encoding
# (no X-Robots-Tag: noindex on production pages; check staging rules didn't leak)

# llms.txt
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Cache-Control: public, max-age=86400

# Keep PDFs out of the index if an HTML equivalent exists (optional)
X-Robots-Tag: noindex
Link: <https://www.example.com/price-list>; rel="canonical"
```
- If you do content negotiation for markdown (e.g., Cloudflare Markdown for Agents), add `Vary: Accept`. The markdown must be equivalent to the HTML at the same URL.

#### Example JSON-LD (server-rendered in `<head>`)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Plumber",
  "name": "Example Plumbing Ltd",
  "url": "https://www.example.com/",
  "telephone": "+44-113-000-0000",
  "address": {"@type": "PostalAddress", "streetAddress": "1 High St", "addressLocality": "Leeds", "postalCode": "LS1 1AA", "addressCountry": "GB"},
  "areaServed": "West Yorkshire",
  "openingHoursSpecification": [{"@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "08:00", "closes": "18:00"}],
  "makesOffer": [{"@type": "Offer", "itemOffered": {"@type": "Service", "name": "Annual boiler service"}, "price": "89.00", "priceCurrency": "GBP"}],
  "potentialAction": {"@type": "ReserveAction", "target": "https://www.example.com/book"},
  "sameAs": ["https://www.facebook.com/example", "https://www.google.com/maps?cid=000"]
}
</script>
```

#### Example agent-friendly form
```html
<form action="/quote" method="post">
  <label for="name">Full name</label>
  <input id="name" name="name" autocomplete="name" required>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="email" required>
  <label for="service">Service</label>
  <select id="service" name="service"><option>Boiler repair</option><option>Boiler installation</option></select>
  <label for="date">Preferred date</label>
  <input id="date" name="date" type="date">
  <input type="text" name="company_website" hidden tabindex="-1" autocomplete="off"> <!-- honeypot -->
  <button type="submit">Request quote</button>
</form>
```
Post-submit, redirect to `/quote/thanks` with a plain-text confirmation and reference number.

#### IndexNow ping (deploy hook)
```bash
curl -X POST "https://api.indexnow.org/indexnow" -H "Content-Type: application/json; charset=utf-8" \
  -d '{"host":"www.example.com","key":"<key>","keyLocation":"https://www.example.com/<key>.txt","urlList":["https://www.example.com/boiler-repair"]}'
```

### Gaps
- The snippets are synthesised from cited findings plus standard robots.txt (RFC 9309), Schema.org and IndexNow conventions. They were not validated against each vendor's current documentation in this session because of the network restrictions noted at the top.
- The `DuckAssistBot` UA is included from general knowledge and was not verified in this session.
