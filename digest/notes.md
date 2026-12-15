## Introducing the reseller program for the Claude Partner Network
- Reseller program in Claude Partner Network; resellers sell Claude and manage the commercial relationship
- Launched in Japan and Korea with nine initial partners
- Local currency, one contract and invoice; also resellable via Amazon Bedrock
- Training, Partner Academy certification, technical support; $100M committed to partner enablement
- More partners and countries planned in coming months
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/introducing-reseller-program

## Introducing a model router for Claude Enterprise
- Beta "Auto" router picks model and effort per chat for Claude Enterprise
- Admin opt-in; Auto becomes the default in the model picker
- Routes among Haiku 5.5 (simple), Sonnet 5.5 (everyday), Opus 5.5 (complex/high-stakes)
- Cost roughly neutral in Anthropic testing; new Analytics page tracks usage and spend
- Unavailable for Efficient mode, ZDR, HIPAA-ready, or customer-managed key orgs
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/auto-model-router

## Don't let infrastructure slow down your agent build
- Best-practices piece (Alexander Bricken) on infrastructure needed before enterprise agents reach production
- Seven components: backend access, test case schema/data intake, MCP gateway, agent runtime, observability, eval harness, release CI/CD
- Delays mostly come from data access, APIs, and approvals, not agent logic
- 14 of 15 surveyed forward deployed engineers said infrastructure was not ready at start
- Advice: request dependencies in week one
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build

## Make your own phone widgets with Claude
- Claude can build custom Home Screen widgets on iPhone, iPad, and Android (beta)
- Available on Pro, Max, and Ultra plans
- Describe what you want; pulls data from one connected app; refreshes about every 15-60 minutes
- Needs iOS 26.4+ or Android 12+; no sharing yet; most health/finance connectors unsupported
- Widget activity counts toward plan usage limits
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/make-widgets

## Giving defenders the advantage in the AI transition
- First in a series by Michael Moore on steps security teams can take against AI-enabled attacks
- Claude Mythos Preview found and exploited zero-days in every major OS and browser; access limited via Project Glasswing
- Six recommended steps, incl. reduce internet exposure, patch critical flaws within 24 hours, phishing-resistant auth
- Exploited vulnerabilities are 31% of breaches (up from 20%) per Verizon
- Anthropic forecasts AI will favor defense long term
Category: announcement
Date: 2026-12-11
URL: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

## Work has a new rhythm with Claude Duet
- Claude Duet, a proactive work agent, is out of research preview (waitlist lifted)
- Monitors connected tools (email, calendar) and starts tasks unprompted
- Asks approval about a third less often; adds recommendations, standing rules, Tasks tab, browser visibility, messaging Claude Code sessions
- Classifier checks important actions; users can delete history or reset memory
- iOS, Android, Mac, web for Pro/Max/Ultra/Team in 150+ countries; not EEA, UK, Switzerland
Category: feature update
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Keep agents working while they wait for tools
- Async tools: Claude continues other work while slow tool calls run
- GA in Messages API; public beta in Claude Managed Agents
- App flags a result as arriving later; developer chooses which calls are async
- Example: keep drafting release notes while a long test suite runs
- Requires Opus 4.8 or newer; Bedrock and Foundry are Messages API only
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Find and build on artifacts your coworkers share
- Explore page lets people find and reuse artifacts (dashboards, calculators) in Claude
- Team and Enterprise get their own Explore page; public version viewable by anyone
- "Make your own" creates a private editable copy; admins can feature artifacts
- Beta on web and desktop; on by default for Team, off by default for Enterprise
- Copies may include original files and data the copier can see; check before sharing
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts

## Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
- Purview sensitivity labels now apply to Claude use in Claude Enterprise
- Owners can block labels in the M365 connector and Claude for Excel, PowerPoint, Word, Outlook
- Beta inference-hook file checks allow/deny chat and project attachments; denied files are not stored
- Compliance API includes label IDs on upload events for SIEM alerting
- Limitations: depends on labels Microsoft reports; not all files or surfaces covered
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

## The political economy of multi-agent governance
- Anthropic research (Hall, Wang, Zou, McCain, Ganguli) applying political economy to groups of AI agents
- Examines five collective failures: resource overuse, rule proliferation, coordination failure, information cascades, free riding
- Clear prescriptive rules worked best (urgent on-time merges 20% to 100% with Opus 5.5); fees and peer sanctions mostly failed
- Shared message boards caused herding; limiting posts to private signals helped
- Data released; calls for broader research agenda
Category: announcement
Date: 2026-12-09
URL: https://www.anthropic.com/research/multi-agent-governance
