## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) is Anthropic's safety layer for business customers, compatible with zero data retention (ZDR)
- Moved from private beta to public beta
- Automated monitoring detects misuse patterns across many requests and produces Safety Cases for review
- Customers bring their own storage (S3, GCS); data is deleted after write, never reviewed or used for training
- Available on Claude Platform, Platform on AWS, Bedrock, Google Cloud; Microsoft Foundry coming soon
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## New ways to build with Claude on AWS
- Announcement tied to AWS re:Invent covering two new options: Managed Agents on Bedrock and Claude via AWS AI Factories
- Managed Agents (public preview) runs long-running agents with AWS operating the service; IAM and CloudTrail governance
- AI Factories run Claude Opus, Sonnet, Haiku in a customer data center, prompts/outputs on premises by default
- Targets regulated orgs with data residency/sovereignty needs (e.g. banks)
- EFS public beta available, but does not yet cover Managed Agents sessions
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- Build and run long-running autonomous Claude agents with AWS operating the service
- Alternative to Claude Platform on AWS (operated by Anthropic); AWS handles agent infra and data processing
- Prompts, outputs, memory, session history stay in AWS; code tools run in customer's account; encryption, IAM, CloudTrail
- Tools run in isolated AgentCore Runtime sandboxes (one container per session); S3 access and MCP via AgentCore Gateway
- No extra charge beyond Bedrock model pricing and AWS resource costs
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Claude can run in a customer's own data center on a dedicated AWS AI Factory, built and operated by AWS
- Served through Amazon Bedrock inside the Factory; inference and data stay on premises
- Includes Claude Opus, Sonnet, Haiku, with new models as they launch in AWS Regions; EFS in public beta
- Helps regulated industries and sovereignty-bound orgs avoid building AI infra themselves
- Approved geographies only; contact Anthropic account team
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- Each project has a coordinator chat that splits a job into parallel threads and tracks them
- Threads start with project instructions; cloud threads use project memory; old projects become "classic projects" (optional upgrade archives the original)
- Owners enable in Organization settings; Team orgs on by default from Dec 9 unless disabled; Enterprise off until enabled
- HIPAA-ready, ZDR, and customer-managed key setups not eligible
- Suited to multi-step work (launches, migrations); uses plan limits faster than single chats
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Claude Mythos 5.2, Opus 5.5, Sonnet 5.5 available via Bedrock in AWS GovCloud (US) for verified cyber defenders
- First Mythos availability in GovCloud and first region supporting ITAR-subject workloads with Mythos
- Access through Anthropic's Cyber Verification Program; not all applicants qualify
- Earlier limited-access participants reported at least 129,000 verified vulnerabilities (Apr-Jul 2026)
- Humans must verify, prioritize, and approve fixes: "Validation is the new bottleneck"
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Anthropic moved its Messages API core request path from Python to Rust; Claude wrote the first version in about a week
- Verified by shadowing production traffic against the live Python API and comparing each step, grouping mismatches by fingerprint without reading customer text
- Nested Claude agent loops fixed differences, with human review at key points
- Results: about 70% less CPU per request, about 20% lower median time to first token, no downtime
- Takeaway: verification, not code writing, is the bottleneck for large live-system migrations
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- "Install as app" (beta) turns Claude artifacts into desktop apps on Mac and Windows
- Apps get own icon and window, can be shared, auto-update when the artifact is edited
- Can send notifications and add menu bar/system tray items
- Three permission levels (browser-equivalent default, app permissions, full computer access); approval covers only the current version
- App requests to Claude count toward plan usage limits
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app

## MCP servers can now ship skills, run tasks, and more with Claude
- MCP updates let servers provide skills, run long tasks, and interact with users
- Skills over MCP (public beta): servers publish guidance with tools; loaded on demand, updated with the server
- Tasks and Elicitation generally available: background long jobs; servers can pause for user approval
- File Uploads rolling out soon: send PDFs, spreadsheets, images to servers without using context window
- Part of the open MCP spec, so works in other compatible clients
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

## KPMG's Todd Lohr on AI when your data is also your clients' data
- Interview with Todd Lohr, KPMG US Vice Chair, on adopting frontier AI while protecting client data
- KPMG launched "Digital Gateway Powered by Claude" in its tax platform and had early EFS access
- EFS detects sophisticated misuse while compatible with zero data retention
- Automated misuse review extends KPMG's Trusted AI framework with human review of serious flags
- Advice: "adopt and secure at the same time"
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/kpmg-todd-lohr-on-ai-when-your-data-is-also-your-clients-data
