## Introducing Claude Opus 5.6 and Claude Sonnet 5.6
- New models for coding, analysis and design; Opus 5.6 improves vision and spatial awareness and checks its work more; Sonnet 5.6 is now the Free plan default
- Per million input/output tokens: Opus $4/$20, Sonnet $2/$10, same as predecessors
- On Claude Platform, AWS, Google Cloud, Microsoft Foundry and paid plans; holiday usage boost up to 2x on eligible paid plans, Dec 21-Jan 3
- Bio, cyber, cryptography and some AI research classifiers redirect blocked requests to earlier models
- Anthropic reports matched or better results on most misalignment measures
Category: announcement
Date: 2026-12-21
URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

## Turn ideas into physical objects with Claude 3D Builds
- New beta artifact type that generates 3D models from descriptions (Pro, Max, Ultra)
- Refine by chat or comments on the design; earlier versions restorable
- Physics simulations and stress tests; real-world testing advised for load-bearing or safety parts
- Gives parts list and assembly steps; files open in 3D printing or CAD software
- Counts toward usage limits; weapons and copyrighted characters not permitted
Category: feature update
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Getting the most out of Opus 5.6
- Guide showing Opus 5.6 gains over 5.5 in visual and mouse-based work
- Read 12 building drawings correctly (31 windows, doors, quantities) in 5 of 5 runs
- Its chess engine beat Opus 5.5's in 98 of 100 games
- Finished an on-screen 144-piece jigsaw in all 5 runs; Opus 5.5 finished none
- Runs more checks so tasks can take longer; limit testing in CLAUDE.md for simple edits; Fable 5.2 still advised for leading agents
Category: announcement
Date: 2026-12-21
URL: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/

## Seven security projects for defenders to start now
- Longer-term follow-up to quick-start steps in the "Giving defenders the advantage" series
- Centralize and normalize logs; treat log content read by agents as untrusted
- Isolate backup and identity credentials, keep immutable backups, test restores
- Agent security review on every PR; prioritize by exploitability and reachability, not CVSS alone
- Cites Verizon DBIR: only 26% of CISA KEVs fully remediated in 2025, down from 38%
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's President and Chief Trust and Infrastructure Officer
- Salesforce is in the Enterprise Frontier Safeguards private beta
- Automated review is machine-only, in memory, and does not retain customer content
- Safeguards must cover frontier risks while preserving privacy, compliance and auditability
- Advises asking who holds keys, where data lives, and what happens on failure or compromise
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can offer eligible customers zero data retention via EFS (public beta)
- Covers top models such as Claude Fable 5.2, with automated misuse monitoring across requests
- Analysis runs on customer- or company-controlled storage; no retention, manual review or training use
- Both company and customer must be eligible
- On Claude Platform, Claude Platform on AWS, Bedrock and Google Cloud; Microsoft Foundry coming soon
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## Talk instead of type with Claude in more apps and languages
- Quick write (beta) dictates into most desktop apps and sites (Mac, Windows, Linux); not yet on Team/Enterprise
- Listens only while shortcut is held; takes no screenshots
- Dictation now 60 languages (was 23), voice mode 50 (was 15); non-English in beta
- Live two-way translation (beta) on iPhone and Android for Pro, Max, Ultra
- Voice mode can run tasks (slides, docs, spreadsheets) while you keep talking (Pro, Max, Ultra, Team)
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## How to evaluate new models: four best practices from six teams
- Build evals from real work (Rogo: 928 finance research tasks, grading process too)
- Re-test every effort level on new models; lower effort on Opus 5.5 often matched or beat higher effort on Opus 5
- Score tokens, cost, time, tool calls and consistency, not just pass/fail
- Measure both misses and false alarms
- Maintain evals: retire saturated tasks and add harder ones
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## The path to an AI-native SDLC: where and how to start
- Prerequisites: weekly Claude Code use, agent access to code and tickets, telemetry, one-command tests, named owner
- Agree on one speed and one quality metric; tier changes by risk; build a small eval set
- Measure stage times over 1-3 months to find the bottleneck
- Fix one bottleneck with one team, running new agents in shadow mode first
- Compare after about 30 days, then expand; expect a new bottleneck (often test/CI)
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## Let users sign up and connect to your plugin with their Claude account
- Beta sign-up and sign-in to supported plugins with a Claude account
- Developers add it through their MCP server and their own login page
- Aims to cut sign-up drop-off and link existing accounts
- Launch partners include Airtable, Zapier, Zoho; HubSpot and Plaud coming soon
- Free, Pro, Max, Ultra, Team; login only, no Claude credits or plan usage included
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/connect-plugins-with-claude-account
