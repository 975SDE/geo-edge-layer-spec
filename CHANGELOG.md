# Changelog

All notable changes to GEO Edge Layer™ will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
