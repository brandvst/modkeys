# On-site Content Strategy for AI Citation and Recommendation (GEO / AEO / LLM SEO), as of December 2026

Method note (read first): Research was done on 2026-12-04. Full-page fetches were blocked in this environment for most key hosts (developers.google.com, ahrefs.com, seerinteractive.com, arxiv.org), so most findings below come from search-engine summaries of those pages rather than from reading the full text. Figures should be checked against the primary page before they are quoted as exact numbers. Almost all large "AI citation" studies come from SEO or GEO tool vendors (Ahrefs, Semrush, SE Ranking, Seer, Profound, Peec, BrightLocal and others). These vendors sell visibility tracking, so they have an interest in AI visibility looking measurable and actionable. The studies are correlational, and their samples, platforms and dates differ.

---

## 1. What do studies show increases inclusion/citation in AI answers?

### Takeaway
The best-supported levers are off-site and SEO-type signals: ranking well in organic search, brand web mentions, referring domains, and presence on review and community sites. On-page "GEO" edits help at the margin. These edits are adding statistics, quotations, cited sources, clear definitive statements and tables. The academic evidence for those edits (Princeton/IIT GEO paper) comes from a controlled benchmark, not from field results for small businesses.

### Cited Findings
**Academic (Princeton/IIT Delhi GEO paper: Aggarwal et al., KDD 2024, arXiv 2311.09735)**
- The paper claims GEO methods can boost visibility "by up to 40%" in generative engine responses. 40% is the best case across the tested methods, not an average. The authors built GEO-bench, a benchmark of 10,000 queries across diverse domains. — [arXiv abstract](https://arxiv.org/abs/2311.09735); [arXiv HTML v2](https://arxiv.org/html/2311.09735v2)
- The methods that performed best were Cite Sources, Quotation Addition and Statistics Addition. On Perplexity.ai, Quotation Addition gave about +22% on Position-Adjusted Word Count, and Statistics Addition gave about +37% on Subjective Impression. — [Search Engine Land coverage](https://searchengineland.com/generative-engine-optimization-framework-introduced-research-paper-435855); [arXiv PDF](https://arxiv.org/pdf/2311.09735)
- Keyword stuffing did not help. In the per-method table it scored slightly below baseline on Position-Adjusted Word Count (17.7 vs 19.3), and one write-up reports it as about 10% worse than baseline on Perplexity. — [arXiv HTML v2](https://arxiv.org/html/2311.09735v2); [AirOps summary](https://www.airops.com/blog/geo-tactics-citation-lift)
- The authors report that effectiveness "depends on the domain of the query". The Perplexity test used only a 200-example subset with the sources supplied as uploaded files, so it does not reproduce live retrieval. — [arXiv](https://arxiv.org/abs/2311.09735); [Search Engine Land](https://searchengineland.com/generative-engine-optimization-framework-introduced-research-paper-435855)
- Several secondary blogs overstate the paper. Some describe a flat "40% boost" or say keyword stuffing has "zero effect". Treat those claims as inflated. — [Indie Hackers example](https://www.indiehackers.com/post/quotes-and-statistics-move-ai-citations-keyword-density-actively-hurts-0f38d93bae); [DEV example](https://dev.to/robozillaai/what-the-princeton-geo-study-proves-about-getting-your-small-business-cited-by-chatgpt-perplexity-39a5)

**Off-site and brand signals (vendor studies)**
- Ahrefs studied 75,000 brands (May 2025) using Spearman correlation with AI Overview brand mentions:
  - Branded web mentions correlated most strongly (0.664), followed by branded anchors (0.527) and branded search volume (0.392).
  - Backlinks correlated at about 0.218 and referring domains at about 0.295.
  - Branded paid search correlated at about 0.2.
  - Brands in the top quartile for web mentions averaged 169 AI Overview mentions, against 14 for the next quartile.
  - 26% of brands had zero AI Overview mentions.
  - The authors caution that correlation does not equal causation. — [Ahrefs](https://ahrefs.com/blog/ai-overview-brand-correlation/)
- SE Ranking studied ChatGPT citations across 129,000 domains, 216,524 pages and 20 niches:
  - Referring domains was the strongest predictor of citation. There was a threshold effect at about 32,000 referring domains, where average citations rose from 2.9 to 5.6.
  - Articles over 2,900 words averaged 5.1 citations, against 3.2 for articles under 800 words.
  - Traffic correlated with citations only above about 190,000 monthly visitors.
  - Domains with very high Reddit and Quora mention counts averaged 7 citations, against 1.8 for domains with minimal activity.
  - Listings on multiple review platforms were associated with more citations.
  - llms.txt "doesn't matter".
  - SE Ranking did not disclose the ChatGPT version or the timeframe. — [SE Ranking](https://seranking.com/blog/chatgpt-citation-factors/); [Search Engine Journal coverage](https://www.searchenginejournal.com/new-data-top-factors-influencing-chatgpt-citations/561954/)

**Ranking correlation (2026 studies)**
- Studies from 2026 (Geekytech, about 11,000 citations; and a 193,507-answer study covered alongside it) found:
  - Domains in Google's top 3 were more likely to be cited by ChatGPT, Gemini and AI Overviews, but a top ranking did not guarantee a citation.
  - AI Overviews cited about 24% of the pages in Google's top 10 for the question, AI Mode about 17% and ChatGPT about 7%.
  - Product pages were the most-cited page type. ChatGPT leaned toward product and profile pages, and AI Overviews toward articles.
  - Pages cited by ChatGPT or Gemini were about 3 times as likely to carry FAQPage schema. The study says this does not prove causation.
  - The search snippets did not make clear which of the two linked pages reported which figure. — [Geekytech AI Citation Study 2026](https://www.geekytech.co.uk/resources-tools/ai-citation-study-2026/); [TJ Robertson 2026 AI Citation Study](https://tjrobertson.com/ai-citation-study/)
- An Ahrefs analysis of 118,931 ChatGPT fan-out queries found that only about 16.6% of the results ChatGPT chose also appeared in Google's results for the same queries. This suggests ChatGPT re-ranks results from a hybrid of sources, so a good Google ranking is helpful but not sufficient for ChatGPT. — [Ahrefs](https://ahrefs.com/blog/is-chatgpt-really-powered-by-google/)

**Domain concentration**
- An aggregation of six studies (more than 680 million citations, August 2024 to April 2026) puts Reddit, Wikipedia, YouTube, LinkedIn and Forbes at the top, with roughly 68% of citations. — [Everything-PR index](https://everything-pr.com/ai-platform-citation-source-index-2026)
- Pew Research found Wikipedia, YouTube and Reddit were the most-cited sources in AI summaries, with government sources at 6% (versus 2% in standard results), as summarized by Frase. — [Frase](https://www.frase.io/blog/which-ai-engines-cite-which-sources)
- In Babel42's 257-question test, YouTube appeared in 76% of AI Overview answers and in 0% of ChatGPT answers. Platforms differ sharply in where they source answers. — [Babel42](https://babel42.io/research/ai-assistants-citations-2026)
- Ahrefs reports that 67% of ChatGPT's top 1,000 cited pages are "off-limits to marketers", meaning they are pages such as Wikipedia and reference sites that a business cannot place content on. — [Ahrefs](https://ahrefs.com/blog/chatgpts-most-cited-pages/)

**Google's official position**
- Google's "AI features and your website" page says SEO best practices remain relevant. It says there are no additional requirements or special optimizations for appearing in AI Overviews or AI Mode. A page only needs to be indexed and eligible to show with a snippet. — [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features)

### Inferences
- For an SMB, the biggest wins are probably classic ones: be indexable, rank for local and service queries, and be mentioned on third-party sites (press, directories, review sites, Reddit, YouTube). On-page GEO edits then raise the odds that a retrieved page gets quoted.
- Adding verifiable statistics, named-source quotes and citations to service pages costs little and is supported by both the academic paper and vendor correlations. Fabricated or unsourced numbers would be a trust risk.

### Gaps
- No peer-reviewed field study shows causal citation lift for real SMB sites. The GEO paper is a benchmark study.
- Profound, BrightEdge and Semrush 2026 datasets were not reached directly because fetches were blocked. The figures above come from other vendors.

---

## 2. How AI search "query fan-out" works and what it means for covering sub-questions

### Takeaway
Google (AI Overviews and AI Mode) and ChatGPT split a prompt into several related sub-searches and assemble the answer from pages that answer the sub-questions. A page that cleanly answers the likely follow-up questions has more chances to be retrieved. Google warns against creating a separate page for every query variation.

### Cited Findings
- Google says AI Overviews and AI Mode may run multiple related searches across subtopics and data sources ("query fan-out") to build a response. Its AI optimization guide defines fan-out as concurrent related queries generated by the model. — [Google: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features); [Google: Optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- Google's guide emphasizes unique, useful content over creating separate pages for each query variation. It discourages pages made mainly to manipulate rankings. — [Google AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- Google's guide includes a mythbusting section. It says special files such as llms.txt and special markup are not needed for its AI features. — [Search Engine Journal on Google's llms.txt guidance](https://www.searchenginejournal.com/googles-llms-txt-guidance-depends-on-which-product-you-ask/575431/)
- Ahrefs studied 66.6 million logged-out ChatGPT responses (described as 15 million queries in the article title):
  - Only about 14.4% of responses triggered a web search.
  - Responses that searched ran about 1.6 fan-out queries on average.
  - Many answers therefore come from the model's training data, not live retrieval. — [Ahrefs: How ChatGPT does query fan-out](https://ahrefs.com/blog/query-fan-out-chatgpt/)
- Evidence on how much ChatGPT relies on Bing conflicts:
  - Ahrefs suggests a hybrid of Google SERPs, Bing SERPs, OpenAI's own index and third-party APIs.
  - A RESONEO analysis argues OpenAI now runs its own index, with only about 1.5% overlap with Bing's top 20.
  - A LinkedIn analysis reports Bing overlap falling from 26% to 8% during 2025.
  - None of these comes from OpenAI. — [Ahrefs](https://ahrefs.com/blog/is-chatgpt-really-powered-by-google/); [Search Engine Land: ChatGPT retrieval stack](https://searchengineland.com/chatgpt-retrieval-stack-index-cache-pages-485036)
- Gary Illyes of Google said ranking in AI Overviews needs only "normal SEO". This was reported second-hand. — [Search Engine Land](https://searchengineland.com/google-says-normal-seo-works-for-ranking-in-ai-overviews-and-llms-txt-wont-be-used-459422)

### Inferences
- Practical pattern: one strong page per service or intent, for example "Car loans for boda-boda riders in Kampala". Each page should have H2/H3 sections for the predictable follow-ups: eligibility, documents needed, interest rate range, repayment period, how long approval takes, branches, and how it compares with alternatives. Thin pages for each follow-up question are not the pattern.
- About 6 in 7 ChatGPT prompts get no web search, so being present in training data matters too. That presence comes from long-standing, widely mentioned web content, which links this question back to brand mentions (Question 1).
- Bing Webmaster Tools and IndexNow submission is low-cost insurance, given that Bing may still feed Copilot and partly ChatGPT. That part is an inference; Microsoft's documentation was not reviewed here.

### Gaps
- No official OpenAI or Perplexity documentation on source selection was found. Microsoft statements on Copilot source selection were not retrieved.

---

## 3. Page structure that is easy to extract

### Takeaway
There is good correlational evidence that ChatGPT cites content near the top of pages, cites definitive and entity-rich statements, and draws on question-style headings. Tables and sequential headings correlate with citation. FAQ schema correlates with citation, but no causal link has been shown. Google says no special markup is needed.

### Cited Findings
- Kevin Indig's analysis of ChatGPT citations (Growth Memo, February 2026; dataset described as 1.2 million answers with 18,012 verified citations):
  - About 44.2% of citations come from the first 30% of a page, 31.1% from the middle and 24.7% from the final third, with a drop at the footer. The model does favor Summary or Conclusion sections just before the footer.
  - Within paragraphs, 53% of citations come from the middle, 24.5% from first sentences and 22.5% from last sentences.
  - Cited content was nearly twice as likely to contain definitive language (36.2% vs 20.2%).
  - 78.4% of question-related citations came from headings.
  - Finance had the steepest ramp, with 43.7% of citations in the first 30%.
  - Secondary sources describe the sample size inconsistently. — [Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483); [Search Engine Journal](https://www.searchenginejournal.com/the-science-of-how-ai-pays-attention/561306/); [Growth Memo](https://www.growth-memo.com/i/188121887/3-entity-richness)
- An AuthorityTech roundup of 2026 studies reports two structural correlations: 40% of the top-10% cited pages include tables, versus 28.2% of the bottom half; and pages with sequential headings are about 2.8 times more likely to be cited. This is a vendor summary. — [AuthorityTech](https://authoritytech.io/blog/page-types-earn-ai-citations-research-data-2026)
- Pages cited by ChatGPT or Gemini were about 3 times as likely to have FAQPage schema, which the study says is not proof of causation. — [Geekytech](https://www.geekytech.co.uk/resources-tools/ai-citation-study-2026/)
- Pages showing real first-hand experience were cited more often in the 193,507-answer 2026 study. — [TJ Robertson](https://tjrobertson.com/ai-citation-study/)
- Google's May 2025 blog post "Top ways to ensure your content performs well in Google's AI experiences" covers several technical and content points:
  - Focus on unique, satisfying content.
  - Make sure pages are crawlable and indexable.
  - Make important content available in text form.
  - Support content with good images and video.
  - Keep structured data consistent with the visible text.
  - Keep Business Profile and Merchant Center information current. — [Google Search Central blog](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search); [Search Engine Land summary](https://searchengineland.com/google-ai-search-experiences-success-455845)
- Vercel and MERJ data show GPTBot fetches with no evidence of JavaScript execution. Content rendered only by client-side JavaScript may therefore be invisible to OpenAI's crawler. — [iPullRank citing Vercel/MERJ](https://ipullrank.com/cloaking-for-llms)

### Inferences
- Recommended page anatomy (inference from the above):
  1. A 1 to 3 sentence answer or summary at the top that states facts: what, who it is for, price or price range, where, and when.
  2. H2s phrased as the questions customers actually ask.
  3. Short self-contained sections, roughly 1 to 3 paragraphs each, that make sense if quoted alone. Name the business and place inside the section, not just "we".
  4. Tables for prices, packages, loan terms, data bundles or room types.
  5. A short summary or FAQ at the end.
  6. A named author or reviewer with credentials, where expertise matters (finance and health especially).
- Hard facts such as hours, address, phone, prices, fees and policies should be in server-rendered HTML text, not in images, PDFs or JavaScript widgets.

### Gaps
- No controlled test was found isolating the effect of answer-first formatting or of FAQ schema on citation rates. The evidence is correlational only.
- E-E-A-T author signals: no AI-citation-specific study was found. The recommendation rests on Google's general helpful-content guidance.

---

## 4. Is a blog necessary? Cadence? Does freshness matter?

### Takeaway
Freshness correlates with AI citations, most strongly for ChatGPT and AI Overviews and less for Perplexity. The 2026 evidence says updating existing key pages matters more than publishing new posts. No evidence was found that a fixed blogging cadence drives AI citations. A blog is useful as a container for question-answering and data content, not as a frequency ritual.

### Cited Findings
- Seer Interactive's 2026 study analyzed 7,683 cited pages and 47,097 citations in ChatGPT, Gemini and Perplexity from March to June 2026:
  - It concludes freshness comes from updating existing pages more than from publishing new ones.
  - Perplexity was the most forgiving platform, with about 65% of its cited pages updated within the past year. — [Seer Interactive 2026](https://www.seerinteractive.com/blog/study-content-recencys-impact-on-ai-visibility-in-2026)
- An earlier Seer study found:
  - About 71% of ChatGPT citations and about 80% of Perplexity citations were to 2023 to 2025 content.
  - AI Overviews were the most recency-biased, at about 85%.
  - Log files showed AI crawlers still fetching content from as far back as 2004.
  - Industry strongly shapes how much recency matters. — [Seer Interactive](https://www.seerinteractive.com/blog/study-ai-brand-visibility-and-content-recency)
- Ahrefs analyzed 17 million citations across 7 platforms:
  - AI assistants cite fresher content than organic search does.
  - ChatGPT was the most freshness-leaning platform. AI Overviews cited slightly older pages than organic results.
  - Freshness is one factor among many.
  - Ahrefs relays John Mueller's warning against changing publish dates without changing the content. — [Ahrefs](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/)
- Ahrefs' December 2025 study found that "recently updated" best-X lists were the most prominent page type among ChatGPT sources. — [Ahrefs best-lists study](https://ahrefs.com/de/blog/best-lists-research/)

### Inferences
- For local and service SMBs, a sensible model is a quarterly review of money pages (services, pricing, locations, FAQs) with real changes and a visible "Last updated" date. Supporting articles should answer real customer questions; a schedule of 2 to 4 posts a month is plenty for most SMBs. That cadence figure is opinion and was not tested.
- Topic ideas for local and service businesses (opinion, derived from fan-out logic):
  - Price explainers such as "How much does a weekend at a Lake Victoria resort cost in 2026?"
  - Requirements and process guides such as "Documents needed for a SACCO or microfinance loan in Uganda".
  - Comparisons such as "MTN vs Airtel data bundles for businesses".
  - Local guides such as "Things to do near Entebbe".
  - Regulation explainers covering URA, UCC and Bank of Uganda rules.
  - Seasonal content such as Christmas packages and school-fees loans.
- Updating dateModified without real changes is risky per Mueller, and it is a weak tactic.

### Gaps
- No study was found isolating dateModified schema as a factor separate from actual content change.
- No evidence was found on optimal blog cadence for AI visibility.

---

## 5. A legitimate "daily updated" section; thin AI content and spam risk

### Takeaway
Frequently changing factual content is legitimate and useful when it reflects real changes: availability, rates, offers, events, news and service status. Mass-generated pages without added value fall under Google's scaled content abuse policy, whatever tool produced them.

### Cited Findings
- Google's guidance on AI-generated content says that using generative AI to create many pages without adding value for users may violate the scaled content abuse spam policy. Danny Sullivan has said the production method (AI, automation or humans) is not what matters. — [Google: guidance on gen-AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content); [Victorious explainer](https://victorious.com/blog/scaled-content-abuse/)
- Google's March 2024 core and spam update introduced scaled content abuse, expired-domain abuse and site reputation abuse policies, aimed at "SEO-optimized junk". — [TechCrunch](https://techcrunch.com/2024/03/05/google-takes-aim-at-seo-optimized-junk-pages-and-spam-with-new-search-update)
- Google's August 2026 spam update has case studies documented by GSQI. Reports say Google's spam policies now explicitly cover AI Overviews and AI Mode, but that comes from a vendor blog, not confirmed Google wording. — [GSQI August 2026 spam update case studies](https://gsqi.com/marketing-blog/august-2026-google-spam-update-case-studies/); [PPC Land](https://ppc.land/google-spam-policies-now-officially-cover-ai-overviews-and-ai-mode-in-search)
- Site reputation abuse policy update (August 2026): Google said it would not enforce manual actions under this policy in the EEA from August 30, 2026, following a European Commission mandate. Affected site sections may instead rank independently from the rest of the site. — [Google Search Central blog](https://developers.google.com/search/blog/2026/08/update-site-reputation-policy); [Search Engine Roundtable](https://www.seroundtable.com/google-site-reputation-abuse-eea-41968.html)
- Several claims could not be verified from Google: a reported October 2026 policy addition, a May 2026 "policy tweak", and 50 to 80% traffic losses for AI-page sites. All come from low-quality or vendor sources. — [Keywords Everywhere](https://keywordseverywhere.com/news/google-algorithm-updates/ai-slop/); [NoGood](https://nogood.io/blog/google-ai-slop/)
- Google advises keeping Business Profile and Merchant Center data current for AI experiences. — [Google Search Central blog May 2025](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search)

### Inferences
- Legitimate "daily" or frequent sections:
  - Resort: room availability and seasonal rates, events calendar, menu of the day.
  - Microfinance: current loan rates and fees, plus branch hours.
  - Telecom: bundle prices and network or outage status.
  - Agency: news and announcements, or a "this week in Uganda digital" roundup with real commentary.
- Each update should be a structured fact change on a stable URL, not a new thin page every day. "Daily AI-written blog posts" is the pattern Google targets.
- Freshness evidence (Question 4) favors updating stable pages, so a daily-changing rates or availability table on a canonical page fits both the evidence and the policies.

### Gaps
- No direct evidence was found that daily updates (as opposed to periodic ones) increase AI citations.

---

## 6. What should be public vs not; gating and cloaking

### Takeaway
AI systems can only cite what they can crawl. Gated, login-only, PDF-buried or JavaScript-only content is effectively invisible. Showing AI bots different content from humans is cloaking: it violates Google's policies and creates trust risk. Blocking AI training crawlers through robots.txt is a separate and sanctioned control.

### Cited Findings
- Google's guide says its generative features use publicly accessible pages and recommends crawlable content. Eligibility requires indexing and snippet eligibility. — [Google AI features](https://developers.google.com/search/docs/appearance/ai-features); [Google AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- Google's spam policies prohibit cloaking, meaning content shown to Googlebot that is not substantially equivalent to what users see. The penalty can be demotion or removal. Conductor argues that because Googlebot feeds AI Overviews and AI Mode, cloaking also endangers AI visibility. It also flags trust and attribution risk when serving different content to OpenAI, Anthropic and Perplexity crawlers. — [Conductor: AEO cloaking](https://www.conductor.com/academy/aeo-cloaking/); [BrightEdge glossary](https://www.brightedge.com/glossary/what-is-cloaking)
- iPullRank takes the minority opposing view ("cloaking for LLMs"), arguing for serving LLM agents a different response because GPTBot does not execute JavaScript. This contradicts Google's rule. — [iPullRank](https://ipullrank.com/cloaking-for-llms)
- Google says blocking Google-Extended does not affect Search rankings, so robots.txt opt-outs from AI training are distinct from cloaking. — [Playwire](https://www.playwire.com/blog/ai-scraping-vs-traditional-seo-crawling-what-publishers-need-to-know-about-blocking-ai)
- A Search Console control lets site owners opt out of generative AI Search features, and sites that opt out get no traffic or impressions from those features. A Google blog says this rolled out to all sites worldwide by August 31, 2026. That date comes from a search summary, so verify it. — [Google blog: new opportunities, control and insights](https://blog.google/products-and-platforms/products/search/new-opportunities-control-and-insights-for-website-owners/)
- Cloudflare's AI-bot blocking has reportedly interfered with crawling, and some managed WordPress hosts block AI bots by default. A site can therefore be invisible to AI without the owner knowing. — [Search Engine Journal](https://www.searchenginejournal.com/report-that-cloudflare-ai-bot-blocking-prevents-googlebot-from-indexing-sites); [Search Engine Land](https://searchengineland.com/managed-wordpress-blocking-ai-bots-476510)
- llms.txt: Google says no AI system it runs uses it. Mueller compared it to the keywords meta tag. Google's AI guide says special files are not needed. SE Ranking found no citation effect. Lighthouse checks for the file only in an experimental agentic-browsing audit. — [Search Engine Roundtable](https://www.seroundtable.com/google-llms-txt-39607.html); [Search Engine Journal](https://www.searchenginejournal.com/googles-llms-txt-guidance-depends-on-which-product-you-ask/575431/); [SE Ranking](https://seranking.com/blog/chatgpt-citation-factors/)

### Inferences
- Make public: prices or price ranges, eligibility criteria, service areas, hours, policies (cancellation, refunds, complaints), product specs, credentials and licences (for example a Bank of Uganda or UMRA licence number for microfinance), and summaries of case studies.
- Keep private (legitimately): customer data, individual quotes, internal pricing negotiations and proprietary tools. Gating whitepapers for lead generation is fine, but the gated content earns no AI citations. Publish a substantive public summary with the key stats, and gate only the full asset.
- Check the robots.txt and CDN bot settings for Googlebot, Bingbot, OAI-SearchBot/ChatGPT-User and PerplexityBot. Note that OpenAI's GPTBot (training) is separate from its search crawler. That distinction comes from general knowledge; OpenAI's documentation was not fetched in this session.

### Gaps
- Official OpenAI and Perplexity crawler documentation was not retrieved in this session.

---

## 7. Comparison / "best X for Y" listicles (including self-promotional ones)

### Takeaway
"Best X" lists are the most-cited page type in ChatGPT in several studies, and self-promotional ones do get cited. The evidence from 2026 is that the effect is shrinking. These lists help unknown brands more than known ones. AI may cite your list but recommend a competitor, and there is reputational and algorithmic risk.

### Cited Findings
- Ahrefs' December 2025 study (Glen Allsopp; 750 top-of-funnel prompts; 26,283 source URLs) found that recently updated "best X" lists were the most prominent page type in ChatGPT sources. This included lists in which the publishing brand ranked itself first. A reported figure is that "best X" listicles make up 43.8% of page types cited by ChatGPT. — [Ahrefs best-lists research](https://ahrefs.com/de/blog/best-lists-research/); [AuthorityTech roundup](https://authoritytech.io/blog/page-types-earn-ai-citations-research-data-2026)
- Ahrefs ran a follow-up experiment in July 2026 (Mateusz Makosiewicz): 34 self-promotional pages and 9,886 answers across ChatGPT, Gemini, Perplexity and Copilot.
  - The pages helped a new conference brand get mentioned.
  - They barely moved visibility for an already well-known product.
  - AI can cite your listicle but recommend someone else from it. — [Ahrefs experiment](https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/)
- Peec (March 2026, 232,000 citations) found:
  - About 11% of citations came from self-promotional listicles.
  - ChatGPT had the lowest self-promo rate at about 4%, against about 10 to 11% for Google AI Mode and Perplexity.
  - Peec advises against the tactic because of reputational and algorithmic risk. Peec is a vendor. — [Peec](https://peec.ai/blog/self-promotional-listicles-analysis-from-232k-citations)
- Seer Interactive found listicle citations in ChatGPT declining in late 2025 and early 2026 (about -2.3 percentage points; the title cites a "30% decline MoM"). — [Seer Interactive](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom)
- Search Engine Land analyzed 25,000 URLs and reported that "AI search loves listicles". — [Search Engine Land](https://searchengineland.com/ai-search-loves-listicles-what-25000-urls-reveal-about-citations-477682)
- A vendor ranking puts comparison content second (76%) after original research (82%) in AI search performance. The methodology is unclear. — [Neil Patel](https://neilpatel.com/marketing-stats/content-types-that-perform-best-in-ai-search/)

### Inferences
- For "best resorts near Kampala" or "best microfinance for small businesses in Uganda", an honest comparison page is defensible and probably useful. Such a page has these traits:
  - Clear criteria, real competitors with accurate facts, and a disclosure that you are one of the options.
  - It places you first only where you genuinely fit a named use case ("best for families", "best for conferences").
  - It includes dates and last-updated notes.
- A fake-neutral "top 10" that crowns the publisher is a trust and spam risk. It may also lead the AI to recommend competitors named in it.
- The higher-value move is getting included in third-party lists (local tourism blogs, Ugandan business media, directories), because cross-source consensus drives recommendations. Brand-mention correlation (Question 1) supports this.

### Gaps
- No East Africa-specific evidence was found on listicle citation behaviour.

---

## 8. Multilingual content (English + Luganda/Swahili) for East Africa

### Takeaway
Google expanded AI Overviews and AI Mode to Kiswahili (and 12 other African languages) in March 2026. Luganda is not among them. LLMs show a measurable bias toward citing English sources, and the bias is stronger for lower-resource languages such as Swahili. English remains the main language for AI citation in Uganda. Swahili pages add reach in Kenya and Tanzania, and Luganda content mainly serves human users and local brand signals.

### Cited Findings
- In March 2026 Google brought AI Overviews and AI Mode to 13 African languages: Kiswahili, Somali, Afrikaans, Akan, Amharic, Hausa, Kinyarwanda, Afaan Oromoo, Sesotho, Setswana, Wolof, Yorùbá and isiZulu. The first wave targeted Kenya, Nigeria, Ethiopia and Tanzania. Luganda is not listed. — [HapaKenya](https://hapakenya.com/2026/03/09/google-brings-ai-overviews-and-ai-mode-to-kiswahili-12-other-african-languages/); [Citizen Digital](https://citizen.digital/article/swahili-somali-among-13-african-languages-added-to-google-ai-search-n378586); [TechArena](https://www.techarena.co.ke/2026/03/05/google-expands-ai-search-features-13-african-languages-kiswahili-somali)
- AI Mode first launched (in English) in Kenya, Nigeria and South Africa in August 2025. — [Google Africa blog](https://blog.google/intl/en-africa/products/explore-get-answers/google-search-introducing-ai-mode-in-africa/); [AllAfrica](https://fr.allafrica.com/stories/202508220701.html)
- A multilingual RAG preprint (under review) finds models prefer to cite English documents. The preference grows when the cited document is in a lower-resource language such as Swahili or Bengali, and models sometimes trade relevance for language preference. — [arXiv 2509.13930](https://arxiv.org/pdf/2509.13930v2)
- Research capacity for African languages is limited: about 1 paper on African languages in multilingual LLM work for every 20 on global languages. Data scarcity creates quality gaps. — [African Languages Lab, arXiv 2510.05644](https://arxiv.org/html/2510.05644v1); [Lugha-Llama, arXiv 2504.06536](https://arxiv.org/pdf/2504.06536)
- Commentary notes that 13 languages out of Africa's 2,000-plus is "a beginning, not a solution". — [Business Report](https://businessreport.co.za/news/brics/2026-03-06-speaking-the-continents-languages-googles-ai-expansion-into-sub-saharan-africa)

### Inferences
- Uganda-focused businesses should make English the canonical, most complete version.
- Add Swahili versions of key pages where cross-border East African customers matter: tourism (Kenyan and Tanzanian visitors), telecom and regional services. Google AI features now answer in Kiswahili, and there is little competing Swahili content.
- Luganda pages, such as an FAQ or service summary, are good for user trust and for local voice and WhatsApp-style queries. Their AI-citation value is unproven. Implement them as properly translated pages with hreflang, not machine-translated thin copies, which risks scaled content abuse (Question 5).

### Gaps
- No study was found measuring AI citation rates for Swahili or Luganda business content.
- It is not confirmed whether Google AI Mode is officially available in Uganda as of December 2026. The sources name the Kenya, Nigeria, South Africa, Ethiopia and Tanzania waves.

---

## 9. Content formats that attract mentions/citations from others (original data, tools)

### Takeaway
Original data and benchmarks, plus tools and calculators, are the formats most associated with both AI citations and third-party mentions. The 2026 evidence shows original data gets cited mainly when it answers a recurring benchmark-style question, not just because it exists.

### Cited Findings
- One analysis of 301 AI-cited pages found that only 8 were primary research, but those 8 averaged about 11.3 citations per page versus 3.4 for other pages. Of the 90 primary-research citations, 75 clustered in one benchmark topic (cloud data warehouse benchmarks). Without that cluster, first-party research "barely registers". The conclusion is that benchmarks beat raw data. — [Search Engine Land: why most original data never gets cited](https://searchengineland.com/why-most-original-data-never-gets-cited-481676); [SEO-Day summary](https://www.seo-day.de/news/article/why-most-original-data-never-gets-cited?lang=en)
- Search Engine Land frames proprietary data as an AI citation asset. — [Search Engine Land](https://searchengineland.com/proprietary-data-ai-citation-asset-481380)
- Vendor rankings put original research first in AI search performance (82%). Another roundup claims original research earns citations at 3 to 10 times the rate of standard posts. Tool and utility pages appear among the highest-cited types; one cited figure is "51+ avg citations" per TripleDart, which could not be verified. — [Neil Patel](https://neilpatel.com/marketing-stats/content-types-that-perform-best-in-ai-search/); [AuthorityTech](https://authoritytech.io/blog/page-types-earn-ai-citations-research-data-2026)
- Local discovery is shifting to AI and depends heavily on reviews and listings:
  - BrightLocal's 2026 consumer survey: 45% of consumers use AI tools for local business recommendations, up from 6%.
  - Local Falcon: 81.3% of small businesses with 1,000+ reviews in the Google Maps top 3 are recommended, versus 18.8% with no reviews.
  - Google Business Profile is the dominant source for AI Overviews and AI Mode local answers.
  - BrightLocal's earlier work found business websites made up 58% of ChatGPT local sources.
  - A UK study found Reddit and business websites were the top two cited source types for ChatGPT local answers. — [BrightLocal (via DesignRush)](https://news.designrush.com/ai-local-business-discovery-website-strategy); [Local Falcon](https://www.localfalcon.com/research/the-state-of-local-ai-search-report); [BrightLocal AI directory sources](https://www.brightlocal.com/resources/ai-directory-sources/); [BrightLocal ChatGPT sources](https://www.brightlocal.com/learn/local-seo/uncovering-chatgpt-search-sources/); [Whito UK study](https://whito.co.uk/research/ai-citation-sources-uk-study/)
- On ChatGPT and Yelp, BrightLocal's own analyses conflict: one reports Yelp in 80% of ChatGPT answers, another finds Yelp absent. A separate August 2026 test found Yelp in none of its answers. — [BrightLocal blog](https://brightlocal.com/blog/ai-search-using-listings-sources); [Zarla AI visibility index](https://www.zarla.com/guides/ai-visibility-index)
- Long "why" and "what" content and infographics earn more referring-domain links than how-to posts. This is a backlink study, not an AI study. — [DesignRush](https://news.designrush.com/data-driven-content-marketing-statistics)

### Inferences
- SMB-scale original-data ideas for Uganda and East Africa, in the benchmark style that the evidence favours:
  - Resort: an annual "Average weekend getaway cost near Kampala/Entebbe" index, or occupancy and seasonality data.
  - Microfinance: "Average SME loan size and repayment time in Uganda" from anonymized portfolio data, or a loan repayment calculator in UGX with current rates.
  - Telecom: a data-bundle price-per-GB comparison table, or a coverage checker.
  - Agency: a "State of Ugandan SME websites / social media" survey, or a free audit tool.
- Publish each with its methodology, date, quotable headline numbers in HTML text, and a tidy table. Repeat it yearly so the same URL accumulates mentions.
- Reviews and Google Business Profile completeness are likely a bigger AI-recommendation lever for local SMBs than any blog content. That is an inference from the local studies. This area is likely covered by another researcher's off-site scope.

### Gaps
- Calculators and tools: no rigorous independent study of their AI citation rates was found, only vendor claims.
- No African or Ugandan market study of AI local recommendations was found.
