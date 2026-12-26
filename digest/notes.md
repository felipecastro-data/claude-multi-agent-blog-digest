## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 has better vision, spatial awareness and self-checking; Sonnet 5.6 is more dependable at high volume and is now the Free plan default.
- Per million input/output tokens: Opus $4/$20, Sonnet $2/$10, unchanged from predecessors.
- On AWS, Google Cloud, Microsoft Foundry, Claude Platform and paid plans; doubled usage limits for eligible paid plans Dec 21 to Jan 3.
- New safeguards (bio, cyber, cryptography, LLM pretraining research) can redirect blocked requests to earlier models.
- Matched or improved on most misalignment measures in automated audits.
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New artifact type: describe an object in chat, get a 3D model to export for printing or hand building.
- Supports part comments, dimension edits, physics simulation and early stress tests.
- Produces parts lists, fabrication steps and assembly instructions.
- Beta on Pro, Max and Ultra; uses more of plan limits than typical chat.
- Lets non-CAD users design objects; load-bearing or safety parts need real-world testing.
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Reads drawings and screenshots more reliably than Opus 5.5; stronger at 3D, animation and games.
- Its self-built chess engines beat Opus 5.5's in 98 of 100 games (2 draws).
- Completed a 144-piece on-screen jigsaw in 5 of 5 runs; Opus 5.5 completed none.
- Runs more self-checks, so tasks often take longer; suggests limiting test runs in CLAUDE.md.
- Recommends keeping Fable 5.2 for leading other agents and multi-day unattended work.
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Seven security projects for defenders to start now
- Longer-term projects for security teams, following an earlier post on quicker steps.
- Advises patching critical internet-facing flaws within 24 hours of a patch, other exploited or reachable ones within days.
- Cites Verizon: only 26% of CISA known exploited vulnerabilities fully remediated in 2025 (38% prior year).
- Cites Unit 42: fastest quarter of attacks reach data exfiltration in 72 minutes.
- As of Dec 5: Claude surfaced 60,727 candidate open-source vulnerabilities; 5,279 reported, 1,424 patched.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview: Salesforce is in the Enterprise Frontier Safeguards private beta.
- Automated review is machine-only and ephemeral; content analyzed in memory, not retained by the review system.
- Outputs are limited to findings and operational indicators, not customer content.
- Frontier-risk safeguards must be weighed equally with privacy, regulation and auditability.
- Advises checking key custody, data location, operator access and failure or compromise behavior.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Agent helps controllers investigate mismatched records ("breaks") at monthly close; 18,000 processed in first month.
- Built in under five months on Sonnet 4.6, suggests actions for human review; move to Opus 5.5 planned.
- Morgan Stanley Fund Services (350+ hedge fund clients, nearly $1T administered) is deploying Opus 5.5 agents.
- Covers reconciliations, NAV, investor servicing, reporting and tax.
- Staff stay responsible for oversight and outcomes.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can offer eligible customers ZDR via EFS, now in public beta.
- Adds monitoring for misuse patterns across requests, which single-request classifiers can miss.
- Analysis runs on customer- or company-controlled storage; Anthropic and cloud provider keep no copy.
- Customer or company chooses who manages storage and reviews flagged cases.
- Both must be eligible; Microsoft Foundry support coming soon.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## Talk instead of type with Claude in more apps and languages
- Quick write (beta, desktop Mac/Windows/Linux) dictates into most apps and sites; not terminals or password fields.
- Quick write is on Free, Pro, Max, Ultra; not yet Team or Enterprise.
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50 (non-English in beta).
- Live translation (beta, phone) on Pro, Max, Ultra.
- Voice mode can carry out tasks while you talk (Pro, Max, Ultra, Team).
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## How to evaluate new models: four best practices from six teams
- Teams share eval methods; Rogo's BigFinance Bench has 928 open-ended finance research tasks, run open-book with tools.
- Newer models at lower effort matched or beat older ones at higher effort (Optiver, Deloitte, Factory).
- Optiver: Opus 5.5 medium scored 75.7% vs Opus 5 extra-high 75.0%, with 53% fewer output tokens.
- Box tracks cost, time and consistency; Deloitte counts missed bugs and false alarms.
- Judge total job cost, including reruns and fixes, not price per answer.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## The path to an AI-native SDLC: where and how to start
- Prerequisites: weekly Claude Code use, agent access to code and tickets, telemetry, sandboxing, one-command tests, owners.
- Set one speed and one quality metric; tier changes by risk.
- Map the pipeline with 1-3 months of data to find the longest wait.
- Fix one bottleneck with one team; run agents in shadow mode before they act.
- Expect new bottlenecks, often testing and CI.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
