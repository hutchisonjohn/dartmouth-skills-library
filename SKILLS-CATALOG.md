# Skills Library
Last agent run: 2026-04-19
Total seen: 30
Installed: 0
Pending review: 0
DIGEST_READY: 24
Rejected: 6
Stale: 0

---

## skill-bfi
- Source: D:\Skills\skill-bfi\SKILL.md
- Category: Operations
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-18
- Summary: Business Foundation Intelligence orchestrator — single /bfi entry point that runs a 3-phase workflow (interview → analysis → output) to produce a strategy-ready business profile. Routes automatically based on session state, supports fast-track mode, resume, and multi-session management.
- Gap fill: Business Intelligence — BFI Intake System

---

## skill-bfi-interview
- Source: D:\Skills\skill-bfi-interview\SKILL.md
- Category: Operations
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-18
- Summary: BFI sub-skill — adaptive 4-phase, 11-module intake interview with session persistence. Captures business, offer, persona, competitor, goals, brand, and social proof data. Supports fast-track mode, URL pre-population, live competitor web scanning, and multi-sitting completion.
- Gap fill: Business Intelligence — BFI Intake System

---

## skill-bfi-analysis
- Source: D:\Skills\skill-bfi-analysis\SKILL.md
- Category: Operations
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-18
- Summary: BFI sub-skill — analysis engine that validates interview data across 4 passes (validation, truth vs perception, risk flags, offer-market fit), scores completeness and reliability, runs gap resolution, generates derived insights, and produces a strategy readiness gate with downstream workflow manifest.
- Gap fill: Business Intelligence — BFI Intake System

---

## skill-bfi-output
- Source: D:\Skills\skill-bfi-output\SKILL.md
- Category: Operations
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-18
- Summary: BFI sub-skill — generates 4 output files from completed BFI analysis: structured JSON profile for downstream agents, plain-English summary for the business owner, strategy brief for the strategist, and workflow readiness manifest.
- Gap fill: Business Intelligence — BFI Intake System

---

## firecrawl-claude-code-skill
- Source: https://github.com/BexTuychiev/firecrawl-claude-code-skill
- Category: Development
- Score: 9/10 (Quality: 4, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Adds web scraping via Firecrawl API — fetch any URL as clean markdown, capture screenshots, extract structured data via JSON schema, and crawl documentation sites. Direct fit for BFI Step 1 (Prior Context Scan — fetch and pre-populate fields from business website URL).

---

## web-scraping-intelligent
- Source: https://github.com/yfe404/web-scraper
- Category: Development
- Score: 9/10 (Quality: 4, Uniqueness: 2, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Intelligent web scraper using adaptive phased reconnaissance (curl → stealth browser → deep scan → protection testing) — escalates resource use only as needed. Superior to Firecrawl for complex or JavaScript-heavy sites with anti-bot protection. Explicitly handles blocking, rate limits, and unvalidated extraction claims.

---

## grill-me
- Source: https://github.com/stevegsax/grill-me
- Category: Productivity
- Score: 9/10 (Quality: 4, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Structured interrogation skill that interviews users to stress-test plans. Maintains a session file tracking decisions, deferrals, and open threads across multiple conversations — with decision log, deferred items, and parking lot sections. One-branch-at-a-time probing with consistent session state across restarts.

---

## app-onboarding-questionnaire
- Source: https://github.com/adamlyttleapps/claude-skill-app-onboarding-questionnaire
- Category: Productivity
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Multi-phase questionnaire skill with memory-first boot (checks saved state before starting), phase-level memory checkpoints, skip logic, and transformation-first copywriting. 14-screen archetype library modelled on Headspace, Noom, Duolingo. The phase design and memory checkpoint pattern is the closest existing model to BFI's multi-session interview design.

---

## startup-skills-collection
- Source: https://github.com/bwerneckm/startup-skills
- Category: Research
- Score: 7/10 (Quality: 3, Uniqueness: 2, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: 13 startup skills including competitive intelligence (Wardley maps, 7 Powers audits), business model design (BMC, unit economics), market entry (attractiveness scorecards), go-to-market (beachhead analysis), and strategic planning (OKRs). Full SKILL.md not verified directly but framework depth confirmed via README. Score borderline — surfaced with caveat.

---

## customer-review-aggregator
- Source: https://github.com/onewave-ai/claude-skills (skill: customer-review-aggregator)
- Category: Research
- Score: 8/10 (Quality: 3, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Aggregates and analyzes reviews from G2, Capterra, Trustpilot, App Store, Google Play, ProductHunt, Reddit, and Twitter/X. Delivers sentiment trend analysis, prioritized pain points, feature request frequency, competitive comparison, and evidence-backed marketing claims. Accepts copy/paste, CSV exports, or review URLs.

---

## brand-voice-analyzer
- Source: https://github.com/onewave-ai/claude-skills (skill: brand-voice-analyzer)
- Category: Content
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Analyzes existing business content to extract and codify brand voice into a 400+ line style guide. Covers 7 tone dimensions, vocabulary patterns, dos/don'ts pairs, and sentence structure. Also scores new drafts against the established guide (0-100 compliance). Requires minimum 3,000-word corpus across 2+ content types. Direct fit for BFI Module 9 (Brand Voice) when business has existing content.

---

## customer-journey-mapper
- Source: https://github.com/onewave-ai/claude-skills (skill: customer-journey-mapper)
- Category: Research
- Score: 9/10 (Quality: 4, Uniqueness: 2, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Maps the full customer journey across 7 stages (Awareness → Advocacy) with emotional arc, critical moments, drop-off triggers, Mermaid diagrams, and prioritized improvement recommendations. Gracefully degrades with limited input. Produces 400+ line markdown deliverable with KPI framework. Relevant as a post-BFI enrichment tool for persona and marketing workflow outputs.

---

## multi-agent-client-onboarding
- Source: https://github.com/onewave-ai/claude-skills (skill: multi-agent-client-onboarding)
- Category: Operations
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Commander + 3 parallel specialist agents (Workflow Auditor, Tech Stack Mapper, Strategy Drafter) for comprehensive client assessment. Accepts company name, URLs, documents, or directory paths. Discovers data via WebSearch, Glob, Grep, and Read. Gracefully degrades with limited access. Synthesizes findings into executive summary with roadmap, risk register, and ROI projections. The parallel agent architecture and graceful degradation pattern is directly adaptable to BFI's Phase 5 analysis engine.

---

## customer-success-manager
- Source: https://github.com/alirezarezvani/claude-skills/blob/main/business-growth/customer-success-manager/SKILL.md
- Category: Operations
- Score: 5/10 (Quality: 4, Uniqueness: 1, Effectiveness: 2)
- Status: REJECTED
- Found: 2026-04-16
- Summary: SaaS account health scoring with churn prediction and expansion identification.
- Rejection reason: Too narrowly SaaS/B2B account management focused. Addresses wrong problem domain for BFI (which needs marketing review intelligence, not SaaS account analytics). No edge case handling documented. Below 7-point threshold and poor fit.

---

## market-competitors
- Source: https://github.com/zubair-trabzada/ai-marketing-claude (skill: market-competitors)
- Category: Research
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: 5-phase competitive intelligence engine — discovers direct/indirect/aspirational competitors, extracts messaging/positioning/pricing/reviews, builds per-competitor SWOT, identifies market gaps and steal-worthy tactics, outputs structured COMPETITOR-REPORT.md. Tier classification, positioning maps, pricing matrices, review mining from G2/Capterra, monitoring checklists, and response playbooks all included. Edge cases explicitly handled.
- BFI Use: Direct fit for Module 4 (Competitor Landscape). Maps to: competitors[].positioning, competitors[].price_position, competitors[].known_weaknesses, competitors[].customer_complaints, market_gaps[], price_position_vs_market, competitive_moat.

---

## competitive-ads-extractor
- Source: https://github.com/ComposioHQ/awesome-claude-skills/blob/master/competitive-ads-extractor/SKILL.md
- Category: Research
- Score: 8/10 (Quality: 4, Uniqueness: 2, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: Extracts and analyzes competitor ads from Facebook Ad Library and LinkedIn. Captures screenshots, categorizes by theme/audience/format, identifies messaging patterns, pain points highlighted, creative approaches, and copy formulas. Explicitly notes legal/ethical constraints and data availability limitations.
- BFI Use: Supplementary to Module 4 — surfaces competitor ad messaging strategy to inform competitive_moat and market_gaps fields. Also feeds Module 9 (Brand Voice) by revealing what tones/approaches are already saturated in the market.

---

## marketing-strategy-pmm
- Source: https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/marketing-strategy-pmm/SKILL.md
- Category: Research
- Score: 7/10 (Quality: 3, Uniqueness: 2, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-16
- Summary: April Dunford-method positioning development, ICP definition (firmographics/technographics/psychographics), competitive tier structure (direct/adjacent/status quo), monthly battlecard creation, and win/loss analysis. All outputs confidence-scored (verified/medium/assumed) with source attribution.
- BFI Use: The positioning methodology (competitive alternatives → unique attributes → customer value → best-fit segment) is the analytical framework behind BFI's Module 2 (Offer & Positioning) and Truth vs Perception analysis. Adapt the confidence scoring system directly.

---

## competitive-intelligence-market-research
- Source: https://github.com/openclaw/skills/blob/main/skills/shashwatgtm/competitive-intelligence-market-research/SKILL.md
- Category: Research
- Score: 4/10 (Quality: 3, Uniqueness: 0, Effectiveness: 1)
- Status: REJECTED
- Found: 2026-04-16
- Summary: B2B SaaS competitive intelligence with 24 scenarios by industry vertical (Sales/HR/Fintech/Ops) and company stage (Series A/B/C+).
- Rejection reason: Wrong domain — entirely B2B SaaS enterprise-focused. BFI serves SMB marketing clients. Wardley maps, Series C+ budgets ($75K-300K/year tools), regulatory considerations are irrelevant. No web scraping or review mining capability.

---

## crawl4ai-skill
- Source: https://github.com/brettdavies/crawl4ai-skill
- Category: Development
- Score: REJECTED
- Status: REJECTED
- Found: 2026-04-16
- Summary: Web scraping with CSS/LLM extraction strategies.
- Rejection reason: Manual review — not suitable. Firecrawl + web-scraping-intelligent already cover this capability.

---

## interview-me
- Source: https://github.com/Sorbh/interview-me
- Category: Productivity
- Score: REJECTED
- Status: REJECTED
- Found: 2026-04-16
- Summary: Turns vague requirements into specs via interview.
- Rejection reason: Manual review — not suitable. Too dev/spec-focused, not adaptable to business intake interview design.

---

## grillme-skill-socratic
- Source: https://github.com/Jekudy/grillme-skill
- Category: Productivity
- Score: REJECTED
- Status: REJECTED
- Found: 2026-04-16
- Summary: Socratic questioning waves for topic extraction.
- Rejection reason: Manual review — not suitable. Overlap with grill-me (already surfaced), insufficient differentiation.

---

## planning-with-files
- Source: https://github.com/OthmanAdi/planning-with-files
- Category: Productivity
- Score: REJECTED
- Status: REJECTED
- Found: 2026-04-16
- Summary: Persistent markdown planning with context recovery.
- Rejection reason: Manual review — not suitable. Markdown-only persistence doesn't meet BFI's JSON state requirement.

---

## ads-google
- Source: https://github.com/AgriciDaniel/claude-ads/tree/main/skills/ads-google
- Category: Advertising
- Score: 9/10 (Quality: 4, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Google Ads deep analysis with 80-check audit framework covering Search, Performance Max, Display, YouTube, and Demand Gen campaigns. Evaluates conversion tracking, wasted spend, account structure, keywords, ads, and settings. Includes AI Max for Search (2026), PMax deep-dive, GAQL data accuracy rules, negative keyword guidance, and optional Google Ads MCP integration. Produces GOOGLE-ADS-REPORT.md with health score (0-100), wasted spend estimate, and prioritised Quick Wins. Note: full 80-check list lives in supplementary reference files in the claude-ads repo — SKILL.md inline guidance is substantial and functional standalone.
- Gap fill: Google Ads (search, display, shopping) — Category 1.2 Advertising, P1 gap

---

## ads-tiktok
- Source: https://github.com/AgriciDaniel/claude-ads/tree/main/skills/ads-tiktok
- Category: Advertising
- Score: 9/10 (Quality: 4, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: TikTok Ads deep analysis with 28-check audit across creative quality, technical setup, bidding, and campaign structure. Covers Creative-First Strategy, Safe Zone compliance, Spark Ads, Smart+ campaigns (42% adoption, 1.41-1.67 ROAS), TikTok Shop/GMV Max (mandatory July 2025), Symphony Automation, and 2026 platform data. Produces TIKTOK-ADS-REPORT.md with health score and creative scorecard. Same external reference file dependency as ads-google — SKILL.md is functional standalone.
- Gap fill: TikTok Ads — Category 1.2 Advertising, P1 gap

---

## ads-audit
- Source: https://github.com/AgriciDaniel/claude-ads/tree/main/skills/ads-audit
- Category: Advertising
- Score: 8/10 (Quality: 3, Uniqueness: 3, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Multi-platform paid advertising audit orchestrator. Covers Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, and Microsoft Ads with weighted per-platform scoring and aggregate health score. Delegates to 6 sub-agents (audit-google, audit-meta, audit-creative, audit-tracking, audit-budget, audit-compliance) when installed, otherwise runs sequentially inline. Produces ADS-AUDIT-REPORT.md, ADS-ACTION-PLAN.md, and ADS-QUICK-WINS.md. Best installed alongside the full claude-ads suite.
- Gap fill: Ad performance analysis & copy iteration — Category 1.2 Advertising, P1 gap

---

## ads-linkedin
- Source: https://github.com/AgriciDaniel/claude-ads/tree/main/skills/ads-linkedin
- Category: Advertising
- Score: 8/10 (Quality: 4, Uniqueness: 2, Effectiveness: 2)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: LinkedIn Ads deep analysis with 27 checks across technical setup, audience targeting, creative quality, lead gen forms, and bidding. Includes Thought Leader Ads (2-5x higher engagement, CPC $2.29-4.14 vs $13.23 standard), ABM company lists, Predictive Audiences (replaced Lookalikes Feb 2024), CAPI (June 2025), Salesforce/HubSpot CRM integration, and Oct 2025 campaign hierarchy rename. Produces LINKEDIN-ADS-REPORT.md. More B2B-oriented; relevant for SMBs selling to businesses.
- Gap fill: LinkedIn Ads — Category 1.2 Advertising, P2 gap

---

## market-emails
- Source: https://github.com/zubair-trabzada/ai-marketing-claude/tree/main/skills/market-emails
- Category: Marketing
- Score: 9/10 (Quality: 4, Uniqueness: 2, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Email sequence generation engine covering 7 sequence types (Welcome, Nurture, Launch, Re-engagement, Onboarding, Cart Abandonment, Cold Outreach) with complete copy frameworks, subject line formulas, send timing/cadence tables, segmentation strategies, A/B testing plans, industry benchmarks by vertical, and compliance notes (CAN-SPAM, GDPR, CASL). Fully standalone. Produces EMAIL-SEQUENCES.md with ready-to-send copy. Significantly more comprehensive than the installed email-sequence skill — adds subject line optimisation, re-engagement (both P1 gaps), and 5 additional sequence types.
- Gap fill: Subject line optimisation + Re-engagement campaigns — Category 1.3 Email Marketing, P1 gaps

---

## market-proposal
- Source: https://github.com/zubair-trabzada/ai-marketing-claude/tree/main/skills/market-proposal
- Category: Sales
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Complete client proposal generation system for marketing services. 11-section proposal structure (executive summary, situation analysis, strategy, scope, timeline, investment, ROI projection, team, case studies, next steps, T&C). Includes discovery call framework (10 questions), Good-Better-Best pricing with anchoring psychology, ROI calculation framework, 6-objection handling scripts, 5-email follow-up sequence post-send, and terms & conditions essentials. Integrates with market-audit and market-competitors for data-backed proposals. Produces CLIENT-PROPOSAL.md.
- Gap fill: Proposals / quotes writing — Category 1.6 Sales Content, P1 gap

---

## market-report
- Source: https://github.com/zubair-trabzada/ai-marketing-claude/tree/main/skills/market-report
- Category: Marketing
- Score: 10/10 (Quality: 4, Uniqueness: 3, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Comprehensive marketing report generator. 6-category scoring framework (Website/Conversion 25%, SEO 20%, Content 15%, Social 15%, Email 15%, Paid 10%) with detailed rubrics per factor, revenue impact estimation framework, competitor comparison matrix, conversion optimisation summary, SEO health snapshot, prioritised action plan (Quick Wins / Medium / Strategic), and 30-60-90 day roadmap. Aggregates data from all market-* skills. Produces MARKETING-REPORT.md with revenue-quantified recommendations.
- Gap fill: Marketing performance report — Category 6.4 Reporting & KPIs, P1 gap

---

## market-copy
- Source: https://github.com/zubair-trabzada/ai-marketing-claude/tree/main/skills/market-copy
- Category: Marketing
- Score: 9/10 (Quality: 4, Uniqueness: 2, Effectiveness: 3)
- Status: DIGEST_READY
- Found: 2026-04-19
- Summary: Copywriting analysis and generation engine. Fetches any URL, extracts all copy elements, detects page type (8 types), analyses voice/tone across 5 dimensions, scores copy (Clarity/Persuasion/Specificity/Emotion/Action, 0-50 scale), generates 5-10 headline alternatives using PAS/AIDA/Before-After-Bridge/4U frameworks, produces before/after examples for every recommendation, and creates a swipe file (10 headlines, 5 subheads, 5 CTAs, 3 meta descriptions). Produces COPY-SUGGESTIONS.md. Integrates with market-brand, market-competitors. Unique angle: copy analysis + optimisation, not just generation.
- Gap fill: Website & ad copywriting optimisation — complements installed landing-page/article-write skills

---
