# Off-site signals that make AI assistants recommend a business: platforms, reviews, mentions, with Uganda and East Africa specifics (as of December 2026)

Research notes compiled 4 December 2026. Method note: web search worked in this session, but direct page fetches to support.google.com, ai.google.dev and searchengineland.com were blocked by the session's network policy. Many findings below come from search-result summaries of those pages, not full-page reads. Where a claim rests only on vendor or agency blogs, it is flagged. No AI vendor publishes its local-ranking formula, so "what influences AI recommendations" is mostly inferred from observational studies and expert surveys.

## 1. Where each AI assistant gets local business data

### Takeaway
Gemini, Google AI Mode and AI Overviews rely on Google Maps and Business Profile data, and Google has documented this in its Maps-grounding and Gemini help. ChatGPT's business cards now come mostly from Yelp, which signed a licensing deal with OpenAI in July 2026. The often-repeated claim that "Foursquare supplies 60-70% of ChatGPT's local results" is weakly sourced, and a 2026 test contradicts it. Copilot draws on Bing Places and the Bing index, but this claim comes from vendors rather than Microsoft documentation. Apple, Meta and Claude's data sources were not verified in this session.

### Cited Findings
- **Gemini / Google:** Google's Grounding with Google Maps documentation is quoted as saying the service "queries Google Maps for relevant information (e.g., places, reviews, photos, addresses, opening hours)". Source is a secondary quote; the direct fetch was blocked. — [Leads Now AI summary](https://leadsnow.ai/google-business-profile-ai-citations-gemini/); [Peekl](https://peekl.io/ai-visibility/guides/google-business-profile-ai-recommendations)
- Google's Gemini help is cited as saying Gemini uses public Google Maps information such as addresses, ratings and opening hours. — [doitwithyoumarketing](https://www.doitwithyoumarketing.com/post/how-gemini-and-ask-maps-read-your-business)
- Google has not said which Business Profile fields AI Mode answers read, or how much reviews count in them. — [Peekl](https://peekl.io/ai-visibility/guides/google-business-profile-ai-recommendations)
- An "~80% of AI Mode local citations come from Maps/GBP" figure, attributed to a Steady Demand study, could not be verified. — [Peekl](https://peekl.io/ai-visibility/guides/google-business-profile-ai-recommendations)
- Google's Business Profile help says local results rest mainly on relevance, distance and prominence, and that "more reviews and positive ratings can help your business's local ranking". — [Leads Now AI quoting GBP help](https://leadsnow.ai/google-business-profile-ai-citations-gemini/)
- **ChatGPT (official):** OpenAI's help page says ChatGPT may share location with "trusted third-party providers that help provide more local information, such as nearby business listings". The page does not name those providers. — [summary of OpenAI help via citeflow / surfacelocal](https://www.surfacelocal.com/blog/how-chatgpt-finds-local-businesses)
- **ChatGPT and Yelp:** Axios reported on 23 July 2026 that Yelp partnered with ChatGPT (OpenAI) to surface reviews. Yelp licenses reviews, photos and other business information to OpenAI. — [Axios](https://axios.com/2026/07/23/yelp-reviews-chatgpt-geo-partnership); [Search Engine Land](https://searchengineland.com/openai-yelp-deal-483326); [MarTech](https://martech.org/yelp-brings-reviews-and-local-leads-to-chatgpt/)
- **Steady Demand test, August 2026 (~2,880 prompts):** Yelp appeared in the structured business-card data of 95.83% of ChatGPT local responses. Foursquare domains appeared in 0.00% of visible citations, with one Foursquare citation in a 1,728-run cross-check. The businesses ChatGPT named overlapped more with Google's ranked set (7.5% mean) than with Foursquare's (5.7%). The study is self-published by a local-SEO agency. — [Steady Demand](https://www.steadydemand.com/?p=4927)
- Steady Demand traces the widely repeated "60-70% Foursquare" figure to a May 2025 study of only 50 prompts in five Spanish cities. — [Steady Demand via search summary](https://www.steadydemand.com/?p=4957). Agency blogs still repeat the 60-70% or "over 70%" figures. — [Pleiades Consultancy](https://www.pleiadesconsultancy.com/blog/foursquare-chatgpt-connection); [mediaelx](https://mediaelx.net/en/news/2270/chatgpt-shows-local-results-from-foursquare/)
- A BrightEdge analysis found Yelp in 49% of Google AI Overviews local prompts and 21% of ChatGPT local prompts. This metric differs from the Steady Demand card-presence measure. — [Steady Demand/BrightEdge via search summary](https://www.webfx.com/blog/ai/yelp-chatgpt/)
- **Copilot / Bing:** Vendors say a verified Bing Places listing controls how a location appears in Bing Search, Bing Maps and Microsoft Copilot. This is not Microsoft documentation. — [Birdeye](https://birdeye.com/blog/business-listing-on-bing); [Uberall](https://uberall.com/en-us/resources/blog/bing-business-listings)
- Bing Copilot answers now show maps and local results, including ads. — [SERoundtable](https://seroundtable.com/bing-copilot-answers-map-local-results-38964.html)
- Microsoft relaunched Bing Places for Business in October 2025. — [Bing blog](https://blogs.bing.com/search/October-2025/Introducing-the-New-Bing-Places-for-Business-Built-for-Business-Owners,-Powered-by-Research)
- **Meta AI:** Meta AI added Google and Bing search integration, which means it pulls web results rather than relying on its own business database. — [Techpoint Africa](https://techpoint.africa/news/meta-ai-enables-google-bing-searches/)

### Inferences
- For Uganda, Google Business Profile is the most important single asset. It feeds Gemini, AI Mode, AI Overviews and Google Maps, and Google is the dominant search engine there.
- The Yelp deal matters little in East Africa. Yelp has minimal coverage there, so ChatGPT's East African local answers probably lean on web search results: Bing index, Tripadvisor, Booking.com, directories, news and business websites. This was not tested in any study found.
- Bing Places is cheap insurance because it covers Copilot and, via the Bing index, possibly ChatGPT web search.

### Gaps
- No official statement was found on the data sources for Apple Intelligence/Siri local answers, presumably Apple Maps and Apple Business Connect, or for Claude. Claude's web search is widely reported to use Brave Search, but this was not verified in this session.
- Perplexity's local data partners were not verified. Earlier reports mention Yelp and Tripadvisor data, but no source was retrieved.
- Microsoft's own documentation tying Copilot to Bing Places was not found.
- No study measures AI local answers for African cities specifically.

## 2. Google Business Profile: setup, verification in Uganda, features that matter

### Takeaway
Video verification is Google's preferred method where offered. It covers storefront, service-area and hybrid businesses, so a business without a storefront can still be listed with its address hidden. No source confirms which methods Google offers in Uganda; the business sees its options in the GBP dashboard. Public Q&A was retired in December 2025 and replaced by Gemini-powered "Ask Maps", which answers from profile data, reviews and the business website.

### Cited Findings
- Video verification is available to storefront, service-area and hybrid businesses. It must be done on a phone or tablet. The video should show the location, signage and proof of management, such as business documents or invoices. Common rejections are missing signage, no proof of management and location mismatch. Google says "if your business is eligible for video verification, we recommend that you use this option", and also says live video verification may not be available for all businesses. — [Google Business Profile Help](https://support.google.com/business/answer/7107242?hl=en); [Search Engine Journal best practices](https://www.searchenginejournal.com/google-business-profile-video-verification-best-practices/518609/); [SERoundtable FAQ](https://www.seroundtable.com/google-business-profiles-video-verification-troubleshooting-faqs-35929.html)
- A rejected video can be re-recorded. If video is the only option and you cannot complete it, Google's fallback is to have an authorized employee help or to contact support. — [Google GBP Help 14271705](https://support.google.com/business/answer/14271705)
- **Q&A retirement:** Google discontinued the Q&A API on 3 November 2025 and began deprecating the public Q&A section on 3 December 2025, replacing it with Gemini-powered "Ask Maps". Old Q&A content may remain visible but is frozen. — [SERoundtable](https://www.seroundtable.com/google-maps-qa-feature-ask-40594.html); [Yext](https://www.yext.com/blog/google-retiring-q-and-a-ai-driven-answers); [slashpost](https://slashpost.ai/blogs/google-business-profile/google-business-profile-qa-removed-2026)
- Ask Maps answers user questions using Business Profile data, reviews and the business's website. As of March 2026 it was available only in the USA and India, on Android and iOS. — [slashpost](https://slashpost.ai/blogs/google-business-profile/google-business-profile-qa-removed-2026); [mysocialpractice Aug 2026](https://mysocialpractice.com/2026/08/quick-tip-optimize-ask-maps/)
- Marketers advise moving old Q&A content to a website FAQ page with schema markup, and fixing inaccurate Ask Maps answers by correcting the source data. You cannot edit the AI's answer directly. — [footbridgemedia](https://www.footbridgemedia.com/marketing-tips/google-shutting-down-gbp-q-a); [sociusmarketing](https://www.sociusmarketing.com/?p=5140)
- **Whitespark Local Search Ranking Factors** (published November 2025, branded "2026"): 47 experts scored 187 factors. GBP signals carry about 32% of local-pack weight. Review signals rose from 16% to about 20% between 2023 and 2026. It is the first edition with an "AI search visibility" category. These figures are second-hand via blogs. — [w3marketinghub](https://w3marketinghub.com/seo/local-seo-ranking/); [biziq](https://biziq.com/blog/local-seo-statistics/)

### Inferences
- In Uganda, postcard verification is likely unreliable because of informal street addressing, so video or phone verification is the practical route. This is inferred and not documented by Google for Uganda. For video verification, a business should have visible signage, a URSB certificate or trading licence, invoices with the business name, and branded premises or vehicle ready to film.
- Because Ask Maps and Gemini read profile data, reviews and the website, the AI-relevant GBP work is the same as standard GBP work. That means the correct primary category plus secondary categories, a filled-in services/products list with descriptions, accurate hours, photos, regular posts, and responses to every review.
- Ask Maps was not confirmed for Uganda or Kenya as of March 2026, so its direct effect in East Africa is limited for now. Gemini and AI Overviews still use the same data.

### Gaps
- There is no Google statement on which verification methods (postcard, phone, email, video) are offered in Uganda, Kenya, Tanzania or Rwanda. The page fetch was blocked, and no African case data was found.
- Google has not published the effect of individual GBP fields (posts, products, attributes) on Gemini or AI Mode selection.

## 3. Bing Places and Apple Business Connect in East Africa

### Takeaway
Apple Business Connect, now renamed "Apple Business", lists Uganda and Kenya in its feature-availability table. Brand and Location Management carries a "not available in all countries" note, so place-card management in Uganda is unconfirmed. Secondary sources say Bing Places covers 190+ countries, but no Microsoft confirmation was found for Uganda verification.

### Cited Findings
- Apple Business Connect is now "Apple Business". Apple's feature-availability page lists Uganda under Middle East and Africa, but the Brand and Location Management feature is noted as not available in all countries and regions. Kenya also appears on the list, but its per-feature availability was unclear in the extracted text. — [Apple Support 126603](https://support.apple.com/126603); [Apple Business feature availability](https://support.apple.com/en-ca/guide/business/feature-availability-axmef1c47twq/web)
- Bing Places is said to have about 3 million listed businesses across 190+ countries, attributed to bing.com/forbusiness by secondary sources. Bing offers several verification methods, and verification is often faster than Google's. — [thestacc guide](https://thestacc.com/blog/bing-places-guide); [Whitespark Bing guide](https://whitespark.ca/guides/the-ultimate-guide-to-your-bing-places-listing/)
- Bing Places can import an existing Google Business Profile, which makes setup quick. This is a widely described feature, not verified in this session. — [Whitespark Bing guide](https://whitespark.ca/guides/the-ultimate-guide-to-your-bing-places-listing/)
- Some markets require manual verification, for example a November 2025 France case on Microsoft Q&A. — [Microsoft Q&A](https://learn.microsoft.com/answers/a/12378852)

### Inferences
- iPhone share in Uganda is low (Android dominates), so Apple Maps and Siri are a low priority there. They are worth claiming for tourism businesses such as resorts and safari lodges serving foreign visitors on iPhones.
- Bing Places is low-effort if imported from GBP, and it may influence Copilot and ChatGPT search. Recommended as step two after GBP.

### Gaps
- Apple Maps place-card claiming for Ugandan addresses was not confirmed.
- There is no first-hand report of Bing Places verification success or failure in Uganda, Kenya, Tanzania or Rwanda.

## 4. Reviews: which platforms, how they influence AI, and ethical generation

### Takeaway
Reviews feed AI answers directly: Google Maps grounding retrieves reviews, and Ask Maps answers from review text. Expert and consumer surveys rate review count, recency and rating as rising factors. Incentivized reviews, review gating and fake reviews breach Google policy and, in the US, the FTC's 2024 rule. Uganda has no equivalent rule found, but Google's policy applies globally.

### Cited Findings
- BrightLocal's 2026 consumer survey (1,002 US adults): 45% of consumers used ChatGPT or other AI tools for local recommendations, up from 6% a year earlier. 41% "always" read reviews (up from 29%). 68% only use businesses rated 4+ stars. 74% seek reviews from the last three months. These figures are second-hand. — [elev8operations](https://www.elev8operations.com/guides/ai-search-statistics-for-local-businesses-2026); [christopholivierconsulting](https://christopholivierconsulting.com/local-seo-statistics/)
- Vendor claims such as a "150+ review threshold" and a "4.3-star AI threshold" (ClickRank, SOCi) are not independently verified. — [w3marketinghub / search summary](https://w3marketinghub.com/seo/local-seo-ranking/)
- A blog says Gemini's Maps grounding reads review text, not just star averages; Google has not confirmed this. Ask Maps explicitly uses review content. — [doitwithyoumarketing](https://www.doitwithyoumarketing.com/post/how-gemini-and-ask-maps-read-your-business); [slashpost](https://slashpost.ai/blogs/google-business-profile/google-business-profile-qa-removed-2026)
- **Google policy:** Google defines incentivized reviews as those "influenced by a payment, discount, free goods or services, or any other benefit offered to the reviewer; or biased by a personal or professional conflict of interest", and prohibits them. — [Google Contribution Policy: Incentivized or Biased Reviews](https://support.google.com/contributionpolicy/answer/16597558)
- Google Merchant Center rules: "Merchants are not allowed to offer their customers financial incentives to write reviews of any kind", including free samples, gift cards and discounts. — [Google Merchant Help](https://support.google.com/merchants/answer/14337038?hl=en)
- Review gating means asking only happy customers for reviews. Vendors describe it as a violation of Google Maps UGC policies. — [Birdeye](https://birdeye.com/blog/google-review-policy); [BrightLocal guidelines](https://www.brightlocal.com/learn/review-management/dos-and-donts/review-platform-guidelines/)
- **FTC (US) rule on fake reviews and testimonials**, finalized August 2024: it bans fake reviews, allows civil penalties for knowing violations, treats incentivized consumer reviews as testimonials, and bars threats or intimidation to suppress negative reviews. — [FTC](https://www.ftc.gov/node/86717); [InMoment](https://inmoment.com/blog/ftc-ban-fake-reviews/)
- An unverified single developer post claims Google added language on undisclosed incentivized reviews to its review-snippet guidelines on 24 July 2026. — [dev.to](https://dev.to/mr_manushukla/googles-24-july-2026-review-rule-a-6-step-audit-before-your-stars-disappear-i7d)

### Inferences
- Ethical approach for Ugandan SMEs: ask every customer, not only happy ones, via a WhatsApp message containing the GBP review link or QR code. Respond to all reviews. Ask customers to mention the specific service and area (for example "boat transfer at Lake Bunyonyi"), since review text may be read by AI. Never offer airtime, mobile money or discounts in exchange for reviews.
- Platform choice by sector:
  - Resorts and tour operators: Google, Tripadvisor, Booking.com, SafariBookings.
  - Shops: Google, Facebook, Jumia/Jiji seller ratings.
  - Loan companies, telecoms and agencies: Google, plus Trustpilot or Facebook reviews where relevant.

### Gaps
- No source quantified how review recency or volume changes AI recommendation probability, as opposed to local-pack ranking.
- No Uganda or Kenya-specific regulation on fake reviews was found. The Uganda Communications Commission and consumer-protection rules were not searched.
- No evidence found on whether Tripadvisor, Booking.com or Facebook reviews feed specific AI assistants in East Africa.

## 5. Third-party mentions: which domains AI cites, and how SMEs earn mentions

### Takeaway
Across studies, Reddit, Wikipedia, YouTube and LinkedIn are the most-cited domains, but the mix varies sharply by engine. ChatGPT leans on Wikipedia, while Perplexity and AI Overviews lean on YouTube and Reddit. In Whitespark's expert survey, third-party "best-of" lists rank as the top AI-visibility factor for local businesses.

### Cited Findings
- **Peec AI** (30 million sources, 31 March 2026): Reddit was the most-cited source across ChatGPT, Google AI Mode, Gemini, Perplexity and AI Overviews. YouTube, LinkedIn, Wikipedia and Forbes made up the rest of the top five. — [Search Engine Land](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)
- **Ahrefs** (June 2025 data): Wikipedia's citation share was 16.3% on ChatGPT, 12.5% on Perplexity and 8.4% on AI Overviews. — [Ahrefs](https://ahrefs.com/blog/top-10-most-cited-domains-ai-assistants)
- An August 2026 report found YouTube led citations on Perplexity (31.2%) and AI Overviews (21.1%) but barely registered on ChatGPT. Only about 11% of cited domains overlap between ChatGPT and Perplexity. — [obsurfable Aug 2026](https://obsurfable.com/resources/reports/top-domains-cited-by-llms-august-2026); [Kairosy](https://kairosy.ai/blog/most-cited-ai-sources)
- A secondary summary claims Reddit alone accounts for 46.5% of Perplexity citations. Unverified. — [Contently](https://contently.com/2026/04/29/top-sources-llms-cite/)
- **Whitespark 2026 LSRF:** three of the top five AI-visibility factors are citation-type, best-of lists rank first, and prominence on industry sites ranks near the top. Second-hand. — [w3marketinghub](https://w3marketinghub.com/seo/local-seo-ranking/); [totoslocal](https://totoslocal.com/local-search-ranking-factors/)
- Search Engine Journal ran an AMA on getting into the Reddit threads AI cites. — [SEJ](https://www.searchenginejournal.com/what-is-visual-search/462489/)

### Inferences
- For a Ugandan SME, the realistic mention sources are:
  - Local news: Daily Monitor, New Vision, Nile Post, ChimpReports; in Kenya, Nation and The Standard; in Tanzania, The Citizen.
  - Tourism listicles and blogs, such as "best lodges in Bwindi" posts.
  - Sector associations, for example AUTO (Association of Uganda Tour Operators) and UMRA for money lenders.
  - YouTube videos (walkthroughs, client stories).
  - Genuine participation in Reddit threads such as r/Uganda and r/Kampala, following subreddit rules and disclosing affiliation.
- Wikipedia is unrealistic for most SMEs because of notability rules. Larger telecoms or banks may qualify.

### Gaps
- No study of citation sources for African-locale queries was found. Global rankings may not reflect what ChatGPT cites for "best resort in Jinja".
- Local news citation frequency in AI answers for East Africa is unmeasured.

## 6. Social profiles (Facebook, Instagram, TikTok, LinkedIn, X, WhatsApp Business)

### Takeaway
LinkedIn and YouTube appear among the top AI-cited domains. Facebook, Instagram and TikTok pages are less visible in citation studies. In Uganda, social media user identities are few relative to the population (about 2 million), while WhatsApp is the dominant business channel. Social profiles matter mainly as consistent identity and corroboration, not as direct ranking inputs.

### Cited Findings
- LinkedIn and YouTube rank in the top three most-cited domains across AI engines in the Peec AI study. — [Search Engine Land](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)
- Uganda had 2.40 million active social media user identities in October 2025 (Digital 2026). A later page reports 1.95 million in October 2026, or 3.7% of the population. DataReportal warns that these counts are hard to compare over time. — [DataReportal Digital 2026 Uganda](https://datareportal.com/reports/digital-2026-uganda); [DataReportal Digital 2027 Uganda](https://datareportal.com/reports/digital-2027-uganda)
- Meta AI launched in Uganda, Nigeria and other African markets in April 2024, and in Kenya around June 2025, inside WhatsApp, Facebook and Instagram. — [TechCrunch](https://techcrunch.com/2024/04/11/whatsapp-trials-meta-ai-chatbot-in-india-more-markets); [Tech-ish](https://tech-ish.com/2025/06/19/meta-ai-whatsapp-kenya/)
- WhatsApp usage in Kenya is 52.9% among internet users (Communications Authority figures, via secondary source), with an estimated 25 million or more WhatsApp users. — [ITWeb Africa](https://itweb.africa/article/africa-tightens-grip-on-whatsapp/kLgB17ezPmGM59N4); [Moses Kemibaro](https://moseskemibaro.medium.com/meta-ai-quietly-launches-in-kenya-finally-33fad6c73573)

### Inferences
- Meta AI inside WhatsApp is probably the most-touched AI assistant for many Ugandans, though no usage data was found. Its local recommendations come from Google and Bing web search, so the same web and listing signals apply.
- A WhatsApp Business profile is not indexed by search engines. Businesses should put the WhatsApp number and a click-to-chat link on GBP, the website and directories, so that AI answers show a contact method.
- Keep the name, address and phone (NAP) consistent across Facebook, Instagram, TikTok and LinkedIn, and link each profile from the website, for example via schema sameAs.

### Gaps
- No evidence was found that Facebook or Instagram follower counts or engagement affect AI recommendations.

## 7. Uganda and East Africa specifics: directories, press, behaviour, AI usage, maps coverage

### Takeaway
Uganda is a low-penetration, mobile-first market: about 11.4-11.6 million internet users, roughly 22% of the population. Survey data from Kenya shows very high AI use among internet users, but much lower population-wide use. Uganda-specific AI usage figures were not found. Local directories exist (yellow.ug, Cybo, Guide2Uganda, sector directories), but most are dated or thin. Their weight for AI is unknown, though they add corroborating citations.

### Cited Findings
- Uganda had 11.4 million internet users in October 2025 (Digital 2026), and 11.6 million at end-2026 with 21.8% penetration (Digital 2027 page). — [DataReportal 2026](https://datareportal.com/reports/digital-2026-uganda); [DataReportal 2027](https://datareportal.com/reports/digital-2027-uganda)
- **Kenya AI usage, measured three ways:**
  - GWI Q2 2026 (via DataReportal): 97.3% of Kenyan internet users aged 16+ used some form of AI in the past month. This broad definition includes embedded AI features.
  - GWI: 58.6% used ChatGPT and 36.8% used Gemini in the past month.
  - DataReportal July 2025: 42.1% of Kenyan internet users had used ChatGPT in the past month, the highest share of any market surveyed.
  — [Tech-Hub Kenya](https://tech-hubkenya.com/kenya-leads-world-in-ai-adoption-as-businesses-deepen-use-of-technology/); [Africa Business Communities](https://africabusinesscommunities.com/tech-24/kenya-tops-world-in-ai-adoption,-new-global-report-shows/); [Afropolitain](https://www.afropolitain.com/who-is-actually-using-ai-in-africa-it-depends-on-whom-you-count/)
- Microsoft AI Diffusion telemetry (Q1 2026) shows generative AI use among people aged 15-64 at 8.7% in Kenya, 10.1% in Nigeria and 23.1% in South Africa. — [Afropolitain](https://www.afropolitain.com/who-is-actually-using-ai-in-africa-it-depends-on-whom-you-count/)
- Kenya leads the world in AI subscription payments, per one study. — [Kenya Today](https://kenya-today.com/report-kenya-leads-world-in-ai-subscription-payments-study-shows-22665/)
- **Ugandan directories:**
  - Yellow.ug: Uganda business listings by category, Kampala-centric, pages updated November 2024.
  - Cybo: global directory with Ugandan entries.
  - Sector directories, such as the Uganda Coffee Development Authority's and the KCCA Kampala agribusiness directory (2023 PDF).
  — [yellow.ug](https://yellow.ug/category/business-networking); [Cybo](https://www.cybo.com/UG/entebbe/mapping-service); [UCDA directory](https://directory.ugandacoffee.go.ug/directory/listing/stanbic-bank-uganda); [KCCA](https://www.kcca.go.ug/kabd/wp-content/uploads/2023/07/Kampala-Agri-business-Directory-pdf-final.pdf)
- Older lists of Ugandan directories include Daily Monitor's directory and Guide2Uganda (free listing). Africa 118's InfoMoby launched in Uganda in 2015. — [Dignited](https://www.dignited.com/12025/uganda-online-directory-5-directories-will-increase-visibility-business-online); [New Vision](https://www.newvision.co.ug/news/1320958/africa-118-launches-online-business-directory); [Disrupt Africa](https://disrupt-africa.com/2015/02/17/africa-118-expands-uganda-launches-infomoby-business-directory/)
- AllBusiness.africa lists businesses by country, including Uganda. — [allbusiness.africa](https://allbusiness.africa/business?country=15)
- COMESA opened a probe into Meta's control of third-party AI bots on WhatsApp, which is relevant to business chatbots in the region. — [Mwanaspoti/Citizen](https://www.mwanaspoti.co.tz/bd/corporate/technology/comesa-s-meta-probe-raises-local-ai-bots-control-stakes--5369462)

### Inferences
- **Priority list for a Ugandan SME:**
  1. Google Business Profile, verified.
  2. Bing Places.
  3. Sector platforms:
     - Tourism: Tripadvisor, Booking.com, SafariBookings, the Uganda Tourism Board/AUTO member lists.
     - Retail: Jumia and Jiji seller pages.
     - Lenders: being listed as UMRA-licensed (Uganda Microfinance Regulatory Authority).
     - Telecoms: UCC licensee lists.
  4. Two or three general directories, such as yellow.ug and Cybo.
  5. Local press mentions.
  6. A consistent website with schema markup, including the URSB registration number.
- A URSB registration number, plus regulator-licence listings (UMRA, Bank of Uganda, UCC, UTB), are verifiable trust corroboration that AI may surface for "is X legit?" queries. This is inferred; no source shows AI uses them.
- Mobile-first users with data-cost sensitivity favour Google Maps and WhatsApp click-to-chat. A complete GBP with a WhatsApp number serves both humans and AI.

### Gaps
- No Uganda-specific data on ChatGPT, Meta AI or Gemini usage was found. The DataReportal Uganda pages may contain GWI-based figures, but they were not read in full.
- Google Maps coverage quality in Uganda (POI completeness, address accuracy) was not found in any source.
- The GSMA 2025 mobile internet report and Uganda data-cost figures were not retrieved.
- Whether Jumia, Jiji, SafariBookings, Tanzanian or Rwandan directories are cited by AI assistants is unmeasured.
- URSB as a trust signal is not documented anywhere as an AI input.

## 8. How long until new profiles, reviews and mentions affect AI answers

### Takeaway
No authoritative timeline exists. Engines that ground answers in live data (Gemini via Maps, ChatGPT/Copilot/Perplexity via search) can reflect a verified GBP or new reviews as soon as the source updates and is re-indexed. Model training data updates take months or longer.

### Cited Findings
- Bing verification is described as usually faster than Google's. — [thestacc](https://thestacc.com/blog/bing-places-guide)
- ChatGPT's named businesses overlap only modestly with Google's ranked set (7.5% mean), which suggests ChatGPT draws on its own source mix rather than mirroring Google. — [Steady Demand](https://www.steadydemand.com/?p=4927)

### Inferences
- Rough expectations, not sourced:
  - GBP changes and reviews: visible to Gemini and Maps-grounded answers within days to weeks of publication and verification.
  - New directory and press pages: affect search-grounded AI answers once indexed by Google or Bing, typically days to weeks.
  - Influence on a model's built-in knowledge without web search: tied to training cutoffs, so months to a year or more.

### Gaps
- No controlled study was found measuring the lag between a new listing, review or mention and its appearance in AI answers.
