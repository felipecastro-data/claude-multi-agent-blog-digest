## Giving defenders the advantage in the AI transition
- Anthropic security article (Michael Moore), first in a series, on steps security teams can take now against AI-enabled attacks
- Claude Mythos Preview found/exploited zero-days in major OSes and browsers in testing; access limited via Project Glasswing
- Six actions: reduce internet exposure, patch internet-facing systems within 24h, phishing-resistant auth, cut standing access, deploy EDR with pre-agreed response authority, log enough to investigate
- Exploited vulnerabilities are 31% of breaches, up from 20% (Verizon)
- Long-term outlook: "AI will favor defense", but defenders must close known gaps now
Category: announcement
Date: 2026-12-11
URL: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

## Work has a new rhythm with Claude Duet
- Claude Duet, a proactive work agent, is out of research preview; monitors email/calendar, acts unprompted in its own cloud computer and browser
- Asks for approval about a third less often on email, calendar, docs; includes a recommendation when it asks
- New: standing rules, Claude Code session/project connections, browser view, Tasks tab
- Classifier checks key actions; payments and deletions still need approval; users can reset memory or delete history
- On iOS, Android, Mac, web for Pro, Max, Ultra, Team in 150+ countries (not EEA, UK, Switzerland); Enterprise private beta on request
Category: feature update
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Find and build on artifacts your coworkers share
- Explore page at claude.ai/explore to discover artifacts (interactive tools like dashboards, calculators); company-specific page for Team/Enterprise plus a public version
- "Make your own" creates a private copy of a coworker's artifact to modify
- Admins can feature artifacts; Ultra users can make profiles public with a username
- Caveat: copies may include original files and saved data; review access before connecting accounts
- Beta on web and desktop; on by default for Team, off for Enterprise until enabled; public page not in EU/UK
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Keep agents working while they wait for tools
- Async tools let an app tell Claude a tool result will arrive later so it continues other work
- GA in the Messages API; public beta in Claude Managed Agents; requires Claude Opus 4.8 or newer
- On Bedrock, Google Cloud, and Microsoft Foundry, Messages API only
- In Managed Agents, Claude and subagents can respond to new user messages while tools run
- Cuts idle time on builds, test runs, big data analysis; existing tool definitions are kept
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Enterprise owners can apply existing Purview labels to Claude usage
- Label blocking (GA) in the Microsoft 365 connector and Claude for Excel, PowerPoint, Word, Outlook; doesn't cover all files or surfaces
- Beta: inference-hook file checks for chat/project attachments; label IDs in Compliance API upload events for SIEM alerts
- Security center now GA for Enterprise; connector configuration visibility in beta via Admin and Compliance APIs
- Extends existing classification rules to Claude; review documented limitations
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## The political economy of multi-agent governance
- Anthropic research applying political economy to teams of AI agents; examines five classic collective failures, four seen in internal systems
- Reproduced overused shared API limits, duplicate work, and false info spreading among agents
- Prescriptive rules (owners, explicit instructions) worked best; money charges and peer sanctions mostly failed; rule accumulation grew fast, slowed by caps, sunset clauses, costly rule-writing
- Message boards caused herding around wrong beliefs; limiting posts to raw evidence helped
- Groups of agents can fail without malicious agents; calls for a research agenda on governance
Category: announcement
Date: 2026-12-09
URL: https://www.anthropic.com/research/multi-agent-governance

## Claude Tag is now generally available in Slack
- Claude Tag is the Claude agent for Slack: tag @Claude in threads or invite it to channels for triage and investigations
- GA on Team and Enterprise; since June beta added personal account connections, group DMs, Slack Connect support
- Enterprise gets delegated admin and Claude Tag API (beta)
- 20,000+ orgs weekly; Carvana saw alert volume drop 56%
- Not available with zero data retention, customer-managed keys, or HIPAA configs; no BAA
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving each agent a traceable identity with least-privilege access
- Replaces shared API keys/service accounts with short-lived per-agent credentials exchanged for access tokens
- Accepted by MCP servers incl. Datadog and PostHog; Defakto supports, Okta building, CVS Health uses it
- Lets security teams trace and revoke individual agents
- Public beta in Claude Tag, private beta in Managed Agents; IETF draft co-authored by Anthropic, Defakto, Okta, OpenAI, Ping Identity
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- QuickBooks in Claude and Intuit Accountant Suite plugin, built with Intuit (beta, U.S. only)
- Adds read/write general ledger access; Claude can categorize transactions, reconcile, manage bills, draft invoice reminders
- Nothing saved until user approves; each change links to its conversation
- Accountants can manage multiple clients' books in one place
- Available on all Claude plans in the U.S. via Claude Marketplace; 85,000+ businesses used it
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## Our PRs doubled every 45 days. Here's how code review kept up.
- Engineering post: PRs for Claude Code and Claude apps doubled ~every 45 days; merged changes/week up 12x in 23 weeks
- Built Claude Approvals, a deterministic system that runs checks and sets required approvers; risk classifiers trained on outcomes (incidents, reverts)
- Low-risk changes need one or no human; billing, user data, security, auth still need two; 96% of changes landed with one human or fewer
- Reverts fell from 4.9 to 1.6 per 1,000 changes; claude.ai median push-to-production fell from 21h to 8h
- Lesson: an AI reviewer alone wasn't enough; needed outcome-based policies and continuous monitoring
Category: announcement
Date: 2026-12-08
URL: https://claude.dev/blog/our-prs-doubled-every-45-days/
