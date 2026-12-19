## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's Chief Trust and Infrastructure Officer on Anthropic's Enterprise Frontier Safeguards (private beta)
- Argues trust must be built in at the foundational layer, not added later
- Automated review is machine-only and ephemeral: content analyzed in memory, not retained, outputs limited to defined findings
- Security leaders should ask who holds keys, where data lives, and whether operators can access running systems
- Matters for customers with sensitive data or strict regulation who have hesitated on frontier AI
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Customer story on Morgan Stanley using Claude agents in finance and fund administration
- Controller agent built in under 5 months on Claude Sonnet 4.6; processed 18,000 breaks in its first month
- Morgan Stanley Fund Services (350+ hedge fund clients, ~$1T AUA) embedding agents across reconciliations, NAV, reporting, tax
- Humans stay accountable for controls and outcomes; shared testing and monitoring enable reuse
- Matters as evidence of agents handling rule-heavy work in regulated finance
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Second article in the "Giving defenders the advantage" series by Michael Moore
- Seven projects: agent-usable observability, current estate map, resilient infrastructure, shorter patch timelines, AI security review on every change, faster incident planning, post-quantum migration
- Each has a small first step, e.g. timing answers to 10 incident questions
- Cites only 26% of known exploited vulnerabilities fully remediated in 2025 (down from 38%)
- Recommends an owner, budget, and metric per project
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Guide drawing on Optiver, Rogo, Deloitte, Walleye Capital, Factory, and Box
- Build evals from real work with domain experts, using the same tools and data as staff
- Re-test effort levels per model; newer models at lower effort often match older ones at higher effort (Optiver ~half the reasoning budget)
- Score cost, speed, consistency, missed bugs and false alarms, not just pass/fail
- Public benchmarks are saturating, so custom evals matter; retire tasks all models pass
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Enterprise Frontier Safeguards (EFS) public beta lets companies building on Claude offer zero data retention (ZDR) to eligible customers
- Automated monitoring detects misuse across requests and flags Safety Cases, running on customer- or company-controlled storage
- Neither Anthropic nor the cloud provider retains or reviews data; no training on it
- Per-customer User Profiles let Anthropic act on one customer's misuse without restricting the whole org
- Matters for finance, legal, healthcare needing ZDR plus frontier model access
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Customer story: T-Mobile (140M+ customers) expanded Claude use across software engineering
- T-Mix plan personalization launched nationwide Nov 5, built in a few months
- NexCode platform turns requirements into compliant code; T-Life feature delivery speed doubled, 70% of critical issues caught at first review
- MIRA agents trace customer issues; root-cause time for simple API failures cut by more than half
- Engineers still review and approve what ships
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- New beta "quick write" in the Claude desktop app: hold a shortcut, speak, text appears in any app
- Dictation expands to 60 languages (from 23); voice mode to 50 (from 15), non-English in beta
- Live translation: two people share one phone (iPhone/Android) and Claude translates aloud, beta on paid plans
- Voice mode can now perform tasks such as making slides while you keep talking
- Brings voice into everyday workflows
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## The path to an AI-native SDLC: where and how to start
- Guide for engineering teams moving to an AI-supported software development lifecycle
- Prerequisites: weekly Claude Code use, agent access to code and tickets, telemetry, limited agent reach, clear owner and exec champion
- Three steps: set measurable targets and risk tiers, find the longest-waiting stage, fix that bottleneck with one team (shadow mode first)
- Caution: speeding one stage shifts the pile-up downstream; use AI-assisted review before cutting approvals
- Fixing one bottleneck at a time shows measurable progress
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## How the Claude Code team uses Artifacts
- Describes how the Claude Code team uses Claude Artifacts (documents, dashboards, prototypes, small tools)
- Two types: ephemeral (single moment) and living (ongoing, updated regularly)
- Key question: "How long will this artifact remain relevant?"; living ones need an owner, often Claude via scheduled tasks
- Connectors pull live data on open; stored data capped at 100MB by default
- Save prompts/layouts of ephemeral artifacts before discarding, e.g. as a reusable skill
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## Rethinking Claude Code best practices
- Playbook by Lydia Hallie (on claude.dev) shifting focus from prompt wording to setup for long-running sessions
- Trim CLAUDE.md of outdated rules; use `/doctor prompt-audit`
- Use auto mode (classifier approves safe commands, blocks risky ones) with explicit trusted repos/hosts; deny rules run before the classifier; sandbox adds OS-level limits
- Enforce checks via `scripts/check.sh` plus a Stop hook (exit code 2 sends Claude back to fix; exit 1 fails silently), plus CI, CODEOWNERS, REVIEW.md reviewer
- Cloud threads don't load repo deny rules or hooks, so CI must cover the gap
Category: feature update
Date: 2026-12-16
URL: https://claude.dev/blog/rethinking-claude-code-best-practices/
