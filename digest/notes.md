## Work has a new rhythm with Claude Duet
- Claude Duet is a standalone work agent that monitors email/calendar and tools, starts tasks unprompted, drafts items for review
- Left research preview; no waitlist; Pro, Max, Ultra, Team in 150+ countries; runs on Claude Opus 5.5 by default
- Finishes more tasks itself, asks approval ~1/3 less often, coordinates with Claude Code sessions/projects
- Visible browser, user takeover, Tasks tab, safety classifier; still asks before payments/deletions
- Takes on follow-ups, briefings, routine coordination work
Category: announcement
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Keep agents working while they wait for tools
- Async tools are GA in the Messages API and public beta in Claude Managed Agents
- Claude no longer pauses on each tool call; app flags a result as pending and Claude continues other work
- Results are sent back when ready so Claude can act on them (e.g. test failures)
- Existing tool definitions kept; choose which results go async
- Requires Claude Opus 4.8+; on Bedrock, Google Cloud, Foundry only the Messages API
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Find and build on artifacts your coworkers share
- New Explore page (claude.ai/explore) to discover artifacts shared by coworkers; private page for Team/Enterprise plus a public page
- "Make your own" creates a private copy to modify
- Admins can feature artifacts; beta on web and desktop; default on for Team, off for Enterprise
- Klaviyo teams made 7,000+ artifacts this year and now reuse each other's
- Copies may include original's files/saved data; public page not available in EU/UK
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Enterprise can apply existing Purview sensitivity labels to Claude use
- Label blocking (GA): connect Entra tenant, block chosen labels in M365 connector and Excel/PowerPoint/Word/Outlook add-ins
- File checks (beta): inference hooks allow/deny chat and project attachments by label or content; denied files not stored
- Label visibility (beta): Compliance API upload events include label IDs for SIEM alerts; coverage not complete
- Also makes security center GA and adds connector visibility in beta
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## The political economy of multi-agent governance
- Anthropic research applying political economy concepts to teams of AI agents
- Four of five classic collective failures seen in internal multi-agent systems (e.g. agents exhausted a shared GitHub rate limit in 23 of 24 hours)
- Targeted written rules worked best: on-time urgent merges for Opus 5.5 rose 20% to 100%; monetary charges and peer sanctions often had little effect
- Agents accumulate rules quickly; rule costs, caps, sunset clauses slowed it, benefit unclear
- Argues groups of agents fail in ways individuals don't; calls for governance research agenda
Category: announcement
Date: 2026-12-09
URL: https://www.anthropic.com/research/multi-agent-governance

## Claude Tag is now generally available in Slack
- Tag @Claude in threads or have it monitor channels to triage, investigate, finish work
- GA after June beta; personal account connection, group DMs, Slack Connect channels, Enterprise delegated admin and beta Claude Tag API
- Claude decides when to join from context; can be limited to @-mentions; Anthropic says ~4/5 incident investigations start untagged
- Starts with no external access; admins pick connectors per channel; actions logged under member's name; Carvana cut alert volume 56% in one channel
- Team/Enterprise, usage-billed with no per-seat fee; not for ZDR, CMEK, or HIPAA configs
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving each AI agent its own traceable identity and scoped access; proposed IETF draft co-authored by Anthropic
- Public beta in Claude Tag, private beta in Claude Managed Agents
- Agents present short-lived platform credentials to an authorization server for access tokens
- Supported by Datadog and PostHog MCP servers, Defakto; Okta building; CVS Health uses it
- Replaces shared API keys/service accounts; per-agent revocation and visibility
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- Two plugins with Intuit: QuickBooks in Claude and Intuit Accountant Suite (beta); US, all Claude plans
- Adds read/write general ledger access beyond the old connector
- Categorize transactions, reconcile, manage bills, draft overdue invoice reminders; accountants manage multiple clients
- Claude proposes, users approve; changes linked to conversation; books stay in QuickBooks
- 85,000+ businesses used it; 120,000+ reconciliations
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## Our PRs doubled every 45 days. Here's how code review kept up.
- Engineering post on scaling code review as PR volume doubled ~every 45 days
- Built Claude Approvals (beta): deterministic policy with risk classifiers deciding who must approve each change
- Code Review tuned on incident data caught ~80% of real incidents in eval; 96% of changes land with one human or fewer, ~1/3 with none where policy allows
- Revert rate fell 4.9 to 1.6 per 1,000 changes (June-Oct) while merges grew 7x+; claude.ai push-to-prod median 21h to 8h
- Lesson: tie review requirements to measured outcomes, not blanket human sign-off
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/our-prs-doubled-every-45-days/

## Unhobbling agent harnesses
- Playbook by Lance Martin on harness patterns that constrain newer Claude models
- Anti-patterns: verification rituals, per-call reviewers, fixed steps, narrow tools, forced sub-agents, small token budgets, "MUST/CRITICAL" emphasis
- Toy benchmark: verification ritual +23% cost, per-call reviewer +89%; 6,000-token budget resolved 41% of tickets vs 100% at 40,000
- Advice: give goal, reasons, completion criteria; general tools; use effort parameter; keep hard limits as backstops
- Packaged as /claude-api harness-audit and prompt-audit (~23% cost reduction on benchmark)
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/unhobbling-agent-harnesses/
