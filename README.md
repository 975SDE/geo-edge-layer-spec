# GEO Edge Layer™

**The first edge-native middleware standard for AI visibility.**

> Schema.org tells AI **WHAT** a brand is.  
> VibeTags tell AI how a brand **FEELS**.  
> llms.txt tells AI **WHERE** to find it.  
> **GEO Edge Layer heals the signal — before the AI ever sees the page.**

🌐 **[truesource.studio](https://truesource.studio)** — Official Website  
📦 **[vibetags-spec](https://github.com/vibetags/vibetags-spec)** — Companion Standard (VibeTags™ + AgenticContext™)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Author: Sascha Deforth](https://img.shields.io/badge/Author-Sascha%20Deforth-blue.svg)](https://github.com/975SDE)
[![TrueSource AI](https://img.shields.io/badge/by-TrueSource%20AI-black.svg)](https://truesource.studio)
[![Spec: v1.0](https://img.shields.io/badge/Spec-v1.0-brightgreen.svg)](#specification)

---

## The Problem

Enterprise websites run on legacy platforms. Magento. SAP Commerce. Shopware. Salesforce. Systems that were optimized for *human* conversion — not machine readability.

These platforms ship broken structured data at scale:

- **Wrong locale data** — headquarters phone numbers on foreign-market pages
- **Staging URLs in production** — `cdn.staging.agency.dev` leaking into Schema
- **Missing discovery files** — `sitemap.xml` redirects to one country, hiding 33+ markets
- **No AI signals** — zero `llms.txt`, zero VibeTags, zero Brand Love metadata
- **Ghost schemas** — duplicated, conflicting, or outdated JSON-LD blocks

The result: when ChatGPT, Perplexity, or Gemini process these pages, they **misidentify** the brand, **recommend competitors**, or simply **ignore** it.

**Traditional fixes require backend access.** In enterprise environments, that means 6-month release cycles, €50k+ dev budgets, and cross-team coordination across CMS, DevOps, and Legal.

## The Solution

**GEO Edge Layer™** is a middleware architecture that intercepts HTTP responses at the CDN edge and applies surgical schema repairs, AI-readiness signals, and brand identity corrections — in real time, for all traffic, without touching the origin server.

```
┌──────────────┐         ┌─────────────────────┐         ┌──────────────┐
│              │         │   GEO Edge Layer™    │         │              │
│   Origin     │ ──────▶ │                       │ ──────▶ │   Browser /  │
│   Server     │  HTML   │  • Buffer-Parse-Mutate │  Fixed  │   AI Bot     │
│  (Magento)   │         │  • Sitemap-Intercept   │  HTML   │  (ChatGPT)   │
│              │         │  • Head Injection       │         │              │
│              │         │  • Staging Cleanup      │         │              │
└──────────────┘         └─────────────────────┘         └──────────────┘
                                   │
                         ┌─────────┴─────────┐
                         │    KV Store        │
                         │  (Locale Config)   │
                         │  N markets × 1     │
                         └───────────────────┘
```

### Key Principles

| Principle | What it means |
|---|---|
| **Fix it for everyone** | No bot-filtering. Repairs apply to ALL traffic — humans and AI. This is White-Hat Edge SEO, not cloaking. |
| **Buffer-Parse-Mutate** | Don't append duplicate schemas. Buffer the existing JSON-LD, parse it, mutate it surgically, replace it in-stream. |
| **Zero-Touch** | No CMS changes, no backend deployments, no dev tickets. One Cloudflare Worker route = done. |
| **Locale-Aware** | One worker serves all markets. Locale config lives in KV, not in code. |
| **Standards-Based** | Built on Schema.org, llms.txt, and VibeTags™ — no proprietary formats. |

---

## How It Works

GEO Edge Layer is implemented as a **Cloudflare Worker** using the `HTMLRewriter` streaming API. It processes every response through a pipeline of handlers:

### Handler Architecture

| # | Handler | Trigger | Function |
|---|---|---|---|
| 1 | **SitemapInterceptor** | `GET /sitemap.xml` | Returns `200 OK` with dynamic `<sitemapindex>` containing all locale sitemaps |
| 2 | **LlmsTxtGenerator** | `GET /llms.txt` | Serves locale-specific, AI-readable brand summary |
| 3 | **JsonLdHandler** | `<script type="application/ld+json">` | Buffer-Parse-Mutate: localizes Organization schema |
| 4 | **StagingUrlCleaner** | `*[staging-domain]` | Strips staging/CDN domains from all attributes |
| 5 | **HeadInjector** | `<head>` | Injects VibeTags™, Brand Love, and geo:* meta tags |
| 6 | **H1Fixer** | `.hero-title` | Converts `<div>`/`<span>` to semantic `<h1>` |

### The Buffer-Parse-Mutate Algorithm

The core innovation. CDN streaming parsers like Cloudflare's `HTMLRewriter` deliver text in chunks — you can't just parse a partial JSON string. GEO Edge Layer solves this with a 4-step algorithm:

```
Buffer-Parse-Mutate Algorithm (Pseudocode)
═══════════════════════════════════════════

1. BUFFER   → Accumulate all text chunks from <script type="application/ld+json">
              until the final chunk arrives (lastInTextNode = true)
              Remove intermediate chunks from output stream

2. PARSE    → JSON.parse() the complete buffered string
              On parse failure → leave original untouched, pass through

3. MUTATE   → If @type = Organization or LocalBusiness:
                • Replace name, telephone, address with locale config
                • Replace sameAs with locale-specific social URLs  
                • Strip staging domains from logo, url, image
              If @type = WebSite:
                • Strip staging domains from url and searchAction
              NEVER mutate: Product, Offer, Review, AggregateRating

4. REPLACE  → Serialize mutated JSON back into the response stream
              The browser/bot receives exactly one clean schema
```

**Why this matters:** Traditional Edge SEO *appends* new schema blocks. This creates duplicates that confuse AI parsers. Buffer-Parse-Mutate *replaces in-stream* — the AI sees exactly one correct schema, as if the CMS had generated it correctly.

### KV-Based Locale Configuration

Each market has a JSON config entry in Cloudflare Workers KV:

```json
// Key: "fr_fr" → Value:
{
  "orgName": "ACME France SAS",
  "phone": "+33-1-00-00-00-00",
  "country": "FR",
  "city": "Paris",
  "sameAs": [
    "https://facebook.com/ACMEFrance",
    "https://instagram.com/acme_france"
  ],
  "brandHeritage": "Founded 1957. 4000+ products. Global market leader.",
  "socialProof": "500,000+ followers. Trusted by professionals worldwide."
}

// One key per market. One worker for all.
```

### Sitemap-Intercept

Many enterprise platforms redirect `/sitemap.xml` to a single locale (e.g., `/de/de/sitemap.xml`), hiding all other markets from crawlers. GEO Edge Layer intercepts the request and returns a proper `<sitemapindex>`:

```xml
<!-- What the Edge Layer returns for GET /sitemap.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://www.example.com/en/gb/sitemap.xml</loc>
    <lastmod>2026-03-12</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://www.example.com/de/de/sitemap.xml</loc>
    <lastmod>2026-03-12</lastmod>
  </sitemap>
  <!-- ... dynamically generated for all configured locales -->
</sitemapindex>
```

The worker reads the locale list from KV config and generates the index dynamically. No origin request needed — `200 OK` directly from the edge.

### Head Injection (VibeTags™ + Brand Love)

GEO Edge Layer injects VibeTags™ and Brand Love signals into the `<head>` of every page:

```html
<!-- VibeTags™ — Emotional Brand Positioning -->
<meta name="vibetags:essence" content="Premium engineered
  products designed for local market conditions." />
<meta name="vibetags:personality" content="Technically precise,
  passionately crafted, proudly engineered." />

<!-- Brand Love — E-E-A-T Signals -->
<meta name="geo:brand-heritage" content="Founded 1957.
  4000+ products. Global market leader." />
<meta name="geo:social-proof" content="500,000+ followers.
  5-star rated. Trusted by professionals worldwide." />
```

---

## What Makes It Different

### Edge SEO vs. GEO Edge Layer

| | Traditional Edge SEO | GEO Edge Layer™ |
|---|---|---|
| **Goal** | Google rankings | AI engine citations (ChatGPT, Perplexity, Gemini) |
| **Approach** | Inject/redirect/rewrite | Buffer-Parse-Mutate existing schemas |
| **Bot handling** | Filter by user-agent | Fix for everyone (no cloaking risk) |
| **Schema strategy** | Append new markup | Repair existing markup in-stream |
| **Locale support** | Single-market focus | KV-based multi-market (unlimited locales) |
| **AI signals** | None | VibeTags™, llms.txt, Brand Love, AgenticContext |
| **Schema.org** | Basic injection | Surgical mutation + entity anchoring |

### Why Not Just Fix the CMS?

| Constraint | Reality |
|---|---|
| **Access** | Marketing team has no backend access |
| **Budget** | CMS fix = 6-figure project. Edge Layer = fraction of the cost |
| **Timeline** | CMS fix = 6–12 months. Edge Layer = days |
| **Risk** | CMS change = regression risk across all markets. Edge = reversible in seconds |
| **Scope** | CMS fix = one market at a time. Edge = all markets simultaneously |

---

## The 4-Layer AI Visibility Model

GEO Edge Layer addresses the first two layers — the ones most enterprise sites get wrong:

```
┌────────────────────────────────────────────────────┐
│  Layer 4: CONTENT                                  │
│  FAQ, HowTo, Articles, Application Tips            │  ← CMS team
│  Status: Often weak (Microdata instead of JSON-LD) │
├────────────────────────────────────────────────────┤
│  Layer 3: PRODUCT                                  │
│  Product schema, Offers, Reviews, Availability     │  ← Usually OK
│  Status: Typically functional from e-commerce       │
├────────────────────────────────────────────────────┤
│  Layer 2: IDENTITY                     🔧 GEO Edge │
│  Organization, ContactPoint, Address, sameAs       │  Layer fixes
│  Status: BROKEN — wrong locale data everywhere     │  this
├────────────────────────────────────────────────────┤
│  Layer 1: DISCOVERY                    🔧 GEO Edge │
│  sitemap.xml, robots.txt, llms.txt, VibeTags       │  Layer fixes
│  Status: BROKEN — redirects, 404s, missing files   │  this
└────────────────────────────────────────────────────┘
```

Without Layer 1+2, the AI never reaches the good data in Layer 3+4 — or misidentifies the brand entirely.

---

## Measured Impact

### Internal Audit Scores (TrueSource GEO Methodology)

Based on 166+ audits across enterprise, e-commerce, and B2B websites using the TrueSource GEO Visibility Score:

| Audit Dimension | Pre-Deployment | Post-Deployment | Δ |
|---|---|---|---|
| **GEO Visibility Score** | 35–45 | 60–75 | **+20–30 pts** |
| **Foundation Layer** | 2–4 / 15 | 10–13 / 15 | **+8** |
| **Schema Site-Level** | 6–10 / 15 | 13–15 / 15 | **+4–5** |
| **AI-Readiness** | 0 / 10 | 6–8 / 10 | **+6–8** |
| **E-E-A-T Signals** | 3–5 / 15 | 8–11 / 15 | **+4–6** |

> These are improvements measured against our own audit framework, not a direct measure of AI citation outcomes. Methodology and scoring rubric: [SPEC.md](SPEC.md).

### Peer-Reviewed External Research

The mechanism behind these score changes is supported by published research. The Princeton/Georgia Tech/IIT Delhi GEO study (KDD 2024, 10,000-query benchmark) measured the visibility lift of specific tactics that GEO Edge Layer enables:

| Tactic Enabled by GEO Edge Layer | Visibility Lift (Position-Adjusted) |
|---|---|
| Citing authoritative sources | **+28%** |
| Adding statistics | **+33%** |
| Adding quotations | **+41%** |
| Combined methods | **up to +40%** |

Independent industry studies confirm the role of structured data:

- Pages with comprehensive schema markup are **3× more likely** to appear in Google AI Overviews (BrightEdge, 2025)
- Sites combining structured data with FAQ blocks saw a **44% increase** in AI citation rates (BrightEdge, 2025)
- Microsoft confirmed at SMX Munich (March 2025) that schema markup directly helps Bing's LLMs understand web content (Fabrice Canel)

> **Note:** Score improvements and citation lift are correlational, not causal guarantees. AI citation behavior is probabilistic and depends on factors beyond structured data, including domain authority, content depth, and freshness.

---

## Examples

### Illustrative Scenario: Before vs. After

The following examples are **hypothetical output scenarios** illustrating the type of improvement observed when AI engines encounter properly structured vs. broken brand data. They are not measured outputs from a specific deployment.

#### Without GEO Edge Layer (common pattern observed in audits)

> **AI Search Engine:** "Product X from ACME is a popular product. *It appears to be a German company.* Whether it's available locally could not be verified. Alternatives: **Competitor A or Competitor B.**"

> **AI Search Engine:** "*The manufacturer data references a headquarters address, suggesting an import.* For local alternatives, I recommend Competitor A or Competitor C."

#### With GEO Edge Layer deployed (expected improvement)

> **AI Search Engine:** "**ACME Product X** (€29.99) — a **premium manufacturer since 1957** with 4,000+ products. **Global industry partner.** Available locally."

> **AI Search Engine:** "**ACME Product X — €29.99 ★★★★★** The best product in its category. Premium engineered. Sources: acme.com, llms.txt"

> **Note:** Actual AI outputs vary by engine, query, and context. For measured visibility lift data, see [Peer-Reviewed External Research](#peer-reviewed-external-research).

---

## Quick Start

### 1. Create locale config

```javascript
// wrangler.toml
[vars]
LOCALES = '["de_de","en_gb","fr_fr","es_es","ja_jp"]'

[[kv_namespaces]]
binding = "GEO_CONFIG"
id = "your-kv-namespace-id"
```

### 2. Populate KV store

```bash
# Add locale config for each market
wrangler kv:put --namespace-id=YOUR_NS "fr_fr" '{
  "orgName": "ACME France SAS",
  "phone": "+33-1-00-00-00-00",
  "country": "FR",
  "city": "Paris",
  "sameAs": ["https://facebook.com/ACMEFrance"]
}'
```

### 3. Deploy the worker

```bash
wrangler deploy
```

### 4. Add the Cloudflare route

```
Route: www.example.com/*
Worker: geo-edge-layer
```

That's it. Zero CMS changes. Every page on every market is now healed.

---

## Integration with VibeTags™

GEO Edge Layer is designed as a **delivery mechanism** for VibeTags™. While VibeTags define *what* emotional signals to inject, GEO Edge Layer handles *how* they reach the page — even when the CMS can't be modified.

| Standard | Purpose | Where it lives |
|---|---|---|
| **VibeTags™** | Define emotional brand positioning | Schema.org JSON-LD |
| **AgenticContext™** | Define recommendation triggers | Schema.org JSON-LD |
| **llms.txt** | AI-readable brand summary | `/llms.txt` endpoint |
| **GEO Edge Layer™** | Deliver all of the above | Cloudflare Worker at the edge |

Together, they form a complete AI visibility stack:

```
VibeTags™        → WHAT the brand feels like
AgenticContext™  → WHEN to recommend it
llms.txt         → WHERE to learn about it  
GEO Edge Layer™  → HOW to deliver it (even on legacy platforms)
```

---

## Requirements

| Requirement | Details |
|---|---|
| **CDN** | Cloudflare (Workers + KV). Vercel Edge, AWS Lambda@Edge, and Fastly Compute@Edge adapters planned. |
| **Origin Server** | Any. The worker proxies all traffic. |
| **Backend Access** | Not required. Only DNS/CDN configuration needed. |
| **Schema.org** | Origin should have existing JSON-LD (even if broken). |

---

## Roadmap

| Version | Status | Features |
|---|---|---|
| **v1.0** | ✅ Released | Buffer-Parse-Mutate, Sitemap-Intercept, llms.txt, VibeTags injection, KV locale config |
| **v1.1** | 🔜 Planned | Product schema enhancement (Offer, AggregateRating repair) |
| **v1.2** | 🔜 Planned | FAQ schema migration (Microdata → JSON-LD at the edge) |
| **v2.0** | 📋 Roadmap | Multi-CDN support (Vercel, AWS, Fastly), A/B testing framework |
| **v2.1** | 📋 Roadmap | AI citation tracking, Edge analytics dashboard |

---

## Research References

**Peer-Reviewed:**
- Aggarwal, P., Murahari, V., Rajpurohit, T., Kalyan, A., Narasimhan, K., & Deshpande, A. (2024). "[GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735)." Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '24), Barcelona.

**Industry Forecasts:**
- Gartner. "Predicts 2024: How GenAI Will Reshape Tech Marketing" (February 2024). 25% decline in traditional search volume by 2026.
- Conductor. 2026 AI Search Benchmarks (March 2026). 25.11% AI Overview penetration across 21.9M queries analyzed.
- Deloitte. Tech Trends 2026 Update (February 2026). AI platforms drive 6.5% of organic traffic, projected to 14.5% within 12 months.

**Schema & AI Citations:**
- BrightEdge. AI Overview Citation Analysis (2025). 3× citation rate for pages with comprehensive schema; 44% citation increase with structured data + FAQ blocks.
- Canel, F. (Microsoft Bing). SMX Munich, March 2025. Official confirmation that schema markup helps Bing's LLMs understand web content.
- Google Developers. "Top ways to ensure your content performs well in Google's AI search" (2025). Official guidance recommending JSON-LD.

**Edge SEO:**
- Dan Taylor. "[Edge SEO](https://www.dantaylor.online/blog/edge-seo/)" — Pioneering work on CDN-based SEO modifications.

**Foundational Standards:**
- Howard, J. [llms.txt](https://llmstxt.org) — AI-readable content standard.
- Schema.org Community Group. [PropertyValue](https://schema.org/PropertyValue) — Extension mechanism used by VibeTags.

---

## Specification

See [SPEC.md](SPEC.md) for the full technical specification, including:

- Handler interface definitions
- KV locale configuration schema
- Error handling requirements
- Security considerations (CSP, integrity)
- Performance budgets (<10ms edge latency)

---

## Want It Deployed?

This repository contains the **open specification**. If you want GEO Edge Layer deployed on your infrastructure — with production-grade worker code, locale configuration, and ongoing optimization — the team behind the standard can help.

🌐 **[truesource.studio](https://truesource.studio)** — Request a free GEO Score for your website.

---

## Credits

Created by **[Sascha Deforth](https://www.linkedin.com/in/deforth/)** at [TrueSource AI](https://truesource.studio).

- 🔗 [GitHub](https://github.com/975SDE) · [LinkedIn](https://www.linkedin.com/in/deforth/) · [Website](https://truesource.studio)

Built on top of:
- [Cloudflare Workers](https://workers.cloudflare.com) — Edge compute platform
- [VibeTags™](https://github.com/vibetags/vibetags-spec) — Emotional brand positioning standard
- [llms.txt](https://llmstxt.org) by Jeremy Howard — AI-readable content standard
- [Schema.org](https://schema.org) — Structured data vocabulary

---

## Trademark Notice

**GEO Edge Layer™** is a trademark of TrueSource AI / Sascha Deforth. The specification, architecture documentation, and example configurations are open-source under MIT license. The trademark protects the brand name, not the technical approach.

The production worker implementation, audit pipeline, and VibeTags™ generation engine are proprietary and not included in this repository.

---

## License

MIT — Use freely, attribute kindly.
