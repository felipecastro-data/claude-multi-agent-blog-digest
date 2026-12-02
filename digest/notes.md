## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) now in public beta after private beta with 100+ customers
- Detects sophisticated misuse without Anthropic or cloud providers retaining customer data (works with ZDR)
- Adds cross-request pattern monitoring; flagged activity creates a Safety Case without inputs/outputs
- Customers keep data in own cloud storage (S3, GCS); not used for training
- Available on Claude Platform, Platform on AWS, Bedrock, Google Cloud; Microsoft Foundry coming
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## Claude projects are now in beta on Team and Enterprise plans
- New projects have a coordinator chat that spawns threads for parallel tasks (research, docs, code)
- Threads inherit project instructions; cloud threads also use project memory
- Older projects become "classic projects"; upgrade optional, creator only
- Team orgs get it on by default Dec 9 unless Owner opts out; Enterprise off until enabled; HIPAA/ZDR ineligible
- Consumes plan limits faster than single chats; pricing unchanged
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Verified US public sector security teams can use Claude Mythos 5.2, Opus 5.5, Sonnet 5.5 via Bedrock in AWS GovCloud (US)
- First Mythos availability in GovCloud and first region for ITAR-subject Mythos workloads
- Access via Anthropic's Cyber Verification Program; not all applicants qualify
- Mythos 5.2 finds, reproduces and fixes more vulnerabilities, including exploit chains
- Earlier participants reported 129,000+ verified vulnerabilities (Apr-Jul 2026); validation is the new bottleneck
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Engineering post on moving the Messages API from Python to Rust across the full request path
- Live Python API used as reference; production traffic shadowed and outputs compared
- Differences grouped by "fingerprint" without reading customer text; agents proposed fixes, engineers reviewed
- Results: about 70% less CPU per request, about 20% lower median time to first token, no downtime
- Lesson: with AI-written code, verification is the bottleneck; production can serve as the verifier
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- "Install as app" (beta) turns a Claude artifact into a desktop app with its own icon and window
- Apps are shareable, auto-update when the artifact is edited, can use Claude and connectors (counts toward usage limits)
- Three permission tiers: browser-level default, app permissions, full computer access; reset after each update
- Open on all plans; not for HIPAA-ready orgs or hybrid deployments; Enterprise admins must enable
- Requires internet and sign-in
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app

## MCP servers can now ship skills, run tasks, and more with Claude
- Skills over MCP in public beta in Claude and Claude Code; servers publish guidance loaded only when relevant
- Tasks (background long-running jobs) and Elicitation (ask user confirmation) GA for Pro, Max, Ultra; rolling out to Team/Enterprise
- File Uploads coming soon: send PDFs, spreadsheets, images to servers without using context window
- Servers can handle longer, higher-stakes work with more user control
- Features are part of open MCP spec, so other clients can support them
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

## KPMG's Todd Lohr on AI when your data is also your clients' data
- Interview with Todd Lohr, KPMG US Vice Chair and Head of Client Technology & Innovation
- KPMG integrated Claude into Digital Gateway tax platform ("Digital Gateway Powered by Claude")
- KPMG had early look at Enterprise Frontier Safeguards (public beta, ZDR-compatible)
- Regulated firms can keep client data in controlled cloud while using frontier models
- Takeaway: adopt and secure AI at the same time; waiting is unlikely to work
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/kpmg-todd-lohr-on-ai-when-your-data-is-also-your-clients-data

## The enterprise guide to securing coding agents
- Security guide for leaders on bounding risks of Claude Code at scale (Team/Enterprise)
- Covers six evaluation questions and four risks: leaked credentials, unvetted dependencies, exfiltration, prompt injection
- Recommends layered defenses: model-level judgment plus permission rules, hooks, sandboxing, managed settings
- New: auto mode is now default starting mode for interactive sessions on every plan; headless, Agent SDK, HIPAA stay manual
- Suggests two-week pilot on a low-sensitivity repo with constant policy
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents

## Introducing Claude Ship
- Beta product that reviews PRs, fixes them, and decides which are ready to merge per team policy
- Combines Code Review (GA) with PR Steward (fixes failing checks/conflicts) and Claude Approvals (policy file in repo)
- Run `/ship` in Claude Code; admins enable per repo, set review depth (Quick/Standard/Deep) and spend caps
- Approvals can start observe-only before enforced by branch protection
- Team/Enterprise, GitHub only, token-billed; not for ZDR, HIPAA, or customer-managed keys
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/introducing-claude-ship

## Linked billing on the Claude Platform
- Beta lets third-party platforms bill customers' Claude API usage without sharing API keys
- Customers link their org via hosted flow, approve each platform, set spend limits, unlink anytime
- No key handling for platforms (no storing/rotating); Anthropic handles approval and billing
- Platforms see usage by customer and choose per request who pays
- Trade-off: requests run in the platform's org, so customer IP allowlists, encryption keys, retention settings don't apply
Category: feature update
Date: 2026-11-17
URL: https://claude.com/resources/articles/linked-billing-on-claude-platform
