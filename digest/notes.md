## Morgan Stanley works with Claude to investigate financial differences and help fund administration
- Morgan Stanley built Claude-powered agents for finance and fund administration
- Agents trace info across systems and investigate mismatched records ("breaks")
- Controllers' agent processed 18,000 breaks in first month; built in under 5 months on Sonnet 4.6, moving to Opus 5.5
- Fund Services embedding agents across reconciliations, NAV, investor servicing, reporting, tax
- Professionals remain accountable for oversight and controls
Category: announcement
Date: 2026-12-18
URL: https://claude.com/resources/articles/morgan-stanley-works-with-claude

## How to evaluate new models: four best practices from six teams
- Guide from Optiver, Rogo, Deloitte, Walleye, Factory, Box on evaluating new Claude models
- Build evals from real work, graded by domain experts, not public benchmarks
- Test every effort setting; score latency, cost, consistency alongside accuracy
- Opus 5.5 at medium effort roughly matched Opus 5 at extra-high with about half the reasoning budget; Factory made medium default
- Retire tasks every model passes; re-test with each new model
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-teams-evaluate-new-models

## Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers
- Enterprise Frontier Safeguards (EFS) ZDR in public beta, now extendable to a company's own customers
- Previously covered only internal use
- Available on Claude Platform, AWS, Amazon Bedrock, Google Cloud; Microsoft Foundry coming soon
- New cross-request misuse-pattern monitoring plus per-customer User Profiles for restriction
- Lets regulated customers (banking, legal) use frontier models without data stored by Anthropic or cloud provider
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

## How T-Mobile uses Claude to reimagine the customer experience
- Customer story: T-Mobile (140M+ customers) uses Claude across engineering
- Uses Claude Code and in-house NexCode platform; MIRA (Claude-powered) investigates customer issues and proposes fixes
- NexCode doubled T-Life feature delivery speed and release cadence; screen/analytics dev ~3 days to ~1
- MIRA cut root-cause time by over half for straightforward API failures
- Engineers still review all AI code and fixes; security/governance reviews completed
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/how-t-mobile-uses-claude

## Talk instead of type with Claude in more apps and languages
- Voice and dictation expanded across apps, languages, and tasks
- Quick write (beta) on desktop (Mac/Windows/Linux) dictates into most apps; not on Team/Enterprise yet
- Dictation now 60 languages (from 23); voice mode 50 (from 15)
- Live translation (beta) on iPhone/Android for two-person conversations
- Voice mode can build slides or update spreadsheets
Category: feature update
Date: 2026-12-17
URL: https://claude.com/resources/articles/talk-instead-of-type

## The path to an AI-native SDLC: where and how to start
- Anthropic guide on beginning an AI-native software development lifecycle
- Prerequisites: weekly Claude Code use, agent access to codebase/tickets, telemetry, one-command tests, limited permissions, named owner
- Three steps: pick speed and quality metrics plus risk tiers; map idea-to-production; fix longest-wait bottleneck with one team (shadow mode first)
- Updated with Claude Ship and Claude Security, maturity levels, review policies, legacy/monorepo guidance
- AI shifts backlog to review and release; rollout should be incremental
Category: announcement
Date: 2026-12-17
URL: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

## How the Claude Code team uses Artifacts
- Best-practices post on how the Claude Code team uses Artifacts (docs, dashboards, prototypes, tools)
- Distinguishes ephemeral vs living artifacts; test is how long it stays relevant
- Living artifacts get an owner or scheduled cloud task; same URL on update, connectors pull live data, 100MB default storage cap
- Save prompts/layouts of ephemeral artifacts for reuse (e.g., turned into a skill)
- No new release; approach guidance only
Category: announcement
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## Rethinking Claude Code best practices
- Playbook by Lydia Hallie: best practices shift from prompting to configuring your setup for long-running, often unattended sessions
- Steering: trim CLAUDE.md, use /doctor prompt-audit
- Approving: use auto mode, remove broad allow rules, set autoMode trust
- Checking: acceptance tests first, verify skill, Stop hook (exit code 2 sends Claude back)
- Orchestrating plus deterministic guardrails: deny rules in settings.json and sandbox (not a security boundary); CI/review on every PR
Category: announcement
Date: 2026-12-16
URL: https://claude.dev/blog/rethinking-claude-code-best-practices/

## Let users sign up and connect to your plugin with their Claude account
- Beta "Sign in with Claude" for plugins, added via the plugin's MCP server
- Live for Airtable, Supabase, Vercel, Zapier; HubSpot and Plaud coming soon
- Helps developers reduce sign-up drop-off; existing users can link accounts
- Users add suggested plugins without a separate login
- Open on Free, Pro, Max, Ultra, Team; account creation and login only, no credits or plan usage
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/connect-plugins-with-claude-account

## Advancing Claude for Microsoft 365
- Claude for Outlook now generally available on all paid plans, joining Excel, PowerPoint, Word add-ins
- Outlook: unread email catch-up, draft replies, saved style feedback, recurring meetings
- Word redlining lists all tracked changes with wider sidebar; PowerPoint better template adherence and chart choice
- Enterprise: Compliance API review, OpenTelemetry streaming, customer-managed keys; deploy via M365 admin center
- Bedrock, Vertex AI, Foundry, or own-gateway customers manage via Enterprise Admin Console (beta)
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
