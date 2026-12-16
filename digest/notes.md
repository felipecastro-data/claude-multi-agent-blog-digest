## Introducing the reseller program for the Claude Partner Network
- Reseller program lets partners sell Claude and hold the commercial relationship; services partners help deploy.
- Launches in Japan and Korea with nine partners (NEC, NRI, Samsung SDS, LG CNS and others).
- Local-currency invoicing under a single contract; resale on Amazon Bedrock supported.
- Partners get certification, training, and technical support.
- More countries/partners planned; $100M committed to training, support, and marketing.
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/introducing-reseller-program

## How the Claude Code team uses Artifacts
- Claude Code team explains how it uses Claude Artifacts (docs, dashboards, prototypes, small tools).
- Splits artifacts into ephemeral (single moment) and living (ongoing work).
- Living artifacts get an owner or scheduled task plus live connector data; same URL on update, 100MB default storage.
- Save reusable prompts/layouts from ephemeral work, e.g. as a skill.
- Helps teams avoid stale or piled-up artifacts.
Category: announcement
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## Rethinking Claude Code best practices
- Playbook by Lydia Hallie for long-running, mostly unsupervised Claude Code sessions.
- Best practice shifts from prompt wording to setup; audit CLAUDE.md with /doctor prompt-audit since heavy emphasis can hurt newer models.
- Auto mode is default (classifier approves/blocks); deny rules run first; sandbox adds OS-level limits.
- Stop hooks (exit code 2) force fixing failing tests; CI, CODEOWNERS and fresh-context reviewer (REVIEW.md) gate merges.
- Deterministic controls replace human checks, but are not guarantees; risky changes still need human review.
Category: announcement
Date: 2026-12-16
URL: https://claude.dev/blog/rethinking-claude-code-best-practices/

## Let users sign up and connect to your plugin with their Claude account
- Beta "Sign in with Claude" option for plugins, removing the need for a separate login.
- Developers add it via the plugin's MCP server, own app or site; eligible orgs can link billing on Claude Platform.
- Reduces sign-up drop-off and eases connecting existing accounts.
- Supported plugins include Airtable, Zapier, Vercel, monday.com; HubSpot and Plaud coming soon.
- Available on Free, Pro, Max, Ultra, Team; covers login only, not Claude credits or usage.
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/connect-plugins-with-claude-account

## Advancing Claude for Microsoft 365
- Claude for Outlook now generally available on all paid plans, joining Excel, PowerPoint, Word add-ins.
- Outlook learns from draft feedback and supports recurring meetings; Word shows tracked changes in one list with sidebar.
- PowerPoint follows company templates better, picks better charts, builds multiple slides at once.
- Enterprise security: Compliance API, OpenTelemetry streaming, customer-managed keys, Purview sensitivity label blocking.
- Admins install via Microsoft 365 admin center; beta Enterprise Admin Console for some cloud platforms.
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise

## Making Claude Science easier to use and share
- Claude Science (research tool for database search, long analyses, GPU jobs, figures with code) moves from standalone app into Claude web and desktop.
- Team and Enterprise users can share work and monitor long analyses from other computers or mobile.
- Existing app work must be migrated at claude.ai/move-claude-science.
- Standalone app available until Dec 16, 2026 (Pro/Max/Ultra/Team) and Jan 8, 2027 (Enterprise).
- Beta, included in paid plans at no added cost; owners enable it in org settings.
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/claude-science-easier-to-use-and-share

## Bringing Salesforce into Claude
- Plugin built with Salesforce brings accounts, opportunities, pipeline into Claude under existing permissions; 37 skills.
- Now generally available on Team and Enterprise; adds Salesforce and Slack connectors.
- Setup skill builds a role-tailored Artifact; features daily brief, meeting prep, deal scoring, follow-up drafts, dashboards.
- Sellers approve changes before write-back to Salesforce.
- Reduces admin work; Anthropic says 14,000 Salesforce sellers use it.
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/salesforce-in-claude

## Introducing a model router for Claude Enterprise
- Beta Auto router picks model and effort per chat among Haiku 5.5, Sonnet 5.5, Opus 5.5.
- Admin opt-in; Auto becomes default in model picker and routes based on the first message.
- Roughly cost neutral in Anthropic testing; no extra charge; new Analytics page shows usage and spend.
- Overrides existing per-model limits.
- Unavailable for Efficient mode members and orgs with zero data retention, HIPAA-ready configs, or customer-managed keys.
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/auto-model-router

## Don't let infrastructure slow down your agent build
- Best-practices article by Alexander Bricken on infrastructure needed before production agents.
- Argues delays come from data, access, and infrastructure, not the agent itself.
- Seven-component stack: backend access, test schema, MCP gateway, agent runtime, observability, eval harness, release CI/CD.
- Includes week-one request table and readiness questions.
- Requesting dependencies early avoids months of delay; prototypes may not need the full stack.
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build

## Make your own phone widgets with Claude
- Claude builds custom Home Screen widgets for iPhone, iPad, and Android from prompts; beta on Pro, Max, Ultra.
- Widgets use data from one connected app or approved sites; refresh about every 15-60 minutes even when app is closed.
- Android adds scrolling lists, typing in widgets, wallpaper matching.
- Needs iOS 26.4+ or Android 12+; no sharing yet; most health/finance connectors unsupported; counts toward usage limits.
- Updates pause if app unopened for seven days.
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/make-widgets
