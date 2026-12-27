## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 improves vision, spatial work and self-checking; Sonnet 5.6 is more dependable at high volume and is the Free plan default.
- Per million input/output tokens: Opus $4/$20, Sonnet $2/$10, unchanged from predecessors.
- On all platforms including AWS, Google Cloud and Microsoft Foundry; eligible paid plans get up to 2x usage limits Dec 21 to Jan 3.
- Safeguards (including bio, cyber, cryptography, LLM pretraining research) may redirect blocked requests to an earlier model.
- Brings stronger capability to all accounts, though some legitimate specialist work may be blocked for now.
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New artifact type: describe an object in chat and get a 3D model to export for printing or hand building.
- Refine via chat, comments or dimension edits; includes physics simulation and early stress tests.
- Provides parts lists, fabrication steps and assembly instructions.
- Beta on Pro, Max and Ultra; uses more of plan limits than a typical chat.
- No CAD experience needed; load-bearing or safety parts need real-world testing.
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Guide by Addy Osmani: Opus 5.6 is stronger at visual and interactive work and self-checks more, so tasks often take longer.
- Give the full problem, a way to verify results, and actual screenshots or drawings.
- Limit excess testing via CLAUDE.md rules, remove stale instructions, and retest effort levels (medium is default).
- Fable 5.2 is still recommended for leading other agents and multi-day unattended work.
- API: set max_tokens to 128,000 for agentic coding, and do not edit earlier messages when returning thinking blocks (400 error).
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview arguing security, privacy and controls must be built into system architecture, not left to policy.
- Salesforce worked with Anthropic on safeguards that preserve data privacy, regulatory duties and auditability.
- Enterprise Frontier Safeguards review is machine-only and in memory, without retaining content.
- Without a governed path to AI, employees will find their own, creating risk.
- Discloses that Salesforce Ventures is an Anthropic investor.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- AI agent helps finance staff trace mismatched records ("breaks") during monthly closes; 18,000 processed in its first month.
- Built in under five months on Claude Sonnet 4.6, now in production, with a planned move to Opus 5.5.
- Fund Services (350+ hedge fund clients, nearly $1 trillion under administration) is embedding Opus 5.5 agents in reconciliations, NAV, reporting and tax.
- Humans remain accountable for oversight and outcomes.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Longer-term projects from Anthropic's cybersecurity lead, as attackers move faster (one cited compromise reached cloud admin in about three hours).
- Agent-ready observability, an evergreen asset map, and resilient infrastructure.
- Faster patching (suggests 24 hours for critical internet-facing flaws) and AI security review plus threat modeling on every change.
- Planning for faster, overlapping incidents and accelerating post-quantum cryptography migration.
- Give each project an owner, budget line and metric, starting from a measured baseline.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Draws on Optiver, Rogo, Deloitte, Walleye Capital, Factory and Box as public benchmarks saturate.
- Build evals from real work with expert-written rubrics.
- Re-test every effort level: Optiver saw Opus 5.5 at medium (75.7%) edge Opus 5 at extra-high (75.0%) with 53% fewer output tokens.
- Track cost, latency and consistency, not just pass/fail.
- Audit the eval itself and raise the bar as it saturates.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can offer eligible customers zero data retention with added safety monitoring.
- Automated monitoring detects misuse patterns across requests and flags "Safety Cases" for review.
- Storage owner (company or customer) controls access, audit logs and encryption keys.
- Public beta on Claude Platform, Claude Platform on AWS, Amazon Bedrock and Google Cloud; Microsoft Foundry coming soon.
- Both company and customer must be eligible; others can register interest.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Expanded Claude across software engineering teams; it helped build T-Mix, launched nationwide Nov 5.
- Claude Code builds knowledge graphs of complex systems.
- NexCode platform doubled T-Life feature delivery speed and caught 70% of critical issues at first review.
- MIRA issue investigation cut root-cause time by more than half for straightforward API failures.
- Engineers still review and approve AI-generated code and fixes before production.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta): dictate or draft text in most desktop apps on Mac, Windows and Linux; Free, Pro, Max, Ultra (not yet Team or Enterprise).
- Live translation (beta) on a shared phone (iOS/Android); Pro, Max, Ultra.
- Voice mode can do tasks like building slides while you talk; Pro, Max, Ultra, Team.
- Dictation grows from 23 to 60 languages and voice mode from 15 to 50; non-English is beta.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
