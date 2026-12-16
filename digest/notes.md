## Making Claude Science easier to use and share
- Claude Science is a beta research tool on paid plans at no extra cost: searches scientific databases, runs long analyses and GPU jobs, makes reproducible figures
- Moves from standalone app into Claude on web and desktop
- Team and Enterprise members can share work with colleagues
- Long-running analyses can be checked from another computer or mobile app; figures include their code
- Standalone app available until Dec 16, 2026 (Pro/Max/Ultra/Team) or Jan 8, 2027 (Enterprise); existing work must be moved manually
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/claude-science-easier-to-use-and-share

## Bringing Salesforce into Claude
- Plugin built with Salesforce brings accounts, opportunities, and pipeline into Claude under existing Salesforce permissions; 37 skills for account executives
- Generally available on Team and Enterprise; includes Salesforce and Slack connectors
- Workflows: morning briefs, call prep, deal scoring, close plans, follow-ups, pipeline dashboards
- Writes to Salesforce only after seller approval; Salesforce stays system of record
- Admins request access via AgentExchange; GitLab, Siemens, Legora deployed it
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/salesforce-in-claude

## Introducing a model router for Claude Enterprise
- Beta "Auto" router for Claude Enterprise; admins enable it and it becomes the model picker default
- Reads first message of a new chat and picks Haiku 5.5, Sonnet 5.5, or Opus 5.5 plus effort level; chat stays on that model
- No extra router fee; billed at chosen model's rate; roughly cost neutral in Anthropic testing
- New Analytics page for admins to track Auto usage and spend
- Not available for some configs (zero data retention, HIPAA-ready)
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/auto-model-router

## Introducing the reseller program for the Claude Partner Network
- Resellers sell Claude and hold the commercial relationship with customers
- Launches in Japan and Korea with nine partners incl. Classmethod, NEC, Samsung SDS, LG CNS
- Partners get training, certification, technical support, single contract/invoice in local currency; can resell via Amazon Bedrock
- More partners and countries planned in coming months
- Anthropic committed $100M to partner training, support, and shared marketing
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/introducing-reseller-program

## Don't let infrastructure slow down your agent build
- Best-practices article on infrastructure needed to get enterprise agents into production
- 14 of 15 forward deployed engineers said required infrastructure wasn't ready at project start
- Recommended 7-part stack: backend API access, test case schema/data intake, MCP gateway, agent runtime, observability, eval harness, release CI/CD
- Delays come from dependencies on other teams; request data access, APIs, expert test cases in week one
- Skip full stack for prototypes, tool-less single calls, static-document agents
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build

## Make your own phone widgets with Claude
- Claude can build custom Home Screen widgets on iPhone, iPad, and Android; beta on Pro, Max, Ultra
- Describe the widget; it can pull data from one connected app or approved websites
- Refreshes about every 15-60 minutes even with app closed; Android adds scrolling lists, typing, wallpaper matching
- Limits: pauses after 7 days without opening app; counts toward usage limits; no sharing; most health/finance connectors unsupported
- Requires iOS 26.4+ or Android 12+
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/make-widgets

## Giving defenders the advantage in the AI transition
- First in a series by Anthropic cybersecurity lead Michael Moore on defending against AI-enabled attacks
- Claude Mythos Preview found zero-days in every major OS and browser in prerelease testing; access was limited to give defenders a head start
- Actions: reduce internet exposure, patch internet-facing systems within 24 hours, phishing-resistant auth, cut standing access, deploy EDR, collect AI-analyzable logs
- Exploited vulnerabilities are 31% of breaches, up from 20% (Verizon)
- Argues "AI will favor defense" long term
Category: announcement
Date: 2026-12-11
URL: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

## Work has a new rhythm with Claude Duet
- Claude Duet is a standalone AI work agent that monitors email, calendar, and other tools and starts tasks unprompted
- Out of research preview; waitlist lifted; 150+ countries on Pro, Max, Ultra, Team
- Completes more steps itself, about a third fewer check-ins, works with Claude Code, runs its own cloud browser
- Classifier checks key actions; payments and deletions need approval; users can delete history or reset memory
- Handles meeting prep, follow-ups, status tracking
Category: announcement
Date: 2026-12-10
URL: https://claude.com/resources/articles/claude-duet-waitlist-lifted

## Keep agents working while they wait for tools
- Async tools are generally available in the Messages API and in Claude Managed Agents (public beta)
- Apps can tell Claude a tool result is coming later so it continues other work instead of blocking
- Example: write release notes while a 20-minute test suite runs, then review failures
- Helps with builds, tests, dataset analysis, document searches
- Requires Claude Opus 4.8 or newer; availability varies by platform
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/async-tools

## Find and build on artifacts your coworkers share
- Explore is a page in Claude for finding and reusing shared artifacts (dashboards, calculators, etc.)
- Team and Enterprise get their own Explore page; anyone can browse a public one; beta on web and desktop
- Users can make a private copy and tailor it
- Klaviyo teams made 7,000+ artifacts this year
- Caveats: copies may include original's files and saved data; public page not available in EU/UK
Category: feature update
Date: 2026-12-09
URL: https://claude.com/resources/articles/explore-artifacts
