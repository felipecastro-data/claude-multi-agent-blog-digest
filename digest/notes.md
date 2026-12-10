## Find and build on artifacts your coworkers share
- Explore is a beta page in Claude web/desktop apps for finding and building on artifacts (interactive dashboards, calculators)
- Team and Enterprise get a company-only Explore page; a public page exists but not in EU/UK; Enterprise off by default until owner enables
- "Make your own" creates a private copy to modify; creators control sharing via "Show on Explore"; Ultra users can claim public usernames
- Lets teams reuse colleagues' work; Klaviyo reports 7,000+ artifacts this year
- Caveat: copies may include original's files and saved data, so check before sharing
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Keep agents working while they wait for tools
- Async tools are GA in the Messages API and public beta in Claude Managed Agents
- Claude no longer blocks on tool results; the app signals a result is coming later and sends it when ready, chosen per call
- Example: write release notes while a 20-minute test suite runs
- Managed Agents: enabled at session creation; subagents keep working and Claude can respond to messages meanwhile
- Requires Claude Opus 4.8 or newer; on Bedrock, Google Cloud, Foundry only via Messages API
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Enterprise orgs can apply existing Purview sensitivity labels to Claude use
- Owners can block labels in the Microsoft 365 connector and Claude for Excel, PowerPoint, Word, Outlook
- Beta file checks via inference hooks let own data security tools allow/deny attached files; denied files are not stored or sent
- Compliance API Activity Feed upload events can include label IDs for SIEM alerting
- Coverage is partial; check documentation limitations
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## Claude Tag is now generally available in Slack
- Tag @Claude in Slack threads or have it monitor channels to triage, investigate, and complete tasks
- GA after June beta; adds personal connectors, group DMs, Slack Connect channels, delegated admin, and Claude Tag API (beta); 20,000+ orgs weekly
- Starts with no external access; admins control connectors per channel; sandboxed sessions, permission checker, audit logs
- Carvana cut alert volume in one channel by 56%
- No per-seat charge, usage-billed; Team and Enterprise only; not for ZDR, CMEK, or HIPAA configs
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving each AI agent its own identity and scoped access; proposed IETF draft co-authored by Anthropic
- Platform issues a short-lived credential; the system's authorization server exchanges it for an access token, replacing shared API keys
- Datadog, PostHog, Defakto support it; Okta building; CVS Health using it
- Public beta in Claude Tag, private beta in Claude Managed Agents
- Enables per-agent traceability, least privilege, and independent revocation
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- Intuit's QuickBooks in Claude plugin and Intuit Accountant Suite plugin (beta), US only
- Gives Claude read/write access to the general ledger: categorize transactions, reconcile, manage bills, draft overdue reminders
- Users approve changes before saving; each change links to the proposing conversation
- Accountant Suite manages all clients' books with firm standards
- Intuit reports 85,000+ businesses used it and 120,000+ reconciliations
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## Our PRs doubled every 45 days. Here's how code review kept up.
- Engineering post on keeping code review from bottlenecking as PRs doubled every ~45 days
- Claude Approvals: deterministic checks and classifiers (risk, scope) decide who must approve; reapproval only when intent changes
- Tuned against real outcomes (incidents, reverts); Code Review caught ~80% of real incidents in eval set
- 96% of changes landed with one human or fewer; about a third with none where policy allows; reverts fell 4.9 to 1.6 per 1,000 changes
- claude.ai median push-to-production fell from 21h to 8h
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/our-prs-doubled-every-45-days/

## Unhobbling agent harnesses
- Lance Martin post on harness anti-patterns: prescriptive scaffolding added for older model weaknesses that now constrains newer models
- Examples: verification rituals, per-step reviewers, mandatory sub-agents, tiny token budgets, "IMPORTANT/MUST" boosters
- Benchmark costs: reviewer per tool call +89% cost, mandated sub-agent +55%, ritual +23%, no accuracy gain; 6k token budget resolved 41% vs 100% at 40k
- Fixes: give goals, reasons, completion criteria; prefer general tools; use the effort parameter
- Audit commands: /doctor prompt-audit and /claude-api harness-audit (~23% cost cut on planted anti-patterns)
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/unhobbling-agent-harnesses/

## How Anthropic's engineers turn ideas into AI agents
- Forward deployed engineering playbook: five phases, 13 steps from prioritization to maintenance for enterprise agents
- Front-loads data access, environment setup, security review on day one; agree acceptance criteria before building
- Evals built from live production snapshots; SMEs review output rather than write tests; held-out set prevents overfitting
- "The build itself is rarely the long pole": access, scope, and sign-off take longer
- Repeatable process and reusable components carry over to later agents
Category: announcement
Date: 2026-12-07
URL: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents

## Containing AI agents with honeytokens
- Honeytokens are planted fake keys/secrets acting as refusal strings; when a model reads one, inference aborts the response
- Paired with inference hooks that check prompts before inference to catch scope or sandbox escapes
- Unlike traditional honeytokens, they halt the model on read rather than alert after use
- Replay of 1,753 Siren sessions: would have stopped ~93% of sandbox escapes, no false positives in-scope
- Open-source Rust implementation; Enterprise can define custom tokens; one layer, not a replacement for sandboxing
Category: announcement
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens
