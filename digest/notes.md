## Find and build on artifacts your coworkers share
- Explore is a new Claude page to find and reuse artifacts (interactive tools like dashboards, calculators)
- Team/Enterprise get a private company Explore page; a public page is also available
- "Make your own" creates a private editable copy; admins can feature artifacts
- Klaviyo teams made 7,000+ artifacts this year; avoids rebuilding existing tools
- Beta on web/desktop, off by default on Enterprise; copies may include files/saved data; public page not in EU/UK
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Giving defenders the advantage in the AI transition
- First in a series by Cybersecurity Lead Michael Moore on defending against AI-enabled attacks
- AI can find and exploit flaws fast; Mythos Preview access limited via Project Glasswing to give defenders a head start
- Advice: patch critical internet-facing flaws within 24h, phishing-resistant auth, cut standing access, deploy EDR, collect AI-analyzable logs
- Exploited vulnerabilities were 31% of breaches in Verizon's report, up from 20%
- Anthropic expects AI to favor defenders over time
Category: announcement
Date: 2026-12-11
URL: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

## Work has a new rhythm with Claude Duet
- Claude Duet is a proactive work agent (standalone app) that checks email/calendar and starts tasks unprompted
- Out of research preview, no waitlist, 150+ countries, on Pro, Max, Ultra, Team
- Completes more steps itself, check-ins about a third less often, can coordinate Claude Code sessions, browser viewable
- Classifier checks key actions against user intent; history deletable, memory resettable
- Handles morning briefs, urgent flagging, meeting prep
Category: feature update
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Keep agents working while they wait for tools
- Async tools: GA in Messages API, public beta in Claude Managed Agents
- App can tell Claude a tool result is pending; Claude continues other work and gets the result later
- Requires Claude Opus 4.8 or newer
- Long steps (e.g. 20-minute test suite) no longer block the task
- In Managed Agents, enabled at session creation; subagents keep working and can respond to users
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Enterprise can apply existing Purview sensitivity labels to Claude use
- Owners can block labels in the Microsoft 365 connector and Claude for Excel, PowerPoint, Word, Outlook (GA)
- Inference hooks allow/deny attached files by label (beta); Compliance API upload events include label IDs (beta)
- Blocking does not change M365 access; coverage not all files/surfaces
- Security center now GA for Enterprise; connector visibility via Admin/Compliance APIs in beta
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## The political economy of multi-agent governance
- Anthropic research applying political economy to teams of AI agents
- Examines five collective failures: overuse of shared resources, rule pile-up, collisions, information cascades, free riding; four seen internally
- Targeted prescriptive instructions (usage rules, assigned owners) worked best; incentives like charges and peer sanctions often flopped
- Rule caps, sunset clauses, costly rule-writing slowed rule buildup; limiting board posts reduced herding
- Data shared for outside research
Category: announcement
Date: 2026-12-09
URL: https://www.anthropic.com/research/multi-agent-governance

## Claude Tag is now generally available in Slack
- Tag @Claude in Slack threads or have it monitor channels to triage, investigate, finish work
- GA after June beta; personal account connection, group DMs, Slack Connect channels
- Enterprise gets delegated admin and a beta API
- Carvana saw alert volume in a channel drop 56%
- Team/Enterprise, usage-billed; admin-controlled connectors, audit logs, permission checker; not for ZDR, CMEK, HIPAA orgs
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving each AI agent its own traceable identity and scoped access
- Supported in Claude Tag (public beta) and Managed Agents (private beta)
- Short-lived credentials replace shared API keys/service accounts
- Datadog, PostHog (MCP servers), Defakto support it; Okta building; CVS Health uses it
- Proposed IETF draft co-authored by Anthropic, Defakto, Okta, OpenAI, Ping Identity
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- Intuit's QuickBooks in Claude plugin for small businesses; Accountant Suite plugin (beta, US) for accountants
- Claude sorts transactions, reconciles, handles bills, drafts payment reminders
- Read/write access to the general ledger, a first for Intuit with an AI partner
- Nothing saved until user approves; changes tied to conversation
- 120,000+ reconciliations done; available on all Claude plans in the US
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## Our PRs doubled every 45 days. Here's how code review kept up.
- Engineering post on keeping code review working as PR volume doubled about every 45 days
- Built Claude Approvals (beta; decides 0/1/2 human reviewers), Code Review (caught ~80% of real incidents in evals), PR Steward (beta; fixes conflicts/tests, never merges)
- Revert rate fell from 4.9 to 1.6 per 1,000 merges (June-Oct) while merges grew over 7x
- 96% of changes land with one human or fewer; about a third with none where policy allows
- Daily outcome checks update classifiers; claude.ai web approval wait fell from 5h to 2h
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/our-prs-doubled-every-45-days/
