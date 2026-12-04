# Structured data, entity identity and knowledge-graph signals for AI findability (as of December 2026)

> Method note: research done 4 Dec 2026 with web search only. Direct page fetches failed for this session (developers.google.com, ahrefs.com, searchenginejournal.com could not be reached). Most findings below come from search result summaries of primary pages (Google Search Central, Google support, schema.org, Microsoft) plus trade press, so exact wording should be spot-checked on the primary page before quoting it verbatim. Vendor and "GEO agency" content is flagged where used.

---

## 1. Which schema.org types matter most for a business website, and what markup should a small business carry?

### Takeaway
The core is an entity layer (Organization or the most specific LocalBusiness subtype, plus WebSite, with stable `@id`s, `sameAs`, `logo`, NAP, `geo`, `openingHoursSpecification`, `areaServed`, and an official registration `identifier`). Add an offer layer (Service/Product + Offer/PriceSpecification) and a content layer (BreadcrumbList, Article/BlogPosting with Person authors). Everything marked up must match visible page text. FAQPage and HowTo no longer give Google rich results, but they are still valid schema.org and are harmless to keep.

### Cited Findings
**Organization / entity layer**
- Google says Organization markup on the home page helps it understand the organization and tell it apart from similar entities. There are **no required properties**, and Google recommends adding as many relevant properties as apply. The `logo` property (URL or ImageObject) helps Google choose the logo shown in results and knowledge panels. — [Google: Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/logo); [Google blog, Nov 2023: Expanding markup support for Organization details](https://developers.google.com/search/blog/2023/11/introducing-organization-markup)
- The Nov 2023 update merged the older logo documentation into Organization. The old Search Console logo report was replaced by Organization validation in the Rich Results Test. Google's official examples use `sameAs` to point to external profiles. Online-only businesses can use the `OnlineBusiness` subtype. — [Google: Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/logo)
- Local businesses should start with Google Business Profile and use LocalBusiness markup alongside Organization markup. — [Google: Establish your business details with Google](https://developers.google.com/search/docs/appearance/establish-business-details)

**LocalBusiness**
- For LocalBusiness rich-result eligibility Google requires `name` and `address` (a PostalAddress). `openingHoursSpecification` is recommended, and Google's examples use `validFrom`/`validThrough` for seasonal hours. — [Google: Local business structured data](https://developers.google.com/search/docs/appearance/structured-data/local-business); summarized at [Unhead schema-org LocalBusiness reference](https://unhead.unjs.io/docs/react/schema-org/api/schema/local-business)
- `priceRange` is a free-text value, for example "$$$". This research did not confirm whether Google lists it as recommended. — [google.schema.org/LocalBusiness](https://google.schema.org/LocalBusiness)

**Financial products**
- `LoanOrCredit` is defined as "a financial product for the loaning of an amount of money, or line of credit, under agreed terms and charges". It sits under `FinancialProduct`, which is a subclass of `Service`. — [schema.org/LoanOrCredit](https://schema.org/LoanOrCredit); [schema.org: Markup for Banks and Financial Institutions](https://schema.org/docs/financial.html)
- Relevant properties include `amount` (MonetaryAmount or Number), `annualPercentageRate` and `interestRate` (inherited from FinancialProduct), `loanTerm` (QuantitativeValue) and `requiredCollateral`. The official financial extension's MortgageLoan example uses amount, interestRate, annualPercentageRate and loanTerm together. — [schema.org financial docs](https://schema.org/docs/financial.html); [alt mirror of LoanOrCredit](https://alt112012.schema.org/LoanOrCredit); [attic.schema.org MortgageLoan](https://attic.schema.org/MortgageLoan)
  - Caveat: the official LoanOrCredit page was reported as a "development version" view. Check the live property table before use.

**Vocabulary version**
- schema.org 30.0 was released 2026-03-19 (equivalence annotations, EU Digital Product Passport examples). A mirror lists 30.1 on 2026-09-16 with Digital Product Passport and eCommerce product vocabulary; this was not confirmed on the main site. Releases aim for a roughly monthly cadence, and staging.schema.org holds unreleased work. — [blog.schema.org releases](https://blog.schema.org/category/releases/); [attic.schema.org releases](https://attic.schema.org/docs/releases.html)

**Reviews and ratings**
- Google's guidelines restrict LocalBusiness/Organization review markup to sites that collect reviews about *other* businesses, so "self-serving" reviews of your own business are not eligible for review stars. Business reviews should sit on pages such as About or Testimonials. — [Search Engine Journal: structured data errors](https://www.searchenginejournal.com/structured-data-errors/381665/); original policy: [Google blog, Sept 2019: Making review rich results more helpful](https://developers.google.com/search/blog/2019/09/making-review-rich-results-more-helpful) (not re-fetched this session)

**FAQPage / HowTo (see Section 2 for details)**
- FAQPage is not deprecated as a schema.org type. Google says you can leave the markup in place, and other search engines may still process it. — [Search Engine Journal: Google drops FAQ rich results](https://www.searchenginejournal.com/google-drops-faq-rich-results-from-search/574429/); [Search Engine Land](https://searchengineland.com/google-to-no-longer-support-faq-rich-results-476957)

### Inferences
- **Recommended stack for a small business site** (priority order):
  1. **Home page:** `@graph` holding one `Organization`/LocalBusiness subtype node with a stable `@id` (for example `https://example.ug/#org`), plus a `WebSite` node (`publisher` → org `@id`).
  2. **Entity properties:** `name`, `legalName`, `alternateName`, `url`, `logo`, `image`, `description`, `telephone`, `email`, `address` (PostalAddress with `addressCountry: "UG"`), `geo`, `hasMap` (Google Maps URL/CID), `openingHoursSpecification`, `areaServed`, `priceRange`, `currenciesAccepted` / `paymentAccepted` (for example "Cash, Mobile Money (MTN MoMo, Airtel Money), Visa"), `foundingDate`, `founder` (Person), `numberOfEmployees`, `knowsAbout`, `identifier` (URSB registration number as PropertyValue), `taxID` (TIN, if you are happy to publish it), `sameAs` (GBP/Maps, Facebook, LinkedIn, X, Instagram, YouTube, TripAdvisor/Booking for hotels, Crunchbase, Wikidata if one exists).
  3. **Offers:** `makesOffer` / `hasOfferCatalog` → `Offer` → `itemOffered` (Service, Product, LoanOrCredit, HotelRoom) with `price`/`priceCurrency: "UGX"` or `priceSpecification` (UnitPriceSpecification with `unitText` such as "per night" or "per month"), and `availability`, `validFrom`, `eligibleRegion`.
  4. **Content pages:** `BreadcrumbList` on every inner page. `Article`/`BlogPosting` with `author` → Person (`sameAs` LinkedIn) and `publisher` → org `@id`. Add `Event` for real dated events, and `FAQPage` only where a visible FAQ exists.
- **Most specific subtype rule:** use `Resort` (LodgingBusiness → LocalBusiness), `Hotel`, `Restaurant`, `FinancialService`/`BankOrCreditUnion`, or `ProfessionalService`/`LegalService`/`AccountingService`, rather than plain LocalBusiness. One entity can carry several types, for example `"@type": ["Resort","Organization"]`.
- **No telecom type:** to my knowledge schema.org has no dedicated "TelecomService" or "InternetServiceProvider" LocalBusiness subtype. Only broadcast/cable types exist, such as `CableOrSatelliteService` and `BroadcastService`. This was not re-verified this session, so check schema.org. A telecom/ISP should use `Organization`/`Corporation` for the company, `LocalBusiness` (or `Store`) for each branch or service centre, and `Service` (with `serviceType`, for example "Fibre internet") or `Product` + `Offer` for bundles and packages.

### Gaps
- Could not fetch Google's live LocalBusiness or Organization property tables to give an exact required/recommended split (for example priceRange). Verify on [developers.google.com](https://developers.google.com/search/docs/appearance/structured-data/local-business).
- No sourced evidence was found on which *specific* schema types (beyond Product/Review, see Section 2) correlate with AI citations for service businesses.

---

## 2. Do LLMs and AI search actually use structured data? What did Google change about rich results, and is the markup still worth it?

### Takeaway
Officially, Google says no special markup is needed for AI Overviews or AI Mode, but structured data feeds its index and entity understanding, and AI features draw on that index. Microsoft has said directly that schema helps its LLMs (Copilot). Controlled studies (Ahrefs 2026, searchVIU, SSRN) find little or no *direct* citation lift from adding JSON-LD, and several LLM fetchers appear to read only visible HTML. Treat markup as cheap entity hygiene that disambiguates the business and feeds Google/Bing knowledge graphs, not as a citation hack. Put every critical fact in visible text as well.

### Cited Findings
**Google statements**
- Google's "AI features and your website" guidance (reported updated 10 Dec 2025) says there is no special schema.org markup for AI search. A page is eligible as a supporting link if it is indexed and eligible to appear in Search with a snippet. Structured data "isn't required for generative AI search" but is worth using for rich results. — [iMasters summary](https://imasters.com/seo/google-no-structured-data-checklist-guarantees-ai-overviews); [WordStream](https://www.wordstream.com/blog/google-ai-search-guidelines); primary: [Google: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features) (could not be fetched)
  - Dating conflict: some secondary sources tie the main guidance to May 2026 / I/O 2026, while iMasters cites a 10 Dec 2025 update. Treat it as live guidance as of late 2025 to 2026.
- At Search Central Live (Zurich, 2026), a Google slide reportedly showed "high-quality, accurate structured data" as the basis for both classic Search and AI Mode, with AI Mode using "a larger number of fields for more nuanced queries". Per the slides, schema.org markup is "cleaned, filtered, and turned into indexed entities" that ground AI Overviews and AI Mode. AI Mode does **not** read raw JSON-LD at query time. — [Search Engine Journal: Google Shows How Structured Data Reaches AI Mode Answers](https://www.searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308/); [DEV Community commentary](https://dev.to/alifar/googles-structured-data-and-ai-search-what-toronto-signals-and-what-it-does-not-3c5c)
  - Caveat: this comes from conference slides reported by press, not a formal Google doc.
- Google's May 2025 public explainer on AI Overviews and AI Mode is at [search.google PDF](https://search.google/pdf/google-about-AI-overviews-AI-Mode.pdf). Its contents were not verified this session.

**Microsoft / Bing statements**
- Fabrice Canel (Bing) said at SMX Munich, March 2025, that schema markup helps Microsoft's LLMs (Copilot) understand content. Bing crawls and processes schema for both web search and LLMs, and Copilot combines the Bing index with OpenAI GPT models. He also recommended IndexNow for freshness. — [Search Engine Land](https://searchengineland.com/microsoft-bing-copilot-use-schema-for-its-llms-453455); [Search Engine Roundtable](https://www.seroundtable.com/schema-llms-copilot-bing-microsoft-39093.html)
- Microsoft Advertising blog (8 Oct 2025), "Optimizing Your Content for Inclusion in AI Search Answers":
  - "Schema is a type of code that helps search engines and AI systems understand your content". It recommends JSON-LD matching the page type and aligning titles, headings and schema.
  - Critical details should **not** live only in markup: "present critical details in HTML".
  - "there's no secret sauce that guarantees selection in AI answers".
  - — [Microsoft Advertising blog](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers); [SER coverage](https://www.seroundtable.com/google-search-console-preferred-source-subscribers-40241.html)

**Studies (with skepticism)**
- **Ahrefs (2026):**
  - Tracked 1,885 pages that added JSON-LD (Aug 2025 to Mar 2026) against matched controls. No meaningful citation gain in Google AI Mode or ChatGPT (ChatGPT about +2.2%, not material). AI Overview citations fell about 4.6% on pages that added JSON-LD, a small but significant drop that was not clearly attributable.
  - Cited pages were about 3x more likely than non-cited pages to have JSON-LD. Ahrefs reads this as a site-quality correlate, not causation.
  - The study covered pages already being cited.
  - — [Ahrefs](https://ahrefs.com/blog/schema-ai-citations/); [Search Engine Journal](https://www.searchenginejournal.com/schema-markup-didnt-move-ai-citations-in-ahrefs-test/574568/)
- **Search/Atlas (Dec 2024):** found no correlation between schema coverage and AI citation rates. — reported by [Search Engine Land](https://searchengineland.com/schema-markup-ai-search-no-hype-472339)
- **searchVIU experiment:** none of five AI systems used schema when fetching a page. They extracted visible HTML and ignored JSON-LD, Microdata and RDFa. A separate test found ChatGPT and Gemini picked up a price from visible HTML but not a price present only in JSON-LD. — summarized in [search results compilation](https://www.searchenginejournal.com/schema-markup-didnt-move-ai-citations-in-ahrefs-test/574568/) and [SERP Werker](https://www.serptwerker.com/schema-markup-gives-ai-assistants-nothing-plain-text-doesnt/)
  - Conflicting: SERP Werker reports some runs where Claude used JSON-LD-only facts and others where it did not. Unresolved.
- **SSRN (Kurt Fischman, 730 citations from ChatGPT and Gemini):** null result for schema presence overall. The exception was pages with **Product or Review schema with populated concrete attributes**, which were cited at substantially higher rates. Correlational, and not peer-reviewed. — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6284518)

**Google rich-result changes (dated)**
- **8 Aug 2023:** FAQ rich results limited to "well-known, authoritative government and health websites". HowTo rich results limited to desktop. **14 Sep 2023:** HowTo rich results removed entirely, with reporting and Rich Results Test support dropped. Google advised not removing the markup. — [Google Search Central blog: Changes to HowTo and FAQ rich results](https://developers.google.com/search/blog/2023/08/howto-faq-changes); [SER](https://www.seroundtable.com/google-faq-howto-rich-results-less-35845.html)
- **12 Jun 2025:** Google phased out seven types to simplify results: Book Actions, Course Info, ClaimReview, Estimated Salary, Learning Video, Special Announcement, Vehicle Listing. From 9 Sep 2025 they were removed from Search Console reporting and the Rich Results Test. Book Actions was later reinstated in November 2025 because a feature still uses it. Rankings are not affected, and use outside Google Search is unaffected. — [Google blog, June 2025](https://developers.google.com/search/blog/2025/06/simplifying-search-results); [Google blog, Nov 2025 update](https://developers.google.com/search/blog/2025/11/update-on-our-efforts); [Search Engine Land](https://searchengineland.com/google-to-drop-support-for-several-rich-result-types-to-simplify-the-search-results-page-456969)
- **Nov 2025:** more features removed (reported: practice problems, Dataset, nutrition facts, nearby offers and others), with Search Console/API support removed from January 2026. Google said this is "definitely not an end to all structured data/rich results". — [Google blog Nov 2025](https://developers.google.com/search/blog/2025/11/update-on-our-efforts); [Search Engine Land](https://searchengineland.com/google-to-remove-more-search-features-including-practice-problems-nutrition-facts-nearby-offers-and-more-464255)
- **7 May 2026:** FAQ rich results stopped appearing for **all** sites. Google's FAQ doc notice says: "We will be dropping the FAQ search appearance, rich result report, and support in the Rich results test in June 2026". Search Console API support is to be removed in August 2026. FAQPage markup is not deprecated and can stay. — [Search Engine Journal](https://www.searchenginejournal.com/google-drops-faq-rich-results-from-search/574429/); [Search Engine Land](https://searchengineland.com/google-to-no-longer-support-faq-rich-results-476957); [TechWyse](https://www.techwyse.com/news/ai-search/google-faq-rich-results-deprecated-2026)
  - Conflict: Elementera claims Google removed the FAQ documentation entirely on 15 Jun 2026. This is unverified. — [Elementera](https://www.elementera.com/blog/google-has-removed-faq-rich-results)

### Inferences
- The causal chain that is supported is **markup → search engine index / knowledge graph entities → AI answers**. The chain **markup → LLM reads your JSON-LD live** is not supported. This explains both Google's and Microsoft's positive statements and the null live-fetch tests.
- Markup is therefore most valuable for Google (AI Overviews, AI Mode, Gemini via Google's index), Bing (Copilot, and ChatGPT search to the extent it uses Bing-derived results), and product/shopping graphs. It is least valuable for "LLM fetches your page" scenarios. **Every fact in JSON-LD must also be in visible HTML** (prices, hours, phone, licence numbers).
- FAQ/HowTo markup has zero Google rich-result value as of Dec 2026, but writing real Q&A content on the page is still useful for AI answers. Keep FAQPage markup if it is already present and accurate. Do not prioritise new HowTo markup.
- The one empirical positive signal (SSRN) favours **detailed Product/Offer/Review data with concrete attributes**. For SMBs this means fully populated Offer/price/terms data, not generic boilerplate schema.

### Gaps
- Could not read Google's "AI features and your website" page or the Ahrefs study directly. Numbers are from secondary summaries.
- No public statement was found from OpenAI, Anthropic or Perplexity on whether their crawlers or retrieval pipelines parse JSON-LD.
- The searchVIU experiment's primary write-up and date were not located.

---

## 3. Entity consistency (NAP), sameAs, Knowledge Graph/Panel, Wikidata/Wikipedia, Crunchbase, LinkedIn, OpenCorporates, government registries (URSB)

### Takeaway
Make one canonical identity (exact legal name, trading name, address, phone, URL, logo) and repeat it identically on the website, Google Business Profile, Bing Places, social profiles, directories and the government registry. Tie them together with `sameAs` and registry identifiers in Organization markup. Claim the Knowledge Panel if one appears. Wikidata is optional and risky for small firms: items must be notable with serious public references, and promotional items get deleted. Wikipedia is out of reach for most SMEs.

### Cited Findings
**Google Knowledge Panel and Business Profile**
- Organization markup helps Google disambiguate the entity, and `logo` influences the knowledge-panel logo. — [Google: Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/logo)
- Knowledge Panels can be claimed through "Get verified on Google". If a panel is already verified, coordinate with whoever claimed it. — [Google Knowledge Panel help](https://support.google.com/knowledgepanel/answer/7534902)
- Local businesses should start with Google Business Profile. — [Google: Establish your business details](https://developers.google.com/search/docs/appearance/establish-business-details)
- Brands can obtain Knowledge Panels without Wikipedia (older practitioner guidance). — [Search Engine Land guide](https://searchengineland.com/how-to-get-a-knowledge-panel-for-your-brand-even-without-wikipedia-338642)

**Wikidata**
- To have an item, a concept must be notable: "a clearly identifiable conceptual or material entity that can be described using serious and publicly available references", or the item must fulfil a structural need. The guidance says: "Most importantly do not create Items for promotional purposes." — [Wikidata:Items help page](https://www.wikidata.org/wiki/Wikidata:Items)
- There is no objective company-notability threshold on Wikidata, and Project Chat shows ongoing debate about mass deletion of business items. — [Wikidata user page on company data](https://www.wikidata.org/wiki/User:Rjlabs/WikiData_Company_Data_Project); [Wikidata:Project chat](https://www.wikidata.org/wiki/Wikidata:Project_Chat)
- Items are deleted as "Spam / advertising". Restoration requests must show how the item meets the notability criteria. — [Wikidata administrators' noticeboard](https://www.wikidata.org/wiki/Wikidata:Administrator_intervention_against_vandalism)

**Wikipedia**
- Wikipedia company notability (WP:NCORP) is stricter. Companies are not kept on the basis of revenue or headcount, and paid/PR editing must follow conflict-of-interest/publicist rules. — [Wikipedia: Notability (organizations and companies)](https://en.wikipedia.org/wiki/Wikipedia:Notability_(organizations_and_companies)); [Wikipedia: For publicists](https://en.wikipedia.org/wiki/Wikipedia:PUBLICIST)

**Uganda registries (URSB, OpenCorporates)**
- URSB runs the official Online Business Registration System (ursb.go.ug). — [URSB](https://ursb.go.ug/2026/03/10/ursb-registrar-general-highlights-role-of-registries-in-strengthening-ugandas-business-environment/)
- URSB changed company numbering in November 2016, so use the post-2016 number format. — [OpenCorporates URSB register page](https://opencorporates.com/registers/267)
- URSB deregistered 37,702 companies (EY, 21 Jul 2026). Monitor also reported a deregistration of about 90,000 inactive companies. — [EY tax news](https://taxnews.ey.com/news/2026-1564-uganda-registration-services-bureau-deregisters-37702-companies); [Daily Monitor](https://www.monitor.co.ug/uganda/news/national/ursb-deregisters-90-000-inactive-companies-in-massive-crackdown-5545816)
- OpenCorporates' Uganda data:
  - The Open Company Data Index scores the Ugandan register 20/100.
  - OpenCorporates' own Uganda status page shows data last updated 27 Jun 2021. A third-party guide calls coverage partial and lagging.
  - — [OpenCorporates](https://opencorporates.com/registers/267); [OpenCorporates Uganda status](https://knowledge.opencorporates.com/knowledge-base/ug/); [businessdataguide](https://businessdataguide.com/blog/jurisdictions/uganda-company-search-guide)

**sameAs**
- Google's examples use `sameAs` to point to official external profiles. Practitioner guides list LinkedIn, YouTube, Crunchbase and Wikidata as typical targets. — [Google Organization doc](https://developers.google.com/search/docs/appearance/structured-data/logo); [DEV Community guide](https://dev.to/forze-dev/organization-schema-markup-the-complete-guide-to-structured-data-for-business-identity-149d)

### Inferences
- **NAP discipline for Uganda/East Africa:**
  - Pick one phone format (+256 7XX XXX XXX) and one address string. Many Ugandan addresses are plot/road/landmark-based, for example "Plot 12, Kampala Road, Kampala". Use `streetAddress`, `addressLocality`, `addressRegion` (for example "Central Region") and `addressCountry: "UG"`, and add `geo` coordinates so missing postcodes do not matter.
  - Use the same name string as the URSB certificate in `legalName`, and the trading name in `name`.
- **Registry identifiers:** put the URSB registration number in `identifier` as a `PropertyValue` with `propertyID: "URSB Registration Number"`, and optionally the regulator licence number (Bank of Uganda, UMRA, UCC, UTB). This lets machines reconcile the website with authoritative registers. Do not rely on OpenCorporates for Ugandan firms: its data is stale.
- **Wikidata decision rule for SMEs:** only create or allow an item if there are independent, serious, public references, such as national newspaper coverage (Daily Monitor, New Vision, The EastAfrican), regulator listings or awards. Never write promotional descriptions, and ideally have a disinterested editor create it. Risks are deletion, vandalism (anyone can edit), and inaccurate facts propagating into knowledge graphs. Benefits: Wikidata QIDs are widely used as `sameAs` anchors and knowledge-graph seeds (inference, not measured in a source found here).
- **Priority profiles for East African SMEs:** Google Business Profile, Bing Places, LinkedIn Company Page, Facebook Page (dominant locally), Instagram/X/TikTok/YouTube if active, sector platforms (TripAdvisor, Booking.com, Google Hotels for resorts; regulator lists for lenders; UCC licensee lists for telecoms), and Crunchbase (low effort, useful for startups and fintechs).

### Gaps
- No source found for a Wikidata property dedicated to Ugandan URSB company IDs.
- No Google primary doc found stating that NAP consistency is a ranking/entity factor. This is long-standing local-SEO practitioner consensus, not an official claim.
- Bing Places' role in Copilot local answers was not researched (time budget).

---

## 4. How LLMs form "knowledge" about a brand: training data vs retrieval

### Takeaway
There are two pathways.
- **Parametric memory:** what the model absorbed in pre-training, which changes only at retraining. It is driven by how often and how consistently a brand is discussed across widely-crawled third-party sources.
- **Retrieval (RAG/live search):** what search finds at answer time. This depends on being indexed and ranking in Bing/Google/the assistant's own index.

Small East African businesses will mostly depend on retrieval, so indexability, an accurate own website and consistent third-party listings matter more than trying to get into model memory.

### Cited Findings
- Parametric memory is knowledge in the model weights and only updates at retraining. Retrieval-augmented answers reflect current content. — [arXiv 2606.21595, Per-Entity Bias Mapping for AI Visibility](https://arxiv.org/pdf/2606.21595)
- Brand *mentions* tend to come from training, while *citations* come from live retrieval. Blocking AI training bots therefore affects the two differently. — [Search Engine Land: impact of blocking AI training bots](https://searchengineland.com/blocking-ai-training-bots-impact-503441)
- About 60% of ChatGPT queries were estimated to be answered without triggering web search. This is a vendor estimate, not primary measurement. — [Digital Bloom 2025 AI Visibility Report](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/)
- Search visibility rises with parametric visibility, and both matter. This is vendor research. — [Graphite: Parametric Knowledge Optimization](https://graphite.io/research/parametric-knowledge-optimization)
- In retrieval-augmented systems, brand mentions fell to about 3% without own-domain retrieval, versus 91 to 100% with it. — [Research Square scoping review of LLM brand-visibility audits](https://www.researchsquare.com/article/rs-11390685/v1)
- LLM brand recommendations correlate only weakly with traditional brand salience. They are better explained by marketplace visibility such as search interest and news coverage. — [arXiv 2609.16304, Evaluating Brand Retrieval and Ranking in LLM Recommendations](https://arxiv.org/pdf/2609.16304)
- Brand web mentions reportedly correlate with AI citation more strongly than backlinks do. This is a vendor aggregation and the primary study was not verified. — [LLM Optimizer research list](https://llmopt.metavert.io/research)

### Inferences
- **To appear in model memory:** a brand needs repeated, consistent, third-party textual coverage in sources likely included in training corpora (news, Wikipedia/Wikidata, large directories, forums such as Reddit, review sites) before a model's training cutoff. For a small Ugandan resort or lender this is slow and uncertain.
- **To appear in search-augmented answers:** the business must be crawlable (do not block Bingbot, Googlebot, OAI-SearchBot or PerplexityBot if you want to be cited), have clear visible facts, and be corroborated by listings. Structured data helps here indirectly via the search engines' entity indexes (Section 2).
- Entity consistency serves both pathways. Inconsistent names, addresses or phone numbers create fragmented or conflated entities, and models then hedge or hallucinate.

### Gaps
- Most quantitative claims are from preprints or vendors. No peer-reviewed measurement was found specific to small or African businesses.
- No provider (OpenAI, Google, Anthropic) has published how brand facts are weighted between parametric and retrieved knowledge.

---

## 5. Tools to validate markup and common errors

### Takeaway
Use Google's Rich Results Test for Google-eligible features, the Schema Markup Validator (validator.schema.org) for full schema.org vocabulary checks, and Search Console enhancement reports for ongoing monitoring. The most common failures are parse errors, markup that does not match visible content, self-serving review stars, wrong or vague types, and stale prices or hours.

### Cited Findings
- **Which tool does what:**
  - The Rich Results Test shows which Google rich results a page can generate.
  - The Schema Markup Validator tests all schema.org markup without Google-specific checks.
  - Google recommends starting with the Rich Results Test.
  - — [Google: Test your structured data](https://developers.google.com/search/docs/appearance/structured-data); [Rich Results Test help](https://support.google.com/webmasters/answer/7445569)
- **Common errors:**
  - Parse errors can stop a validator from reading any markup at all.
  - Remove comments from JSON-LD before publishing.
  - Irrelevant or misleading markup, including fake reviews, is a policy problem.
  - The Rich Results Test once misreported an AggregateRating page as LocalBusiness, while the schema.org validator read it correctly.
  - — [Search Engine Journal: structured data errors](https://www.searchenginejournal.com/structured-data-errors/381665/); [SEJ on Google's tool vs validator](https://www.searchenginejournal.com/google-structured-data-validator/488772/)
- After the June 2026 change, the Rich Results Test no longer validates FAQ. Use validator.schema.org for FAQPage syntax. — [Search Engine Journal](https://www.searchenginejournal.com/google-drops-faq-rich-results-from-search/574429/)

### Inferences
- SMB checklist:
  - Valid JSON (no trailing commas, no comments, straight quotes).
  - `@context: "https://schema.org"`.
  - One consistent `@id` per entity, reused across pages.
  - ISO 4217 currency (`UGX`, `KES`, `TZS`, `RWF`, `USD`) and plain numeric `price` (no commas or "UGX" in the number).
  - ISO 8601 times (`"opens": "08:00"`).
  - `addressCountry` as ISO code `UG`.
  - Images that are crawlable and at least 112x112 px for logos (Google's long-standing logo guidance, not re-verified this session).
  - No AggregateRating on your own LocalBusiness unless you follow Google's review policy.
  - Update markup when prices or hours change, ideally generated from the same CMS fields as the visible text.

### Gaps
- Could not fetch Google's general structured data guidelines page to list its quality/spam rules verbatim.

---

## 6. Machine-readable product, price and package data: Offer markup, Google Merchant Center, OpenAI product feeds

### Takeaway
For Google, the Merchant Center product feed (plus on-page Product/Offer markup) feeds the Shopping Graph, which powers shopping in AI Mode and Gemini. Agentic checkout (Universal Commerce Protocol) is limited to approved merchants in the US, Canada and Australia. For ChatGPT, OpenAI accepts merchant product feeds under the Agentic Commerce Protocol (with Stripe), but onboarding is limited to approved partners, and reports conflict on whether Instant Checkout is still live. For most East African service businesses (resorts, lenders, ISPs), on-page Offer/PriceSpecification markup with visible prices is the realistic lever. Feeds matter mainly for retailers with physical products.

### Cited Findings
**Google**
- AI Mode draws on the Shopping Graph, which is populated from Merchant Center feeds and schema.org markup. Merchants can reuse existing Merchant Center feeds. — [ChannelEngine](https://www.channelengine.com/en/blog/google-universal-commerce-protocol-merchant-center-ai-shopping); [paz.ai guide](https://www.paz.ai/guides/google-merchant-center-for-ai-mode)
- Google's UCP FAQ says UCP supports "the broader shopping journey (including discovery and consideration) powered by our Shopping Graph". — [Google UCP FAQ](https://developers.google.com/merchant/ucp/faq)
- UCP:
  - is an open standard compatible with A2A, AP2 and MCP;
  - checkout is "available for select merchants at this time" and needs the `native_commerce` (checkout_eligibility) attribute;
  - the integration "must be approved by Google before you can go live on AI Mode in Google Search and Gemini";
  - the help article applies only to products eligible in the US, Canada and Australia.
  - — [Google UCP developer page](https://developers.google.com/universal-commerce-protocol); [Merchant Center Help: About UCP](https://support.google.com/merchants/answer/16837055?hl=en); [UCP guides](https://developers.google.com/merchant/ucp/guides)

**OpenAI / ChatGPT**
- The ChatGPT product feed is merchant-supplied, so ChatGPT does not rely only on crawling.
  - Files are gzip-compressed JSONL, CSV or XML, pushed to an OpenAI endpoint.
  - Reported fields: title (max 150 chars), description (max 5,000), price with ISO 4217 currency, availability, images, GTIN/MPN, shipping, and eligibility flags for search and checkout.
  - Refresh can be as often as every 15 minutes.
  - — [Lengow](https://www.lengow.com/get-to-know-more/chatgpt-product-feed); [FeedRobin](https://www.feedrobin.com/guides/chatgpt-instant-checkout-agentic-commerce-protocol) (third-party summaries of OpenAI docs)
- The Agentic Commerce Protocol is an open standard developed with Stripe and jointly maintained by OpenAI and Stripe. Feed onboarding is "currently available to approved partners". — [Opascope](https://opascope.com/insights/ai-shopping-assistant-guide-2026-agentic-commerce-protocols/); [Ekamoira](https://www.ekamoira.com/blog/chatgpt-instant-checkout-agentic-commerce-protocol-2026)
- **Conflict on Instant Checkout status:** one source says OpenAI retired Instant Checkout in March 2026. Another (October 2026) says the Help Center still describes it as available for some eligible products and merchants. Unresolved. — [get-ryze.ai](https://www.get-ryze.ai/blog/prepping-your-product-feed-for-agentic-checkout-after-instant-checkout); [unveilrai](https://unveilrai.com/feeds/chatgpt-instant-checkout-and-acp)

### Inferences
- **Uganda/East Africa:** UCP checkout is not available in Uganda. Merchant Center free listings availability by country was not verified this session. ChatGPT feed onboarding is partner-gated. A Kampala resort, SACCO/microfinance lender or ISP should therefore:
  - publish prices and packages as visible HTML tables;
  - mirror them in `Offer`/`AggregateOffer`/`UnitPriceSpecification` JSON-LD;
  - for lenders, use `LoanOrCredit` with amount ranges, term and APR.
- Product retailers with physical goods should set up Merchant Center if their country is supported, and watch for ChatGPT feed access opening up.
- The empirical positive signal from SSRN (Product/Review schema with concrete attributes) aligns with this: populated price, availability and terms fields are the highest-value markup.

### Gaps
- OpenAI's official feed spec and the current Instant Checkout status could not be verified from openai.com.
- Merchant Center free-listing country eligibility for Uganda, Kenya, Tanzania and Rwanda was not checked.
- Hotel-specific feeds (Google Hotel Center / free booking links) were not researched and may matter more than schema for resorts.

---

## Appendix: ready-to-adapt JSON-LD examples

> All values are placeholders: replace every `example` value and keep every fact identical to visible page text. Place inside `<script type="application/ld+json">` on the home page (entity graph) or the relevant page (offers). Validate with validator.schema.org and Google's Rich Results Test. Property choices follow the schema.org types cited above. Type and property names were checked against the sources in Section 1 where possible. `amenityFeature`, `checkinTime`, `checkoutTime`, `starRating` and `numberOfRooms` are LodgingBusiness properties per schema.org (to my knowledge, not re-verified this session).

### A. Resort (Uganda lakeside resort)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://www.example-resort.ug/#org",
      "name": "Example Lake Resort",
      "legalName": "Example Lake Resort Limited",
      "url": "https://www.example-resort.ug/",
      "logo": "https://www.example-resort.ug/images/logo-512.png",
      "identifier": {
        "@type": "PropertyValue",
        "propertyID": "URSB Registration Number",
        "value": "80020000000000"
      },
      "sameAs": [
        "https://www.facebook.com/examplelakeresort",
        "https://www.instagram.com/examplelakeresort",
        "https://www.linkedin.com/company/example-lake-resort",
        "https://www.tripadvisor.com/Hotel_Review-EXAMPLE",
        "https://maps.google.com/?cid=000000000000000000"
      ]
    },
    {
      "@type": "Resort",
      "@id": "https://www.example-resort.ug/#resort",
      "name": "Example Lake Resort",
      "parentOrganization": { "@id": "https://www.example-resort.ug/#org" },
      "url": "https://www.example-resort.ug/",
      "image": [
        "https://www.example-resort.ug/images/aerial-16x9.jpg",
        "https://www.example-resort.ug/images/pool-4x3.jpg"
      ],
      "description": "Lakeside resort on Lake Victoria, 40 minutes from Entebbe International Airport, with 32 cottages, pool, spa and conference hall.",
      "telephone": "+256 700 000000",
      "email": "reservations@example-resort.ug",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "Plot 1, Example Road, Garuga",
        "addressLocality": "Entebbe",
        "addressRegion": "Wakiso District",
        "addressCountry": "UG"
      },
      "geo": { "@type": "GeoCoordinates", "latitude": 0.0000, "longitude": 32.0000 },
      "hasMap": "https://maps.google.com/?cid=000000000000000000",
      "checkinTime": "14:00",
      "checkoutTime": "11:00",
      "numberOfRooms": 32,
      "petsAllowed": false,
      "starRating": { "@type": "Rating", "ratingValue": "4" },
      "priceRange": "UGX 350,000 - 1,200,000 per night",
      "currenciesAccepted": "UGX, USD",
      "paymentAccepted": "Cash, MTN Mobile Money, Airtel Money, Visa, Mastercard",
      "amenityFeature": [
        { "@type": "LocationFeatureSpecification", "name": "Outdoor swimming pool", "value": true },
        { "@type": "LocationFeatureSpecification", "name": "Free Wi-Fi", "value": true },
        { "@type": "LocationFeatureSpecification", "name": "Airport shuttle (Entebbe)", "value": true },
        { "@type": "LocationFeatureSpecification", "name": "Conference hall (150 seats)", "value": true }
      ],
      "openingHoursSpecification": {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
        "opens": "00:00",
        "closes": "23:59"
      },
      "makesOffer": [
        {
          "@type": "Offer",
          "name": "Deluxe Lake-View Cottage, Bed & Breakfast",
          "url": "https://www.example-resort.ug/rooms/deluxe-cottage",
          "priceSpecification": {
            "@type": "UnitPriceSpecification",
            "price": 450000,
            "priceCurrency": "UGX",
            "unitText": "per night, 2 adults, breakfast included"
          },
          "itemOffered": {
            "@type": "HotelRoom",
            "name": "Deluxe Lake-View Cottage",
            "bed": { "@type": "BedDetails", "typeOfBed": "King", "numberOfBeds": 1 },
            "occupancy": { "@type": "QuantitativeValue", "maxValue": 3 }
          }
        },
        {
          "@type": "Offer",
          "name": "Weekend Getaway Package (2 nights, full board)",
          "url": "https://www.example-resort.ug/packages/weekend-getaway",
          "price": 1500000,
          "priceCurrency": "UGX",
          "validFrom": "2026-12-01",
          "validThrough": "2027-03-31",
          "availability": "https://schema.org/InStock"
        }
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://www.example-resort.ug/#website",
      "url": "https://www.example-resort.ug/",
      "name": "Example Lake Resort",
      "publisher": { "@id": "https://www.example-resort.ug/#org" },
      "inLanguage": "en-UG"
    }
  ]
}
```
Notes: do not add `aggregateRating` for your own reviews (Google self-serving review policy). Link TripAdvisor/Booking/Google reviews via `sameAs` instead. Seasonal hours or prices: use `validFrom`/`validThrough`.

### B. Microfinance / loan company (FinancialService + LoanOrCredit)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": ["FinancialService", "Organization"],
      "@id": "https://www.example-credit.ug/#org",
      "name": "Example Credit",
      "legalName": "Example Credit Uganda Limited",
      "alternateName": "ECU",
      "url": "https://www.example-credit.ug/",
      "logo": "https://www.example-credit.ug/logo-512.png",
      "description": "Licensed money lender providing business and salary loans to SMEs and salaried workers in Kampala, Wakiso and Mukono.",
      "foundingDate": "2018-05-10",
      "founder": { "@type": "Person", "name": "Jane Example", "sameAs": "https://www.linkedin.com/in/jane-example" },
      "telephone": "+256 312 000000",
      "email": "loans@example-credit.ug",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "Plot 10, Example Street, 2nd Floor",
        "addressLocality": "Kampala",
        "addressRegion": "Central Region",
        "addressCountry": "UG"
      },
      "geo": { "@type": "GeoCoordinates", "latitude": 0.3136, "longitude": 32.5811 },
      "areaServed": [
        { "@type": "City", "name": "Kampala" },
        { "@type": "AdministrativeArea", "name": "Wakiso District" },
        { "@type": "AdministrativeArea", "name": "Mukono District" }
      ],
      "openingHoursSpecification": [
        { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "08:30", "closes": "17:00" },
        { "@type": "OpeningHoursSpecification", "dayOfWeek": "Saturday", "opens": "09:00", "closes": "13:00" }
      ],
      "identifier": [
        { "@type": "PropertyValue", "propertyID": "URSB Registration Number", "value": "80020000000001" },
        { "@type": "PropertyValue", "propertyID": "Regulator licence number (e.g. UMRA money-lender licence)", "value": "EXAMPLE-0000" }
      ],
      "sameAs": [
        "https://www.facebook.com/examplecredit",
        "https://www.linkedin.com/company/example-credit",
        "https://x.com/examplecredit",
        "https://maps.google.com/?cid=000000000000000001"
      ],
      "hasOfferCatalog": {
        "@type": "OfferCatalog",
        "name": "Loan products",
        "itemListElement": [
          {
            "@type": "Offer",
            "url": "https://www.example-credit.ug/loans/sme-business-loan",
            "eligibleRegion": { "@type": "Country", "name": "UG" },
            "itemOffered": {
              "@type": "LoanOrCredit",
              "name": "SME Business Loan",
              "description": "Working-capital loan for registered businesses trading at least 6 months.",
              "amount": {
                "@type": "MonetaryAmount",
                "minValue": 1000000,
                "maxValue": 50000000,
                "currency": "UGX"
              },
              "loanTerm": { "@type": "QuantitativeValue", "minValue": 3, "maxValue": 24, "unitCode": "MON" },
              "interestRate": { "@type": "QuantitativeValue", "value": 3.5, "unitText": "percent per month, reducing balance" },
              "annualPercentageRate": { "@type": "QuantitativeValue", "value": 48, "unitText": "percent (illustrative, all fees included)" },
              "requiredCollateral": "Land title, logbook or chattel; or two guarantors for loans under UGX 5,000,000",
              "feesAndCommissionsSpecification": "https://www.example-credit.ug/loans/fees",
              "provider": { "@id": "https://www.example-credit.ug/#org" }
            }
          },
          {
            "@type": "Offer",
            "url": "https://www.example-credit.ug/loans/salary-loan",
            "itemOffered": {
              "@type": "LoanOrCredit",
              "name": "Salary Advance Loan",
              "amount": { "@type": "MonetaryAmount", "minValue": 200000, "maxValue": 10000000, "currency": "UGX" },
              "loanTerm": { "@type": "QuantitativeValue", "minValue": 1, "maxValue": 12, "unitCode": "MON" },
              "provider": { "@id": "https://www.example-credit.ug/#org" }
            }
          }
        ]
      }
    },
    {
      "@type": "WebSite",
      "@id": "https://www.example-credit.ug/#website",
      "url": "https://www.example-credit.ug/",
      "name": "Example Credit",
      "publisher": { "@id": "https://www.example-credit.ug/#org" }
    }
  ]
}
```
Notes:
- Rates, fees and collateral must match the visible product page and regulatory disclosures exactly. Lending is a YMYL (Your Money or Your Life) category, and inaccurate markup is a trust risk.
- `interestRate`/`annualPercentageRate` accept Number or QuantitativeValue. Using a plain Number (for example `"annualPercentageRate": 48`) is the safest validator option.
- For a deposit-taking SACCO or bank, `BankOrCreditUnion` is the more specific FinancialService subtype.

### C. Telecom / internet service provider (Organization + branch LocalBusiness + Service offers)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Corporation",
      "@id": "https://www.example-net.co.ug/#org",
      "name": "ExampleNet",
      "legalName": "ExampleNet Uganda Limited",
      "url": "https://www.example-net.co.ug/",
      "logo": "https://www.example-net.co.ug/logo-512.png",
      "description": "Fibre and fixed-wireless internet provider for homes and businesses in Kampala, Entebbe, Jinja and Mbarara.",
      "foundingDate": "2015",
      "telephone": "+256 200 000000",
      "email": "support@example-net.co.ug",
      "contactPoint": [
        { "@type": "ContactPoint", "contactType": "customer support", "telephone": "+256 200 000000", "availableLanguage": ["English", "Luganda"], "hoursAvailable": { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"], "opens": "00:00", "closes": "23:59" } },
        { "@type": "ContactPoint", "contactType": "sales", "telephone": "+256 700 000001", "contactOption": "TollFree" }
      ],
      "areaServed": [
        { "@type": "City", "name": "Kampala" },
        { "@type": "City", "name": "Entebbe" },
        { "@type": "City", "name": "Jinja" },
        { "@type": "City", "name": "Mbarara" }
      ],
      "identifier": [
        { "@type": "PropertyValue", "propertyID": "URSB Registration Number", "value": "80020000000002" },
        { "@type": "PropertyValue", "propertyID": "UCC licence number", "value": "EXAMPLE-UCC-0000" }
      ],
      "knowsAbout": ["Fibre-to-the-home", "Dedicated internet access", "Fixed wireless", "Managed Wi-Fi"],
      "sameAs": [
        "https://www.facebook.com/examplenetug",
        "https://x.com/examplenetug",
        "https://www.linkedin.com/company/examplenet-uganda",
        "https://www.youtube.com/@examplenetug",
        "https://www.crunchbase.com/organization/examplenet"
      ],
      "subOrganization": { "@id": "https://www.example-net.co.ug/branches/kampala#branch" }
    },
    {
      "@type": "LocalBusiness",
      "@id": "https://www.example-net.co.ug/branches/kampala#branch",
      "name": "ExampleNet Service Centre - Kampala",
      "parentOrganization": { "@id": "https://www.example-net.co.ug/#org" },
      "url": "https://www.example-net.co.ug/branches/kampala",
      "image": "https://www.example-net.co.ug/images/kampala-shop.jpg",
      "telephone": "+256 200 000000",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "Plot 5, Example Avenue",
        "addressLocality": "Kampala",
        "addressCountry": "UG"
      },
      "geo": { "@type": "GeoCoordinates", "latitude": 0.3200, "longitude": 32.5800 },
      "openingHoursSpecification": {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"],
        "opens": "08:00",
        "closes": "18:00"
      }
    },
    {
      "@type": "Service",
      "@id": "https://www.example-net.co.ug/home-fibre#service",
      "name": "Home Fibre Internet",
      "serviceType": "Fibre-to-the-home broadband",
      "provider": { "@id": "https://www.example-net.co.ug/#org" },
      "areaServed": { "@type": "City", "name": "Kampala" },
      "url": "https://www.example-net.co.ug/home-fibre",
      "offers": {
        "@type": "AggregateOffer",
        "priceCurrency": "UGX",
        "lowPrice": 150000,
        "highPrice": 450000,
        "offerCount": 3,
        "offers": [
          {
            "@type": "Offer",
            "name": "Home Fibre 20 Mbps, unlimited",
            "priceSpecification": { "@type": "UnitPriceSpecification", "price": 150000, "priceCurrency": "UGX", "unitText": "per month", "referenceQuantity": { "@type": "QuantitativeValue", "value": 1, "unitCode": "MON" } },
            "availability": "https://schema.org/InStock"
          },
          {
            "@type": "Offer",
            "name": "Home Fibre 50 Mbps, unlimited",
            "priceSpecification": { "@type": "UnitPriceSpecification", "price": 250000, "priceCurrency": "UGX", "unitText": "per month" }
          },
          {
            "@type": "Offer",
            "name": "Home Fibre 100 Mbps, unlimited",
            "priceSpecification": { "@type": "UnitPriceSpecification", "price": 450000, "priceCurrency": "UGX", "unitText": "per month" }
          }
        ]
      }
    }
  ]
}
```
Notes:
- schema.org has no dedicated telecom/ISP LocalBusiness subtype (to my knowledge; check schema.org). The pattern above (Corporation + branch LocalBusiness + Service/AggregateOffer) is the conventional workaround.
- The same pattern fits other service companies (security firms, logistics, IT services). For professional services, use the `ProfessionalService` subtype or a specific one such as `AccountingService` or `LegalService`.

### D. Content-page add-ons (any business)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.example.ug/" },
        { "@type": "ListItem", "position": 2, "name": "Blog", "item": "https://www.example.ug/blog/" },
        { "@type": "ListItem", "position": 3, "name": "How to choose a business loan in Uganda" }
      ]
    },
    {
      "@type": "BlogPosting",
      "headline": "How to choose a business loan in Uganda",
      "datePublished": "2026-11-20",
      "dateModified": "2026-12-01",
      "author": { "@type": "Person", "name": "Jane Example", "jobTitle": "Head of Credit", "url": "https://www.example.ug/team/jane-example", "sameAs": "https://www.linkedin.com/in/jane-example" },
      "publisher": { "@id": "https://www.example.ug/#org" },
      "image": "https://www.example.ug/images/blog/business-loan-16x9.jpg",
      "mainEntityOfPage": "https://www.example.ug/blog/choose-business-loan-uganda"
    }
  ]
}
```
FAQPage example (use only where the Q&A is visible on the page; no Google rich result since May 2026, still valid schema.org):
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "Do you accept Mobile Money?", "acceptedAnswer": { "@type": "Answer", "text": "Yes. We accept MTN Mobile Money and Airtel Money for deposits and repayments." } }
  ]
}
```
