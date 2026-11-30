## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) is misuse detection that works with zero data retention
- Moves from private beta (100+ customers) to public beta
- Monitors patterns across many requests; creates Safety Cases (no inputs/outputs) for review
- Data stays in customer cloud storage; no human review, never used for training
- Available on Claude Platform, AWS (incl. Bedrock), Google Cloud; Microsoft Foundry coming
Category: feature update
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## Claude projects are now in beta on Team and Enterprise plans
- Each project has a coordinator chat that splits work into parallel threads
- Uses project instructions and memory; cloud threads keep running when laptop closed
- Existing projects become "classic projects"
- Team: default on from Dec 9 unless Owner opts out; Enterprise off until enabled; HIPAA/ZDR not eligible
- Uses plan limits faster; pricing unchanged
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Mythos 5.2, Opus 5.5, Sonnet 5.5 available via Amazon Bedrock in AWS GovCloud (US)
- First Mythos availability in GovCloud; usable for ITAR workloads by approved customers
- Access limited to Cyber Verification Program organizations
- Earlier program reported 129,000+ verified vulnerabilities (Apr-Jul 2026)
- Validation and remediation are becoming the bottleneck
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Engineering post on moving the Messages API from Python to Rust
- Production Python API used as reference; outputs replayed and diffs grouped by fingerprint, Claude agents fixed mismatches
- About 70% less CPU, ~20% lower median time to first token, 80%+ less memory per request
- Done without downtime
- Verification, not code generation, was the bottleneck
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- "Install as app" beta turns an artifact into a desktop app with own icon/window
- Auto-updates when artifact is edited; can use Claude and connectors
- Three permission levels: default, app permissions, full computer access; re-asked after updates
- Beta on all plans; not for HIPAA-ready or hybrid deployments; Enterprise off until owner enables
- Usage counts toward plan limits
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app

## MCP servers can now ship skills, run tasks, and more with Claude
- Skills over MCP (public beta): servers publish skills alongside tools, loaded on demand
- Tasks and Elicitation now GA: long-running jobs and user input/sign-off requests
- File Uploads rolling out soon, bypassing context window
- Part of open MCP spec so other clients can support them
- Enables longer multi-step agent work with more oversight
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

## KPMG's Todd Lohr on AI when your data is also your clients' data
- Interview with KPMG US Vice Chair Todd Lohr
- KPMG's tax platform now "Digital Gateway Powered by Claude"
- Cites Enterprise Frontier Safeguards (public beta) for data control plus misuse review
- Regulated firms can use frontier models without giving up data control
- Lohr: adopt AI and build guardrails simultaneously
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/kpmg-todd-lohr-on-ai-when-your-data-is-also-your-clients-data

## The enterprise guide to securing coding agents
- Guide for security leaders on securing agents like Claude Code
- Two layers: judgment (alignment, injection probes, auto mode classifier) and fixed boundaries (permissions, hooks, sandboxing, egress allowlists, managed settings)
- Covers credential leaks, unvetted dependencies, exfiltration, prompt injection
- Auto mode now default start mode for interactive Claude Code; study: blocked 89% of dangerous commands vs 13.6% by human reviewers
- Includes six evaluation questions and two-week pilot checklist
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents

## Introducing Claude Ship
- Beta for GitHub PRs on Team and Enterprise: Code Review (GA) plus PR Steward and Claude Approvals agents
- Claude fixes failing checks, merge conflicts, review feedback, and approves per policy
- `/ship` in Claude Code pushes and opens a PR
- Admins set per-repo enablement, review depth, spend limits, approval rules; observe-only mode available
- Anthropic's Claude Code team merged PRs more than doubled June to September
Category: feature update
Date: 2026-11-23
URL: https://claude.com/resources/articles/introducing-claude-ship

## Linked billing on the Claude Platform
- Beta lets third-party tools bill customers' Claude API usage without sharing API keys
- Customers link org via hosted flow, set monthly spend limits, track in Console, unlink anytime
- Platforms skip key storage/rotation and metering; choose per request who pays
- Usage can draw down existing Anthropic commitments
- Org-level settings (IP allowlists, encryption keys, retention) don't apply to platform-org requests
Category: feature update
Date: 2026-11-17
URL: https://claude.com/resources/articles/linked-billing-on-claude-platform
