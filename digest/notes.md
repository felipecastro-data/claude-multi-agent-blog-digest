## Containing AI agents with honeytokens
- Honeytokens are decoy data planted near sensitive workloads; Anthropic uses them as refusal strings that abort the model's response when read
- Triggers on read, not on attacker use, so the agent halts immediately
- Claude Enterprise users can deploy via inference hooks; open-source Rust implementation released
- Replay of 1,753 Siren eval sessions: would have stopped ~93% of sandbox escapes, no false positives
- A layer to combine with sandboxing, not a full solution; agents that probe without exposing tokens can evade
Category: announcement
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens

## Understanding the business value of Claude Code
- IDC Business Value brief (Anthropic-sponsored) studying four U.S. enterprises using Claude Code
- Average 46.7% time saving, about 18.7 hours per developer per 40-hour week
- Modernization/migrations over 50% faster; more releases per app per year; faster legacy onboarding
- IDC estimates ~$49.6M developer staff-time value per organization per year (avg 1,063 developers)
- Humans retained product direction, prioritization, and compliance
Category: announcement
Date: 2026-12-03
URL: https://claude.com/resources/articles/understanding-the-business-value-of-claude-code

## New ways to build with Claude on AWS
- Announced at AWS re:Invent: two new ways to build with Claude on AWS
- Claude Managed Agents for Amazon Bedrock in public preview; governed by IAM and CloudTrail
- Claude Opus, Sonnet, Haiku can run in a customer data center via AWS AI Factories; prompts/outputs stay on premises by default
- Enterprise Frontier Safeguards in public beta, compatible with zero data retention (not yet covering Managed Agents sessions)
- Helps regulated orgs use Claude for work like fraud and AML investigations
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- Build long-running agents on Claude with AWS operating the service
- Tools run in AgentCore Runtime sandboxes in the customer's AWS account; S3 files and MCP tools via AgentCore Gateway
- Prompts, outputs, memory, and session history stay within AWS; encryption at rest, IAM, CloudTrail
- Early results: Above Security matched accuracy at 41% lower model cost; Ripple reached production within days
- No extra charge beyond Bedrock model pricing and AWS resource costs
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Claude available via AWS AI Factories: dedicated deployment in customer data center, built and operated by AWS, served through Bedrock
- Opus, Sonnet, Haiku run on premises; customer supplies space, power, cooling
- New models arrive when they launch in AWS Regions
- Prompts and outputs stay in customer environment; Enterprise Frontier Safeguards (public beta) available
- Approved geographies only; contact Anthropic account team
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- New projects have a coordinator chat that splits work into parallel threads sharing project instructions (cloud threads also share memory)
- Older projects become "classic projects" and keep working
- Decisions carry between threads; steer from web, desktop, or mobile
- Team orgs get projects on by default from Dec 9 unless disabled; Enterprise off until an Owner enables
- Not available for some configs (e.g., HIPAA-ready); uses plan limits faster than single chats
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Claude Mythos 5.2, Opus 5.5, Sonnet 5.5 available via Bedrock in AWS GovCloud (US) for cyber defense
- Limited to verified U.S. public sector teams via Cyber Verification Program
- First Mythos availability in GovCloud and for ITAR-subject workloads
- Earlier program found 129,000+ verified vulnerabilities (Apr-Jul 2026); Booz Allen analyst covered 8 systems/138 repos in 12 days
- Validation and remediation are the new bottleneck; plan staffing
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Anthropic rewrote the Messages API from Python to Rust with no downtime or feature freeze
- Live Python API served as reference; same traffic run through both, differences logged as anonymized fingerprints
- Claude wrote the first core request path in about a week; agents fixed diffs, humans reviewed
- Results: ~70% less CPU per request, ~20% lower median time to first token
- Lesson: verification is the new bottleneck; production systems can act as the verifier
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- "Install as app" (beta) installs Claude artifacts as desktop apps with own icon and window
- Apps can send notifications, use menu bar/system tray, use Claude and connectors; auto-update with artifact edits
- Three permission levels: default, app permissions, full computer access; re-approval after each update
- Anthropic does not review apps; grant full access only to trusted ones
- Counts toward plan usage; not available to HIPAA-ready orgs or hybrid deployments
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app

## MCP servers can now ship skills, run tasks, and more with Claude
- Skills over MCP (public beta): servers publish skills alongside tools; update with the server
- Tasks and Elicitation now GA: hand off slow jobs; servers can pause to ask the user for confirmation/input
- File Uploads rolling out soon: send PDFs, spreadsheets, images to servers without using context window
- Part of the open MCP spec, so should work in other compatible clients
- Enables longer, more interactive work with less context overhead
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
