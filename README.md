# Awesome AI Search Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Getting brands and web pages found, cited, and recommended in AI answers from ChatGPT, Google AI Overviews, AI Mode, Gemini, Perplexity, Claude, and Microsoft Copilot.

AI search visibility is how often, how prominently, and how accurately AI answers name or cite a brand or page. The work of improving it goes by several names: answer engine optimization (AEO), generative engine optimization (GEO), AI SEO, and LLM optimization (LLMO). All of them build on search engine optimization (SEO).

This list favors the engines' own documentation, peer-reviewed research, and studies that publish their method. Every link was opened or confirmed in December 2026.

[GetRecited](https://getrecited.com), an AI search visibility platform, maintains this list. Our own pages are labeled "Published by the maintainer", and competitors are listed on the same terms.

<!--The FAQ cites sources that also appear in the list.-->
<!--lint disable double-link-->

## Contents

- [Key Terms](#key-terms)
- [Start Here](#start-here)
- [Official Engine Documentation](#official-engine-documentation)
- [AI Crawlers and User Agents](#ai-crawlers-and-user-agents)
- [Standards and Protocols](#standards-and-protocols)
- [Research Papers](#research-papers)
- [Industry Studies and Data](#industry-studies-and-data)
- [Measurement](#measurement)
- [AI Visibility Platforms](#ai-visibility-platforms)
- [Open Source Tools](#open-source-tools)
- [Audit and Technical SEO Tools](#audit-and-technical-seo-tools)
- [Agent Skills and MCP Servers](#agent-skills-and-mcp-servers)
- [Agentic Commerce](#agentic-commerce)
- [Courses, Guides, and Books](#courses-guides-and-books)
- [News and Community](#news-and-community)
- [Frequently Asked Questions](#frequently-asked-questions)

## Key Terms

| Term                                 | Meaning                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| AI search visibility                 | How often, how prominently, and how accurately AI answers name or cite a brand or page.                            |
| Answer engine optimization (AEO)     | Getting a brand or page into direct answers, as a named recommendation or a cited source.                          |
| Generative engine optimization (GEO) | The same goal, named for the generative engines that write the answers. The term comes from a 2023 research paper. |
| AI SEO, LLM SEO, LLMO                | Umbrella labels for the same work. "AI SEO" can also mean using AI tools to do SEO.                                |
| Search engine optimization (SEO)     | Making pages crawlable, indexable, and useful enough to rank. AI engines that search the web depend on it.         |
| Mention                              | An AI answer names the brand, with or without a link.                                                              |
| Citation                             | An AI answer links to a page as a source.                                                                          |
| Share of voice                       | A brand's mentions as a share of all brand mentions across a tracked set of prompts.                               |
| Query fan-out                        | An engine runs several related searches for one prompt, then answers from the combined results.                    |
| Grounding                            | Basing an answer on retrieved web pages instead of the model's memory alone.                                       |

## Start Here

Five resources to read first.

- [Google's Guide to Optimizing for Generative AI Features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) - Google's own position on AEO and GEO, including which popular tactics to ignore.
- [GEO in 2026: What's Changed and What Works](https://about.ads.microsoft.com/en/blog/post/december-2026/geo-in-2026-whats-changed-what-still-works) - Microsoft follows one shopping request from discovery to decision and shows what each step needs from a page.
- [Optimizing Visibility in Generative Engines: A Critical Survey](https://arxiv.org/abs/2607.14035) - Reviews 45 studies published from 2023 to 2026 and separates proven effects from assumptions.
- [LearningAISearch.com](https://learningaisearch.com/) - Aleyda Solis's free roadmap from fundamentals to technical setup, content, and tools.
- [The AI Search Manual](https://ipullrank.com/ai-search-manual) - iPullRank's free 26-chapter book on retrieval, query fan-out, content engineering, and measurement.

## Official Engine Documentation

What the engines say about how they find, use, and cite web pages.

### Google

- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) - The basics that Google says also apply to AI Overviews and AI Mode.
- [Google Search Essentials](https://developers.google.com/search/docs/essentials) - Minimum technical, spam, and quality requirements for appearing in Search.
- [Creating Helpful, Reliable, People-First Content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) - Self-assessment questions for content quality, including experience, expertise, authority, and trust (E-E-A-T).
- [Attribution and Factuality in Search Generative AI Features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) - How Google picks the pages it links in AI answers, checks claims, and handles misattribution.
- [Search Generative AI Control](https://support.google.com/webmasters/answer/16908024) - Search Console setting that includes or excludes a site from AI Overviews, AI Mode, and AI features in Discover.
- [Robots Meta Tag Specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Page and text-level controls such as `nosnippet`, `data-nosnippet`, and `max-snippet`.
- [Guidance on Generative AI Content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) - When AI-written content is acceptable and when it becomes scaled content abuse.
- [Spam Policies for Google Web Search](https://developers.google.com/search/docs/essentials/spam-policies) - Tactics that can lower a page's ranking or remove it from results.

### Microsoft Bing and Copilot

- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) - Bing's rules for indexing, ranking, and eligibility for grounding in AI answers.
- [Clearer Preferences for Training and Grounding](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/) - New AI Training and AI Grounding preferences replace `NOARCHIVE` and `NOCACHE` from February 2027.
- [Optimizing Your Content for Inclusion in AI Search Answers](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) - Microsoft's advice on structure, clarity, and snippet-ready passages.

### OpenAI, Perplexity, and Anthropic

- [Searching the Web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) - How ChatGPT searches, cites sources, and uses location.
- [Claude Web Search Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) - How Claude requests searches and returns cited sources through the API.

Each company's crawler documentation is linked in the next section.

## AI Crawlers and User Agents

Many operators run separate bots for search, user requests, and training, so a site can stay citable while opting out of training. The table shows the robots.txt names published by each operator.

| Operator   | Search and citation | User-requested fetch                                                                                              | Training                                   | Documentation                                                                                                                                         |
| ---------- | ------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Amazon     | `Amzn-SearchBot`    | `Amzn-User`                                                                                                       | `Amazonbot`                                | [Amazon crawlers](https://developer.amazon.com/docs/amazonbot/amazonbot)                                                                              |
| Anthropic  | `Claude-SearchBot`  | `Claude-User`                                                                                                     | `ClaudeBot`                                | [Anthropic crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| Apple      | `Applebot`          | None listed                                                                                                       | `Applebot-Extended` (control token)        | [About Applebot](https://support.apple.com/en-us/119829)                                                                                              |
| DuckDuckGo | `DuckAssistBot`     | None listed                                                                                                       | None, not used for training                | [DuckAssistBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot)                                                                   |
| Google     | `Googlebot`         | [Listed separately](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) | `Google-Extended` (control token)          | [Google crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)                                               |
| Meta       | `Meta-WebIndexer`   | `Meta-ExternalFetcher`                                                                                            | `Meta-ExternalAgent`                       | [Meta web crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)                                                    |
| Microsoft  | `Bingbot`           | See documentation                                                                                                 | AI Training preference, from February 2027 | [Bing crawlers](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0)                                                           |
| Mistral    | `MistralAI-Index`   | `MistralAI-User`                                                                                                  | `MistralAI-Training`                       | [Mistral crawlers](https://docs.mistral.ai/robots)                                                                                                    |
| OpenAI     | `OAI-SearchBot`     | `ChatGPT-User`                                                                                                    | `GPTBot`                                   | [OpenAI crawlers](https://developers.openai.com/api/docs/bots)                                                                                        |
| Perplexity | `PerplexityBot`     | `Perplexity-User`                                                                                                 | None, not used for foundation models       | [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)                                                                  |

A control token is a robots.txt name with no bot of its own, so it never appears in server logs. Amazon, Meta, OpenAI, and Perplexity say that user-requested fetches may not follow robots.txt.

- [Verify Requests from Google Crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) - How to confirm that a request claiming to be Googlebot is real.
- [Known Agents](https://knownagents.com/) - Directory and analytics for AI agents and bots, formerly Dark Visitors.
- [Crawler User Agents](https://github.com/monperrus/crawler-user-agents) - Machine-readable patterns for spotting bots in server logs.
- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community blocklist of AI crawlers. Copying it whole also blocks search bots such as `OAI-SearchBot`, which removes a site from their answers.
- [CCBot](https://commoncrawl.org/ccbot) - Common Crawl's bot, which builds the open web archive.
- [The Rise of the AI Crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler) - Vercel's traffic analysis of how AI crawlers handle JavaScript and assets.

## Standards and Protocols

- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/info/rfc9309/) - The formal robots.txt standard.
- [Schema.org](https://schema.org/) - Shared vocabulary for describing organizations, products, articles, and other entities in structured data.
- [Introduction to Structured Data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Google's guide to JSON-LD, Microdata, and RDFa.
- [Sitemaps XML Format](https://www.sitemaps.org/protocol.html) - The protocol for listing a site's URLs and when each one changed.
- [IndexNow](https://www.indexnow.org/) - Protocol for telling participating search engines, including Bing, that a page changed.
- [llms.txt](https://llmstxt.org/) - Proposal for a Markdown file that helps AI agents use a website.
- [IETF AI Preferences Working Group](https://datatracker.ietf.org/wg/aipref/about/) - Standards work on stating how content may be used by AI systems.
- [IETF Web Bot Auth Working Group](https://datatracker.ietf.org/wg/webbotauth/about/) - Standards work on cryptographic identity for bots and agents.
- [Really Simple Licensing](https://rslstandard.org/) - Open standard for publishing machine-readable content licensing terms.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Open protocol that connects AI applications to external data and tools.
- [WebMCP](https://github.com/webmachinelearning/webmcp) - Draft browser API that lets a web page offer tools to AI agents.
- [NLWeb](https://github.com/nlweb-ai/NLWeb) - Reference implementation of a natural language interface for websites.

## Research Papers

### Foundations

- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - The paper that named the field, with GEO-bench and visibility gains of up to 40% in its test setting (KDD 2024).
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Human audit of four engines in which only 51.5% of generated sentences were fully supported by citations (EMNLP Findings 2023).
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper, which explains the mechanism behind cited answers (NeurIPS 2020).

### What Gets Cited

- [What Gets Cited: Competitive GEO in AI Answer Engines](https://arxiv.org/abs/2605.25517) - Runs 252,000 controlled trials and finds relevance and position matter most, while formatting-only edits do little.
- [Understanding ChatGPT Citations](https://arxiv.org/abs/2610.15382) - Tracks how ChatGPT rewrites queries, retrieves pages, and chooses sources across four production settings (WSDM 2027).
- [From Citation Selection to Citation Absorption](https://arxiv.org/abs/2604.25707) - Separates being cited from shaping the answer, using 21,143 citations across three platforms.
- [Diagnosing and Repairing Citation Failures](https://arxiv.org/abs/2603.09296) - Taxonomy of why pages are not cited, plus an agent that fixes them with small edits (NeurIPS 2026).
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Large comparison showing that AI search leans toward earned media over brand-owned pages.
- [What Evidence Do Language Models Find Convincing?](https://arxiv.org/abs/2402.11782) - Models weigh relevance heavily and mostly ignore cues such as scientific references or neutral tone (ACL 2024).
- [AutoGEO: What Generative Search Engines Like](https://arxiv.org/abs/2510.11438) - Learns engine preferences automatically and rewrites pages to match them (ICLR 2026).

### Reality Checks

- [C-SEO Bench: Does Conversational SEO Work?](https://arxiv.org/abs/2506.11097) - Most conversational SEO rewrites were ineffective, and traditional SEO worked better (NeurIPS 2025).
- [SAGEO Arena](https://arxiv.org/abs/2602.12187) - Tests optimization through the full search pipeline, where many methods hurt retrieval and reranking (KDD 2026).
- [The Discovery Gap](https://arxiv.org/abs/2601.00912) - ChatGPT recognized 99.4% of 112 startups by name but surfaced them in only 3.3% of discovery queries.
- [Disentangling AEO from Platform Growth](https://arxiv.org/abs/2606.04362) - Natural experiment showing how much claimed AEO growth is simply ChatGPT growing.

### Measuring Visibility

- [Don't Measure Once](https://arxiv.org/abs/2604.07585) - Argues that visibility is a distribution, so one answer is not a measurement.
- [Quantifying Uncertainty in AI Visibility](https://arxiv.org/abs/2603.08924) - Confidence intervals and sample size guidance for citation metrics.
- [Generative Engine Optimization at Scale](https://arxiv.org/abs/2606.20065) - Studies 100,000+ responses for 100+ brands, with first-run visibility from 73% for household names to 11% for small brands.
- [What Current AI Benchmarks Leave Unmeasured](https://arxiv.org/abs/2608.06202) - Finds that ChatGPT's interface and OpenAI's API give different answers and cite different sources.

### Commerce, Agents, and Manipulation

- [E-GEO: A Testbed for E-Commerce](https://arxiv.org/abs/2511.20867) - Product queries paired with real listings for testing which descriptions AI shopping assistants prefer (NeurIPS 2026).
- [MCP vs RAG vs NLWeb vs HTML](https://arxiv.org/abs/2511.23281) - Agents completed shopping tasks faster and more accurately through RAG, MCP, or NLWeb than through raw HTML.
- [One Polluted Page Is Enough](https://arxiv.org/abs/2606.13610) - A single manipulated page led models to recommend fake products in up to 27% of cases (EMNLP Findings 2026).
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) - Shows how prompt injection in web pages changes source rankings (EMNLP 2024).
- [Generative Engine Optimization Creates Underexamined Risks](https://arxiv.org/abs/2606.12439) - Position paper on concentrated influence and undisclosed commercial content in AI answers (ICML 2026).

## Industry Studies and Data

Vendors ran most of these studies, so check the method and date before you quote a number.

- [Do People Click on Links in Google AI Summaries?](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/) - Pew Research Center browsing data from March 2025, with 8% of visits leading to a click when a summary appeared and 15% without one.
- [AIs Are Highly Inconsistent When Recommending Brands](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/) - SparkToro's 2,961 prompt runs by 600 volunteers, with identical brand lists less than 1 time in 100.
- [AI Search Has a Citation Problem](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php) - Tow Center test of eight AI search tools, which answered more than 60% of news source queries incorrectly.
- [AI Overviews Reduce Clicks by 58%](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/) - Ahrefs estimate of lost clicks for top-ranking pages.
- [AI Overview Citations and the Top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/) - Data from 863,000 results pages showing 38% of cited pages also rank in the top 10, down from 76%.
- [Only 12% of AI Cited URLs Rank in Google's Top 10](https://ahrefs.com/blog/ai-search-overlap/) - Compares citations from ChatGPT, Gemini, Copilot, and Perplexity with search rankings for the same prompt.
- [We Tracked 1,885 Pages Adding Schema](https://ahrefs.com/blog/schema-ai-citations/) - Controlled comparison that found almost no change in AI citations.
- [How ChatGPT Does Query Fan-Out](https://ahrefs.com/blog/query-fan-out-chatgpt/) - Analysis of 15 million searches that ChatGPT ran to answer prompts.
- [AI Citation Drift](https://www.sistrix.com/blog/ai-citation-drift-how-stable-are-sources-in-ai-search-results/) - SISTRIX followed 82,619 prompts for 17 weeks and found 56% of AI Mode sources and 74% of ChatGPT sources changed weekly.
- [Schema Markup and AI Put to the Test](https://www.searchviu.com/en/guides/schema-markup-ai/) - Direct-fetch experiment in which no assistant reported a price that existed only in JSON-LD.
- [API Results vs Scraped AI Answers](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results/) - Surfer's 1,000-prompt comparison, with 30% overlap at best between API and interface results.
- [llms.txt Adoption Report](https://www.rankability.com/blog/llms-txt-adoption/) - Rankability's scan of the top 10,000 domains, with downloadable data.
- [2026 AEO and GEO Benchmarks](https://www.conductor.com/academy/aeo-geo-benchmarks-report/) - Conductor's AI referral traffic and AI Overview figures for 10 industries.
- [Web Almanac: Generative AI](https://almanac.httparchive.org/en/2025/generative-ai) - HTTP Archive data on llms.txt, browser AI, and signs of AI-written pages.
- [Web Almanac: SEO](https://almanac.httparchive.org/en/2025/seo) - How the web handles crawlability, metadata, and structured data in practice.
- [Awesome GEO Benchmarks](https://github.com/Albert-Weasker/awesome-geo-benchmarks) - Open JSON and CSV data on 8,835 pages cited by ChatGPT and Perplexity for 45 software brands.
- [GetRecited Open Index](https://getrecited.com/categories) - Free leaderboards of the brands AI engines recommend by software category, with the collected answers behind them. Published by the maintainer.

## Measurement

First-party data comes first. Trackers add the answers that never produce a click.

- [Search Console Generative AI Report](https://support.google.com/webmasters/answer/16984139) - Google's own data on how a site performs in AI Overviews and AI Mode.
- [Impressions, Position, and Clicks in Search Console](https://support.google.com/webmasters/answer/7042828) - How Google counts each metric, including inside AI features.
- [AI Visibility Insights in Bing Webmaster Tools](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/) - Citations, intents, topics, and citation share for Copilot and Bing AI answers.
- [Google Analytics Default Channel Group](https://support.google.com/analytics/answer/9756891) - Defines the AI Assistant channel for visits from ChatGPT, Gemini, Copilot, and similar tools.
- [Measuring Visibility in the AI Era](https://www.iab.com/guidelines/measuring-visibility-in-the-ai-era/) - IAB framework of shared metrics for brands and publishers.
- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) - Monitor and control which AI services access a site.
- [Cloudflare Radar AI Insights](https://radar.cloudflare.com/ai-insights) - Public data on AI crawler traffic and how many pages each platform crawls per visitor it refers.
- [AI Visibility Methodology](https://getrecited.com/methodology) - Numerators, denominators, and uncertainty rules for AI visibility metrics, and why percentages differ between tools. Published by the maintainer.

## AI Visibility Platforms

Commercial platforms that track brands in AI answers, in alphabetical order. Prices are monthly entry prices in US dollars, read from vendor pages between 21 and 25 December 2026.

| Platform                                                                 | AI engines on self-serve plans                                                      | Entry price                                | Free option                     |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------- |
| [Ahrefs Brand Radar](https://ahrefs.com/brand-radar)                     | ChatGPT, Gemini, Perplexity, AI Overviews, AI Mode; more with custom prompts        | $50 for custom prompts, $199 for the index | None listed                     |
| [AthenaHQ](https://athenahq.ai/)                                         | ChatGPT, Perplexity, AI Overviews, Gemini, Copilot on the free plan; 11 on Starter  | $295                                       | Free plan, 300 credits          |
| [GetRecited](https://getrecited.com/pricing) (maintainer)                | ChatGPT, Claude, Perplexity on Starter; Gemini and AI Overviews on Growth           | $99                                        | Free plan, one brand in ChatGPT |
| [Otterly.AI](https://otterly.ai/)                                        | 12 available; plan prices assume 4                                                  | $29                                        | 7-day trial                     |
| [Peec AI](https://peec.ai/)                                              | 3 of your choice, including ChatGPT, Perplexity, Gemini, AI Overviews, AI Mode      | $95                                        | None listed                     |
| [Profound](https://www.tryprofound.com/)                                 | Up to 11, on Enterprise only                                                        | Custom                                     | None listed                     |
| [Rankscale](https://rankscale.ai/)                                       | ChatGPT, AI Mode, Claude, and 15+ others on every plan                              | $99                                        | 7-day trial                     |
| [Scrunch](https://scrunch.com/)                                          | 8 on Core, including ChatGPT, Perplexity, Gemini, AI Overviews; Claude is an add-on | $250                                       | 7-day trial                     |
| [SE Visible](https://visible.seranking.com/)                             | ChatGPT, AI Overviews, AI Mode, Gemini, Copilot; Claude on higher plans             | $89                                        | Free trial                      |
| [Semrush AI Visibility](https://www.semrush.com/features/ai-visibility/) | ChatGPT, Google AI, Gemini, Perplexity                                              | $99 per domain, billed yearly              | Limited free plan               |

Before you buy, check which engines your plan includes, how prompts are counted, how often each prompt runs, whether you can read the full answers, and whether you can export the data.

- [AI Visibility Tools Compared](https://getrecited.com/compare) - Side-by-side prices, limits, and engines with sources, including where competitors are the better fit. Published by the maintainer.

## Open Source Tools

Trackers you can host yourself, plus building blocks for making a site easier for AI systems to read. Self-hosted trackers still need paid model or search APIs.

- [Elmo](https://github.com/elmohq/elmo) - Tracks how ChatGPT, Claude, Perplexity, Gemini, Copilot, Grok, and AI Overviews mention and cite a brand.
- [Canonry](https://github.com/Canonry/canonry) - Agent-first platform for monitoring and acting on mentions and citations.
- [Ansvisor](https://github.com/ansvisor/ansvisor) - AEO and GEO platform covering seven AI engines, with content opportunities.
- [GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker) - Prompt tracker with a dashboard, command line, and MCP server, with results by country.
- [OneGlanse](https://github.com/oneglanse/oneglanse) - Collects answers through the real product interfaces instead of APIs.
- [CrawlSEO](https://github.com/crawlseo/crawlseo) - Combines Search Console data, AI Overview and AI Mode clicks, a site crawler, and Core Web Vitals.
- [WebSearcher](https://github.com/gitronald/WebSearcher) - Python package for collecting and parsing search results pages, built for research.
- [GEO-bench](https://github.com/GEO-optim/GEO) - Code and benchmark from the original GEO paper.
- [Dualmark](https://github.com/dodopayments/dualmark) - Serves Markdown to AI agents and HTML to people from the same URL.
- [llms.txt Hub](https://github.com/thedaviddias/llms-txt-hub) - Directory of sites and tools that use llms.txt.
- [Web Bot Auth](https://github.com/cloudflare/web-bot-auth) - Cloudflare's libraries for signing and verifying bot requests.
- [schema-dts](https://github.com/google/schema-dts) - Google's TypeScript types for valid Schema.org JSON-LD.

## Audit and Technical SEO Tools

### AI and Agent Readiness

- [Lighthouse Agentic Browsing](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) - Chrome's experimental checks for how well a page works for AI agents.
- [Build Agent-Friendly Websites](https://web.dev/articles/ai-agent-site-ux) - Google's design practices for sites used by both people and agents.
- [Is Your Site Agent-Ready?](https://isitagentready.com/) - Free scan for robots.txt AI rules, Markdown responses, MCP, and commerce protocols.
- [GEO Optimizer](https://github.com/Auriti-Labs/geo-optimizer-skill) - Command line and MCP audit of crawler access, structured data, and content.
- [Agentic SEO](https://github.com/addyosmani/agentic-seo) - Addy Osmani's command line audit for content that AI coding agents read.
- [AI Search Grader](https://www.hubspot.com/ai-search-grader) - HubSpot's free check of how ChatGPT, Perplexity, and Gemini describe a brand.
- [Free AI Visibility Audit](https://getrecited.com/audit) - PDF report on whether AI assistants name a brand, what they say, and what to fix first. Published by the maintainer.

### Technical SEO

- [Google Search Console](https://search.google.com/search-console/about) - Indexing, performance, and AI feature reports straight from Google.
- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) - Indexing and AI citation reports for Bing and Copilot.
- [Rich Results Test](https://search.google.com/test/rich-results) - Checks which Google rich results a page's structured data supports.
- [Schema Markup Validator](https://validator.schema.org/) - Validates any Schema.org markup, beyond what Google uses.
- [robots.txt Validator](https://technicalseo.com/tools/robots-txt/) - Tests whether a given bot can crawl a URL.
- [PageSpeed Insights](https://pagespeed.web.dev/) - Lab and field data on Core Web Vitals.
- [Unlighthouse](https://github.com/harlan-zw/unlighthouse) - Runs Lighthouse across every page of a site.
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) - Desktop crawler for technical audits, free for small sites.
- [Sitebulb](https://sitebulb.com/) - Desktop and cloud crawler that explains and prioritizes issues.
- [SEOnaut](https://github.com/StJudeWasHere/seonaut) - Open source site auditor that groups issues by severity.
- [advertools](https://github.com/eliasdabbas/advertools) - Python library for crawling, sitemap, robots.txt, and log file analysis.
- [OpenSEO](https://github.com/every-app/open-seo) - Open source alternative to Semrush and Ahrefs.
- [AlsoAsked](https://alsoasked.com/) - Maps "People Also Ask" questions, a useful source of prompts to track.

## Agent Skills and MCP Servers

- [Google Search Console MCP](https://github.com/AminForou/mcp-gsc) - Lets an AI assistant query Search Console data.
- [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) - Google's official server for Analytics reports and real-time data.
- [Claude SEO](https://github.com/AgriciDaniel/claude-seo) - Claude Code skill covering technical SEO, schema, AEO, GEO, and agent readiness.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Skills for SEO, copywriting, conversion, and analytics that work with several coding agents.
- [GetRecited MCP](https://github.com/GetRecited/getrecited-mcp) - Read-only servers and skills for querying AI visibility data. Published by the maintainer.

## Agentic Commerce

How products get into AI shopping answers, and how agents buy them.

- [Agentic Commerce Protocol](https://www.agenticcommerce.dev/) - Open standard from OpenAI and Stripe for purchases made through AI agents.
- [Universal Commerce Protocol](https://ucp.dev/) - Open standard that connects platforms, agents, and businesses.
- [Google UCP Guide](https://developers.google.com/merchant/ucp) - How merchants enable buying in AI Mode and Gemini.
- [OpenAI Product Feed Schema](https://developers.openai.com/commerce/specs/file-upload/products) - Product fields for being discovered in ChatGPT.
- [Google Merchant Center Product Data](https://support.google.com/merchants/answer/7052112) - The product attributes Google uses to match items to queries.
- [How to Get Products Into ChatGPT and Google AI Shopping](https://getrecited.com/guides/get-products-in-chatgpt-shopping) - Steps and required fields by store platform. Published by the maintainer.

## Courses, Guides, and Books

- [Answer Engine Optimization Course](https://ahrefs.com/academy/aeo-course) - Free video course from Ahrefs on how AI search works and how to earn citations.
- [Introduction to Generative Engine Optimization](https://www.open.edu/openlearncreate/course/view.php?id=15505) - Free one-hour beginner course on OpenLearn Create.
- [AI Search Content Optimization Checklist](https://www.aleydasolis.com/en/ai-search/ai-search-optimization-checklist/) - Aleyda Solis's working checklist, updated in September 2026.
- [What Is Generative Engine Optimization?](https://searchengineland.com/what-is-generative-engine-optimization-geo-444418) - Search Engine Land's explainer on GEO and how it relates to SEO.
- [How to Get Your Brand Recommended by ChatGPT](https://getrecited.com/guides/get-recommended-by-chatgpt) - Seven steps based on the engines' documentation and published research. Published by the maintainer.
- [How AI Search Grounding Works](https://dejan.ai/blog/grounding/) - Compares how Google, OpenAI, and Anthropic retrieve and cite pages.
- [LearningSEO.io](https://learningseo.io/) - Free SEO roadmap built from vetted guides and tools.
- [Beginner's Guide to SEO](https://moz.com/beginners-guide-to-seo) - Moz's long-running introduction to search.
- [Answer Engine Optimization](https://www.oreilly.com/library/view/answer-engine-optimization/0642572275549/) - O'Reilly book by Rodrigo Stockebrand on making content findable and citable by AI systems.

## News and Community

- [Search Engine Land](https://searchengineland.com/) - Daily news and guides on SEO, paid search, and AI search.
- [Search Engine Roundtable](https://www.seroundtable.com/) - Barry Schwartz's daily coverage of search changes and community reports.
- [Search Engine Journal](https://www.searchenginejournal.com/) - News and analysis on SEO and AI search.
- [SEOFOMO](https://seofomo.co/) - Weekly newsletter on SEO and AI search by Aleyda Solis.
- [Growth Memo](https://www.growth-memo.com/) - Kevin Indig's data-led newsletter on organic growth and AI search.
- [Search and AI News You Can Use](https://www.mariehaynes.com/marie-haynes-newsletter/) - Marie Haynes's newsletter on search quality and AI.
- [Search Off the Record](https://developers.google.com/search/podcasts/search-off-the-record) - Podcast from Google's Search team.
- [Search with Candour](https://withcandour.co.uk/podcast) - Weekly podcast with practitioner interviews on SEO and AI search.
- [Crawling Mondays](https://www.youtube.com/@CrawlingMondaysbyAleyda) - Video series on SEO and AI search optimization.
- [The SEO Community](https://theseocommunity.com/) - Free Slack group for SEO professionals.
- [Women in Tech SEO](https://www.womenintechseo.com/) - Global community with mentoring, events, and resources.
- [The AEO Community](https://theaeocommunity.com/) - Community for marketers working on answer engine optimization.
- [r/TechSEO](https://www.reddit.com/r/TechSEO/) - Reddit forum for technical SEO questions.
- [brightonSEO](https://brightonseo.com/) - One of the largest search marketing conferences.

## Frequently Asked Questions

<!--lint disable no-heading-punctuation-->

### What is the difference between SEO, AEO, GEO, and AI SEO?

SEO helps pages rank in search results. AEO and GEO aim to get a brand or page named or cited in AI answers, and AI SEO is an umbrella term for both. The work overlaps heavily: [Google says](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) that optimizing for its generative AI features is "still SEO", and the [C-SEO Bench study](https://arxiv.org/abs/2506.11097) found traditional SEO more effective than most AI-specific rewrites.

### How do I get my website cited by ChatGPT?

Start by allowing `OAI-SearchBot`. [OpenAI says](https://developers.openai.com/api/docs/bots) that sites opted out of it are not shown in ChatGPT search answers. Then work on being retrieved: a [study of ChatGPT's production web search](https://arxiv.org/abs/2610.15382) found that pages retrieved more often, ranked higher, and closer to the query were more likely to be cited. In [252,000 controlled trials](https://arxiv.org/abs/2605.25517), explicit prices and a recent timestamp also helped, while formatting-only edits had little impact.

### Does blocking GPTBot remove my site from ChatGPT search?

No. `GPTBot` collects content that may train OpenAI's models, and `OAI-SearchBot` surfaces sites in ChatGPT search. [OpenAI documents them](https://developers.openai.com/api/docs/bots) as separate robots.txt settings, so you can block training and stay eligible for search.

### Does llms.txt improve AI search visibility?

Not in Google Search. [Google's guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) lists llms.txt among the things site owners can ignore. The [proposal itself](https://llmstxt.org/) is about helping agents use a website, and [Chrome's agentic browsing checks](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) look for the file. Treat it as an aid for agents and developer tools, not a ranking factor.

### Does schema markup increase AI citations?

Current tests show little direct effect. [Ahrefs](https://ahrefs.com/blog/schema-ai-citations/) tracked 1,885 pages that added JSON-LD and saw almost no change in citations. [Google](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) says structured data isn't required for generative AI search, but recommends keeping it for rich results.

### How do you measure AI search visibility?

Choose the questions your buyers ask, run each one several times on every engine, and report how often the brand is mentioned and cited. One run is not enough: [SparkToro](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/) found that ChatGPT and Google's AI return the same brand list less than 1 time in 100. Add first-party data from [Search Console](https://support.google.com/webmasters/answer/16984139) and [Bing Webmaster Tools](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/).

### Do AI Overviews reduce website traffic?

The evidence points that way. [Pew Research Center](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/) found that people clicked a search result in 8% of visits with an AI summary and 15% without one. [Ahrefs](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/) estimates a 58% lower clickthrough rate for top-ranking pages. Both studies are observational.

<!--lint enable no-heading-punctuation-->

## Related Lists

- [Awesome GEO](https://github.com/DavidHuji/Awesome-GEO) - Academic papers on generative engine optimization.
- [Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization) - Broad collection of GEO guides, tools, and research.
- [Awesome AEO and SEO](https://github.com/discoveredlabs/awesome-aeo-seo) - Research and implementation guides for engineers.
- [Awesome AEO and SEO Tools](https://github.com/discoveredlabs/awesome-aeo-seo-tools) - Free and open source tools only.
- [Awesome AI Visibility](https://github.com/alternbits/awesome-ai-visibility) - Resources on monitoring and benchmarking.
- [Awesome GEO Tools](https://github.com/RankSpotAI/awesome-geo-tools) - Commercial tools compared by engine, price, and data access.
- [Awesome Answer Engine Optimization](https://github.com/elmohq/awesome-answer-engine-optimization) - Official documentation and crawler user agent strings.
- [Awesome GEO China](https://github.com/LLM-X-Factorer/awesome-geo-cn) - Resources for Chinese AI search engines, in Chinese.

## Contributing

Corrections and additions are welcome, especially dead links, changed prices, and new primary sources. Read the [contribution guidelines](contributing.md) first.
