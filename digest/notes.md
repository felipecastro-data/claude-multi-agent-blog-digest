## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's Chief Trust and Infrastructure Officer on Anthropic's Enterprise Frontier Safeguards (private beta at Salesforce)
- Security and privacy built "at the architecture level, not just the policy level"
- Automated review is machine-only and ephemeral: content analyzed in memory, not retained; outputs limited to defined findings
- Advice for security leaders: ask who holds keys, where data lives, what reviews retain
- Matters because enterprises need a governed path as employees will use AI regardless
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Morgan Stanley built Claude-powered agents for finance and fund administration
- Controller agent (Claude Sonnet 4.6, built in under 5 months) processed 18,000 breaks in its first month; planned move to Opus 5.5
- Morgan Stanley Fund Services (350+ hedge fund clients, ~$1T assets) embedding agents in reconciliations, NAV, reporting, tax
- Humans stay accountable for oversight, controls, outcomes
- Matters: scale with client complexity without matching manual effort
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Second post in Anthropic's "Giving defenders the advantage" series (Michael Moore)
- Projects: agent-queryable logging, live asset map, rebuildable/isolated infrastructure, faster patching, AI security review on every change, faster incident prep, post-quantum migration
- Each has a small first step and a metric (e.g., median time from disclosure to verified fix)
- AI can now do labor that stalled these projects; agents need own identities and narrow permissions
- Matters: attacks are speeding up (one stolen token to cloud admin in ~3 hours)
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Optiver, Rogo, Deloitte, Walleye Capital, Factory, Box share how they evaluate new models
- Build evals from real work with domain experts (Rogo: 928 tasks, ~15,656 criteria)
- Re-test every effort level per model (Optiver: Opus 5.5 medium matched Opus 5 extra-high at about half the reasoning budget)
- Score beyond pass/fail: cost, latency, consistency across repeated runs, false alarms
- Matters: public benchmarks are saturating; maintain and harden evals over time
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Enterprise Frontier Safeguards (EFS) in public beta lets companies offer zero data retention (ZDR) with automated safety monitoring
- Detects multi-request misuse patterns; data stays in customer- or company-controlled storage, Anthropic keeps no copy
- Per-customer User Profile IDs; only the storage owner sees flagged "Safety Cases"
- Available on Claude Platform, on AWS, Bedrock, Google Cloud; Microsoft Foundry coming soon
- Matters: regulated sectors (banking, legal, finance) need ZDR; early partners Harvey and Rogo
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Customer story on Claude across T-Mobile software engineering
- Claude helped map thousands of systems and ship the T-Mix plan (launched Nov 5) in a few months
- NexCode platform: doubled T-Life feature pace and app release cadence; 70% of critical issues caught at first review
- MIRA traces customer issues to root causes; cut root-cause time by over half for simple API failures
- Engineers review and approve all fixes; security/governance reviews done
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) on desktop: hold a shortcut, speak into any app; Claude cleans up dictation or drafts/edits text
- Dictation now 60 languages (was 23); voice mode 50 (was 15); non-English in beta
- Live translation (beta) on iPhone/Android: shared phone, Claude translates speech aloud
- Voice mode can now handle tasks, e.g., building slides from call notes
- Matters: speaking is often faster than typing
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## The path to an AI-native SDLC: where and how to start
- Guide for moving the software development lifecycle to AI-native practices one bottleneck at a time
- Prerequisites: weekly Claude Code use, agents with codebase/ticket access, telemetry, sandbox, one-command tests, named owner
- Three steps: set speed and quality targets with risk tiers; map idea-to-production and find longest wait; fix it with one team, shadow mode first
- Risk-based review: focus reviewers on high-risk changes
- Matters: faster coding alone just moves the backlog to review/release
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## How the Claude Code team uses Artifacts
- Describes how the Claude Code team uses Artifacts (docs, dashboards, prototypes, small tools)
- Ephemeral artifacts serve one short need; living artifacts (e.g., Project Tracker) need an owner
- Keep living ones current via connectors, scheduled tasks, persisted storage (100MB default cap)
- Save prompt/layout of ephemeral work before discarding; can rerun as a skill
- Test: "How long will this artifact remain relevant?"
Category: announcement
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## Rethinking Claude Code best practices
- Lydia Hallie playbook for long-running, mostly unattended Claude Code sessions; focus shifts from prompts to harness, permissions, sandbox, checks
- Trim CLAUDE.md, use auto mode, `/doctor prompt-audit`, deny rules (checked before classifier), sandbox, cloud environments
- Verification: acceptance tests first, `verify` skill, Stop hook (exit 0 allows, 2 sends back)
- CI and review: fresh-session PR review with REVIEW.md, separate agents to find, fix, decide; CODEOWNERS on tests/hooks
- Matters: safety and quality must be enforced by environment and CI, not instructions alone
Category: announcement
Date: 2026-12-16
URL: https://claude.dev/blog/rethinking-claude-code-best-practices/
