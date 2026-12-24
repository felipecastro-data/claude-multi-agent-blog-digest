## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 improves vision, spatial reasoning and self-checking at $4/$20 per million input/output tokens, same as Opus 5.5
- Sonnet 5.6 keeps prior pricing, is more dependable on high-volume tasks, and is now the Free plan default
- Opus 5.6 scored 73.0% on Terminal-Bench 4.1 (Opus 5.5: 69.2%); Sonnet 5.6 found 94% of planted errors in an external 540-page audit (5.5: 65%)
- Bio, cyber, cryptography and LLM pretraining classifiers redirect some requests to earlier models; may block legitimate work
- Holiday usage limits up to 2x on eligible paid plans, Dec 21 to Jan 3
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type for designing 3D objects from a description, photo, sketch or CAD file
- Refine by chat or comments, then export for 3D printing or hand-building
- Offers physics simulations, early stress tests, parts lists, fabrication steps and assembly instructions
- Available on Pro, Max and Ultra plans, building on Opus 5.6 and Sonnet 5.6 spatial reasoning
- Lets non-CAD users engineer objects; load-bearing or safety parts still need real-world testing
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Addy Osmani playbook on bigger tasks, drawings/screenshots, mouse-driven work and self-checking
- Opus 5.6 reads visuals better and is more precise with a mouse than 5.5, but self-checks more, which can slow tasks
- Authors' tests: 98 wins, 2 draws, 0 losses vs 5.5 at chess-engine building match; solved 144-piece jigsaw 5/5 (5.5: none)
- Advice: give the full problem plus a way to verify results; set a testing budget in CLAUDE.md to avoid over-verification
- Fable 5.2 still recommended for some work, such as leading agents and long unattended runs
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's Chief Trust and Infrastructure Officer on frontier model safeguards
- Salesforce is in the Enterprise Frontier Safeguards private beta with Anthropic
- Automated review is machine-only and in-memory; customer content is not retained, outputs limited to defined findings and signals
- Advises security leaders to check who holds keys, where data lives, operator access and failure behavior
- Amiel says more work remains to meet some organizations' trust expectations
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Case study on AI agents for finance operations and fund administration
- Agent on Sonnet 4.6, built in under five months, processed 18,000 record mismatches ("breaks") in its first month; move to Opus 5.5 planned
- Fund Services (350+ hedge fund clients, nearly $1T assets under administration) is embedding Opus 5.5 agents in reconciliations, NAV, reporting, tax and more
- Frees staff from manual work for analysis and judgment
- Staff remain accountable for oversight, controls and outcomes
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Second post in "Giving defenders the advantage" series, by Cybersecurity Lead Michael Moore
- Covers observability, asset mapping, resilience, faster patching, AI review/threat modeling, incident response and post-quantum cryptography
- Longer-term work than earlier guidance; AI can now do much of what used to stall it
- Urgency: Unit 42 reports exfiltration within 72 minutes in fastest cases; Verizon DBIR shows full KEV remediation fell from 38% to 26%
- Give each project an owner, budget and tracked metric; baseline now
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- How Optiver, Rogo, Deloitte, Walleye Capital, Factory and Box test models on real work
- Optiver: Opus 5.5 at medium effort scored 75.7% vs Opus 5 at extra-high 75.0%, with 53% fewer output tokens
- Deloitte: Opus 5.5 at lowest effort caught 72% of known bugs vs 56% for Opus 5 at high
- Practices: evals from real tasks, re-test all effort levels, score latency/cost/consistency, retire saturated tasks
- Helps balance quality and cost; results are self-reported and workload-specific
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Public beta: companies building on Claude can offer eligible customers zero data retention (ZDR)
- Extends EFS ZDR beyond internal company use; adds automated monitoring for misuse patterns across requests
- Data sits in customer- or company-supplied S3 or Google Cloud Storage; no Anthropic human review or training use
- User Profiles separate customer traffic; flagged Safety Cases are reviewed by the storage owner
- Opens frontier models to strict-retention sectors such as banking and law
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Customer story on Claude across T-Mobile's software engineering teams
- Helped launch T-Mix plan personalization in a few months; powers work via NexCode and MIRA tools
- NexCode doubled feature speed and release cadence for the T-Life app
- MIRA cut root-cause investigation time by more than half for straightforward API failures
- Engineers still approve code and fixes; security and governance reviews preceded expansion
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Beta quick write: dictate, draft or edit in most Mac, Windows and Linux apps (Free, Pro, Max, Ultra; not Team/Enterprise)
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50; non-English in beta
- Live translation on one shared iPhone or Android phone (Pro, Max, Ultra)
- Voice mode can carry out tasks, such as making slides, while the user keeps talking
- Audio is not stored; text is saved and not used for training unless flagged for safety review
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
