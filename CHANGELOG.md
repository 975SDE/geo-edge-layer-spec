# Changelog

All notable changes to GEO Edge Layer™ will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-04-28

### Changed — Credibility Hardening
- **Measured Impact restructured** — split into "Internal Audit Scores (TrueSource GEO Methodology)" and "Peer-Reviewed External Research" panels
- **KDD 2024 visibility lift data added** — Princeton GEO study: +28% (Cite Sources), +33% (Statistics), +41% (Quotations), up to +40% (Combined)
- **BrightEdge data added** — 3× citation rate for schema-rich pages; 44% citation increase with structured data + FAQ blocks
- **Microsoft SMX confirmation added** — Fabrice Canel's official statement that schema markup helps Bing's LLMs
- **AI output examples reframed** — renamed to "Illustrative Scenario" with explicit "hypothetical output" disclaimer; removed platform-specific attribution (ChatGPT/Perplexity → generic "AI Search Engine")
- **Research References consolidated** — categorized into Peer-Reviewed, Industry Forecasts, Schema & AI Citations, Edge SEO, and Foundational Standards
- **Interamplify reference removed** — replaced with peer-reviewed KDD 2024 and BrightEdge data

## [1.0.0] - 2026-03-12

### Added
- Initial specification release
- **Buffer-Parse-Mutate** algorithm for in-stream JSON-LD mutation
- **SitemapInterceptor** — dynamic sitemapindex generation for multi-locale sites
- **LlmsTxtGenerator** — locale-specific llms.txt endpoint with VibeTags™ Brand Context
- **JsonLdHandler** — Organization/WebSite schema mutation via HTMLRewriter
- **StagingUrlCleaner** — production URL normalization across all HTML attributes
- **HeadInjector** — VibeTags™ and Brand Love meta tag injection
- **H1Fixer** — semantic heading restoration for non-semantic hero elements
- **KV Locale Configuration** — per-market config schema with 34+ locale support
- 4-Layer AI Visibility Model documentation
- Security model (no cloaking, no content fabrication)
- Performance requirements (<10ms edge latency)
- Error handling specification (fail-safe to origin)
- Integration guide with VibeTags™, AgenticContext™, and llms.txt
