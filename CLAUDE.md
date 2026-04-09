# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is an AI agent knowledge base for **Hair & Compounds (H&C)**, a 30-year-old professional hair extension company specializing in 100% natural Indian Remy hair. The knowledge documents ground agents in company facts, hard business rules, and brand standards. There is no source code.

## Primary Goal: AI Innovation Challenge

The active objective is to propose **one bold, genuinely innovative AI feature** for the H&C website that wins an internal innovation challenge (₹1 lakh reward). The deliverable is a **5-slide presentation** covering:

1. Feature description
2. User problem solved
3. Differentiation value vs. competitors
4. High-level feasibility assumptions
5. (Implicit) business value for H&C

**What disqualifies an idea:** basic chatbots, simple FAQs, standard product recommendations — anything already common in the market. The winning idea must be original, forward-thinking, and create measurable differentiation.

The full challenge brief is in [knowledge/innovation-challenge.md](knowledge/innovation-challenge.md). Use the rest of the knowledge base (product catalog, business rules, value propositions, company differentiators) to ground ideas in H&C's actual domain: professional-grade Remy hair extensions for salon professionals and stylists.

## Already-Developed Concepts

### Chatbot (POC presented to CEOs)
An AI-powered chatbot integrated into the H&C Shopify storefront, trained on H&C's FAQ/knowledge base, connected to Shopify Storefront + Admin APIs for real-time product, order, and inventory data. Business goal: reduce support tickets 30–50%, improve conversion, enable 24/7 self-service. Phase 1 is web widget; WhatsApp/Instagram are future phases. Direct cart manipulation, payment, and CRM are out of scope for Phase 1. Full spec in [knowledge/chatbot-summary.md](knowledge/chatbot-summary.md).

> **Status:** This idea has already been shown to CEOs as a POC/technical proposal. It is a known quantity — do not re-propose it as the innovation challenge winner.

### Earlier Candidate Ideas
Both are in [knowledge/ideas-in-mind.md](knowledge/ideas-in-mind.md):

**Concept 1 — AI Custom Color Formulation Engine:** Stylists photograph client hair; AI decomposes it into H&C's 45-shade system and outputs a blended "recipe" (root/midlength/end shades, ratios, density) that feeds directly into H&C's custom order form. Eliminates swatch-mailing, reduces production mismatches on non-refundable custom orders.

**Concept 2 — AI Stylist "Client Book" (B2B Portfolio Intelligence):** A CRM built for extension stylists — logs each install (method, color, length), tracks client profiles via photos, predicts reorder windows, suggests upsells, and generates one-click reorder carts on H&C's Shopify store. Turns H&C from a supplier into a business operations platform, creating deep lock-in.

### Leading Proposal: "Hair Genome" (V2)
The current front-runner proposal is **Hair Genome** — an AI-powered hair science diagnostics and authenticity intelligence platform. It leverages H&C's existing in-house lab (microscopes, elasticity testers, moisture analyzers, running since 1996) to generate per-bundle **Hair Integrity Scores** (a verifiable quality certificate), client **Hair Health Diagnostics** for biological compatibility, and before/after proof that extensions didn't damage hair. Competitors cannot replicate this because they lack a lab and their cuticle-stripped products would fail the analysis. Full proposal in [outputs/ai-innovation-proposal-v2.md](outputs/ai-innovation-proposal-v2.md). An Excalidraw flow diagram is in [outputs/hair-genome-flow-nanobanana.json](outputs/hair-genome-flow-nanobanana.json).

## Knowledge Base Structure

All documents live in [knowledge/](knowledge/) and use wiki-link syntax (`[[document-name]]`) to reference each other:

| File | Contents |
|---|---|
| [business-rules.md](knowledge/business-rules.md) | **Primary reference for agents.** Non-negotiable rules grouped by domain: refund policy, product constraints, order system, content standards, care education. |
| [product-catalog.md](knowledge/product-catalog.md) | Full specs: extension types (I-Tips, Poly Bonds, Hand-Tied Wefts), textures, finishes, color system (Levels 1–12), density tiers, shrinkage tables, tip sizes. |
| [custom-ordering.md](knowledge/custom-ordering.md) | 3-tier ordering system details, qualification requirements, timelines, deposit rules, and decision frameworks. |
| [company-overview.md](knowledge/company-overview.md) | Mission, core principles, competitive advantages, policies, and communication standards. |
| [company-Value-Propositions-Problem-Statements.md](knowledge/company-Value-Propositions-Problem-Statements.md) | Value propositions framed around customer problems. |
| [what-makes-our-hair-different.md](knowledge/what-makes-our-hair-different.md) | Quality differentiation: Remy hair integrity, ethical sourcing, cuticle-intact commitment, batch variation transparency. |
| [innovation-challenge.md](knowledge/innovation-challenge.md) | Full brief for the AI Innovation Challenge: objectives, rules, evaluation criteria, example idea types, and deliverable format. |
| [ideas-in-mind.md](knowledge/ideas-in-mind.md) | Two candidate innovation concepts already developed: AI Custom Color Formulation Engine and AI Stylist "Client Book" (B2B Portfolio Intelligence). |
| [chatbot-summary.md](knowledge/chatbot-summary.md) | POC + technical summary of the AI chatbot proposal already presented to H&C CEOs: Shopify-integrated conversational AI, scope, business objectives, and API architecture. |

## Outputs Directory

The [outputs/](outputs/) directory contains deliverables generated from the knowledge base:

| File | Contents |
|---|---|
| [ai-innovation-proposal.md](outputs/ai-innovation-proposal.md) | V1 of the innovation challenge proposal. |
| [ai-innovation-proposal-v2.md](outputs/ai-innovation-proposal-v2.md) | **Current version.** "Hair Genome" proposal — the leading submission for the innovation challenge. |
| [hair-genome-flow-nanobanana.json](outputs/hair-genome-flow-nanobanana.json) | Excalidraw diagram of the Hair Genome user/data flow. |

## Missing Referenced Documents

The `Connections` sections in existing docs reference documents not yet created:
- `[[brand-voice]]` — tone and communication style rules
- `[[luxury-lexicon]]` — approved/banned terminology (banned words listed in `business-rules.md`)
- `[[content-workflows]]`, `[[create-social-post]]`, `[[create-blog-post]]`, `[[create-image-prompt]]`, `[[check-brand-compliance]]`, `[[content-creator]]`

## Critical Rules for Any Agent Using This Knowledge Base

These are non-negotiable constraints from `business-rules.md`:

- **All custom orders are non-refundable** (Tier 1, 2, and 3) once production begins — state this multiple times during ordering, not once at checkout.
- **No straight hair, no Type 4 coily hair** — not offered; direct clients to other suppliers.
- **No Curly at Level 12 or Level 11 Ash** — physically impossible; bleaching destroys curl pattern.
- **No Premium (Double Drawn) Curly** — weight destroys curl definition.
- **All extensions measured stretched** — mandatory shrinkage education before every wavy/curly purchase.
- **50% deposit required** before production begins on any custom tier.
- **Tier 3 requires 6 prior orders** — no alternative qualification path (unlike Tier 2, which accepts wire/Zelle payment instead).
- **Production timelines are fixed** — no rush: Tier 1 = 4–5 wks, Tier 2 = 5–7 wks, Tier 3 = 8–10 wks.
- **Instagram posts use exactly 5 hashtags** from the approved library: `#haircompounds #hairextensions #hairextensionspecialist #hairextensionsupplier #extensions`
- **Banned terms** — never use: `ordinary`, `economical`, `low-end`, `common`, `simple`, `promotion`, `easy`, `quick`, `accessibility`, `mass-produced`, `virgin hair`, `raw hair`, `no chemicals`. Use "100% human hair" or "Remy hair" instead of "virgin hair"; use "minimal processing" instead of "no chemicals."
- **Extensions do not damage hair** — improper installation does. Never frame the product as the cause.

## Document Frontmatter Convention

Knowledge files use YAML frontmatter with `type`, `tags`, and `aliases` fields. Maintain this format when adding new documents:

```yaml
---
type: knowledge
tags: [hc/knowledge, <relevant-tags>]
aliases: [Display Name, Alternative Name]
---
```
