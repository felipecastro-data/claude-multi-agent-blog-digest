## Claude Opus 5.6 and Claude Sonnet 5.6
- New models: Opus 5.6 improves most in vision, front-end, charts/documents and 3D; Sonnet 5.6 is more capable and dependable, and is the Free plan default.
- FrontierCode 2.0: Opus 57.6% (vs 47.3% for 5.5), Sonnet 52.1% (vs 42.2%).
- Per million input/output tokens: Opus $4/$20, Sonnet $2/$10, unchanged; thinking is always on.
- On Claude Platform, AWS, Google Cloud and Microsoft Foundry; eligible paid plans get up to 2x usage limits Dec 21 to Jan 3.
- Safeguards (including bio, cyber, cryptography) redirect most blocked requests to an earlier model.
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type: design 3D objects by chatting, no CAD experience needed.
- Produces printable or buildable designs with parts lists, assembly steps and a shopping list.
- Offers physics simulation and weak-point stress tests; load-bearing or safety parts still need real-world testing.
- Available on Pro, Max and Ultra; counts toward usage limits and uses more than a typical chat.
- Weapons and copyrighted characters are declined.
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Playbook by Addy Osmani: Opus 5.6 is stronger at vision, 3D/animation and mouse control, and self-checks more, so long tasks take longer.
- Give the full problem plus a way to verify it, and attach images directly.
- Limit excess testing in CLAUDE.md; start at medium effort and re-test settings carried over from 5.5.
- API: use max_tokens 128,000 with streaming for agentic coding; editing earlier context when returning thinking blocks causes a 400 error.
- Fable 5.2 is still recommended for leading agent teams and multi-day unattended work.
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's Chief Trust and Infrastructure Officer about Enterprise Frontier Safeguards, now in public beta.
- Security, privacy and controls should be built into architecture from the start, not only set by policy.
- Safety review is automated and ephemeral: content is analyzed in memory and not retained.
- Leaders should ask who holds keys, where data lives, who can access it and what is retained.
- Without a governed path, employees may adopt AI on their own; Salesforce Ventures is an Anthropic investor.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- An agent built with Anthropic helps finance controllers investigate mismatched records at monthly close; it processed 18,000 in its first month.
- Built in under five months on Claude Sonnet 4.6, now in production, with a planned move to Opus 5.5.
- Morgan Stanley Fund Services (350+ hedge fund clients) is embedding Opus 5.5 agents in reconciliation, NAV, reporting and tax work.
- Staff review suggested actions and remain accountable for controls and outcomes.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Longer-horizon security projects from Anthropic, following an earlier post on six quick steps.
- Covers agent-readable logging, a live asset map, resilient infrastructure and faster patching (critical internet-facing flaws within 24 hours).
- Also AI security review on every change, faster incident response and post-quantum cryptography.
- Urgency: in one reported case, a stolen developer token led to full cloud admin control in about three hours.
- Give each project an owner, budget and metric, and measure the baseline first.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Lessons from Optiver, Rogo, Walleye Capital, Deloitte, Factory and Box.
- Build evals from real tasks with expert rubrics.
- Re-test every effort level: Factory found Opus 5.5 at medium matched Opus 5 at high with 20-25% fewer output tokens.
- Score cost, latency, consistency and error types, not just pass/fail.
- Maintain evals by retiring saturated tasks and adding harder ones.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can now offer zero data retention to eligible customers; previously it covered only internal use.
- Automated monitoring detects misuse across requests with no data retention, human review or training on the data.
- Both the company and its customers must be eligible.
- Public beta on Claude Platform (including on AWS), Amazon Bedrock and Google Cloud; Microsoft Foundry coming soon.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- T-Mobile expanded Claude across software engineering; it helped build the T-Mix plan personalization offering.
- Its NexCode platform doubled feature delivery speed and release cadence, and catches 70% of critical issues at first review.
- MIRA investigation system cut root-cause time for simple API failures by more than half.
- Engineers still review and approve AI-generated code and fixes.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta): dictate or draft text in almost any desktop app (Mac, Windows, Linux); Free, Pro, Max, Ultra.
- Live translation (beta) on iPhone and Android for Pro, Max, Ultra.
- Dictation grows from 23 to 60 languages and voice mode from 15 to 50 (non-English in beta).
- Voice mode can now build slides, documents and spreadsheet updates while you talk (Pro, Max, Ultra, Team).
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
