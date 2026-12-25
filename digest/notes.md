## Claude Opus 5.6 and Claude Sonnet 5.6
- New models: Opus 5.6 is the more capable one; Sonnet 5.6 targets everyday, high-volume work
- Opus 5.6 improves vision, spatial awareness, front-end, 3D and self-checking; Sonnet 5.6 is more dependable and clearer
- Pricing unchanged: Opus $4/$20 per million input/output tokens (fast mode $8/$40), Sonnet $2/$10
- On Claude Platform, AWS, Google Cloud, Microsoft Foundry and paid plans; Sonnet 5.6 is the free default; up to 2x limits on eligible paid plans Dec 21-Jan 3
- Safeguards in bio, cyber, cryptography and LLM pretraining may redirect some requests to earlier models
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type (Pro, Max, Ultra) turning text, photos, sketches or CAD files into 3D models
- Refine by chat or comments, run physics simulations and stress tests, export for 3D printing or templates
- Lists parts, how to make them and how they fit together; no CAD experience needed
- Counts toward usage limits; declines weapons and copyrighted characters
- Stress tests are early estimates; load-bearing or safety-critical parts need real-world testing
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Playbook by Addy Osmani on using Opus 5.6
- Give the full problem and a measurable way to check results; be specific in follow-ups
- Stronger on drawings, screenshots, 3D and computer use; Fable 5.2 still advised for orchestration and multi-day unattended work
- Runs more checks by default, so set testing rules and time targets; start at medium effort
- API: set max_tokens to 128,000, stream, check stop_reason before parsing structured output
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Seven security projects for defenders to start now
- Longer-term security projects for defenders
- Agent-usable observability and a maintained map of the asset estate
- Resilience: tested rebuilds, immutable backups, default-deny outbound traffic
- Faster patching, with critical internet-facing flaws fixed within 24 hours
- Mandatory AI security review of changes, overlapping-incident planning, post-quantum crypto inventory
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview: more capable models require security and privacy controls designed in from the start
- Salesforce worked with Anthropic on Enterprise Frontier Safeguards (private beta)
- Automated review is machine-only and in-memory; content not retained, only defined findings and signals output
- Without a trusted AI path, employees adopt their own tools, creating risk
- Security leaders should check key control, data residency, operator access and compromise response
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Claude agent traces data across systems to explain mismatched records ("breaks") in monthly close
- Handled 18,000 breaks in first month; proposes next steps for controller approval
- Built on Sonnet 4.6, now in production; upgrade to Opus 5.5 planned
- Fund Services (350+ hedge fund clients) is embedding Opus 5.5 agents in reconciliation, NAV, reporting, tax and more
- Staff remain responsible for oversight, controls and results
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Public beta: companies building on Claude can offer eligible customers zero data retention with automated safety monitoring
- Previously covered only a company's internal use; monitoring spots misuse patterns across requests
- Both company and customer must be eligible; others use default retention meanwhile
- No Anthropic or cloud-provider copy or human review; storage owner decides who reviews flagged cases
- Claude Platform (native and AWS), Bedrock and Google Cloud; Microsoft Foundry coming
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## Talk instead of type with Claude in more apps and languages
- Quick write (beta, desktop): dictate, draft or edit in almost any app; Free, Pro, Max, Ultra (not Team/Enterprise)
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50; non-English in beta
- Live translation (beta) through one iPhone or Android phone; Pro, Max, Ultra
- Voice mode can carry out tasks, such as building slides, while you talk; Pro, Max, Ultra, Team
- Brings faster spoken input to more of where people work
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## How to evaluate new models: four best practices from six teams
- Guidance on model evals drawn from six teams
- Build evals from real work, with experts writing tasks, reference answers and rubrics
- Retest every effort level; some teams found newer models matched older ones at lower effort
- Score latency, cost, consistency and error types, not just pass/fail
- Retire saturated tasks and add harder ones
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## The path to an AI-native SDLC: where and how to start
- Start with one team already using Claude Code, with telemetry, sandbox limits and one test/build command
- Set one speed and one quality target; tier changes by risk
- Map idea-to-production wait times and find the longest delay (deployment review in the example)
- Fix one bottleneck at a time with an owner and baseline, maturing crawl-walk-run
- Pilot on a real feature, shadow-test new agents, expand only if speed rises without more reverts
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
