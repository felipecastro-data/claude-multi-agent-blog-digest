## How the Claude Code team uses Artifacts
- Claude Code team explains how they use artifacts (docs, dashboards, prototypes, small tools).
- Ephemeral artifacts serve short-term needs (meeting briefs) and are discarded.
- Living artifacts (trackers, dashboards) stay current via live connector data, stored data (100MB default cap), and scheduled tasks; each update is a new version at the same URL.
- Worthwhile parts of ephemeral work (prompt, layout) get saved; one became a reusable skill.
- Asking how long an artifact stays relevant avoids stale, unowned dashboards.
Category: announcement
Date: 2026-12-16
URL: https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts

## Rethinking Claude Code best practices
- Playbook by Lydia Hallie for long-running, low-supervision Claude Code sessions; best practices shift from prompt wording to setup (model, harness, environment).
- Trim outdated CLAUDE.md emphasis (IMPORTANT/MUST); use `/doctor prompt-audit`; turn hard rules into deny rules, hooks, or CI checks.
- Auto mode is the default permission mode (classifier approves/blocks); deny rules are checked first; `/sandbox` enforces OS-level limits (not a full security boundary).
- Write acceptance tests first, add a `verify` skill, and use a Stop hook (exit 2 sends failures back to Claude).
- Cited study: ~14% of testers caught a planted dangerous command vs 89% blocked by auto mode; still review high-risk changes.
Category: announcement
Date: 2026-12-16
URL: https://claude.dev/blog/rethinking-claude-code-best-practices/

## Let users sign up and connect to your plugin with their Claude account
- Beta "Sign in with Claude" lets users create accounts or log in to supported plugins with their Claude account.
- Developers add it to their plugin's MCP server and their own app or login page.
- About 20+ plugins already support it (Sentry, Vercel, Zapier, etc.); HubSpot and Plaud coming soon.
- Reduces sign-up drop-off for developers; one less login for users; no added credits or usage change.
- Available on Free, Pro, Max, Ultra, and Team; works with admin auto-connect for Team/Enterprise.
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/connect-plugins-with-claude-account

## Advancing Claude for Microsoft 365
- Claude add-ins for Outlook, Excel, Word, and PowerPoint get updates.
- Outlook now generally available on all paid plans: email catch-up, draft replies, saved writing-style feedback, recurring meetings.
- Word redlining redesigned: all tracked changes listed in one place with expanded sidebar (helps legal review).
- PowerPoint follows company templates better, picks better charts, works on multiple slides.
- Enterprise controls: Compliance API/OpenTelemetry review, customer-managed keys, Purview sensitivity-label blocking, Enterprise Admin Console (beta).
Category: feature update
Date: 2026-12-16
URL: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise

## Making Claude Science easier to use and share
- Claude Science (research tool: database search, long analyses, GPU jobs on own clusters, figures with code) moves from standalone app into Claude web and desktop.
- Team/Enterprise users can share work and monitor long-running analyses from other computers or mobile.
- Standalone app available until Dec 16, 2026 (Pro/Max/Ultra/Team) and Jan 8, 2027 (Enterprise); migrate via claude.ai/move-claude-science and reconnect lab machines.
- Beta, included in paid plans at no added cost.
- Life Sciences Verification Program available for biology research orgs.
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/claude-science-easier-to-use-and-share

## Bringing Salesforce into Claude
- Salesforce plugin built with Salesforce, with 37 skills (account research, call prep, pipeline review, CRM updates).
- Now generally available on Team and Enterprise; admins connect once and choose access groups.
- Claude respects each seller's Salesforce permissions and asks approval before writing changes.
- Sends daily briefs, drafts follow-ups; 14,000 Salesforce sellers use it (GitLab, Siemens, Legora).
- No training on customer data by default on Team/Enterprise.
Category: feature update
Date: 2026-12-15
URL: https://claude.com/resources/articles/salesforce-in-claude

## Introducing a model router for Claude Enterprise
- Beta "Auto" model router: becomes default in model picker, choosing Haiku 5.5, Sonnet 5.5, or Opus 5.5 plus effort level from each chat's first message.
- Admins enable org-wide or per custom role; overrides existing model/effort limits; new Analytics page tracks usage and spend.
- Unavailable for Efficient mode members, zero data retention, and HIPAA-ready setups.
- Haiku for simple, Sonnet for everyday, Opus for multi-step/high-stakes; chats mostly stay on one model for prompt cache.
- Anthropic testing found roughly cost neutral overall; varies by org.
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/auto-model-router

## Introducing the reseller program for the Claude Partner Network
- New reseller program: local partners sell Claude and own the commercial relationship.
- Launched in Japan and Korea with nine partners (Classmethod, NEC, Samsung SDS, LG CNS, etc.).
- One agreement and one bill in local currency; can resell Claude on Amazon Bedrock.
- Partner staff can earn certification via Anthropic Partner Academy.
- More partners/countries planned; $100 million committed to training, support, and marketing.
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/introducing-reseller-program

## Don't let infrastructure slow down your agent build
- Guide by Alexander Bricken on infrastructure needed to take custom Claude agents to production.
- Delays stem from data, access, and infrastructure; 14 of 15 forward deployed engineers said needed infrastructure wasn't ready at start.
- Seven-part stack: backend access/capacity, test case schema, MCP gateway, agent runtime, observability, eval harness, release CI/CD.
- Request dependencies in week one; assign ownership across agent, system-owner, and security/governance teams.
- Prototypes and single-call tasks may not need the full stack.
Category: announcement
Date: 2026-12-14
URL: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build

## Make your own phone widgets with Claude
- Claude can build custom Home Screen widgets for iPhone, iPad, and Android from a description; beta on Pro, Max, Ultra.
- Widgets can pull from one connected app or approved sites and use Claude itself (e.g., meeting summaries).
- Refresh every ~15-60 minutes; pause if Claude app unopened for 7 days; Android adds scrolling lists, input, wallpaper matching.
- Limits: beta quality, no sharing yet, most health/finance connectors unsupported, counts toward usage limits.
- Requires updated app and iOS 26.4+ or Android 12+.
Category: feature update
Date: 2026-12-14
URL: https://claude.com/resources/articles/make-widgets
