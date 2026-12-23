## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 improves vision, spatial reasoning, front-end and 3D work; Sonnet 5.6 is more reliable at high volume and is the Free plan default.
- Pricing unchanged: Opus $4/$20, Sonnet $2/$10 per million input/output tokens.
- On Claude Platform, AWS, Google Cloud, Microsoft Foundry and paid apps; holiday usage limits up to 2x on eligible paid plans (Dec 21-Jan 3).
- Classifiers in high-risk areas (e.g. cyber, biology) redirect flagged requests to earlier models; false positives expected.
- Anthropic reports the models matched or beat recent ones on 10 of 11 alignment measures.
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New artifact type: describe an object and Claude builds a 3D model you refine in chat.
- Includes physics simulation and stress testing; real-world testing still advised for load-bearing or safety uses.
- Outputs parts lists, build instructions, printable templates and files for 3D printing or CAD.
- Beta on Pro, Max and Ultra; uses more of plan limits than a typical chat.
- Lets people without CAD experience design custom objects.
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Guidance by Addy Osmani: give the whole problem plus a way to measure success (tests or a score), and leave the steps open.
- Attach source drawings or screenshots rather than describing them; ask it to flag mismatches.
- Iterate with specific feedback and use a fresh subagent to critique work.
- It tests more by default; cap in CLAUDE.md or set a time target; start at medium effort.
- API: for agentic coding set max_tokens to 128,000 and stream; don't modify earlier messages when returning thinking.
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's President and Chief Trust and Infrastructure Officer.
- Salesforce is in the Enterprise Frontier Safeguards private beta with Anthropic.
- Safety review is automated, ephemeral and in memory; customer content is not retained by the review system.
- Amiel: without a secure, governed path to AI, customers create their own, adding risk.
- Advises checking architecture, not just policy: key control, data residency, operator access, failure handling.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Agent investigates month-end record mismatches ("breaks"); processed 18,000 in its first month.
- Built in under five months on Sonnet 4.6, now in production; move to Opus 5.5 planned.
- Morgan Stanley Fund Services (350+ hedge fund clients, nearly $1T under administration) is adding Opus 5.5 agents to reconciliations, NAV, reporting and tax work.
- Staff remain accountable for oversight and outcomes.
- Shared tooling and monitoring let teams extend agents instead of rebuilding.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Longer-term defender projects; attackers now move much faster (one token-to-cloud-admin compromise took about three hours).
- Projects: agent-usable observability, live asset map, resilience (immutable backups, deny egress), faster patching, AI security review on every change, faster incident response, post-quantum migration.
- Recommends patching critical internet-facing flaws within 24 hours.
- Anthropic plans to finish its own post-quantum migration in H1 2027.
- Give each project an owner, budget and metric, starting from a measured baseline.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Practices from Optiver, Rogo, Deloitte, Walleye Capital, Factory and Box.
- Build evals from real tasks, reference answers and rubrics.
- Re-test every effort level on new models; use the lowest that meets the quality bar.
- Measure latency, cost and run-to-run consistency, not just pass/fail.
- Audit the eval itself; retire saturated tasks and add harder ones.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can now offer ZDR to their eligible customers (public beta), including the most capable models.
- Previously EFS ZDR covered only a company's internal use.
- Adds automated cross-request misuse monitoring on storage controlled by the customer or company; Anthropic stores no customer data.
- Both the company and its customers must be eligible.
- Helps serve regulated sectors such as banking and legal.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- T-Mobile expanded Claude across software engineering teams.
- Helped deliver the T-Mix plan-personalization offering (launched Nov 5) in a few months.
- Its NexCode platform reportedly doubled new feature delivery speed in the T-Life app and catches 70% of critical issues at first review.
- MIRA issue-investigation system more than halved root-cause time for simple API failures.
- Engineers approve proposed fixes before they ship.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) on Mac, Windows and Linux: dictate, draft or edit in almost any app (not terminals or password fields); Free, Pro, Max, Ultra.
- Live translation (beta) for two people sharing one phone, iOS and Android; Pro, Max, Ultra.
- Dictation grows from 23 to 60 languages, voice mode from 15 to 50 (non-English in beta).
- Voice mode can now do tasks like slides, documents and spreadsheets (Pro, Max, Ultra, Team).
- Quick write not yet on Team or Enterprise.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
