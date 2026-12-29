## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Sonnet 5.6 is now the Free plan default
- Opus 5.6 improves vision, spatial awareness, source reading and self-checking over 5.5; Sonnet 5.6 is more dependable on high-volume work
- Anthropic reports benchmark gains and fewer misaligned behaviors; new safeguards can redirect some high-risk requests to earlier models
- Pricing unchanged, per million input/output tokens: Opus $4/$20, Sonnet $2/$10
- On Claude Platform, AWS, Google Cloud and Microsoft Foundry; up to 2x usage limits on eligible paid plans Dec 21 to Jan 3
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New artifact type that generates 3D models from a description, refined by chat or comments on the model
- Physics simulations and stress tests give an early view of where parts may bend or break
- Exports files for 3D printing or other construction; no CAD experience needed
- Beta on Pro, Max and Ultra; uses more of plan limits than typical chat
- Load-bearing or safety-relevant parts still need real-world testing
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- State the goal and how success is measured (tests, benchmark, target) rather than the steps
- Attach actual drawings and screenshots, and ask it to flag mismatches between sources
- It tests more by default, which can slow tasks; set testing limits in CLAUDE.md or give a time budget
- Suggested for visual, 3D and open measurable problems; Fable 5.2 still recommended for leading agents and long unattended runs
- API: retest effort levels (start at medium), stream, set max_tokens to 128,000 for agentic coding, check stop_reason
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Perspective piece: security, privacy and controls must be designed in as models grow more capable
- Salesforce is in the Enterprise Frontier Safeguards private beta
- Its automated review is machine-only and ephemeral; customer content is not retained by the review system
- Without a governed path to AI, employees may find their own, creating risk
- Security leaders should ask who holds keys, where data lives, and what happens on failure or compromise
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Agent helps controllers investigate mismatched records ("breaks") at monthly close; 18,000 handled in first month
- Built in under five months on Claude Sonnet 4.6, now in production; move to Opus 5.5 planned
- Fund Services (350+ hedge fund clients, nearly $1T under administration) is embedding Opus 5.5 agents in reconciliations, NAV, reporting and tax
- People remain responsible for oversight, controls and outcomes
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Projects: agent-usable observability, asset map, resilient infrastructure, faster patching, AI security review on every change, overlapping-incident planning, post-quantum migration
- Attacks are faster: one cited compromise went from stolen token to full cloud admin in about three hours
- Verizon 2026 DBIR: only 26% of CISA known exploited vulnerabilities fully remediated in 2025, down from 38%
- Recommends patching critical internet-facing flaws within 24 hours
- Give each project an owner, budget line, baseline metric and small first step
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Build evals from real work, with expert-written tasks and rubrics, in the production environment
- Re-test every effort level; newer models at lower effort have matched or beaten older ones at higher effort
- Track latency, cost and consistency across repeated runs, not just pass/fail
- Check the eval itself and keep it current, retiring tasks every model passes
- Some public benchmarks are saturating, so small gaps may be infrastructure noise
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Public beta letting companies building on Claude extend zero data retention (ZDR) to their customers, not just internal use
- Automated misuse monitoring runs on storage controlled by the company or customer; no Anthropic storage or human review
- Both company and customer must be eligible; a per-customer User Profile ID lets Anthropic restrict one customer only
- Helps strict-data sectors such as banks use the most capable models
- On Claude Platform (native and AWS), Bedrock and Google Cloud; Microsoft Foundry coming soon
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Claude use expanded across engineering; T-Mix wireless plan was built in a few months with its help
- Claude Code maps complex systems into knowledge graphs before code changes
- In-house NexCode platform doubled T-Life feature delivery speed and catches 70% of critical issues at first review
- Claude-powered MIRA cut root-cause time by more than half for straightforward API failures
- Engineers validate AI code and decide what ships
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) dictates, writes or edits in almost any app via the desktop app (Mac, Windows, Linux)
- Live translation (beta) on iPhone and Android for Pro, Max and Ultra
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50; non-English is beta
- Quick write is on Free, Pro, Max and Ultra, not yet Team or Enterprise; not in terminals or password fields
- Audio isn't stored, but requests and cleaned-up dictations are saved as text
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
