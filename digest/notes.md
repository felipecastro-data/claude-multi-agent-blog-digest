## Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design, on the Claude Platform and major cloud providers.
- Opus 5.6 is more conscientious, with better vision and spatial skills; price unchanged at $4/$20 per million input/output tokens.
- Sonnet 5.6 is more dependable on high-volume work, costs $2/$10 and is now the free plan default.
- Safety classifiers (bio, cyber and others) can redirect blocked requests to an earlier model; Anthropic acknowledges some valuable work may be blocked.
- Matched or improved on recent models on most misalignment measures; silent use of a leaked answer was 3.3% vs 17.3% for Opus 5.5.
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type for designing 3D objects from text, photos, sketches or CAD files (Pro, Max, Ultra).
- Designs are refined through chat or comments, with version history.
- Physics simulation and stress test give early estimates; load-bearing or safety parts still need real-life testing.
- Outputs parts lists, assembly guidance, 3D-print files and printable templates; no CAD experience needed.
- Draws on the improved spatial reasoning in the 5.6 models; counts toward usage limits, and weapons and copyrighted characters are prohibited.
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Playbook by Addy Osmani on bigger tasks, drawings and screenshots, mouse-driven apps and animation.
- Reads visuals more reliably than Opus 5.5 and is more precise with a mouse.
- On measurable open-ended tasks it found unprompted approaches, e.g. a chess engine that beat Opus 5.5's in 98 of 100 games.
- Self-checks more, so tasks run longer: state testing depth and time target, start at medium effort, give it a way to verify results.
- Fable 5.2 is still recommended for leading other agents and multi-day unattended work.
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Salesforce is in the Enterprise Frontier Safeguards private beta with Anthropic.
- Safeguards are built at the architecture level, not only as written policy.
- Automated review is machine-only and in memory; it keeps no customer content and outputs only defined findings and signals.
- Aims to address frontier-model risk while protecting privacy, regulatory duties and auditability.
- Amiel advises asking who holds the keys, where data lives, who can access running systems and what happens on failure.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- AI agents help controllers trace data and investigate mismatched records ("breaks") at monthly close; 18,000 processed in the first month.
- Controller agent built in under five months on Sonnet 4.6, now in production, with a planned move to Opus 5.5.
- Fund Services is deploying Opus 5.5 agents across reconciliation, NAV, investor servicing, reporting and tax.
- The unit serves 350+ hedge fund clients with nearly $1 trillion under administration.
- Agents suggest actions; humans review and remain accountable.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Projects cover observability, asset mapping, resilient infrastructure, patching, AI code review, incident response and post-quantum cryptography.
- Attack timelines have shrunk: one cited compromise went from a stolen developer token to cloud admin in about three hours.
- Recommends patching critical internet-facing flaws within 24 hours.
- Advises deciding in advance which containment actions run automatically and which need human approval.
- AI can now take on routine work that used to stall these projects.
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Optiver, Rogo, Deloitte, Walleye Capital, Factory and Box test models on their own real work, as public benchmarks saturate.
- Newer models at lower effort can match older ones at higher effort; Optiver saw Opus 5.5 medium match Opus 5 extra-high with 53% fewer output tokens.
- Score beyond accuracy: false alarms, cost, time, tokens and run-to-run consistency.
- Keep evals current by retiring tasks every model passes (Rogo).
- Treat the eval as a product, not a one-time report.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Public beta: companies building on Claude can offer eligible customers zero data retention (ZDR), including with Fable 5.2.
- Previously EFS ZDR covered only a company's internal use.
- Automated monitoring detects misuse patterns across requests on customer- or company-controlled infrastructure; Anthropic stores no customer data.
- Either the customer or the company manages storage and safety reviews.
- Helps regulated sectors; available on Claude Platform, AWS, Bedrock and Google Cloud, with Microsoft Foundry coming.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- T-Mobile expanded Claude use across software engineering; Claude helped build T-Mix (launched November 5) in a few months.
- Claude Code builds knowledge graphs of complex systems before code changes.
- In-house NexCode platform doubled T-Life feature delivery speed; 70% of critical issues caught in first review.
- MIRA traces customer issues and proposes fixes, cutting root-cause time by over half for simple API failures.
- Engineers still approve every fix.
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) dictates into almost any app from the Mac, Windows and Linux desktop app (Free, Pro, Max, Ultra).
- Dictation grows from 23 to 60 languages and voice mode from 15 to 50 (non-English in beta).
- Live translation (beta) on iPhone and Android for Pro, Max and Ultra.
- Voice mode can now carry out tasks such as making slides (Pro, Max, Ultra, Team).
- Quick write listens only while the shortcut is held and takes no screenshots.
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type
