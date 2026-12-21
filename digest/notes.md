## Turn ideas into physical objects with Claude 3D Builds
- New artifact type that creates 3D models from text, photos, sketches or CAD files; no CAD experience needed
- Flow: design in chat, test in physics simulation (optional stress test), export files, assembly steps and parts lists
- Credited to improved visual and spatial reasoning in Claude Opus 5.6 and Sonnet 5.6
- Beta for Pro, Max and Ultra; uses more of plan limits than a typical chat
- Safety or load-bearing parts should also be tested in real life; weapons and copyrighted characters barred
Category: announcement
Date: 2026-12-21
URL: https://claude.com/resources/articles/claude-3d-builds

## Salesforce's Meir Amiel on why safeguards belong in architecture
- Interview with Salesforce's President and Chief Trust and Infrastructure Officer on Enterprise Frontier Safeguards
- Security and privacy capabilities were developed with Anthropic at the architecture level, not just policy
- Automated review is machine-only and ephemeral; content is not retained and outputs are limited to defined findings
- Safeguards must not undermine data privacy, regulatory obligations or customers' ability to audit controls
- Without a governed path to AI, employees may adopt their own tools, creating risk
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture

## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Customer story: Claude agents for Morgan Stanley finance operations and Morgan Stanley Fund Services (MSFS)
- Controller-assist agent (Sonnet 4.6, moving to Opus 5.5) processed 18,000 record breaks in its first month; staff review its suggestions
- MSFS (350+ hedge fund clients, nearly $1T under administration) is embedding Opus 5.5 agents in reconciliations, NAV, reporting and tax
- Aim is to free staff for analysis and judgment; more agents planned
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## Seven security projects for defenders to start now
- Guide on hardening against AI-enabled attacks: observability, asset map, resilient infrastructure, faster patching, AI review of changes, overlapping-incident planning, post-quantum migration
- Cites a September compromise that went from a stolen developer token to full cloud admin in about three hours
- Cites Verizon data: known exploited vulnerabilities fully fixed fell from 38% to 26%; median time rose from 32 to 43 days
- Each project has a first step; track a baseline metric and assign an owner and budget
- Mentions Claude Security plugin (beta) and Defense Access via the Cyber Verification Program
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

## How to evaluate new models: four best practices from six teams
- Guide on evaluating models with real tasks rather than saturating public benchmarks
- Re-test every effort level per model; score latency, cost and consistency with accuracy; retire evals every model passes
- Optiver: Opus 5.5 at medium effort scored 75.7% vs 75.0% for Opus 5 at extra-high, with 53% fewer output tokens
- Box saw equal quality with about a third of the tokens; Deloitte saw more bugs caught with less noise
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Companies building on Claude can now extend zero data retention (ZDR) via EFS to their own eligible customers, not just internal use
- Adds automated monitoring across many requests; legacy ZDR screened only individual requests
- Anthropic does not retain, human-review or train on the data; storage is in the company's or customer's own S3 or Google Cloud Storage
- Per-customer User Profile IDs let access be restricted for one customer instead of the whole organization
- Public beta on Claude Platform, Claude Platform on AWS, Bedrock and Google Cloud; Microsoft Foundry coming
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Customer story on T-Mobile expanding Claude across software engineering
- Helped launch T-Mix plan personalization (nationwide November 5) in a few months
- Company-reported: NexCode doubled speed of new T-Life app features and cut screen/analytics work about 3x
- Company-reported: MIRA more than halved root-cause analysis time for straightforward API failures
- Humans still review AI code and approve fixes before production
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Quick write (beta): dictate, draft or edit in almost any app from the Mac, Windows or Linux desktop app (Free, Pro, Max, Ultra)
- Live translation (beta) on iPhone and Android for Pro, Max, Ultra
- Dictation grows from 23 to 60 languages (non-English in beta); voice mode from 15 to 50
- Voice mode can handle tasks while you talk (Pro, Max, Ultra, Team)
- Quick write listens only while the shortcut is held; audio not stored, but text is saved; no terminals or password fields
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## The path to an AI-native SDLC: where and how to start
- Getting-started guide expanding the AI-native SDLC playbook; covers Claude Ship and updated Claude Security
- Faster coding shifts the queue to review and release; fix the longest wait first with one team
- Pair speed and quality metrics, classify changes by risk, run new agents in shadow mode first
- Code Review (in Claude Ship) needs GitHub and Team or Enterprise; Claude Ship unavailable with ZDR, HIPAA setup or customer-managed keys
- Claude Approvals, PR Steward, Claude Security and /eval-builder are in beta
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## How the Claude Code team uses Artifacts
- Best-practices article splitting artifacts into ephemeral (short-term) and living (ongoing); no new features announced
- Ask how long an artifact will stay relevant before building it
- Living artifacts get an owner, live connector data, stored data (100MB default) and scheduled tasks, at the same link
- Save useful ephemeral prompts or layouts for reuse, e.g. as a skill
- Most capabilities work in Claude Code and the Claude app (web, desktop) on paid plans
Category: announcement
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts
