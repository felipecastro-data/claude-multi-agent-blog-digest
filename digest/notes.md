## Giving defenders the advantage in the AI transition
- First in an Anthropic cybersecurity series by security lead Michael Moore; practical steps against AI-enabled attacks
- Claude Mythos Preview found/exploited zero-days in every major OS and browser in prerelease testing; access limited via Project Glasswing
- Models quickly turn published patches into exploits; recommends patching critical internet-facing flaws within 24 hours
- Six steps: reduce exposure, patch fast, phishing-resistant auth, cut standing access, deploy EDR with pre-agreed authority, collect logs
- Caveat: Anthropic safeguards can block legitimate security analysis, so test tools before an incident
Category: announcement
Date: 2026-12-11
URL: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

## Work has a new rhythm with Claude Duet
- Claude Duet is a proactive standalone work agent that monitors email/calendar, starts tasks unprompted, sends a daily brief
- Runs in its own cloud computer and browser, works while user is away
- Out of research preview, no waitlist; Pro, Max, Ultra, Team in 150+ countries (not EEA, UK, Switzerland)
- Asks for approval about a third less often; standing rules, Tasks tab, coordinates with Claude Code sessions
- Classifier checks key actions; payments and deletions still need approval
Category: feature update
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Find and build on artifacts your coworkers share
- New Explore page to find and reuse artifacts (interactive tools built by describing them to Claude)
- Team/Enterprise get a private Explore page; anyone can browse a public one
- "Make your own" copies an artifact for adjusting; beta on web and desktop, off by default on Enterprise
- Klaviyo teams made 7,000+ artifacts this year
- Copies may include original's files and data creator could see; public copies exclude saved data
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Keep agents working while they wait for tools
- Async tools GA in Claude Messages API and public beta in Claude Managed Agents
- Claude no longer blocks on every tool call; app can say a result arrives later
- Chosen call by call with existing tool definitions; enabled at session creation in Managed Agents
- Requires Claude Opus 4.8 or newer; Bedrock, Google-managed, Foundry support Messages API only
- Long builds, tests, and data analysis no longer stall the whole task
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Existing Purview sensitivity labels can now govern Claude use in Enterprise
- Owners can block labels in the Microsoft 365 connector and Claude for Excel, PowerPoint, Word, Outlook
- Beta file checks via inference hooks let org tools allow/deny attached files; denied files not stored
- Compliance API upload events can include label IDs; security center GA; connector configs viewable via APIs (beta)
- Controls don't cover every file or surface; review limitations
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## The political economy of multi-agent governance
- Anthropic research applying political economy to agent teams: commons, rule proliferation, coordination failure, info cascades, free riding
- Four seen internally; no clear free riding case
- Targeted, prescriptive directions worked best; written rules raised Opus 5.5 on-time urgent fixes 20% to 100%
- Assigned-owner conventions got Sonnet 5.5 to 100% exactly-once completion; charges/sanctions flopped; shared board caused herding
- Agents add rules faster than removing them; caps and sunset clauses help; data released
Category: announcement
Date: 2026-12-09
URL: https://www.anthropic.com/research/multi-agent-governance

## Claude Tag is now generally available in Slack
- Claude Tag lets teams @mention Claude in Slack or add it to channels for triage, investigation, follow-up
- GA after June beta; personal accounts, group DMs, Slack Connect support; Enterprise delegated admin and Tag API (beta)
- 20,000+ orgs weekly; about 4 in 5 incident investigations start without a tag; Carvana cut alert volume 56% in one channel
- Starts with no external access; admins control connectors per channel; service accounts with audit logs; usage-based billing, no per-seat fee
- Team and Enterprise only; not covered by BAA, so no PHI
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving each AI agent its own traceable identity and scoped access
- Supported in Claude Tag (public beta) and Managed Agents (private beta); Datadog and PostHog MCP servers added it; Okta building
- IETF draft co-authored by Anthropic, Defakto, Okta, OpenAI, Ping Identity
- Short-lived platform credentials replace shared API keys/service accounts
- Per-agent auditing and revocation; CVS Health uses it for Managed Agents to internal MCP servers
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- Two plugins with Intuit: QuickBooks in Claude (small business) and Intuit Accountant Suite (beta, accountants)
- Adds read/write general ledger access missing from the old connector
- Claude can categorize transactions, reconcile, manage bills, draft invoice reminders; user approval required before saving
- Each change has an ID linking to its conversation
- US only, all Claude plans via Claude Marketplace; features depend on QuickBooks plan
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## Our PRs doubled every 45 days. Here's how code review kept up.
- Anthropic engineering post on scaling code review as Claude Code/Claude app PRs doubled every ~45 days
- Built Claude Approvals (deterministic approval policy), tuned Code Review (~80% of real incidents caught in eval), and PR Steward for conflicts/tests
- Revert rate fell from 4.9 to 1.6 per 1,000 merges (June to October) while merges grew 7x+
- 96% of changes get one human reviewer or fewer; about a third none; claude.ai median time to production fell 21h to 8h
- Self-reported figures; Approvals and PR Steward still beta
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/our-prs-doubled-every-45-days/
