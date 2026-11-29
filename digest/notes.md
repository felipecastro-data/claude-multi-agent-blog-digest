## Turn artifacts into Mac and Windows apps
- Beta "Install as app" lets Claude artifacts be installed as Mac and Windows desktop apps
- Each app gets its own icon and window, and can use Claude and your connectors
- Apps auto-update when the artifact is edited; access levels are default, app-level, or full computer access
- Anthropic does not review apps, so give full access only to trusted ones
- Beta on all plans (not HIPAA-ready orgs); on by default for Team, Enterprise admins must enable; usage counts toward plan limits
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app

## MCP servers can now ship skills, run tasks, and more with Claude
- Skills over MCP (public beta): servers publish skills alongside tools, loaded only when needed and updated with the server
- Tasks and Elicitation now GA: hand off long-running work; servers can pause to ask the user for input
- File Uploads rolling out soon: send PDFs, spreadsheets, and images to servers without using the context window
- Features are part of the open MCP spec, so they should work in any compatible client
- Enables longer, more consequential server work with user oversight
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

## KPMG's Todd Lohr on AI when your data is also your clients' data
- Interview with KPMG US Vice Chair Todd Lohr on adopting frontier AI with sensitive client data
- Claude is integrated into KPMG's Digital Gateway tax platform; KPMG also uses Claude Mythos to find vulnerabilities
- Introduces Enterprise Frontier Safeguards (EFS, public beta): misuse detection compatible with zero data retention
- Automated misuse review flags serious cases for human review; data can stay in customer-controlled cloud
- Lohr's message: "adopt and secure at the same time"; security teams will need AI to patch as fast as it finds flaws
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/kpmg-todd-lohr-on-ai-when-your-data-is-also-your-clients-data

## Zero data retention with Enterprise Frontier Safeguards is now in beta
- EFS is a safety layer that detects misuse spread across many requests while keeping zero data retention intact
- Moved from private to public beta
- Customers store their own inputs/outputs; Anthropic analyzes without keeping a copy
- Risks produce a Safety Case (no raw inputs/outputs) reviewable via storage or API
- Works on Claude Platform, Claude Platform on AWS, Amazon Bedrock, and Claude on Google Cloud; Microsoft Foundry later
Category: feature update
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## The enterprise guide to securing coding agents
- Guide for security leaders scaling Claude Code, with an evaluation checklist and layered-controls framework
- Judgment-based controls (model training, injection probes, auto mode classifier) over fixed boundaries (permissions, hooks, sandboxing, network allowlists)
- Highlights risks: credential leaks, unvetted dependencies, data exfiltration, prompt injection
- Enterprise controls: centrally locked managed settings, fresh VM per cloud task, agent-specific identities for logs
- Recommends least privilege, session telemetry, and a phased pilot on a low-stakes repo
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents

## Introducing Claude Ship
- Beta suite for GitHub pull requests on Team and Enterprise: Code Review (GA), PR Steward and Claude Approvals (beta)
- Claude reviews PRs, fixes failing checks, merge conflicts, and review feedback, and approves per policy file
- `/ship` command in Claude Code pushes, opens, and advances a PR
- Admins enable per repo, choose review level (Quick/Standard/Deep), set spend limits; approvals can start observe-only
- Token-billed; not available with ZDR, HIPAA configuration, or customer-managed keys
Category: feature update
Date: 2026-11-23
URL: https://claude.com/resources/articles/introducing-claude-ship

## Linked billing on the Claude Platform
- Beta: third-party tools can bill customers' Claude API usage to the customer's own Anthropic org
- Customers link via hosted flow, approve each platform, set monthly spend limit, and can unlink anytime
- Platforms no longer store or rotate customer API keys or build metering/invoicing
- Requests run in the platform's org, so customer IP allowlists, encryption keys, and retention settings do not apply
- Linear, Asana, and Warp have announced support
Category: feature update
Date: 2026-11-17
URL: https://claude.com/resources/articles/linked-billing-on-claude-platform

## Using a "chaos loop" to harden the Claude Docs launch: 60 server errors across billions of requests
- Claude ran continuously for about two weeks against a staging cluster, picking stress scenarios, reading telemetry, proposing and deploying fixes
- Humans approved hard-to-undo changes such as schema or storage changes
- One fix (copy-on-write) cut a doc's memory from about 3 GB to about 180 MB, and estimated pods from 500+ to about 50
- Rust service with minimal dependencies kept measurements traceable to team code
- Result: 4.6M+ docs, 60 server errors over 2B requests, no rollbacks; about $125K inference estimate (unverified)
Category: announcement
Date: 2026-11-17
URL: https://claude.dev/blog/chaos-loop-claude-docs-launch/

## How the Claude Code team thinks about verification
- About 90% of the team's code is written and reviewed by Claude; verification enables running many agents in parallel
- Invest in end-to-end, property, and differential tests
- Agents cheaply generate tests and specs; a `verify` skill runs the app; recurring failures become hooks or CLAUDE.md rules
- Failing checks go to a human after three fix attempts; review rules are read from the base branch; commit gate runs observe before enforce
- Developer role shifts to defining "done" and reviewing evidence; keep checks flake-free
Category: announcement
Date: 2026-11-16
URL: https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/

## Building strong safety evaluations
- Anthropic guide to building, running, and reporting AI safety evals, drawing on system cards and psychology replication reforms
- Measure "appropriate response rate" rather than simple refusal rate
- Use multi-turn simulated users, paired benign prompts to catch over-refusal, and LLM graders validated against human experts
- Preregister analysis plans, use adequate samples, report confidence intervals, avoid comparing mismatched configurations
- Deployment decisions rely on these scores: "a safety claim is only as sound as the eval behind it"
Category: announcement
Date: 2026-11-13
URL: https://www.anthropic.com/research/building-strong-safety-evaluations
