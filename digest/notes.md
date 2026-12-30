## Introducing Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Sonnet 5.6 is the new Free plan default on claude.ai
- Opus 5.6 improves vision, spatial reasoning, source reading and self-checking over 5.5; Sonnet 5.6 is more reliable on high-volume work
- Safeguards in high-risk areas (bio, cyber, cryptography, some AI research) may redirect flagged requests to earlier models
- Pricing unchanged, per million input/output tokens: Opus $4/$20, Sonnet $2/$10
- On Claude Platform, AWS, Google Cloud and Microsoft Foundry; holiday usage limits up to 2x, Dec 21 to Jan 3
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type that generates 3D models from text descriptions, refined through chat and part-level comments
- Built-in physics simulations and stress tests; real-world testing still advised for load-bearing or safety items
- Provides parts list, fabrication and assembly steps, and exports for 3D printing or CAD
- Lowers the barrier to physical design; no CAD experience needed
- On Pro, Max and Ultra; uses more of plan limits than a typical chat
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Give it the whole problem plus a score or test to check against, leaving the steps open
- Send drawings and screenshots directly; vision is more reliable than 5.5
- It self-tests more by default, so cap testing in CLAUDE.md or set a time target
- Suited to drawings, 3D, mouse tasks and scored open problems; Fable 5.2 remains the pick for leading agents and multi-day runs
- API: use max_tokens 128,000 with streaming and check stop_reason before parsing structured output
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview arguing security, privacy and controls must be designed in from the start, not retrofitted
- In the Enterprise Frontier Safeguards private beta, safety review is machine-only and in memory, with no customer content retained
- Without a sanctioned AI path, employees find their own, creating security and compliance risk
- Leaders should check architecture: who holds keys, where data lives, what is retained, what happens on compromise
- Some regulated workloads are still held back from frontier AI
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Morgan Stanley and Anthropic built agents that investigate exceptions in finance and fund administration
- Agent processed 18,000 reconciliation "breaks" in its first month, suggesting actions for controller review
- Built in under five months on Sonnet 4.6, now in production, with a planned move to Opus 5.5
- Fund Services (350+ hedge fund clients) is embedding Opus 5.5 agents in reconciliations, NAV, reporting and tax
- Staff keep oversight and controls while shifting to judgment work
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Anthropic's Michael Moore outlines longer-term hardening against AI-enabled attacks
- Projects: agent-usable logs, current asset map, resilient infrastructure, faster patching
- Also: AI security review on every change, faster incident response, post-quantum cryptography migration
- Fastest attacks go from access to exfiltration in 72 minutes
- Give each project an owner, budget, metric and baseline
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Public beta lets companies building on Claude Platform extend zero data retention (ZDR) to their customers, not just internal use
- Adds automated monitoring for misuse patterns across many requests
- Both company and customer must be eligible; neither Anthropic nor the cloud provider retains data
- Matters for regulated sectors such as banking, legal and finance
- On Claude Platform, Claude on AWS, Bedrock and Google Cloud; Microsoft Foundry coming soon
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) dictates into almost any app from the Mac, Windows or Linux desktop app; not yet on Team or Enterprise
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50; non-English is beta
- Live translation (beta) on iPhone and Android for Pro, Max and Ultra
- Voice mode can now make slides, documents and spreadsheet updates (Pro, Max, Ultra, Team)
- Quick write does not work in terminals or password fields
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## How to evaluate new models: four best practices from six teams
- Build evals from real work with domain experts; public benchmarks miss your data and conventions
- Re-test effort levels per model: Optiver saw Opus 5.5 medium beat Opus 5 extra-high (75.7% vs 75.0%) with 53% fewer output tokens
- Score latency, cost, consistency, misses and false alarms across repeated runs
- Check the eval itself; retire saturated tasks and add harder ones
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## The path to an AI-native SDLC: where and how to start
- Prerequisites: weekly real use of Claude Code, agent access to code and tickets, sandbox limits, one-command tests, named owners
- Set one speed and one quality metric, and tier changes by risk
- Build a small eval set from past incidents, reverts and missed bugs
- Fix the longest wait first with one team, running new agents in shadow mode
- Expand only if speed improves and reverts stay flat, then tackle the next bottleneck
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
