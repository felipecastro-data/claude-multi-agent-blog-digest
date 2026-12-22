## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 has stronger vision/spatial skills and checks its work more carefully
- Sonnet 5.6 is more dependable on high-volume tasks and is now the Free plan default
- Pricing unchanged per M input/output tokens: Opus $4/$20 (fast mode $8/$40, up to 2.5x faster), Sonnet $2/$10
- Available on Claude Platform, AWS, Google Cloud and Microsoft Foundry; up to 2x usage limits on eligible paid plans Dec 21-Jan 3
- Safeguards in bio, cyber, cryptography and LLM pretraining research may redirect some requests to earlier models
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New artifact type for designing 3D objects through conversation; no CAD experience needed
- Refine in chat, run physics simulation and rough stress test, export files for 3D printing or other building
- Draws on better visual and spatial reasoning in Opus 5.6 and Sonnet 5.6
- Beta on Pro, Max and Ultra; counts toward plan limits; weapons and copyrighted characters not permitted
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Guide by Addy Osmani: give the full problem, a goal, a test or score to check against, and a time limit
- Show drawings and screenshots directly; ask it to flag conflicts between sources
- Plan review rounds with specific feedback; use fresh subagents as critics
- Runs more checks by default, so set testing expectations (e.g. in CLAUDE.md)
- Opus 5.6 suits visual, 3D and scored open problems; Fable 5.2 still recommended for leading agents and multi-day work; start at medium effort
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's Chief Trust and Infrastructure Officer
- Salesforce is in the Enterprise Frontier Safeguards private beta, working on security and privacy at the architecture level
- Automated review is machine-only and ephemeral: content analyzed in memory and not retained by the review system
- Outputs are limited to defined findings and operational signals, not customer content
- Advice to security leaders: look past policy and ask who holds the keys and where data lives
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Agent helps finance controllers investigate mismatched records ("breaks") at month-end close; 18,000 processed in first month
- Built in under five months on Sonnet 4.6, now in production; move to Opus 5.5 planned
- Morgan Stanley Fund Services (350+ hedge fund clients, nearly $1T in assets) is embedding Opus 5.5 agents across operations
- Staff remain accountable for oversight, controls and outcomes
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Projects: observability, estate map, resilient infrastructure, faster patching, AI security review/threat modeling, incident response, post-quantum migration
- Cites Verizon 2026 DBIR: only 26% of CISA known exploited vulnerabilities fully remediated in 2025, down from 38%
- Patch critical internet-facing flaws within 24 hours; prioritize by exploitation and reachability, not CVSS alone
- Require agent security review on every pull request; give each project an owner, budget and metric
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Build evals from real work (e.g. Rogo's 928-task finance research benchmark)
- Re-test effort levels per model: Optiver found Opus 5.5 at medium matched Opus 5 at extra-high with 53% fewer output tokens
- Score beyond pass/fail: tokens, cost, time, tool calls, consistency, false alarms
- Audit the eval itself and keep it current, retiring tasks every model passes
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can offer eligible customers zero data retention via EFS, in public beta
- Unlike legacy ZDR's per-request classifiers, EFS also monitors for misuse patterns across requests
- Analysis runs on storage controlled by the customer or company; no retention, human review or training by Anthropic
- Both company and customers must be eligible; Microsoft Foundry support coming soon
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- T-Mobile (140M+ customers) is bringing more engineering in-house; launched T-Mix plans nationwide Nov 5
- In-house NexCode platform doubled T-Life feature delivery speed and caught 70% of critical issues at first review
- Claude-powered MIRA cut root-cause time for straightforward API failures by more than half
- Engineers approve fixes and review AI code; security and governance reviews preceded expansion
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta): desktop dictation and drafting in almost any app (Free, Pro, Max, Ultra; not in terminals or password fields)
- Live translation (beta) between two speakers, on iPhone and Android (Pro, Max, Ultra)
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50; non-English in beta
- Voice mode can now carry out tasks such as building slides while you talk (Pro, Max, Ultra, Team)
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
