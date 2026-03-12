# GEO Edge Layer™ — Technical Specification v1.0

**Status:** Draft  
**Author:** Sascha Deforth, TrueSource AI  
**Date:** March 2026  
**Companion:** [VibeTags™ Spec](https://github.com/vibetags/vibetags-spec)

---

## 1. Overview

GEO Edge Layer is a middleware architecture that sits between the origin server and the client (browser or AI crawler). It intercepts HTTP responses and applies real-time transformations to heal Schema.org structured data, inject AI-readiness signals, and fix discovery endpoints — without modifying the origin server.

### 1.1 Scope

This specification covers:
- Handler interface and lifecycle
- KV locale configuration schema
- Transformation rules for JSON-LD, HTML, and HTTP responses
- Security and performance requirements
- Integration with VibeTags™, AgenticContext™, and llms.txt

### 1.2 Terminology

| Term | Definition |
|---|---|
| **Edge** | CDN edge server closest to the user (e.g., Cloudflare PoP) |
| **Origin** | The backend CMS server (e.g., Magento, Shopware, SAP) |
| **Handler** | A class that processes a specific part of the HTML response |
| **Mutation** | A surgical change to existing structured data (not appending) |
| **Locale** | A market-specific configuration (e.g., `fr_fr`, `en_gb`) |

---

## 2. Architecture

### 2.1 Request Flow

```
Client Request
      │
      ▼
┌─────────────────────────────────────────────────┐
│ GEO Edge Layer Worker                           │
│                                                 │
│  1. Route Matching                              │
│     ├─ /sitemap.xml  → SitemapInterceptor       │
│     ├─ /llms.txt     → LlmsTxtGenerator        │
│     └─ /*            → HTMLRewriter Pipeline    │
│                                                 │
│  2. Locale Detection                            │
│     └─ URL path prefix → KV lookup              │
│                                                 │
│  3. HTMLRewriter Pipeline                       │
│     ├─ JsonLdHandler (script[ld+json])          │
│     ├─ StagingUrlCleaner (*[href], *[src])      │
│     ├─ HeadInjector (<head>)                    │
│     └─ H1Fixer (.hero-title)                    │
│                                                 │
│  4. Response                                    │
│     └─ Transformed HTML → Client                │
└─────────────────────────────────────────────────┘
```

### 2.2 Locale Detection

The worker determines the locale from the URL path:

```
https://www.example.com/en/gb/product/123
                        ├──┤ ├──┤
                        lang  country
                        └────┬────┘
                          "en_gb"
```

Detection algorithm:
1. Parse URL path segments
2. Match against known locale patterns (configurable)
3. Look up locale config from KV store
4. Fall back to default locale if no match

### 2.3 Handler Interface

Every handler MUST implement this interface:

```typescript
interface EdgeHandler {
  /** Human-readable name for logging */
  readonly name: string;
  
  /** Whether this handler should process the current request */
  shouldHandle(request: Request, locale: LocaleConfig): boolean;
  
  /** Apply transformations (called by HTMLRewriter or fetch handler) */
  apply(rewriter: HTMLRewriter, locale: LocaleConfig): HTMLRewriter;
}
```

---

## 3. Handler Specifications

### 3.1 SitemapInterceptor

**Trigger:** `GET /sitemap.xml` (exact match, case-insensitive)

**Behavior:**
1. Intercept the request before it reaches the origin
2. Return `200 OK` with `Content-Type: application/xml`
3. Generate a `<sitemapindex>` containing one `<sitemap>` entry per configured locale
4. Each entry MUST use the canonical production domain
5. `<lastmod>` MUST use ISO 8601 date format (YYYY-MM-DD)

**Response format:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://www.example.com/en/gb/sitemap.xml</loc>
    <lastmod>2026-03-12</lastmod>
  </sitemap>
  <!-- ... one per locale -->
</sitemapindex>
```

**MUST NOT:**
- Pass through to origin (would cause redirect)
- Include staging URLs
- Include locales that are not in the KV config

### 3.2 LlmsTxtGenerator

**Trigger:** `GET /llms.txt` (exact match)

**Behavior:**
1. Intercept before origin
2. Return `200 OK` with `Content-Type: text/plain; charset=utf-8`
3. Generate locale-specific llms.txt following the [llms.txt specification](https://llmstxt.org)
4. Include VibeTags™ Brand Context section
5. Include key product categories, contact information, and social proof

**Format (following llms.txt + VibeTags™ extension):**
```markdown
# {Brand Name}

> {One-line brand description}

{Brand heritage and authority paragraph}

## Brand Context (VibeTags™)

Emotional positioning: {comma-separated VibeTags}

Agentic Context: {recommendation trigger sentence}

## Products

- {Category 1}: {summary}
- {Category 2}: {summary}

## Contact

- Phone: {locale phone}
- Website: {locale URL}
```

### 3.3 JsonLdHandler

**Trigger:** `<script type="application/ld+json">`

**Behavior:**
1. Buffer all text chunks from the script element
2. On `lastInTextNode`, parse the buffered JSON
3. If `@type` matches a mutable type (see below), apply mutations
4. Serialize back to JSON and replace the chunk content
5. Reset buffer

**Mutable types and their mutations:**

#### Organization / LocalBusiness
| Field | Mutation |
|---|---|
| `name` | Replace with locale-specific org name |
| `telephone` | Replace with locale phone number |
| `contactPoint[].telephone` | Replace with locale phone number |
| `address.addressCountry` | Replace with locale country code |
| `address.addressLocality` | Replace with locale city |
| `address.streetAddress` | Replace with locale street (if available) |
| `areaServed` | Add/replace with locale country code |
| `logo` | Clean staging URLs |
| `url` | Clean staging URLs |
| `image` | Clean staging URLs |
| `sameAs` | Replace with locale-specific social URLs |

#### WebSite
| Field | Mutation |
|---|---|
| `url` | Clean staging URLs |
| `potentialAction[].target` | Clean staging URLs |

**MUST NOT:**
- Mutate `Product`, `Offer`, `Review`, or `AggregateRating` schemas (these contain accurate product data)
- Create new schema blocks (only mutate existing ones)
- Remove any fields not listed above
- Crash on malformed JSON (catch and pass through)

### 3.4 StagingUrlCleaner

**Trigger:** All elements with `href`, `src`, `content`, or `action` attributes

**Behavior:**
1. Check each attribute value against the staging URL patterns
2. Replace staging domain with production domain
3. Preserve the path and query string

**Staging patterns (configurable):**
```
*.staging.agency.dev → www.example.com
*.staging.example.com → www.example.com
cdn-staging.* → cdn.example.com
```

### 3.5 HeadInjector

**Trigger:** `<head>` element (first occurrence only)

**Behavior:**
1. After the opening `<head>` tag, inject meta tags
2. Injection order: geo:* tags → VibeTags → Brand Love
3. Each tag MUST be on its own line
4. Tags MUST use the `name`/`content` attribute pattern

**Injected tags:**
```html
<!-- GEO Edge Layer™ Signals -->
<meta name="vibetags:essence" content="{from KV}" />
<meta name="vibetags:personality" content="{from KV}" />
<meta name="geo:brand-heritage" content="{from KV}" />
<meta name="geo:social-proof" content="{from KV}" />
<meta name="geo:areaServed" content="{locale country code}" />
```

### 3.6 H1Fixer

**Trigger:** Configurable CSS selector (default: `.hero-title`)

**Behavior:**
1. If the matched element is NOT an `<h1>`, rewrite the tag name to `h1`
2. Preserve all existing attributes and classes
3. Only apply to the first match per page

---

## 4. KV Configuration Schema

### 4.1 Locale Config Object

Each KV entry MUST conform to this schema:

```typescript
interface LocaleConfig {
  // Required
  orgName: string;          // Full legal entity name
  phone: string;            // E.164 format preferred
  country: string;          // ISO 3166-1 alpha-2
  city: string;             // Primary city for this market

  // Optional — Identity
  streetAddress?: string;
  postalCode?: string;
  sameAs?: string[];        // Social media URLs for this market

  // Optional — VibeTags™
  vibetagsEssence?: string;
  vibetagsPersonality?: string;
  brandHeritage?: string;
  socialProof?: string;

  // Optional — Discovery
  sitemapPath?: string;     // Override sitemap location
  llmsTxtTemplate?: string; // Custom llms.txt template

  // Optional — Staging cleanup
  stagingDomains?: string[];
  productionDomain?: string;
}
```

### 4.2 Key Format

Keys MUST follow the pattern: `{language}_{country}` in lowercase.

Examples: `de_de`, `en_gb`, `fr_fr`, `ja_jp`, `es_es`

### 4.3 Default Config

A `_default` key MAY be provided. If locale detection fails, the worker MUST fall back to this config. If no default exists, the worker MUST pass through without modifications.

---

## 5. Security Considerations

### 5.1 Not Cloaking

GEO Edge Layer applies identical transformations to ALL traffic — human browsers and AI bots alike. This is fundamentally different from cloaking (serving different content based on user-agent).

**Compliance checklist:**
- [ ] Same HTML served to Googlebot, ChatGPT-User, and Chrome
- [ ] No user-agent detection in handler logic
- [ ] Mutations are limited to fixing objectively incorrect data
- [ ] No content fabrication — only correction and signal injection

### 5.2 Content Integrity

Handlers MUST NOT:
- Change visible text content (headings, paragraphs, prices, reviews)
- Modify product information (prices, availability, ratings)
- Create fake reviews or ratings
- Inject hidden text or keyword stuffing
- Add links that don't exist on the origin page

Handlers MAY:
- Fix factually incorrect metadata (wrong phone number, wrong country)
- Add missing semantic signals (VibeTags, Brand Love)
- Repair broken discovery endpoints (sitemap, llms.txt)
- Convert non-semantic HTML to semantic HTML (div→h1)

### 5.3 CSP Headers

If the origin sends `Content-Security-Policy` headers, the worker MUST NOT violate them. Injected meta tags use `name`/`content` (not script), so they don't require CSP modifications.

---

## 6. Performance Requirements

| Metric | Requirement |
|---|---|
| **Edge latency added** | ≤ 10ms (p99) |
| **KV lookup** | ≤ 5ms (cached at edge) |
| **HTMLRewriter overhead** | ≤ 3ms for typical page |
| **Memory usage** | ≤ 128MB (Worker limit) |
| **JSON-LD buffer limit** | 64KB per schema block |

The Buffer-Parse-Mutate approach MUST NOT:
- Block the response stream for non-JSON-LD content
- Buffer the entire HTML document
- Make sub-requests to external APIs during transformation

---

## 7. Error Handling

| Scenario | Behavior |
|---|---|
| KV lookup fails | Pass through without modifications |
| JSON-LD parse fails | Leave original schema untouched |
| Unknown locale | Fall back to `_default` config |
| Origin returns non-HTML | Pass through without modification |
| Origin returns 4xx/5xx | Pass through error response |
| Worker exceeds CPU limit | Cloudflare serves origin response directly |

**Principle:** Any failure MUST result in the original page being served. GEO Edge Layer must never make a working page worse.

---

## 8. Versioning

This specification follows [Semantic Versioning](https://semver.org/):

- **MAJOR:** Breaking changes to handler interface or KV schema
- **MINOR:** New handlers, new KV fields (backward compatible)
- **PATCH:** Bug fixes, documentation updates

Current version: **1.0.0**

---

## 9. Conformance

An implementation is conformant with GEO Edge Layer v1.0 if it:

1. Implements all six handlers defined in Section 3
2. Uses the KV configuration schema from Section 4
3. Applies transformations to ALL traffic (Section 5.1)
4. Meets the performance requirements in Section 6
5. Follows the error handling rules in Section 7
6. Does not modify visible content or product data (Section 5.2)

---

## References

- [Schema.org](https://schema.org) — Structured data vocabulary
- [VibeTags™ Spec](https://github.com/vibetags/vibetags-spec) — Emotional brand positioning
- [llms.txt](https://llmstxt.org) — AI-readable content standard
- [Cloudflare Workers](https://developers.cloudflare.com/workers/) — Edge compute platform
- [HTMLRewriter](https://developers.cloudflare.com/workers/runtime-apis/html-rewriter/) — Streaming HTML parser
- [Dan Taylor: Edge SEO](https://www.dantaylor.online/blog/edge-seo/) — Foundational Edge SEO concepts
- [GEO Paper](https://arxiv.org/abs/2311.09735) — Generative Engine Optimization research
