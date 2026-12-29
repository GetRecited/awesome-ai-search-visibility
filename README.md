# Awesome AI Search Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Getting brands and web pages found, cited, and recommended in AI answers from ChatGPT, Google AI Overviews, AI Mode, Gemini, Perplexity, Claude, and Microsoft Copilot.

AI search visibility is how often, how prominently, and how accurately AI answers name or cite a brand or page. The work of improving it goes by several names: answer engine optimization (AEO), generative engine optimization (GEO), AI SEO, and LLM optimization (LLMO). All of them build on search engine optimization (SEO).

Maintained by [GetRecited](https://getrecited.com), an AI search visibility platform. Our own pages are labeled "Published by the maintainer".

<!--The FAQ and tables cite sources that also appear in the list.-->
<!--lint disable double-link-->

## Contents

- [Start Here](#start-here)
- [Key Terms](#key-terms)
- [Engine Documentation](#engine-documentation)
  - [Google](#google)
  - [Microsoft Bing and Copilot](#microsoft-bing-and-copilot)
  - [OpenAI](#openai)
  - [Anthropic, Perplexity, and Others](#anthropic-perplexity-and-others)
- [AI Crawlers](#ai-crawlers)
  - [Robots.txt Names by Operator](#robotstxt-names-by-operator)
  - [Bot Verification and Directories](#bot-verification-and-directories)
- [Standards and Protocols](#standards-and-protocols)
  - [Crawling and Indexing](#crawling-and-indexing)
  - [Content Use and Licensing](#content-use-and-licensing)
  - [Structured Data](#structured-data)
  - [Agent-Readable Sites](#agent-readable-sites)
  - [Agent Identity and Interoperability](#agent-identity-and-interoperability)
- [Agentic Commerce](#agentic-commerce)
  - [Commerce and Payment Protocols](#commerce-and-payment-protocols)
  - [Selling Through AI Assistants](#selling-through-ai-assistants)
- [Entities and Business Profiles](#entities-and-business-profiles)
- [Research Papers](#research-papers)
  - [Foundations](#foundations)
  - [What Gets Cited](#what-gets-cited)
  - [Reality Checks](#reality-checks)
  - [Measurement and Stability](#measurement-and-stability)
  - [Effects on Search and Publishers](#effects-on-search-and-publishers)
  - [Agents and Shopping](#agents-and-shopping)
  - [Manipulation and Defenses](#manipulation-and-defenses)
  - [Benchmarks and Datasets](#benchmarks-and-datasets)
- [Industry Studies and Data](#industry-studies-and-data)
  - [Clicks and Traffic](#clicks-and-traffic)
  - [Citations and Sources](#citations-and-sources)
  - [Stability and Collection Methods](#stability-and-collection-methods)
  - [Technical Tests](#technical-tests)
  - [Live Dashboards](#live-dashboards)
- [Measurement](#measurement)
  - [First-Party Data](#first-party-data)
  - [Crawler Analytics and Logs](#crawler-analytics-and-logs)
  - [Metrics and Methods](#metrics-and-methods)
- [AI Visibility Platforms](#ai-visibility-platforms)
  - [Self-Serve Platforms](#self-serve-platforms)
  - [Enterprise Platforms](#enterprise-platforms)
- [Tools](#tools)
  - [Free Checkers](#free-checkers)
  - [Open Source Trackers](#open-source-trackers)
  - [Search and Answer APIs](#search-and-answer-apis)
  - [Technical SEO](#technical-seo)
  - [Structured Data Tools](#structured-data-tools)
  - [llms.txt and Markdown Tools](#llmstxt-and-markdown-tools)
  - [CMS and Framework Guides](#cms-and-framework-guides)
  - [Content and Entity Tools](#content-and-entity-tools)
  - [Browser Extensions](#browser-extensions)
- [Agent Skills](#agent-skills)
  - [SEO and AI Search Skills](#seo-and-ai-search-skills)
  - [Website and Commerce Skills](#website-and-commerce-skills)
  - [Skill Specifications and Directories](#skill-specifications-and-directories)
- [MCP Servers](#mcp-servers)
  - [Search and Analytics Data](#search-and-analytics-data)
  - [SEO and AI Visibility Platforms](#seo-and-ai-visibility-platforms)
  - [Websites, Browsers, and Stores](#websites-browsers-and-stores)
  - [MCP Specifications and Directories](#mcp-specifications-and-directories)
- [Learning](#learning)
  - [Courses and Guides](#courses-and-guides)
  - [Books](#books)
  - [Podcasts and Video](#podcasts-and-video)
- [News and Community](#news-and-community)
  - [Newsletters and Blogs](#newsletters-and-blogs)
  - [People to Follow](#people-to-follow)
  - [Communities](#communities)
  - [Events](#events)
- [Policy and Publishers](#policy-and-publishers)
- [Frequently Asked Questions](#frequently-asked-questions)

## Start Here

| Your goal                           | Where to look                                                                                                                 |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Learn the vocabulary and the basics | [Key Terms](#key-terms), [Courses and Guides](#courses-and-guides), [Frequently Asked Questions](#frequently-asked-questions) |
| Get pages cited in AI answers       | [Engine Documentation](#engine-documentation), [What Gets Cited](#what-gets-cited), [Structured Data](#structured-data)       |
| Decide which AI bots to allow       | [AI Crawlers](#ai-crawlers), [Content Use and Licensing](#content-use-and-licensing)                                          |
| Make a website work for AI agents   | [Agent-Readable Sites](#agent-readable-sites), [CMS and Framework Guides](#cms-and-framework-guides)                          |
| Measure where a brand stands        | [First-Party Data](#first-party-data), [Free Checkers](#free-checkers), [AI Visibility Platforms](#ai-visibility-platforms)   |
| Sell products through AI assistants | [Agentic Commerce](#agentic-commerce)                                                                                         |
| Do the work with an AI agent        | [Agent Skills](#agent-skills), [MCP Servers](#mcp-servers)                                                                    |

If you only read five things:

- [Google's Guide to Optimizing for Generative AI Features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) - Google's own position on AEO and GEO, including which popular tactics to ignore.
- [GEO in 2026: What's Changed and What Works](https://about.ads.microsoft.com/en/blog/post/december-2026/geo-in-2026-whats-changed-what-still-works) - Microsoft follows one shopping request from discovery to decision and shows what each step needs from a page.
- [Optimizing Visibility in Generative Engines: A Critical Survey](https://arxiv.org/abs/2607.14035) - Reviews 45 studies published from 2023 to 2026 and separates proven effects from assumptions.
- [LearningAISearch.com](https://learningaisearch.com/) - Aleyda Solis's free roadmap from fundamentals to technical setup, content, and tools.
- [The AI Search Manual](https://ipullrank.com/ai-search-manual) - iPullRank's free 26-chapter book on retrieval, query fan-out, content engineering, and measurement.

## Key Terms

| Term                                 | Meaning                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| AI search visibility                 | How often, how prominently, and how accurately AI answers name or cite a brand or page.                            |
| Answer engine optimization (AEO)     | Getting a brand or page into direct answers, as a named recommendation or a cited source.                          |
| Generative engine optimization (GEO) | The same goal, named for the generative engines that write the answers. The term comes from a 2023 research paper. |
| AI SEO, LLM SEO, LLMO                | Umbrella labels for the same work. "AI SEO" can also mean using AI tools to do SEO.                                |
| Search engine optimization (SEO)     | Making pages crawlable, indexable, and useful enough to rank. AI engines that search the web depend on it.         |
| AI Overviews and AI Mode             | Google's AI summary above search results, and its separate conversational search page.                             |
| Mention                              | An AI answer names the brand, with or without a link.                                                              |
| Citation                             | An AI answer links to a page as a source.                                                                          |
| Share of voice                       | A brand's mentions as a share of all brand mentions across a tracked set of prompts.                               |
| Query fan-out                        | An engine runs several related searches for one prompt, then answers from the combined results.                    |
| Grounding                            | Basing an answer on retrieved web pages instead of the model's memory alone.                                       |
| AI crawler                           | A bot that fetches pages for an AI company, for search, for a user's request, or for training.                     |
| Agent readiness                      | How well AI agents can find, read, and act on a website.                                                           |
| Agent skill                          | A folder with a `SKILL.md` file that teaches an AI agent how to do a task.                                         |
| MCP server                           | A service that gives AI assistants tools and data through the Model Context Protocol.                              |

## Engine Documentation

What the engines themselves say about how they find, use, and cite web pages.

### Google

- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) - The basics that Google says also apply to AI Overviews and AI Mode.
- [Google Search Essentials](https://developers.google.com/search/docs/essentials) - Minimum technical, spam, and quality requirements for appearing in Search.
- [Creating Helpful, Reliable, People-First Content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) - Self-assessment questions for content quality, including experience, expertise, authority, and trust (E-E-A-T).
- [Attribution and Factuality in Search Generative AI Features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) - How Google picks the pages it links in AI answers, checks claims, and handles misattribution.
- [AI Mode in Google Search](https://support.google.com/websearch/answer/16011537) - Google's user help page, which describes query fan-out and how to report a wrong answer.
- [Search Generative AI Control](https://support.google.com/webmasters/answer/16908024) - Search Console setting that includes or excludes a site from AI Overviews, AI Mode, and AI features in Discover.
- [Favorites in Google Search](https://developers.google.com/search/docs/appearance/favorites) - Readers can mark a site as a favorite, which makes it more likely to be linked in AI Mode and AI Overviews.
- [Robots Meta Tag Specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Page and text-level controls such as `nosnippet`, `data-nosnippet`, and `max-snippet`.
- [JavaScript SEO Basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) - How Google renders JavaScript pages, with the warning that not all bots can run JavaScript.
- [Guidance on Generative AI Content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) - When AI-written content is acceptable and when it becomes scaled content abuse.
- [Spam Policies for Google Web Search](https://developers.google.com/search/docs/essentials/spam-policies) - Tactics that can lower a page's ranking or remove it from results.
- [Grounding with Google Search](https://aistudio.google.com/docs/google-search) - How Gemini API answers use Google Search, including the queries run and the sources returned.
- [Google Search Documentation Updates](https://developers.google.com/search/updates) - Dated log of every change to Google's search documentation, with an RSS feed.

### Microsoft Bing and Copilot

- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) - Bing's rules for indexing, ranking, and eligibility for grounding in AI answers.
- [Optimizing Your Content for Inclusion in AI Search Answers](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers) - Microsoft's advice on structure, clarity, and snippet-ready passages.
- [Clearer Preferences for Training and Grounding](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/) - New AI Training and AI Grounding preferences replace `NOARCHIVE` and `NOCACHE` from February 2027.
- [Transparency Note for Microsoft Copilot](https://support.microsoft.com/en-us/privacy/microsoft-copilot/transparency-note) - Microsoft says Copilot centers grounded answers on high-ranking web content and links to its sources.
- [Microsoft Web IQ FAQ](https://learn.microsoft.com/en-us/web-iq/resources/faq) - Answers on the web index that grounds Copilot and ChatGPT, including which publisher controls it honors.
- [How Bing Delivers Search Results](https://support.microsoft.com/en-us/bing/how-bing-delivers-search-results) - Bing's own account of how it crawls, ranks, and judges the quality and credibility of pages.
- [Robots Meta Tags That Bing Supports](https://www.bing.com/webmasters/help/robots-meta-tags-and-attributes-that-bing-supports-5198d240) - Reference for page-level tags that control indexing, snippets, and use of content in Copilot.
- [Grounding with Bing Search](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/bing-tools) - How Microsoft Foundry agents ground their responses in Bing web data.

### OpenAI

- [Searching the Web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) - How ChatGPT searches, cites sources, and uses location.
- [ChatGPT Search Recommendation, Ranking, and Personalization](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization) - OpenAI names relevance, recency, and intent as ranking factors and explains how Memory changes searches.
- [Shopping with ChatGPT Search](https://help.openai.com/en/articles/11128490-shopping-with-chatgpt-search) - How ChatGPT picks products and ranks merchants by availability, price, quality, and whether they are the primary seller.
- [OpenAI Web Search Tool](https://developers.openai.com/api/docs/guides/tools-web-search) - How OpenAI models search the web through the API, with documented citations and source lists.

### Anthropic, Perplexity, and Others

- [Claude Web Search Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) - How Claude requests searches and returns cited sources through the API.
- [Claude Web Fetch Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool) - How Claude reads a specific URL through the API, noting that it does not render JavaScript pages.
- [Report, Block, and Remove Content from Claude](https://support.claude.com/en/articles/7996906-report-block-and-remove-content-from-claude) - How site owners keep pages out of Claude's web search and how anyone can report a bad answer.
- [Perplexity Search API](https://docs.perplexity.ai/docs/search/quickstart) - Returns the ranked pages, extracted text, and dates that Perplexity's index holds for a query.
- [Grok Web Search](https://docs.grok.com/developers/tools/web-search) - Documents how Grok searches the web through the API, returns citations, and limits results to chosen domains.
- [Mistral Web Search](https://docs.mistral.ai/studio/agents/agent-tools/websearch) - How Mistral agents search the web, reference their sources, and filter by domain.
- [About Meta AI Web Search](https://faq.whatsapp.com/1462468411932488?lang=en) - Meta's help page on how the assistant writes a search query and where users can see its sources.
- [Brave Search Crawler](https://search.brave.com/help/brave-search-crawler) - Brave crawls only pages open to Googlebot, uses no distinct user agent, and removes pages marked `noindex`.
- [DuckDuckGo Search Assist](https://duckduckgo.com/duckduckgo-help-pages/results/ai-assisted-answers) - Explains DuckDuckGo's AI answers, which link to one or two sources.

## AI Crawlers

Many operators run separate bots for search, user requests, and training, so a site can stay citable while opting out of training.

### Robots.txt Names by Operator

| Operator     | Search and citation | User-requested fetch                                                                                              | Training                                   | Documentation                                                                                                                                         |
| ------------ | ------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Amazon       | `Amzn-SearchBot`    | `Amzn-User`                                                                                                       | `Amazonbot`                                | [Amazon crawlers](https://developer.amazon.com/docs/amazonbot/amazonbot)                                                                              |
| Anthropic    | `Claude-SearchBot`  | `Claude-User`                                                                                                     | `ClaudeBot`                                | [Anthropic crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| Apple        | `Applebot`          | None listed                                                                                                       | `Applebot-Extended` (control token)        | [About Applebot](https://support.apple.com/en-us/119829)                                                                                              |
| Common Crawl | None listed         | None listed                                                                                                       | `CCBot` (open web archive)                 | [CCBot](https://commoncrawl.org/ccbot)                                                                                                                |
| DuckDuckGo   | `DuckAssistBot`     | None listed                                                                                                       | None, not used for training                | [DuckAssistBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot)                                                                   |
| Google       | `Googlebot`         | [Listed separately](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) | `Google-Extended` (control token)          | [Google crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)                                               |
| Meta         | `Meta-WebIndexer`   | `Meta-ExternalFetcher`                                                                                            | `Meta-ExternalAgent`                       | [Meta web crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)                                                    |
| Microsoft    | `Bingbot`           | See documentation                                                                                                 | AI Training preference, from February 2027 | [Bing crawlers](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0)                                                           |
| Mistral      | `MistralAI-Index`   | `MistralAI-User`                                                                                                  | `MistralAI-Training`                       | [Mistral crawlers](https://docs.mistral.ai/robots)                                                                                                    |
| OpenAI       | `OAI-SearchBot`     | `ChatGPT-User`                                                                                                    | `GPTBot`                                   | [OpenAI crawlers](https://developers.openai.com/api/docs/bots)                                                                                        |
| Perplexity   | `PerplexityBot`     | `Perplexity-User`                                                                                                 | None, not used for foundation models       | [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)                                                                  |

A control token is a robots.txt name with no bot of its own, so it never appears in server logs. Amazon, Meta, OpenAI, and Perplexity say that user-requested fetches may not follow robots.txt.

To stay eligible for AI search while asking not to be used for training, block only the training names:

```text
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Applebot-Extended
User-agent: Meta-ExternalAgent
User-agent: Amazonbot
User-agent: MistralAI-Training
User-agent: CCBot
Disallow: /
```

`Google-Extended` is left out on purpose: it also controls [grounding in Gemini outside Google Search](https://developers.google.com/crawling/docs/google-extended), so blocking it can cost you visibility there.

### Bot Verification and Directories

- [Overview of Google Crawlers and Fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/overview-google-crawlers) - Technical properties of Google's bots, including file size limits and caching through `ETag` and `Last-Modified`.
- [Verify Requests from Google Crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) - How to confirm that a request claiming to be Googlebot is real.
- [Cloudflare Verified Bots](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/) - Policy for which bots and agents Cloudflare treats as legitimate, including the former signed agents group.
- [Bots.fyi](https://bots.fyi/) - Vercel's public directory of verified and unverified bots, sorted by purpose such as search, assistant, or training.
- [Known Agents](https://knownagents.com/) - Directory and analytics for AI agents and bots, formerly Dark Visitors.
- [Crawler User Agents](https://github.com/monperrus/crawler-user-agents) - Machine-readable patterns for spotting bots in server logs.
- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) - Community blocklist of AI crawlers. Copying it whole also blocks search bots such as `OAI-SearchBot`, which removes a site from their answers.
- [Help Ensure Cloud Browser Access](https://developers.openai.com/commerce/agent-access) - OpenAI's instructions for letting ChatGPT's browser through Akamai, Cloudflare, HUMAN, Vercel, and other firewalls.
- [The Rise of the AI Crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler) - Vercel's traffic analysis of how AI crawlers handle JavaScript and assets.

## Standards and Protocols

### Crawling and Indexing

- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/info/rfc9309/) - The formal robots.txt standard.
- [How Google Interprets the robots.txt Specification](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) - Google's reading of robots.txt, including a cache of up to 24 hours and a 500 KiB size limit.
- [Sitemaps XML Format](https://www.sitemaps.org/protocol.html) - The protocol for listing a site's URLs and when each one changed.
- [IndexNow](https://www.indexnow.org/) - Protocol for telling participating search engines, including Bing, that a page changed.
- [RFC 6596: The Canonical Link Relation](https://www.rfc-editor.org/info/rfc6596/) - Informational RFC defining `rel="canonical"`, which names the preferred URL among pages with duplicate content.
- [How to Specify a Canonical URL](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) - Google ranks redirects and `rel="canonical"` as strong signals for choosing the main URL, and sitemaps as a weak one.
- [Localized Versions of Your Pages](https://developers.google.com/search/docs/specialty/international/localized-versions) - Google's rules for `hreflang`, which links language and regional versions of the same page.
- [How HTTP Status Codes Affect Google's Crawlers](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes) - Explains which responses remove a page from the index and why 403 should not be used to slow crawling.

### Content Use and Licensing

- [IETF AI Preferences Working Group](https://datatracker.ietf.org/wg/aipref/about/) - Standards work on stating how content may be used by AI systems.
- [AI Preferences Vocabulary Draft](https://datatracker.ietf.org/doc/draft-ietf-aipref-vocab/) - IETF working group draft defining the terms sites can use to allow or refuse AI uses of their content.
- [AI Preferences Attachment Draft](https://datatracker.ietf.org/doc/draft-ietf-aipref-attach/) - IETF working group draft for stating AI usage preferences in robots.txt or a `Content-Usage` HTTP header.
- [Machine-Readable Training Preference Signal](https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/) - Individual IETF draft that puts one AI training preference in robots.txt under the `__usage_ai-training` token.
- [Supporting a Shared AI Training Control](https://developers.google.com/search/blog/2026/10/ai-training-control) - Google's plan to honor a shared robots.txt training opt-out by treating it as a `Google-Extended` disallow.
- [How the Google-Extended Token Works](https://developers.google.com/crawling/docs/google-extended) - Defines the robots.txt token that controls Gemini training and grounding outside Google Search.
- [Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/) - Cloudflare's robots.txt convention for stating yes or no to `search`, `ai-input`, and `ai-train` uses.
- [Really Simple Licensing](https://rslstandard.org/) - Open standard for publishing machine-readable content licensing terms.
- [TDM Reservation Protocol](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/) - W3C Community Group report, not a W3C Standard, for reserving text and data mining rights by file, header, or metadata.
- [Generative AI Opt-Out Best Practices](https://www.iptc.org/std/guidelines/data-mining-opt-out/IPTC-Generative-AI-Opt-Out-Best-Practices.pdf) - IPTC's 13 recommendations for publishers that want to reserve rights, from robots.txt rules to image metadata.
- [Content Monetization Protocols for AI](https://iabtechlab.com/standards/comp-content-monetization-protocols-initiative/) - IAB Tech Lab specification for how content owners and AI systems agree on access and payment.
- [Content Credentials: C2PA Technical Specification](https://spec.c2pa.org/specifications/specifications/2.5/index.html) - Industry specification for signed records of where images, video, and other media came from and how they changed.

### Structured Data

- [Schema.org](https://schema.org/) - Shared vocabulary for describing organizations, products, articles, and other entities in structured data.
- [Schema.org Releases](https://schema.org/docs/releases.html) - Version history of the vocabulary, showing which types and properties were added or changed.
- [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) - W3C Recommendation for the JSON format that Google recommends for structured data.
- [Introduction to Structured Data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Google's guide to JSON-LD, Microdata, and RDFa.
- [Structured Data Search Gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) - Every structured data type Google currently turns into a search feature, with links to each type's rules.
- [Organization Structured Data](https://developers.google.com/search/docs/appearance/structured-data/organization) - How markup on a home page helps Google tell a company apart from others and fill its knowledge panel.
- [Merchant Listing Structured Data](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) - Google's rules for `Product` and `Offer` markup on pages where shoppers can buy.
- [The Open Graph Protocol](https://ogp.me/) - Vendor-neutral meta tags that set the title, type, image, and URL a page shows when shared.

### Agent-Readable Sites

- [llms.txt](https://llmstxt.org/) - Proposal for a Markdown file that helps AI agents use a website.
- [AGENTS.md](https://agents.md/) - Open format for a repository file that gives coding agents setup, test, and style instructions.
- [Accept Markdown](https://acceptmarkdown.com/) - Explains Markdown content negotiation and tests whether a URL returns Markdown to agents that ask for it.
- [The Website Specification](https://specification.website/) - Platform-agnostic checklist of what a website should have, covering SEO, accessibility, security, and agent readiness.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Open protocol that connects AI applications to external data and tools.
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) - Official MCP extension that lets a server return interactive interfaces inside an AI chat.
- [WebMCP](https://github.com/webmachinelearning/webmcp) - Draft browser API that lets a web page offer tools to AI agents.
- [WebMCP in Chrome](https://developer.chrome.com/docs/ai/webmcp) - Chrome's guide to the proposed standard, with JavaScript and HTML form APIs in an origin trial from Chrome 149.
- [NLWeb](https://github.com/nlweb-ai/NLWeb) - Reference implementation of a natural language interface for websites.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) - Standard description format for HTTP APIs, which agents and tools can read to learn how to call them.
- [RFC 9727: api-catalog](https://www.rfc-editor.org/info/rfc9727/) - Published RFC for a well-known URL where a site lists its public APIs for automated discovery.
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/) - W3C Recommendation for the roles and states in the accessibility tree, which some browser agents read.
- [Build Agent-Friendly Websites](https://web.dev/articles/ai-agent-site-ux) - Google's design practices for sites used by both people and agents.

### Agent Identity and Interoperability

- [IETF Web Bot Auth Working Group](https://datatracker.ietf.org/wg/webbotauth/about/) - Standards work on cryptographic identity for bots and agents.
- [HTTP Message Signatures for Automated Traffic](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) - The working group draft behind Web Bot Auth, in which bots sign requests so sites can verify them.
- [RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/info/rfc9421/) - Published RFC for signing parts of an HTTP message, the base for Web Bot Auth and Visa's agent protocol.
- [Google's Guide to Web Bot Auth](https://developers.google.com/crawling/docs/crawlers-fetchers/web-bot-auth) - How to verify signed requests from Google's AI agents while signing is experimental and only partly rolled out.
- [Cloudflare Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/) - Steps for bot operators to create keys, publish a key directory, and sign requests that Cloudflare can verify.
- [Web Bot Auth](https://github.com/cloudflare/web-bot-auth) - Cloudflare's open source libraries for signing and verifying bot requests.
- [Agent2Agent Protocol](https://a2a-protocol.org/latest/specification/) - Open Linux Foundation standard for agents from different vendors to exchange messages and tasks.
- [A2A Agent Discovery](https://a2a-protocol.org/latest/topics/agent-discovery/) - Explains agent cards, the JSON files that describe an agent at `/.well-known/agent-card.json`.
- [RFC 9728: OAuth 2.0 Protected Resource Metadata](https://www.rfc-editor.org/info/rfc9728/) - Published RFC for a metadata file that tells clients how to get authorized for a protected API.

## Agentic Commerce

How products get into AI shopping answers, and how agents buy them.

### Commerce and Payment Protocols

- [Agentic Commerce Protocol](https://www.agenticcommerce.dev/) - Open standard for purchases made through AI agents, started by OpenAI and Stripe.
- [Universal Commerce Protocol](https://ucp.dev/) - Open standard that connects platforms, agents, and businesses.
- [Agent Payments Protocol](https://ap2-protocol.org/) - Open protocol for proving that a user authorized an agent's payment, started by Google and donated to the FIDO Alliance.
- [x402](https://docs.x402.org/introduction) - Open payment standard that uses HTTP status 402 so software can pay for APIs and content per request.
- [Visa Trusted Agent Protocol](https://developer.visa.com/docs/trusted-agent-protocol) - Visa's specification for merchants to check that a shopping agent is genuine and acting for a real customer.
- [Mastercard Agentic Commerce Guide](https://developer.mastercard.com/merchant-cloud/documentation/tutorials-and-guides/agentic-commerce-guide/21/) - Merchant guide to removing barriers for legitimate shopping agents and recognizing Mastercard Agent Pay traffic.

### Selling Through AI Assistants

- [ChatGPT Commerce Partner Playbook](https://developers.openai.com/commerce/guides/overview) - OpenAI's overview of how ChatGPT finds, compares, and helps buy offers, and what a business can build for each stage.
- [OpenAI Product Feed Schema](https://developers.openai.com/commerce/specs/file-upload/products) - Product fields for being discovered in ChatGPT.
- [Google UCP Guide](https://developers.google.com/merchant/ucp) - How merchants enable buying in AI Mode and Gemini.
- [Google Merchant Center Product Data](https://support.google.com/merchants/answer/7052112) - The product attributes Google uses to match items to queries.
- [Merchant Center Conversational Attributes](https://support.google.com/merchants/answer/17085370) - Optional product fields, such as questions and answers, that help AI Mode and other AI surfaces understand products.
- [Microsoft Agentic Commerce](https://about.ads.microsoft.com/en/solutions/technology/agentic-commerce) - Setup steps for a UCP-ready feed in Microsoft Merchant Center and for Copilot Checkout.
- [Shopify Agentic Storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts) - How eligible Shopify stores appear in ChatGPT, Google AI Mode, Gemini, Copilot, and Meta by default.
- [Stripe Agentic Commerce](https://docs.stripe.com/agentic-commerce) - Documentation for selling through AI agents and for building agents that pay, covering ACP and UCP.
- [Amazon Shop Direct](https://www.aboutamazon.com/news/retail/amazon-shop-direct-external-stores) - How merchants outside Amazon's store can send product feeds that appear in Amazon search and Buy for Me.
- [How to Get Products Into ChatGPT and Google AI Shopping](https://getrecited.com/guides/get-products-in-chatgpt-shopping) - Steps and required fields by store platform. Published by the maintainer.

## Entities and Business Profiles

The facts engines hold about a brand, and where to correct them.

- [Businesses in ChatGPT](https://openai.com/business/businesses-in-chatgpt/) - Where a company claims its ChatGPT profile, edits key details, and sees how often it is mentioned.
- [Get Verified on a Google Knowledge Panel](https://support.google.com/knowledgepanel/answer/7534902) - Steps for a person or organization to claim its knowledge panel and suggest changes.
- [How Google's Knowledge Graph Works](https://support.google.com/knowledgepanel/answer/9787176) - Where Google's facts about people, places, and things come from, and how errors are corrected.
- [Google Knowledge Graph Search API](https://docs.cloud.google.com/enterprise-knowledge-graph/docs/search-api) - Lets you check whether Google recognizes a brand as an entity, now offered through Google Cloud in preview.
- [Improve Your Local Ranking on Google](https://support.google.com/business/answer/7091) - Google's explanation of relevance, distance, and popularity in local results, with steps for a Business Profile.
- [Guidelines for Representing Your Business on Google](https://support.google.com/business/answer/3038177) - Rules on names, addresses, categories, and eligibility for a Google Business Profile.
- [Bing Places for Business](https://www.bing.com/forbusiness) - Microsoft's tool to claim and edit a business listing on Bing and Bing Maps.
- [Apple Business](https://business.apple.com/) - Controls how a company's logo, hours, images, and location appear in Apple Maps, replacing Apple Business Connect.
- [Wikidata](https://www.wikidata.org/wiki/Wikidata:Introduction) - Open knowledge base of structured records about people, places, and organizations that anyone can read, reuse, and edit.
- [Wikidata Notability](https://www.wikidata.org/wiki/Wikidata:Notability) - The criteria an organization or person must meet to have a Wikidata item.
- [Wikipedia Notability for Organizations](https://en.wikipedia.org/wiki/Wikipedia:Notability_%28organizations_and_companies%29) - Guideline requiring significant coverage in independent, reliable sources before a company gets an article.
- [Wikipedia Conflict of Interest Guideline](https://en.wikipedia.org/wiki/Wikipedia:Conflict_of_interest) - Strongly discourages people from editing articles about themselves or their company, and requires disclosure of paid editing.

## Research Papers

### Foundations

- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - The paper that named the field, with GEO-bench and visibility gains of up to 40% in its test setting (KDD 2024).
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper, which explains the mechanism behind cited answers (NeurIPS 2020).
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Human audit of four engines in which only 51.5% of generated sentences were fully supported by citations (EMNLP Findings 2023).
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) - Shows models use information at the start or end of a long context better than information in the middle (TACL).

### What Gets Cited

- [What Drives AI Citations?](https://arxiv.org/abs/2610.15033) - Analyzes 468,037 citations and finds that what ChatGPT's own search retrieves explains far more than page properties.
- [What Gets Cited: Competitive GEO in AI Answer Engines](https://arxiv.org/abs/2605.25517) - Runs 252,000 controlled trials and finds relevance and position matter most, while formatting-only edits do little.
- [Understanding ChatGPT Citations](https://arxiv.org/abs/2610.15382) - Tracks how ChatGPT rewrites queries, retrieves pages, and chooses sources across four production settings (WSDM 2027).
- [From Citation Selection to Citation Absorption](https://arxiv.org/abs/2604.25707) - Separates being cited from shaping the answer, using 21,143 citations across three platforms.
- [Diagnosing and Repairing Citation Failures](https://arxiv.org/abs/2603.09296) - Taxonomy of why pages are not cited, plus an agent that fixes them with small edits (NeurIPS 2026).
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Large comparison showing that AI search leans toward earned media over brand-owned pages.
- [Cited Web Sources in LLM Answers About Brands](https://arxiv.org/abs/2606.25787) - Audits 167,551 citations across 128 brands and 13 languages, with Wikipedia the top source in 11 of 12 query languages.
- [The Popular Get More Popular](https://arxiv.org/abs/2611.07614) - Audits brand bias and finds top-quintile brands cited 1.4 to 2.8 times more often than the average brand.
- [In Agents We Trust, but Who Do Agents Trust?](https://arxiv.org/abs/2602.15456) - Tests twelve models and finds consistent source preferences that can outweigh content, even when prompts say to avoid them (ICLR 2026).
- [What Evidence Do Language Models Find Convincing?](https://arxiv.org/abs/2402.11782) - Models weigh relevance heavily and mostly ignore cues such as scientific references or neutral tone (ACL 2024).
- [Do Large Language Models Favor Recent Content?](https://arxiv.org/abs/2509.11353) - Adds artificial dates to passages and finds seven models consistently promote the ones that look newer when reranking.
- [AutoGEO: What Generative Search Engines Like](https://arxiv.org/abs/2510.11438) - Learns engine preferences automatically and rewrites pages to match them (ICLR 2026).
- [Location, Location, Generation](https://arxiv.org/abs/2610.24081) - Compares 31,200 answers and finds ChatGPT follows the declared location while Gemini follows the network's country.
- [Faux Polyglot](https://arxiv.org/abs/2407.05502) - Shows retrieval-augmented models favor documents in the query's language, then documents in high-resource languages (NAACL 2025).

### Reality Checks

- [C-SEO Bench: Does Conversational SEO Work?](https://arxiv.org/abs/2506.11097) - Most conversational SEO rewrites were ineffective, and traditional SEO worked better (NeurIPS 2025).
- [SAGEO Arena](https://arxiv.org/abs/2602.12187) - Tests optimization through the full search pipeline, where many methods hurt retrieval and reranking (KDD 2026).
- [LIVE-GEO: Do GEO Gains Survive the Live Web?](https://arxiv.org/abs/2611.01126) - Publishes rewritten pages for 80 fictional brands to test whether optimization gains hold in ChatGPT, Gemini, and Grok.
- [The Discovery Gap](https://arxiv.org/abs/2601.00912) - ChatGPT recognized 99.4% of 112 startups by name but surfaced them in only 3.3% of discovery queries.
- [Disentangling AEO from Platform Growth](https://arxiv.org/abs/2606.04362) - Natural experiment showing how much claimed AEO growth is simply ChatGPT growing.
- [Manifest-Assisted Retrieval in Artificial Intelligence Search](https://arxiv.org/abs/2610.38361) - Reviews the evidence on llms.txt and finds 15 tools made no automatic requests for the file in 45 trials (IEEE FLLM 2026).

### Measurement and Stability

- [Don't Measure Once](https://arxiv.org/abs/2604.07585) - Argues that visibility is a distribution, so one answer is not a measurement.
- [Ask Again: Answer-List Instability in Generative Engines](https://arxiv.org/abs/2611.30819) - Finds across 60,000 responses that the same prompt names a different first item 32% of the time.
- [Quantifying Uncertainty in AI Visibility](https://arxiv.org/abs/2603.08924) - Confidence intervals and sample size guidance for citation metrics.
- [Generative Engine Optimization at Scale](https://arxiv.org/abs/2606.20065) - Studies 100,000+ responses for 100+ brands, with first-run visibility from 73% for household names to 11% for small brands.
- [What Current AI Benchmarks Leave Unmeasured](https://arxiv.org/abs/2608.06202) - Finds that ChatGPT's interface and OpenAI's API give different answers and cite different sources.
- [An Approach to the External Auditing of Query Fan-Out](https://arxiv.org/abs/2612.03698) - Audits query fan-out through provider APIs and finds only 9% of 2,015 derived queries match the user's wording.
- [How Soon AI Crawlers Fetch New Pages](https://arxiv.org/abs/2612.05157) - Finds AI search crawlers reach 28 to 47% of a site's new pages within 30 days, against 80 to 97% for Googlebot.

### Effects on Search and Publishers

- [AI in Search Reduces Publisher Referrals Without Improving User Experience](https://arxiv.org/abs/2608.18352) - Preregistered field experiment with 1,100 people in which removing AI Overviews and AI Mode raised clicks to publishers.
- [Impact of AI Search Summaries on Website Traffic](https://arxiv.org/abs/2602.18455) - Uses the staggered AI Overviews rollout to estimate a drop of about 5% in search traffic to English Wikipedia articles.
- [Measuring Google AI Overviews](https://arxiv.org/abs/2605.14021) - Issues 55,393 trending queries over 40 days and finds 11% of claims unsupported by the cited pages (IMC 2026).
- [How Generative AI Disrupts Search](https://arxiv.org/abs/2604.27790) - Compares Google Search, AI Overviews, and Gemini on 11,500 queries and finds little overlap in the sources each retrieves (SIGIR 2026).
- [Free to Leave, Choosing to Stay](https://arxiv.org/abs/2611.37645) - Early evidence that almost no websites used Google's AI Overviews opt-out in its first eleven weeks.

### Agents and Shopping

- [AX Is the New AEO](https://arxiv.org/abs/2609.34951) - Runs 37,927 agent journeys and finds businesses with agent-readable sites are clearly recommended 1.9 times more often.
- [Designing Agent-Ready Websites for AI Web Agents](https://arxiv.org/abs/2607.12056) - Controlled test in which an agent-ready shop passed 134 of 150 runs, against 74 for the standard version.
- [MCP vs RAG vs NLWeb vs HTML](https://arxiv.org/abs/2511.23281) - Agents completed shopping tasks faster and more accurately through RAG, MCP, or NLWeb than through raw HTML.
- [What Is Your AI Agent Buying?](https://arxiv.org/abs/2508.02630) - Audits shopping agents and finds position bias, penalties for sponsored tags, and choices that shift with model updates.
- [E-GEO: A Testbed for E-Commerce](https://arxiv.org/abs/2511.20867) - Product queries paired with real listings for testing which descriptions AI shopping assistants prefer (NeurIPS 2026).
- [Ads That Talk Back](https://arxiv.org/abs/2409.15436) - Experiment with 179 people who struggled to detect personalized ads embedded in chatbot answers (IMWUT 2025).

### Manipulation and Defenses

- [One Polluted Page Is Enough](https://arxiv.org/abs/2606.13610) - A single manipulated page led models to recommend fake products in up to 27% of cases (EMNLP Findings 2026).
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) - Shows how prompt injection in web pages changes source rankings (EMNLP 2024).
- [GEOHunter](https://arxiv.org/abs/2611.26564) - Maps a paid network of 1,985 accounts whose clients appeared in 52% of answers on eight engines.
- [GEO-Flag](https://arxiv.org/abs/2608.16824) - Detector for pages rewritten to win citations, estimating that 8.9% of 10,095 retrieved pages show such optimization.
- [Counter-GEO-Bench](https://arxiv.org/abs/2609.02316) - Benchmark of 247 queries in which off-the-shelf guardrails barely reduced misinformation planted through optimized pages (EMNLP 2026).
- [Generative Engine Optimization Creates Underexamined Risks](https://arxiv.org/abs/2606.12439) - Position paper on concentrated influence and undisclosed commercial content in AI answers (ICML 2026).

### Benchmarks and Datasets

- [GEO-bench](https://github.com/GEO-optim/GEO) - Code and benchmark from the original GEO paper.
- [GEO Citation Benchmark](https://huggingface.co/datasets/citead/geo-citation-benchmark) - Ranks five candidate sources by the share of an answer that ten engines cite, with predictions and code.
- [Awesome GEO Benchmarks](https://github.com/Albert-Weasker/awesome-geo-benchmarks) - Open JSON and CSV data on 8,835 pages cited by ChatGPT and Perplexity for 45 software brands.
- [Search Arena](https://huggingface.co/datasets/lmarena-ai/search-arena-24k) - Human preference data from 24,069 multi-turn conversations with search-enabled models, with citations and system traces (ICLR 2026).
- [ALCE: Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Benchmark for whether generated text is fluent, correct, and supported by its citations (EMNLP 2023).
- [TREC RAG Track](https://trec-rag.github.io/) - Shared task that tests retrieval-augmented answers for relevance, completeness, and attribution.
- [BrowseComp-Plus](https://texttron.github.io/BrowseComp-Plus/) - Compares deep research agents and retrievers on a fixed corpus of about 100,000 human-verified documents (ACL 2026).
- [Magentic Marketplace](https://github.com/microsoft/multi-agent-marketplace) - Microsoft framework for simulating markets of buyer and seller agents and measuring bias, welfare, and manipulation.
- [Common Crawl](https://commoncrawl.org/get-started) - Free, regularly updated archive of crawled web pages, with link graphs, indexes, and access instructions.
- [HTTP Archive](https://httparchive.org/) - Periodic crawl of top sites that records how pages are built, with public data for queries.
- [Web Data Commons Structured Data](https://webdatacommons.org/structureddata/) - Schema.org and other markup extracted from Common Crawl, for studying how sites use structured data.

## Industry Studies and Data

Vendors ran most of these studies, so check the method and date before you quote a number.

### Clicks and Traffic

- [Do People Click on Links in Google AI Summaries?](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/) - Pew Research Center browsing data from March 2025, with 8% of visits leading to a click when a summary appeared and 15% without one.
- [In 2026, Less Than One Third of Google Searches Still Send a Click](https://sparktoro.com/blog/in-2026-less-than-one-third-of-google-searches-still-send-a-click/) - SparkToro and Similarweb data showing 68.01% of US Google searches ended without a click in early 2026.
- [AI Overviews Reduce Clicks by 58%](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/) - Ahrefs estimate of lost clicks for top-ranking pages.
- [AIO Impact on Google CTR: 2026 Update](https://www.seerinteractive.com/insights/aio-impact-on-google-ctr-2026-update) - Seer's study of 53 brands, with click-through on AI Overview queries rising from 1.3% to 2.4% in two months.
- [AI Overviews Cut CTR by 24.4% in France](https://ahrefs.com/blog/ai-overviews-ctr-france/) - Ahrefs compared 31,612 French keywords before and after the July 2026 launch and measured the drop in click-through rate.
- [ChatGPT Traffic Analysis](https://www.semrush.com/blog/chatgpt-search-insights/) - Semrush clickstream study to February 2026, with web search used on 34.5% of ChatGPT queries.
- [Dark Traffic Study 2026](https://sparktoro.com/blog/dark-traffic-study-2026-google-analytics-missed-the-source-of-1-in-5-visits/) - SparkToro test of 22 platforms in which Google Analytics credited none of 63 Claude visits and 57 of 62 from Perplexity.
- [2026 AEO and GEO Benchmarks](https://www.conductor.com/academy/aeo-geo-benchmarks-report/) - Conductor's AI referral traffic and AI Overview figures for 10 industries.
- [How Do Americans Use AI Tools in 2026?](https://sparktoro.com/blog/we-analyzed-11800-chatgpt-prompts-from-12000-users-to-answer-how-do-americans-use-ai-tools-in-2026/) - SparkToro's analysis of 118,000 ChatGPT prompts, with brands, products, or companies appearing in 12.1% of responses.
- [Digital News Report 2026: Emerging Uses of AI Chatbots for News](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/emerging-uses-ai-chatbots-news-and-what-it-means-journalism) - Reuters Institute survey in which weekly use of AI chatbots for news rose from 7% to 10% in a year.
- [Cloudflare Radar 2026 Year in Review](https://blog.cloudflare.com/radar-2026-year-in-review/) - Cloudflare network data for 2026, in which bots made 60% of requests for HTML pages.

### Citations and Sources

- [AI Overview Citations and the Top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/) - Data from 863,000 results pages showing 38% of cited pages also rank in the top 10, down from 76%.
- [AI Overviews and Organic Rankings](https://www.conductor.com/academy/aio-vs-organic-rankings/) - Conductor's analysis of nearly 168 million citations, with 57% going to pages outside the organic top 10.
- [AI Overviews at the One-Year Mark](https://www.brightedge.com/resources/weekly-ai-search-insights/ai-overviews-one-year-presence-size-citing) - BrightEdge's 12-month tracking, with AI Overviews on 48% of queries and 17% of cited sources in the top 10.
- [Only 12% of AI Cited URLs Rank in Google's Top 10](https://ahrefs.com/blog/ai-search-overlap/) - Compares citations from ChatGPT, Gemini, Copilot, and Perplexity with search rankings for the same prompt.
- [Are Citations in AI Search Affected by Google Organic Visibility Changes?](https://lilyraynyc.substack.com/p/are-citations-in-ai-search-affected) - Tracks 11 sites that lost Google visibility in January 2026 and finds their AI citations fell as well.
- [Top Brand Visibility Factors in ChatGPT, AI Mode, and AI Overviews](https://ahrefs.com/blog/ai-brand-visibility-correlations/) - Ahrefs correlation study of 75,000 brands in which YouTube mentions tracked AI visibility most closely.
- [The Ghost Citations Study](https://www.semrush.com/blog/the-ghost-citations-study/) - Kevin Indig and Semrush logged 3,981 domain appearances and found 62% of AI citations lead to no brand mention.
- [What Is AI Reading?](https://media.muckrack.com/documents/What_Is_AI_Reading__Oct_2026.pdf) - Muck Rack's analysis of more than 40 million AI responses, with journalism at about 22% of citations.
- [With Location On, AI Cites the Sources That Know Places](https://www.yext.com/research/articles/ai-citation-behavior-across-models-consistent-source-preferences-across-a-growing-ai-landscape/) - Yext's study of 155.5 million citations for 1,623 brands, with 80% pointing to websites or listings.
- [Local vs Global AI Citations](https://www.aleydasolis.com/en/ai-search/local-vs-global-ai-citations/) - Compares citations by market, with local domains making up 41.4% in Brazil, 38.3% in the UK, and 24% in Spain.
- [AI Search Has a Citation Problem](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php) - Tow Center test of eight AI search tools, which answered more than 60% of news source queries incorrectly.
- [What Claude Code Actually Chooses](https://amplifying.ai/research/claude-code-picks) - Survey of 2,430 Claude Code runs showing which developer tools the agent picks across 20 categories.

### Stability and Collection Methods

- [AIs Are Highly Inconsistent When Recommending Brands](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/) - SparkToro's 2,961 prompt runs by 600 volunteers, with identical brand lists less than 1 time in 100.
- [How Stable Are AI Citations?](https://ahrefs.com/blog/how-stable-are-ai-citations/) - Ahrefs tracked 37,500 citations for 20 days and found 50 to 83% gone the next day, though most later return.
- [AI Citation Drift](https://www.sistrix.com/blog/ai-citation-drift-how-stable-are-sources-in-ai-search-results/) - SISTRIX followed 82,619 prompts for 17 weeks and found 56% of AI Mode sources and 74% of ChatGPT sources changed weekly.
- [API Results vs Scraped AI Answers](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results/) - Surfer's 1,000-prompt comparison, with 30% overlap at best between API and interface results.
- [How ChatGPT Does Query Fan-Out](https://ahrefs.com/blog/query-fan-out-chatgpt/) - Analysis of 15 million searches that ChatGPT ran to answer prompts.
- [Does ChatGPT Recommend the Same Businesses Every Time?](https://tokino.ai/study/who-chatgpt-keeps-naming) - Tokino's December 2026 count of 1,050 ChatGPT answers about local businesses in 10 US cities, where, of businesses named once in the first 10 answers, 21 of 81 storefronts and 31 of 110 contractors came back in five later ones.

### Technical Tests

- [We Tracked 1,885 Pages Adding Schema](https://ahrefs.com/blog/schema-ai-citations/) - Controlled comparison that found almost no change in AI citations.
- [Schema Markup and AI Put to the Test](https://www.searchviu.com/en/guides/schema-markup-ai/) - Direct-fetch experiment in which no assistant reported a price that existed only in JSON-LD.
- [Can AI Search Platforms Render JavaScript?](https://www.gsqi.com/marketing-blog/can-ai-search-platforms-render-javascript/) - October 2026 retest of whether AI assistants can read pages that depend on JavaScript.
- [llms.txt Adoption Report](https://www.rankability.com/blog/llms-txt-adoption/) - Rankability's scan of the top 10,000 domains, with downloadable data.
- [Web Almanac: Generative AI](https://almanac.httparchive.org/en/2025/generative-ai) - HTTP Archive data on llms.txt, browser AI, and signs of AI-written pages.
- [Web Almanac: SEO](https://almanac.httparchive.org/en/2025/seo) - How the web handles crawlability, metadata, and structured data in practice.

### Live Dashboards

- [Ahrefs AI vs Search Traffic](https://ahrefs.com/benchmarks/ai-vs-search) - Monthly comparison of the traffic that AI platforms and search engines send to 126,535 sites.
- [Ahrefs AI Bot Activity](https://ahrefs.com/benchmarks/ai-bot-activity) - Crawl activity of 20 AI bots over time, by bot and by website industry.
- [Cloudflare Radar AI Insights](https://radar.cloudflare.com/ai-insights) - Public data on AI crawler traffic and how many pages each platform crawls per visitor it refers.
- [AI Search Sensor](https://www.hubspot.com/ai-search-sensor) - Daily volatility score for ChatGPT, Gemini, and Perplexity, plus AI-referred traffic and citation data by industry.
- [Semrush AI Visibility Index](https://ai-visibility-index.semrush.com/) - Monthly rankings of the brands and sources that four AI platforms name across 22 industries.
- [GetRecited Open Index](https://getrecited.com/categories) - Free leaderboards of the brands AI engines recommend by software category, with the collected answers behind them. Published by the maintainer.
- [Surfer Pulse](https://surfer.ai/ai-volatility-tracker/) - Daily measure of how much ChatGPT and AI Overviews answers change.
- [Google Organic CTR Study](https://www.advancedwebranking.com/free-seo-tools/google-organic-ctr) - Monthly click-through rates by position, with and without AI Overviews, from Search Console data.
- [Google AI Overview Tool](https://www.advancedwebranking.com/free-seo-tools/google-ai-overview) - Charts how often AI Overviews appear by industry and intent, and which domains they link to.
- [AI Search Stats](https://aisearch.similarweb.com/blog/gen-ai-stats/) - Similarweb figures on AI assistant market share, referral traffic, citations, and ads in AI answers.
- [State of the Bots](https://tollbit.com/state-of-the-bots/) - Recurring TollBit report on AI scraping, robots.txt bypassing, and referral traffic.
- [OpenAI Signals](https://openai.com/signals/data/) - Data from OpenAI on how people use ChatGPT, by region, group, and type of use.

## Measurement

First-party data shows what already reaches your site. Trackers add the answers that never produce a click.

### First-Party Data

- [Search Console Generative AI Report](https://support.google.com/webmasters/answer/16984139) - Google's own data on how a site performs in AI Overviews and AI Mode.
- [Impressions, Position, and Clicks in Search Console](https://support.google.com/webmasters/answer/7042828) - How Google counts each metric, including inside AI features.
- [AI Visibility Insights in Bing Webmaster Tools](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/) - Citations, intents, topics, and citation share for Copilot and Bing AI answers.
- [Google Analytics Default Channel Group](https://support.google.com/analytics/answer/9756891) - Defines the AI Assistant channel for visits from ChatGPT, Gemini, Copilot, and similar tools.
- [Microsoft Clarity Citations](https://clarity.microsoft.com/blog/citations-now-generally-available/) - Reports page citations, citation share, and AI referral traffic for a site across supported AI experiences.
- [Matomo AI Assistants Reports](https://matomo.org/guide/reports/ai-assistants/) - Shows visits and content requests from ChatGPT, Claude, Copilot, and other assistants apart from human traffic.

### Crawler Analytics and Logs

- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) - Monitor and control which AI services access a site.
- [Vercel Observability](https://vercel.com/docs/observability/insights) - Breaks AI traffic into crawlers and assistants, with top paths, errors, and Markdown requests.
- [Netlify User Agent Categories](https://docs.netlify.com/manage/monitoring/observability/reference/user-agent-category/) - Defines how Netlify Observability separates on-demand AI agents from bulk crawlers and human visitors.
- [AWS WAF Traffic Dashboards](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-dashboards.html) - Includes an AI Traffic Analysis view of bot identity, intent, access patterns, and trends.
- [Fastly Bot Traffic Monitoring](https://www.fastly.com/documentation/guides/security/bot-management/contentguard/monitoring-bot-traffic/) - Documents the dashboard that shows bot volume and types on Fastly services with Bot Management.
- [Microsoft Clarity Bot Activity](https://clarity.microsoft.com/blog/updates-to-bot-activity-in-clarity/) - Uses CDN and server logs to show which AI systems request a site, how often, and which pages.
- [GoAccess](https://goaccess.io/) - Open source log analyzer with a separate category for AI crawlers since version 1.12.
- [Screaming Frog Log File Analyser](https://www.screamingfrog.co.uk/log-file-analyser/) - Desktop log analyzer that can verify whether requests claiming to be AI bots are genuine.
- [Oncrawl Log Analyzer](https://www.oncrawl.com/platform/log-analyzer/) - Hosted log analysis covering search engines and bots from OpenAI, Perplexity, Claude, Gemini, and Mistral.
- [GEOInflow](https://github.com/yaojingang/GEOInflow) - Self-hosted analytics that joins visitors, AI referrals, and server logs to show which pages AI crawlers request.

### Metrics and Methods

- [Measuring Visibility in the AI Era](https://www.iab.com/guidelines/measuring-visibility-in-the-ai-era/) - IAB framework of shared metrics for brands and publishers.
- [AI Visibility Methodology](https://getrecited.com/methodology) - Numerators, denominators, and uncertainty rules for AI visibility metrics, and why percentages differ between tools. Published by the maintainer.

## AI Visibility Platforms

Commercial platforms that track brands in AI answers, in alphabetical order.

### Self-Serve Platforms

Entry prices per month in US dollars unless marked, read on vendor pages between 21 and 25 December 2026.

| Platform                                                                       | AI engines on self-serve plans                                                      | Entry price                                | Free option                                                                      |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------- |
| [Advanced Web Ranking](https://www.advancedwebranking.com/pricing)             | ChatGPT, Gemini, Perplexity, AI Mode, AI Overviews                                  | $139                                       | Free trial                                                                       |
| [Ahrefs Brand Radar](https://ahrefs.com/brand-radar)                           | ChatGPT, Gemini, Perplexity, AI Overviews, AI Mode; more with custom prompts        | $50 for custom prompts, $199 for the index | [Free checker](https://ahrefs.com/ai-visibility-checker)                         |
| [AthenaHQ](https://athenahq.ai/)                                               | ChatGPT, Perplexity, AI Overviews, Gemini, Copilot on the free plan; 11 on Starter  | $295                                       | Free plan, 300 credits                                                           |
| [Evertune](https://www.evertune.ai/pricing)                                    | Up to 5 models on Starter, 10 on Pro                                                | $60                                        | 7-day trial                                                                      |
| [Gauge](https://www.withgauge.com/pricing/)                                    | ChatGPT, AI Mode, Bing; more on Enterprise                                          | $599                                       | None for tracking                                                                |
| [GetRecited](https://getrecited.com/pricing) (maintainer)                      | ChatGPT, Claude, Perplexity on Starter; Gemini and AI Overviews on Growth           | $99                                        | Free plan, one brand in ChatGPT                                                  |
| [Goodie](https://higoodie.com/pricing/)                                        | ChatGPT, AI Overviews, AI Mode, Perplexity, Copilot; Gemini on Pro                  | $295, billed yearly                        | 7-day trial                                                                      |
| [HubSpot AEO](https://www.hubspot.com/products/aeo)                            | ChatGPT, Gemini, Perplexity, Claude, AI Mode, AI Overviews                          | $50                                        | Free trial                                                                       |
| [Knowatoa](https://knowatoa.com/pricing)                                       | ChatGPT, AI Overviews, AI Mode, Perplexity, Claude, Gemini, Grok, Meta              | $99                                        | Free plan, 2 audits a month                                                      |
| [LLMrefs](https://llmrefs.com/)                                                | 10 engines, including ChatGPT, AI Overviews, AI Mode, Gemini, Perplexity, Claude    | $79                                        | 7-day trial                                                                      |
| [Moz Pro](https://moz.com/products/pro/pricing)                                | ChatGPT, Gemini, AI Mode                                                            | $99                                        | Free trial                                                                       |
| [Nightwatch](https://nightwatch.io/pricing/)                                   | ChatGPT, Gemini, Perplexity, AI Mode, AI Overviews; Claude on Enterprise            | €79, billed yearly                         | 14-day trial                                                                     |
| [Otterly.AI](https://otterly.ai/)                                              | 12 available; plan prices assume 4                                                  | $29                                        | 7-day trial                                                                      |
| [Parse](https://parse.gl/pricing)                                              | ChatGPT, AI Mode, Perplexity, Gemini, Claude                                        | $12 per brand                              | Free plan, one brand weekly in ChatGPT                                           |
| [Peec AI](https://peec.ai/pricing)                                             | 3 of your choice, including ChatGPT, Perplexity, Gemini, AI Overviews, AI Mode      | $95                                        | Free trial                                                                       |
| [Promptwatch](https://promptwatch.com/pricing)                                 | 10 engines on every plan, including ChatGPT, AI Overviews, AI Mode, Copilot, Claude | $95                                        | 7-day trial                                                                      |
| [Rankscale](https://rankscale.ai/)                                             | ChatGPT, AI Mode, Claude, and 15+ others on every plan                              | $99                                        | 7-day trial                                                                      |
| [Scrunch](https://scrunch.com/)                                                | 8 on Core, including ChatGPT, Perplexity, Gemini, AI Overviews; Claude is an add-on | $250                                       | 7-day trial                                                                      |
| [SE Visible](https://visible.seranking.com/)                                   | ChatGPT, AI Overviews, AI Mode, Gemini, Copilot; Claude on higher plans             | $89                                        | Free trial                                                                       |
| [Semrush AI Visibility](https://www.semrush.com/kb/1493-ai-visibility-toolkit) | ChatGPT, Google AI, Gemini, Perplexity                                              | $99 per domain                             | [Free checker](https://www.semrush.com/free-tools/ai-search-visibility-checker/) |
| [Similarweb AI Search Intelligence](https://aisearch.similarweb.com/)          | ChatGPT, Gemini, Perplexity, AI Mode                                                | $129                                       | Free trial                                                                       |
| [SISTRIX](https://www.sistrix.com/pricing/)                                    | ChatGPT, AI Overviews, AI Mode, Gemini, Perplexity, Copilot, Grok                   | €149                                       | 14-day trial                                                                     |
| [Surfer](https://surfer.ai/pricing/)                                           | ChatGPT, Gemini, Perplexity, AI Overviews, AI Mode                                  | $95                                        | None listed                                                                      |
| [Waikay](https://waikay.io/)                                                   | ChatGPT, Google, Claude, Perplexity Sonar                                           | $24.95                                     | Free start                                                                       |
| [Writesonic](https://writesonic.com/pricing)                                   | Any 3 platforms, including ChatGPT, Gemini, Google AI                               | $79, billed yearly                         | 7-day trial                                                                      |
| [ZipTie](https://ziptie.ai/pricing/)                                           | ChatGPT, AI Overviews, AI Mode, Gemini, Perplexity, Bing, each priced separately    | $25.65                                     | 7-day trial                                                                      |

Before you buy, check which engines your plan includes, how prompts are counted, how often each prompt runs, whether you can read the full answers, and whether you can export the data.

- [AI Visibility Tools Compared](https://getrecited.com/compare) - Side-by-side prices, limits, and engines with sources, including where competitors are the better fit. Published by the maintainer.

### Enterprise Platforms

Quote-only products.

- [Adobe Brand Visibility](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home) - Tracks brand mentions and citations across up to 10 AI engines, including ChatGPT, Google AI Mode, Gemini, Claude, Perplexity, and Copilot.
- [Bluefish](https://www.bluefishai.com/products/ai-monitoring-suite) - Monitors enterprise brands daily across more than 10 models, including ChatGPT, Gemini, and Perplexity.
- [BrightEdge AI Catalyst](https://www.brightedge.com/products/ai-catalyst) - Tracks enterprise brands in ChatGPT, AI Overviews, AI Mode, Gemini, Perplexity, Claude, and Microsoft Copilot.
- [Conductor](https://www.conductor.com/pricing/) - Reports mentions, citations, and sentiment in ChatGPT, Perplexity, and Google AI Overviews beside traditional search data.
- [Meltwater GenAI Lens](https://www.meltwater.com/en/products/genai-lens) - Adds monitoring of ChatGPT, Gemini, Claude, Perplexity, AI Overviews, AI Mode, Copilot, Grok, and other models to a media intelligence suite.
- [Profound](https://www.tryprofound.com/) - Tracks up to 11 AI engines, with sentiment, citation, and shopping reports.
- [seoClarity ArcAI](https://www.seoclarity.net/ai-seo/pricing) - Covers ChatGPT, Perplexity, AI Mode, AI Overviews, Gemini, DeepSeek, Claude, Copilot, and Grok for enterprise teams.
- [Yext Scout](https://www.yext.com/platform/scout) - Compares multi-location brands across AI Overviews, ChatGPT, Gemini, Claude, Perplexity, Google Search, and Google Maps.

## Tools

### Free Checkers

- [Ahrefs AI Visibility Checker](https://ahrefs.com/ai-visibility-checker) - Shows a brand's mentions and citations in ChatGPT, Gemini, Perplexity, Copilot, and AI Overviews, limited to five results per section.
- [Semrush AI Visibility Checker](https://www.semrush.com/free-tools/ai-search-visibility-checker/) - Gives a domain a visibility score and lists the pages that AI platforms cite, for three checks a day.
- [AI Search Grader](https://www.hubspot.com/ai-search-grader) - HubSpot's free check of how ChatGPT, Perplexity, and Gemini describe a brand.
- [Free AI Visibility Audit](https://getrecited.com/audit) - PDF report on whether AI assistants name a brand, what they say, and what to fix first. Published by the maintainer.
- [AI Crawler Checker](https://www.365i.co.uk/tools/ai-bot-checker/) - Tests 14 AI bots against robots.txt and with live requests, which exposes blocks set by hosts and firewalls.
- [CrawlerCheck](https://crawlercheck.com/) - Reports which search and AI crawlers a URL allows by reading robots.txt, robots meta tags, and X-Robots-Tag headers.
- [AI Crawlability Checker](https://llmrefs.com/tools/ai-crawl-checker) - Fetches a page as GPTBot without running JavaScript and shows the text that remains.
- [Is Your Site Agent-Ready?](https://isitagentready.com/) - Free scan for robots.txt AI rules, Markdown responses, MCP, and commerce protocols.
- [IsAgentReady](https://isagentready.com/en/) - Scores how well agents can find, read, and act on a site, then ranks the fixes.
- [AgentReady.md](https://agentready.md/) - Runs 23 checks on AI access, structured data, semantic HTML, and content efficiency, with published weights for each group.
- [Ora](https://ora.ai/) - Scores a domain or MCP server for agent readiness and keeps a public ranking of scanned companies.
- [AI Readiness Audit](https://llmstxt.studio/) - Runs 41 checks on AI access, discovery, content understanding, and machine-readable data, each with its own documentation page.
- [Lighthouse Agentic Browsing](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) - Chrome's experimental checks for how well a page works for AI agents.

### Open Source Trackers

Self-hosted trackers still need paid model or search APIs.

- [Elmo](https://github.com/elmohq/elmo) - Tracks how ChatGPT, Claude, Perplexity, Gemini, Copilot, Grok, and AI Overviews mention and cite a brand.
- [Canonry](https://github.com/Canonry/canonry) - Agent-first platform for monitoring and acting on mentions and citations.
- [Ansvisor](https://github.com/ansvisor/ansvisor) - AEO and GEO platform covering seven AI engines, with content opportunities.
- [GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker) - Prompt tracker with a dashboard, command line, and MCP server, with results by country.
- [OneGlanse](https://github.com/oneglanse/oneglanse) - Collects answers through the real product interfaces instead of APIs.
- [Limelit Open](https://github.com/limelit-co/open) - Tracks mentions and citations in ChatGPT, Claude, Perplexity, Gemini, AI Overviews, and AI Mode from one self-hosted binary.
- [GetCito](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) - Tracks prompts, mentions, sentiment, and citations across answer engines, with content briefs and a REST API.
- [Gego](https://github.com/AI2HU/gego) - Schedules prompts across OpenAI, Anthropic, Google, Perplexity, and Ollama models, then charts brand mentions and cited domains.
- [CrawlSEO](https://github.com/crawlseo/crawlseo) - Combines Search Console data, AI Overview and AI Mode clicks, a site crawler, and Core Web Vitals.

### Search and Answer APIs

APIs that return AI answers and citations, and the web search APIs that ground AI systems.

- [DataForSEO AI Optimization API](https://docs.dataforseo.com/v3/ai_optimization/overview/) - Returns LLM responses, scraped AI answers, brand mentions, and AI keyword volumes for ChatGPT, Claude, Gemini, and Perplexity.
- [SerpApi Google AI Mode API](https://serpapi.com/google-ai-mode-api) - Returns Google AI Mode answers and their references as JSON, with location and language settings.
- [SearchApi Google AI Overview API](https://www.searchapi.io/docs/google-ai-overview-api) - Returns AI Overview text blocks, Markdown, and reference links as structured data.
- [Bright Data ChatGPT Scraper](https://docs.brightdata.com/products/scrapers/chatgpt/introduction) - Sends prompts to ChatGPT and returns the answer, citations, and sources as structured JSON.
- [Oxylabs LLM Targets](https://developers.oxylabs.io/products/web-scraper-api/targets/llms-and-ai) - Collects parsed answers from ChatGPT, Gemini, and Bing AI Mode through the Oxylabs Web Scraper API.
- [cloro](https://cloro.com/docs) - Returns answer text, sources, and citations from nine engines, including ChatGPT, AI Overviews, AI Mode, Gemini, and Meta AI.
- [WebSearcher](https://github.com/gitronald/WebSearcher) - Python package for collecting and parsing search results pages, built for research.
- [Brave Search API](https://api-dashboard.search.brave.com/documentation) - Provides web results, page content for LLMs, and cited answers from an independent index.
- [Exa](https://exa.ai/docs/search/quickstart) - Combines neural and keyword retrieval in a search API that returns ranked results with page content.
- [Tavily](https://docs.tavily.com/) - Gives agents web search, page extraction, site crawling, and cited research through one API.
- [Parallel Search API](https://docs.parallel.ai/search/search-quickstart) - Runs natural language searches and returns page excerpts sized for language models.
- [Linkup](https://docs.linkup.so/pages/documentation/get-started/introduction) - Offers a web search API for AI applications, with control over which sources and domains to prefer.
- [Firecrawl](https://docs.firecrawl.dev/introduction) - Searches the web and returns full pages as Markdown, HTML, or structured JSON.

### Technical SEO

- [Google Search Console](https://search.google.com/search-console/about) - Indexing, performance, and AI feature reports straight from Google.
- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) - Indexing and AI citation reports for Bing and Copilot.
- [PageSpeed Insights](https://pagespeed.web.dev/) - Lab and field data on Core Web Vitals.
- [robots.txt Validator](https://technicalseo.com/tools/robots-txt/) - Tests whether a given bot can crawl a URL.
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) - Desktop crawler for technical audits, free for small sites.
- [Sitebulb](https://sitebulb.com/) - Desktop and cloud crawler that explains and prioritizes issues.
- [Unlighthouse](https://github.com/harlan-zw/unlighthouse) - Runs Lighthouse across every page of a site.
- [SEOnaut](https://github.com/StJudeWasHere/seonaut) - Open source site auditor that groups issues by severity.
- [OpenSEO](https://github.com/every-app/open-seo) - Open source alternative to Semrush and Ahrefs.
- [advertools](https://github.com/eliasdabbas/advertools) - Python library for crawling, sitemap, robots.txt, and log file analysis.
- [Google robots.txt Parser](https://github.com/google/robotstxt) - Google's C++ library for parsing robots.txt and matching its rules against a URL.
- [GEO Optimizer](https://github.com/Auriti-Labs/geo-optimizer-skill) - Command line and MCP audit of crawler access, structured data, and content.
- [geo-doctor](https://github.com/Fangx-AI/geo-doctor) - Audits a website from the command line for JavaScript-only content, blocked AI bots, and unanswered buyer questions.
- [Agentic SEO](https://github.com/addyosmani/agentic-seo) - Addy Osmani's command line audit for content that AI coding agents read.

### Structured Data Tools

- [Rich Results Test](https://search.google.com/test/rich-results) - Checks which Google rich results a page's structured data supports.
- [Schema Markup Validator](https://validator.schema.org/) - Validates any Schema.org markup, beyond what Google uses.
- [Schema Markup Generator](https://technicalseo.com/tools/schema-markup-generator/) - Form-based tool that writes JSON-LD for common types and marks the required properties.
- [Classy Schema Structured Data Viewer](https://classyschema.org/Visualisation) - Draws JSON-LD and Microdata as a graph and checks it against Schema.org.
- [Schema Paths Tool](https://www.schemaapp.com/schema-paths/) - Finds the properties that can connect two Schema.org types.
- [JSON-LD Playground](https://json-ld.org/playground/) - Browser tool for expanding, compacting, and debugging JSON-LD documents.
- [schema-dts](https://github.com/google/schema-dts) - Google's TypeScript types for valid Schema.org JSON-LD.
- [react-schemaorg](https://github.com/google/react-schemaorg) - Google library for adding type-checked Schema.org JSON-LD to React pages.
- [spatie/schema-org](https://github.com/spatie/schema-org) - PHP builder that covers Schema.org types and outputs JSON-LD.
- [extruct](https://github.com/scrapinghub/extruct) - Python library that extracts JSON-LD, Microdata, RDFa, and Open Graph data from HTML.

### llms.txt and Markdown Tools

- [llms-txt Python Tools](https://github.com/AnswerDotAI/llms-txt) - Reference parser and command line tool from the proposal's authors, which expands llms.txt into model context.
- [llms.txt Checker](https://llmstxtchecker.net/) - Validates an llms.txt file by URL or pasted Markdown and tests the pages it links to.
- [llms.txt Hub](https://github.com/thedaviddias/llms-txt-hub) - Directory of sites and tools that use llms.txt.
- [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) - Cloudflare feature that converts HTML to Markdown when a client asks for `text/markdown`.
- [Dualmark](https://github.com/dodopayments/dualmark) - Serves Markdown to AI agents and HTML to people from the same URL.
- [mdream](https://github.com/harlan-zw/mdream) - Streaming HTML to Markdown converter for JavaScript, built for language model input.
- [Turndown](https://github.com/mixmark-io/turndown) - JavaScript library that converts HTML to Markdown with custom rules.
- [html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) - Go library for converting whole pages or sites from HTML to Markdown.
- [Defuddle](https://github.com/kepano/defuddle) - Extracts a page's main content as Markdown and drops navigation and clutter.
- [Trafilatura](https://github.com/adbar/trafilatura) - Python library and command line tool that extracts main text and metadata from web pages.
- [Jina Reader](https://jina.ai/reader/) - Returns any public URL as Markdown, a quick way to preview what a model might read.
- [MarkItDown](https://github.com/microsoft/markitdown) - Microsoft's Python tool for turning PDFs, Office files, and other documents into Markdown.

### CMS and Framework Guides

- [Yoast SEO llms.txt Specification](https://developer.yoast.com/features/llms-txt/functional-specification/) - Documents how the WordPress plugin builds llms.txt, refreshes it weekly, and treats an existing file.
- [Yoast Schema Aggregation](https://yoast.com/features/structured-data/schema-aggregation/) - Opt-in endpoint that returns a WordPress site's whole schema graph in one response.
- [Rank Math llms.txt Guide](https://rankmath.com/kb/llms-txt/) - Steps for turning on the llms.txt module in WordPress and choosing which content it lists.
- [AIOSEO llms.txt Guide](https://aioseo.com/docs/how-to-create-an-llms-txt-using-all-in-one-seo/) - Covers the llms.txt file that All in One SEO creates by default and how to change it.
- [GetRecited Crawler Logs for WordPress](https://github.com/GetRecited/getrecited-wordpress) - Plugin that reports which AI crawlers request a WordPress site. Published by the maintainer.
- [Shopify agents.md Template](https://shopify.dev/docs/storefronts/themes/architecture/templates/agents-md-liquid) - How Shopify serves agents.md and llms.txt on every store by default, and how to override them.
- [Webflow llms.txt Upload](https://help.webflow.com/hc/en-us/articles/43240104183315-Upload-an-llms-txt-file-to-your-site) - Instructions for hosting an llms.txt file at the root of a Webflow site.
- [Wix llms.txt File](https://support.wix.com/en/article/understanding-your-sites-llms-txt-file) - Describes the llms.txt file that Wix generates and maintains, and how to edit it or opt out.
- [Framer Markdown for AI Agents](https://www.framer.com/help/articles/make-site-readable-by-ai-agents/) - Explains the Markdown version of every page that Framer serves to agents through content negotiation.
- [Squarespace AI Exclusion Setting](https://support.squarespace.com/hc/en-us/articles/360022347072-Request-that-AI-models-exclude-your-site) - How to ask AI crawlers not to use a Squarespace site's content.
- [Next.js JSON-LD Guide](https://nextjs.org/docs/app/guides/json-ld) - Official pattern for adding JSON-LD structured data to Next.js pages.
- [Nuxt AI Ready](https://nuxtseo.com/docs/ai-ready/getting-started/introduction) - Nuxt module that publishes Markdown pages, llms.txt, and optional MCP tools.
- [Nuxt Robots AI Directives](https://nuxtseo.com/docs/robots/guides/ai-directives) - Shows how to add Content-Usage and Content-Signal preferences to robots.txt in a Nuxt site.
- [Starlight llms.txt](https://github.com/delucis/starlight-llms-txt) - Plugin that builds llms.txt files from Astro Starlight documentation sites.
- [VitePress llms.txt Plugin](https://github.com/okineadev/vitepress-plugin-llms) - Generates documentation files that language models can read from a VitePress site.
- [Mintlify llms.txt](https://www.mintlify.com/docs/ai/llmstxt) - Documents the llms.txt and llms-full.txt files Mintlify creates automatically for hosted docs.
- [GitBook LLM-Ready Docs](https://gitbook.com/docs/getting-started/llm-ready-docs) - Covers the formats GitBook publishes so AI tools can discover and read documentation.

### Content and Entity Tools

- [DEJAN Query Fan-Out](https://dejan.ai/tools/fanout/) - Lists the searches a Gemini model runs with Google Search when it researches a prompt.
- [AlsoAsked](https://alsoasked.com/) - Maps "People Also Ask" questions, a useful source of prompts to track.
- [AnswerThePublic](https://answerthepublic.com/) - Collects the questions people type into search engines around a topic.
- [Answer Socrates](https://answersocrates.com/) - Gathers questions from Google, Bing, and YouTube and turns them into prompts to track.
- [Clearscope](https://www.clearscope.io/) - Grades drafts and tracks which queries mention a brand in Google, ChatGPT, Gemini, and Claude.
- [Frase](https://www.frase.io/) - Combines content research, writing, and site audits with daily AI question tracking.
- [NEURONwriter](https://neuronwriter.com/) - Content editor with term recommendations and a small allowance of monitored AI questions.
- [Screaming Frog Semantic Similarity](https://www.screamingfrog.co.uk/seo-spider/semantic-similarity/) - Tutorial on using embeddings to find near-duplicate pages and content far from a site's main topic.
- [Sentence Transformers](https://github.com/huggingface/sentence-transformers) - Python library for embeddings and reranking, useful for scoring how closely a passage matches a query.
- [GLiNER](https://github.com/urchade/GLiNER) - Lightweight model that extracts any named entity type from text without task-specific training.
- [Google Cloud Entity Analysis](https://docs.cloud.google.com/natural-language/docs/analyzing-entities) - Identifies entities in text, how central each one is, and its Wikipedia link when one exists.

### Browser Extensions

- [Search and Fan-Out Capture](https://chromewebstore.google.com/detail/search-fan-out-capture-61/hlpghnnocnclmnkhmoacpoejpebfeifm) - Records the searches, pages read, and pages cited behind ChatGPT and Gemini answers, with exports.
- [Robots Exclusion Checker](https://chromewebstore.google.com/detail/robots-exclusion-checker/lnadekhdikcpjfnlhnbingbkhkfkddkl) - Flags robots.txt, meta robots, X-Robots-Tag, and canonical rules on the current page, including rules for AI bots.
- [View Rendered Source](https://chromewebstore.google.com/detail/view-rendered-source/ejgngohbdedoabanmclafpkoogegdpob) - Compares raw HTML with the rendered page to show what crawlers miss without JavaScript.
- [Detailed SEO Extension](https://chromewebstore.google.com/detail/detailed-seo-extension/pfjdepjjfjjahkjfpkcgfmfhmnakjfba) - Shows a page's title, meta tags, links, hreflang, and schema markup from the toolbar.
- [Model Context Tool Inspector](https://chromewebstore.google.com/detail/webmcp-model-context-tool/gbpdfapgefenggkahomfgkhfehlcenpd) - Lists the WebMCP tools a page exposes and runs them by hand or with Gemini.

## Agent Skills

Skills teach coding agents and assistants such as Claude Code, Codex, and Cursor how to do SEO and AI search work.

### SEO and AI Search Skills

- [Claude SEO](https://github.com/AgriciDaniel/claude-seo) - Claude Code skill covering technical SEO, schema, AEO, GEO, and agent readiness.
- [GEO-SEO Claude](https://github.com/zubair-trabzada/geo-seo-claude) - Audits citability, AI crawler access, brand mentions, llms.txt, and schema, then writes a report.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Skills for SEO, copywriting, conversion, and analytics that work with several coding agents.
- [Anthropic Marketing Plugin](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing) - Anthropic's own plugin for marketers, with skills for SEO audits, content drafting, competitive briefs, and performance reports.
- [Semrush Skills](https://github.com/semrush/skills) - Official playbooks for technical audits, internal links, schema markup, and content briefs, run on data from the Semrush MCP server.
- [SE Ranking SEO Skills](https://github.com/seranking/seo-skills) - Official skills for content briefs, audits, backlink gaps, and AI search share of voice, using the SE Ranking MCP server.
- [Sitebulb Skills](https://github.com/sitebulb/sitebulb-plugin) - Official plugin with five technical SEO skills that prioritize fixes and compare crawls using a user's own Sitebulb audits.
- [SEO Skills by Illyism](https://github.com/Illyism/seo-skills) - Workflows for Search Console, SERP research, internal linking, and content refreshes that end in files or pull requests.
- [Local SEO Skills](https://github.com/garrettjsmith/localseoskills) - Covers Google Business Profile, reviews, citations, and AI local search. The bundled data tools need paid credits.
- [Fire Your SEO Agency](https://github.com/leopard627/fire-your-seo-agency) - Audits sites for Google, AI answers, and Naver, including Naver's AI Briefing, with English and Korean documentation.
- [GetRecited Skills](https://github.com/GetRecited/getrecited-mcp#agent-skills) - Two read-only skills for querying AI visibility data and documentation. Published by the maintainer.
- [SEO Skill Bench](https://github.com/aleclindz/seo-skill-bench) - Benchmark whose ten highest rows, including a run with no skill, count as ties. The maintainer's own skill is an entrant.

### Website and Commerce Skills

- [Is Your Site Agent-Ready? Skills](https://isitagentready.com/.well-known/agent-skills/index.json) - Machine-readable index of skills that fix each check in the scanner, from robots.txt AI rules to Markdown negotiation and WebMCP.
- [Web Quality Skills](https://github.com/addyosmani/web-quality-skills) - Unofficial skills that audit performance, accessibility, SEO, and agentic browsing with Lighthouse and Core Web Vitals data.
- [WordPress Agent Skills](https://github.com/WordPress/agent-skills) - Teaches coding agents WordPress development, including performance work and the Abilities API that exposes site actions to AI agents.
- [Shopify AI Toolkit](https://github.com/Shopify/Shopify-AI-Toolkit) - Official plugin that gives coding agents Shopify documentation, API schemas, code validation, and a Universal Commerce Protocol skill.
- [Adobe Skills](https://github.com/adobe/skills) - Official set for Adobe products, with Edge Delivery Services skills for GEO rewrites, structured data, sitemaps, and metadata.

### Skill Specifications and Directories

- [Agent Skills Specification](https://agentskills.io/specification) - Defines the SKILL.md format, its required fields, and how agents load instructions, scripts, and reference files.
- [Agent Skills Discovery](https://github.com/cloudflare/agent-skills-discovery-rfc) - Draft from Cloudflare for publishing a site's agent skills under `/.well-known/agent-skills/`.
- [Skills Extension for MCP](https://modelcontextprotocol.io/extensions/skills/overview) - Official extension that lets MCP servers deliver skills to clients. Client support is still being implemented.
- [Agent Plugins Specification](https://agent-plugins.org/specification) - Vendor-neutral package format that bundles skills, MCP servers, and hooks into one portable plugin.
- [Anthropic Skills](https://github.com/anthropics/skills) - Anthropic's reference collection, including a skill for creating skills and one for building MCP servers.
- [Extend Claude with Skills](https://code.claude.com/docs/en/skills) - Claude Code documentation on writing, sharing, and controlling skills.
- [Build Skills for ChatGPT and Codex](https://learn.chatgpt.com/docs/build-skills) - OpenAI documentation on authoring skills and packaging them as plugins for ChatGPT and Codex.
- [skills.sh](https://www.skills.sh/) - Directory that ranks skills by anonymous install data from the open source command line installer.
- [GitHub CLI Skill Commands](https://cli.github.com/manual/gh_skill) - Preview commands to search, install, and update skills, and to validate them against the specification before publishing.
- [Skill Validator](https://github.com/agent-ecosystem/skill-validator) - Command line checks for specification compliance, broken links, token counts, and content quality.
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - NVIDIA's scanner for malicious patterns and vulnerabilities in a skill before you install it.

## MCP Servers

Model Context Protocol servers connect an AI assistant to live search, analytics, and website data.

### Search and Analytics Data

- [Google Search Console MCP](https://github.com/AminForou/mcp-gsc) - Lets an AI assistant query Search Console data.
- [Search Console MCP](https://github.com/saurabhsharma2u/search-console-mcp) - Combines Search Console, Bing Webmaster Tools, Analytics, and AdSense, including Google's generative AI performance data.
- [Google Runs a Search Console MCP Server It Doesn't List](https://www.searchenginejournal.com/google-server-lets-ai-assistants-query-search-console-data/602670/) - Reports on a read-only Google endpoint for Search Console performance data that is not on Google's list of supported servers.
- [Bing Webmaster Tools MCP](https://github.com/isiahw1/mcp-server-bing-webmaster) - Community server for Bing query statistics, crawl data, and site management.
- [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) - Google's official server for Analytics reports and real-time data.
- [Microsoft Clarity MCP](https://learn.microsoft.com/en-us/clarity/third-party-integrations/clarity-mcp-server) - Official server for Clarity analytics, session recordings, AI citation metrics, and AI crawler activity.
- [Google Ads MCP](https://github.com/googleads/google-ads-mcp) - Google's official server for campaign reporting and account changes that need confirmation.
- [Merchant API MCP](https://developers.google.com/merchant/api/guides/agentic-tools/merchant-data-mcp) - Google's alpha service for diagnosing product disapprovals and reading performance reports from Merchant Center.
- [PageSpeed Insights MCP](https://github.com/ruslanlap/pagespeed-insights-mcp) - Runs PageSpeed Insights and Lighthouse audits and reads real-user Core Web Vitals history from the Chrome UX Report.
- [SerpApi MCP](https://github.com/serpapi/serpapi-mcp) - Official server that returns structured results from Google, Bing, YouTube, and other engines.
- [DataForSEO MCP](https://github.com/dataforseo/mcp-server-typescript) - Official server for browsing DataForSEO's API documentation and making authenticated requests for search data.

### SEO and AI Visibility Platforms

- [Ahrefs MCP](https://docs.ahrefs.com/en/mcp/docs/introduction) - Hosted server for keyword, backlink, and competitor data, available from the Lite plan with row and unit limits.
- [AthenaHQ MCP](https://claude.com/marketplace/plugins/athenahq) - Connector for share of voice, citations, prompts, and content workflows. Claude's own answer data is excluded in Claude sessions.
- [Conductor MCP](https://www.conductor.com/docs/mcp/what-is-mcp/) - Connects ChatGPT, Claude, and Copilot to Conductor's enterprise AEO and search data.
- [GetRecited MCP](https://github.com/GetRecited/getrecited-mcp) - Read-only servers for brand visibility, cited sources, and AI crawler data. Published by the maintainer.
- [Local Falcon MCP](https://www.localfalcon.com/features/mcp) - Runs map ranking scans, checks AI visibility, and manages Google Business Profiles from an assistant.
- [Moz MCP](https://moz.com/api/docs/guides/mcp-servers) - Beta servers for Moz link, keyword, and site metrics and for Moz Local listings, limited to account owners.
- [Otterly.AI MCP](https://docs.otterly.ai/mcp-server) - Gives assistants brand reports, prompts, citations, recommendations, and audit checks through a browser sign-in.
- [Peec AI MCP](https://docs.peec.ai/mcp/introduction) - Queries visibility, sources, and AI bot traffic, and edits tracked prompts and brands after confirmation.
- [Profound MCP](https://docs.tryprofound.com/mcp/overview) - Hosted server for visibility, sentiment, citation, and shopping reports, available on the Enterprise plan.
- [Rankscale MCP](https://rankscale.ai/mcp) - Reads visibility data with the full AI answer behind each number, and can edit setup or run tracking.
- [Screaming Frog SEO Spider MCP](https://www.screamingfrog.co.uk/guides/mcp-server/) - Built into the desktop crawler, so assistants can run crawls and analyze exports.
- [Scrunch MCP](https://developers.scrunch.com/mcp/overview) - Reads presence, position, sentiment, and citations, manages brands and prompts, and analyzes imported AI crawler logs.
- [SE Ranking MCP](https://seranking.com/api/integrations/mcp/) - Hosted server for keyword, backlink, and audit data, plus AI visibility data from SE Visible.
- [Semrush MCP](https://developer.semrush.com/api/v4/semrush-mcp/overview/) - Hosted server that brings Semrush keyword, backlink, and traffic data into AI tools.
- [SISTRIX MCP](https://www.sistrix.com/ask-sistrix/ai-basics/mcp/) - Connects ChatGPT and Claude to SISTRIX data on every plan without using API credits.
- [Sitebulb MCP](https://sitebulb.com/mcp/) - Read-only access to finished Sitebulb crawls, their issues, and affected URLs.

### Websites, Browsers, and Stores

- [Chrome DevTools for Agents](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Google's server and command line tool for inspecting live pages, recording performance traces, and running Lighthouse audits.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Microsoft's browser automation server, which reads pages through the accessibility tree instead of screenshots.
- [WebMCP Tools](https://github.com/GoogleChromeLabs/webmcp-tools) - Inspector extension, evaluation tool, skills, and demos for adding WebMCP tools to a website.
- [Cloudflare MCP Servers](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) - Managed servers for the Cloudflare API and documentation, plus one that converts web pages to Markdown.
- [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) - Official server that searches the web, crawls sites, and returns pages as clean Markdown.
- [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter) - Official package that turns registered WordPress abilities into tools AI agents can call.
- [Yoast SEO Abilities](https://developer.yoast.com/features/yoast-seo-abilities/overview/) - Lets AI agents read and change schema, llms.txt, sitemap, and metadata settings through the WordPress Abilities API.
- [Webflow MCP](https://developers.webflow.com/mcp/reference/overview) - Official server for building pages, managing CMS content, and working on SEO and AEO from an AI tool.
- [Wix MCP](https://dev.wix.com/docs/sdk/articles/use-the-wix-mcp/about-the-wix-mcp) - Official server for managing Wix sites, with links to the separate servers that visitors' agents use.
- [Shopify Catalog MCP](https://shopify.dev/docs/agents/catalog) - Endpoints where agents search products across all Shopify merchants or in one store, without an API key.
- [Shopify WebMCP Tools](https://shopify.dev/docs/api/web-mcp) - Built-in storefront tools that let a shopper's browser agent search, fill a cart, and move to checkout.
- [WooCommerce MCP Integration](https://developer.woocommerce.com/docs/features/mcp/) - Explains how AI assistants can run store operations on WooCommerce through MCP.
- [BigCommerce MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/overview) - Explains the store's three agent interfaces: Storefront MCP, WebMCP, and an early access server for administrators.

### MCP Specifications and Directories

- [MCP Registry](https://modelcontextprotocol.io/registry/about) - Official metadata store for public MCP servers, with verified namespaces and an API. Still in preview.
- [MCP Server Cards](https://modelcontextprotocol.io/seps/2127-mcp-server-cards) - Accepted MCP proposal for a metadata file that describes a server before an agent connects.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official tool for testing and debugging MCP servers in the browser, terminal, or CI.
- [Glama MCP Servers](https://glama.ai/mcp/servers) - Large public index of open source servers, updated daily.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - Community list of servers grouped by category, such as browser automation and cloud platforms.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - Scans installed agents, MCP servers, and skills for prompt injection and other vulnerabilities.

## Learning

### Courses and Guides

- [Answer Engine Optimization Course](https://ahrefs.com/academy/aeo-course) - Free video course from Ahrefs on how AI search works and how to earn citations.
- [AEO Fundamentals](https://academy.hubspot.com/courses/aeo-fundamentals-certification-en) - Free HubSpot Academy certification on how answer engines work and how to plan for AI visibility.
- [AI Visibility Essentials with Semrush](https://academy.semrush.com/ai-seo-course) - Free course on tracking prompts, measuring brand mentions, and adapting content for language models.
- [Introduction to Generative Engine Optimization](https://www.open.edu/openlearncreate/course/view.php?id=15505) - Free one-hour beginner course on OpenLearn Create.
- [AI Search Content Optimization Checklist](https://www.aleydasolis.com/en/ai-search/ai-search-optimization-checklist/) - Aleyda Solis's working checklist, updated in September 2026.
- [Third-Party Citation Optimization Prioritization](https://www.aleydasolis.com/en/ai-search/third-party-citation-optimization-ai-search/) - Framework and worksheet for deciding which third-party pages that AI answers cite are worth pursuing.
- [AI Citation Ranking Factors](https://signal.zyppy.com/p/ai-citation-ranking-factors) - Review of 54 experiments, patents, and case studies that scores each suggested citation factor by its evidence.
- [What Is Generative Engine Optimization?](https://searchengineland.com/what-is-generative-engine-optimization-geo-444418) - Search Engine Land's explainer on GEO and how it relates to SEO.
- [From Discovery to Influence: A Guide to AEO and GEO](https://about.ads.microsoft.com/en/blog/post/january-2026/from-discovery-to-influence-a-guide-to-geo) - Microsoft's guide for retailers on the data that AI assistants, browsers, and agents use to recommend products.
- [AI Search Lab](https://www.wix.com/studio/ai-search-lab) - Wix Studio's library of guides, research, and tactics on generative search.
- [How AI Search Grounding Works](https://dejan.ai/blog/grounding/) - Compares how Google, OpenAI, and Anthropic retrieve and cite pages.
- [How to Get Your Brand Recommended by ChatGPT](https://getrecited.com/guides/get-recommended-by-chatgpt) - Seven steps based on the engines' documentation and published research. Published by the maintainer.
- [LearningSEO.io](https://learningseo.io/) - Free SEO roadmap built from vetted guides and tools.
- [Beginner's Guide to SEO](https://moz.com/beginners-guide-to-seo) - Moz's long-running introduction to search.

### Books

- [Answer Engine Optimization](https://www.oreilly.com/library/view/answer-engine-optimization/0642572275549/) - O'Reilly book by Rodrigo Stockebrand on making content findable and citable by AI systems.
- [Generative Engine Optimization: The Definitive Guide to AI SEO](https://www.wiley.com/en-us/shop/general-introductory-computer-science/generative-engine-optimization-the-definitive-guide-to-ai-seo-p-9781394439805) - Ross Hudgens on optimizing content for AI answer engines (Wiley, October 2026).
- [The New Rules of AI Search](https://www.wiley.com/en-us/shop/general-introductory-computer-science/the-new-rules-of-ai-search-seo-for-visibility-in-chatgpt-google-gemini-and-generative-search-p-9781394399697) - Crystal Carter on brand visibility in ChatGPT, Gemini, and generative search (Wiley, September 2026).
- [AI SEO For Dummies](https://www.wiley.com/en-us/shop/general-introductory-computer-science/ai-seo-for-dummies-p-9781394418985) - Nathan Gotch's introduction to adapting web content for search engines that summarize results (Wiley, September 2026).
- [AI-Powered Search](https://www.manning.com/books/ai-powered-search) - Explains how search systems use machine learning, knowledge graphs, and language models to rank results (Manning, December 2024).
- [The Art of SEO, 4th Edition](https://www.oreilly.com/library/view/the-art-of/9781098102609/) - Reference by Eric Enge, Stephan Spencer, and Jessie Stricchiola, with a chapter on generative AI (O'Reilly, 2023).

### Podcasts and Video

- [Search Off the Record](https://developers.google.com/search/podcasts/search-off-the-record) - Podcast from Google's Search team.
- [Search with Candour](https://withcandour.co.uk/podcast) - Weekly podcast with practitioner interviews on SEO and AI search.
- [Crawling Mondays](https://www.youtube.com/@CrawlingMondaysbyAleyda) - Video series on SEO and AI search optimization.
- [No Hacks](https://nohacks.co/) - Weekly podcast by Slobodan Manić on how AI changes the way people search, choose, and buy online.
- [Found in AI](https://podcasts.apple.com/us/podcast/found-in-ai-ai-search-visibility-seo-geo/id1832498269) - Cassie Clark's podcast on AI search visibility, SEO, and GEO.
- [The Search Session](https://podcasts.apple.com/us/podcast/the-search-session/id1796043201) - Interviews with search practitioners on SEO and AI search, from Advanced Web Ranking.
- [The Near Memo](https://podcasts.apple.com/us/podcast/the-near-memo/id1553296558) - Weekly discussion of local search, reviews, and AI features by the Near Media team.
- [SEO in 2027](https://majestic.com/seo-in-2027) - Majestic's annual book, podcast, and video series of single tips from SEO practitioners.

## News and Community

### Newsletters and Blogs

- [Google Search Central Blog](https://developers.google.com/search/blog) - Official posts on Search features, Search Console reports, and generative AI performance data.
- [Bing Search Blog](https://blogs.bing.com/search/) - Microsoft's announcements on AI answers in Bing, Webmaster Tools reports, and publisher controls.
- [Search Engine Land](https://searchengineland.com/) - Daily news and guides on SEO, paid search, and AI search.
- [Search Engine Roundtable](https://www.seroundtable.com/) - Barry Schwartz's daily coverage of search changes and community reports.
- [Search Engine Journal](https://www.searchenginejournal.com/) - News and analysis on SEO and AI search.
- [SEOFOMO](https://seofomo.co/) - Weekly newsletter on SEO and AI search by Aleyda Solis.
- [Growth Memo](https://www.growth-memo.com/) - Kevin Indig's data-led newsletter on organic growth and AI search.
- [Zyppy Signal](https://signal.zyppy.com/) - Cyrus Shepard's newsletter with data studies on Google rankings and AI citations.
- [Duane Forrester Decodes](https://duaneforresterdecodes.substack.com/) - Weekly essays on how AI systems retrieve, count, and report sources.
- [Search and AI News You Can Use](https://www.mariehaynes.com/marie-haynes-newsletter/) - Marie Haynes's newsletter on search quality and AI.
- [DEJAN Blog](https://dejan.ai/blog/) - Experiments on how Gemini and other models ground answers and describe brands.
- [WordLift Blog](https://wordlift.io/blog/en/) - Articles on knowledge graphs, entity linking, and structured data for search engines and agents.
- [SEO for Google News](https://www.seoforgooglenews.com/) - Barry Adams's newsletter on Google Search, News, and Discover for publishers.
- [Cloudflare Blog: AI Bots](https://blog.cloudflare.com/tag/ai-bots/) - Posts on AI crawler traffic, bot identity, content controls, and paid crawling.

### People to Follow

- [Glenn Gabe](https://www.gsqi.com/marketing-blog/) - Publishes case studies on Google core updates, AI Overviews rollouts, and rendering in AI search.
- [Jono Alderson](https://www.jonoalderson.com/) - Writes essays on technical SEO, structured data, and how machines judge websites.
- [Lily Ray](https://lilyraynyc.substack.com/) - Publishes analyses of Google updates, fan-out queries, and how rankings relate to AI citations.
- [Metehan Yeşilyurt](https://metehan.ai/) - Publishes experiments on how ChatGPT, Perplexity, and Gemini find, rank, and cite pages.
- [Natzir Turrado](https://natzir.com/) - Publishes Spanish-language tests of how Gemini, AI Mode, and AI Overviews fetch pages and use structured data.
- [Nelson Liu](https://cs.stanford.edu/~nfliu/) - Researches citation verifiability in generative search and how models use long contexts.
- [Shayne Longpre](https://www.shaynelongpre.com/) - Researches data for AI systems, including how websites restrict AI crawlers.
- [Simon Willison](https://simonwillison.net/tags/ai-assisted-search/) - Keeps hands-on notes on how AI assistants use search tools.
- [Suganthan Mohanadasan](https://suganthan.com/) - Publishes tests of how Gemini, DeepSeek, and ChatGPT pick sources, plus free tools.

### Communities

- [The SEO Community](https://theseocommunity.com/) - Free Slack group for SEO professionals.
- [Women in Tech SEO](https://www.womenintechseo.com/) - Global community with mentoring, events, and resources.
- [The AEO Community](https://theaeocommunity.com/) - Community for marketers working on answer engine optimization.
- [Google Search Central Community](https://support.google.com/webmasters/community) - Help forum run by Google for questions about indexing, ranking, and Search Console.
- [Traffic Think Tank](https://trafficthinktank.com/) - Membership community for search marketers with an AI channel, run by Search Engine Land.
- [r/TechSEO](https://www.reddit.com/r/TechSEO/) - Reddit forum for technical SEO questions.

### Events

- [brightonSEO](https://brightonseo.com/) - One of the largest search marketing conferences.
- [Relevance](https://relevanceconf.com/) - AI search conference in New York on April 6 to 8, 2027, formerly SEO Week.
- [Tech SEO Connect](https://www.techseoconnect.com/) - Two-day technical SEO conference in Durham, North Carolina, returning December 7 to 8, 2027.
- [Ahrefs Evolve](https://ahrefsevolve.com/) - Search and marketing conference with 2027 editions in Singapore, London, and Austin.
- [SMX Advanced](https://searchengineland.com/smx/advanced) - Search Engine Land's conference on advanced SEO, GEO, and paid search, held in San Diego and Boston in 2027.
- [Google Search Central Live](https://developers.google.com/search/events/search-central-live) - In-person events where Google's Search team talks with site owners about SEO and Search.
- [SIGIR 2027](https://sigir2027.org/) - Research conference on information retrieval and retrieval-augmented AI, in San Jose on July 19 to 24, 2027.

## Policy and Publishers

Regulation and publisher programs that affect how sites appear in AI answers.

- [Google Search Publisher Conduct Requirement](https://www.gov.uk/find-digital-markets-measures/google-search-publisher-conduct-requirement) - UK rule from June 2026 requiring Google to give publishers control over generative AI use, metrics, and clear attribution.
- [Google Search Fair Ranking Conduct Requirement](https://www.gov.uk/find-digital-markets-measures/google-search-fair-ranking-conduct-requirement) - UK rule from June 2026 requiring Google to rank organic results on objective criteria, including in generative AI features.
- [CMA Case Page on Google Search](https://www.gov.uk/cma-cases/googles-general-search-and-search-advertising-services) - Timeline and documents for UK regulation of Google Search, including the September 2026 consultation on user choice.
- [New Opportunities, Control and Insights for Website Owners](https://blog.google/products-and-platforms/products/search/new-controls-website-owners/) - Google's announcement of website controls and reports for generative AI in Search, available worldwide since August 31, 2026.
- [EU Investigation into Google's Use of Online Content for AI](https://ec.europa.eu/commission/presscorner/detail/en/ip_25_2964) - Press release opening an antitrust case on Google's use of publisher and YouTube content for AI.
- [EU Decision on Sharing Google Search Data](https://digital-markets-act.ec.europa.eu/commission-provides-guidance-google-ai-interoperability-android-and-sharing-google-search-data-under-2026-07-16_en) - July 2026 measures for sharing Google Search data with rivals, including AI chatbots that offer search.
- [Copyright and Artificial Intelligence](https://www.copyright.gov/ai/) - US Copyright Office reports, including a pre-publication part that covers training and retrieval-augmented generation.
- [Microsoft Publisher Content Marketplace](https://about.ads.microsoft.com/en/blog/post/february-2026/building-toward-a-sustainable-content-economy-for-the-agentic-web) - Marketplace where publishers license content to AI products and get paid for its use.

## Frequently Asked Questions

<!--lint disable no-heading-punctuation-->

### What is the difference between SEO, AEO, GEO, and AI SEO?

SEO helps pages rank in search results. AEO and GEO aim to get a brand or page named or cited in AI answers, and AI SEO is an umbrella term for both. The work overlaps heavily: [Google says](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) that optimizing for its generative AI features is "still SEO", and the [C-SEO Bench study](https://arxiv.org/abs/2506.11097) found traditional SEO more effective than most AI-specific rewrites.

### How do AI engines choose which pages to cite?

They search first, then answer from what they retrieved. [OpenAI](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization) names relevance, recency, and intent as ranking factors in ChatGPT search. [Microsoft](https://support.microsoft.com/en-us/privacy/microsoft-copilot/transparency-note) says Copilot centers grounded answers on high-ranking web content. Google describes a similar process of [query fan-out and corroboration](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) for AI Overviews and AI Mode.

### How do I get my website cited by ChatGPT?

Start by allowing `OAI-SearchBot`. [OpenAI says](https://developers.openai.com/api/docs/bots) that sites opted out of it are not shown in ChatGPT search answers. Then work on being retrieved: a [study of ChatGPT's production web search](https://arxiv.org/abs/2610.15382) found that pages retrieved more often, ranked higher, and closer to the query were more likely to be cited. In [252,000 controlled trials](https://arxiv.org/abs/2605.25517), explicit prices and a recent timestamp also helped, while formatting-only edits had little impact.

### Does blocking GPTBot remove my site from ChatGPT search?

No. `GPTBot` collects content that may train OpenAI's models, and `OAI-SearchBot` surfaces sites in ChatGPT search. [OpenAI documents them](https://developers.openai.com/api/docs/bots) as separate robots.txt settings, so you can block training and stay eligible for search.

### Does llms.txt improve AI search visibility?

Not in Google Search. [Google's guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) lists llms.txt among the things site owners can ignore. The [proposal itself](https://llmstxt.org/) is about helping agents use a website, and [Chrome's agentic browsing checks](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) look for the file. In [45 trials](https://arxiv.org/abs/2610.38361), 15 AI tools never requested the file on their own. Treat it as an aid for agents and developer tools that support it, not a ranking factor.

### Does schema markup increase AI citations?

Current tests show little direct effect. [Ahrefs](https://ahrefs.com/blog/schema-ai-citations/) tracked 1,885 pages that added JSON-LD and saw almost no change in citations. [Google](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) says structured data isn't required for generative AI search, but recommends keeping it for rich results.

### How do you measure AI search visibility?

Choose the questions your buyers ask, run each one several times on every engine, and report how often the brand is mentioned and cited. One run is not enough: [SparkToro](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/) found that ChatGPT and Google's AI return the same brand list less than 1 time in 100. Add first-party data from [Search Console](https://support.google.com/webmasters/answer/16984139) and [Bing Webmaster Tools](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/).

### Do AI Overviews reduce website traffic?

The evidence points that way. [Pew Research Center](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/) found that people clicked a search result in 8% of visits with an AI summary and 15% without one. [Ahrefs](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/) estimates a 58% lower clickthrough rate for top-ranking pages. Those two are observational, but a [field experiment with 1,100 people](https://arxiv.org/abs/2608.18352) agrees: removing AI Overviews and AI Mode raised clicks to publishers.

### How do I make a website ready for AI agents?

Serve the main content without requiring JavaScript, use semantic HTML with accessible names, and make sure your firewall lets legitimate agents in. [Google's guide](https://web.dev/articles/ai-agent-site-ux) covers the design side, and [OpenAI's instructions](https://developers.openai.com/commerce/agent-access) cover the common firewalls. Then test the site with [Lighthouse](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) or [Is Your Site Agent-Ready?](https://isitagentready.com/)

### What are agent skills and MCP servers used for in SEO?

A skill tells an AI agent how to do a task, such as a technical audit or a content brief. An MCP server gives it the data, such as Search Console queries or brand mentions. Used together, they let an assistant run an audit on your real numbers. The formats are defined by the [Agent Skills specification](https://agentskills.io/specification) and the [Model Context Protocol](https://modelcontextprotocol.io/).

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
