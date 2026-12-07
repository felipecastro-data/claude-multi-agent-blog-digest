## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) adds automated misuse monitoring on top of zero data retention (ZDR)
- Moved from private to public beta; on Claude Platform, Claude Platform on AWS, Bedrock, Claude on Google Cloud (Microsoft Foundry coming)
- Customers keep inputs/outputs in own cloud storage; risk detection creates Safety Cases without inputs/outputs
- Can catch attacks split across many harmless-looking requests
- No human review of data and no training use; customers control keys and access
Category: feature update
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## How Anthropic's engineers turn ideas into AI agents
- Forward deployed engineers' playbook: five phases, 13 steps from idea to production agent in enterprises
- Covers prioritization, discovery/design, build and eval, go-live sign-off, maintenance
- Prototypes take days; production takes longer due to system access and risk review
- Methods: evals from production snapshots, agreed acceptance criteria, shadow mode beside current team
- Helps teams anticipate late-stage issues and reuse a shared agent platform
Category: announcement
Date: 2026-12-07
URL: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents

## Containing AI agents with honeytokens
- Honeytokens are decoys that act as refusal strings; a model reading one has its response aborted
- Claude Enterprise users can set custom refusal strings via inference hooks; open-source Rust implementation released
- Replay of 1,753 sessions: about 93% of sandbox escapes would have been stopped, no false positives in-scope
- Misses occurred when agents already knew their target path; effectiveness is context-dependent
- Adds a fast layer on top of sandboxing
Category: feature update
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens

## Understanding the business value of Claude Code
- Summarizes an Anthropic-sponsored IDC study of four U.S. organizations using Claude Code
- Average 46.7% time saving (about 18.7 hrs per developer per 40-hr week)
- Faster feature delivery, more releases, quicker legacy onboarding, migrations over 50% faster
- IDC estimate: about $49.6M per organization per year in developer time value (avg 1,063 developers)
- Reference point for leaders; human judgment still central; validate against own data
Category: announcement
Date: 2026-12-03
URL: https://claude.com/resources/articles/understanding-the-business-value-of-claude-code

## New ways to build with Claude on AWS
- Announced around AWS re:Invent: two new ways to use Claude on AWS
- Claude Managed Agents for Amazon Bedrock (public preview) for long-running agents run by AWS
- Claude via AWS AI Factories puts Claude in a customer's own data center, AWS-operated
- Works with IAM and CloudTrail; EFS in public beta but does not yet cover Managed Agents sessions
- Helps with data residency and sovereignty needs
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- Bedrock customers can build and deploy long-running autonomous agents; AWS operates the service
- Tools run in AgentCore Runtime sandboxes in customer's AWS account, one container per session
- Access to S3 files and MCP tools/internal systems via AgentCore Gateway
- Data stays in AWS with encryption, IAM, CloudTrail; one early customer matched accuracy at 41% lower model cost
- No extra service charge; pay Bedrock and AWS resource rates
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Enterprises run Claude in their own data centers on dedicated AWS-built and operated deployment, served via Bedrock
- Customer supplies space, power, cooling; inference stays fully on premises
- Includes Opus, Sonnet, Haiku; Fable access varies by geography; new models follow Region launches
- EFS in public beta; offered in approved geographies via Anthropic account team
- Suits strict data residency, sovereignty, and confidentiality requirements
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- Each project has a coordinator chat; Claude sorts requests into parallel threads
- Threads use project instructions; cloud threads also use project memory
- Existing projects become "classic projects"; optional upgrade by original creator
- Eligible Team orgs get it on by default Dec 9 unless Owner disables; Enterprise off until enabled; not available for HIPAA-ready, ZDR, or third-party provider setups
- Uses plan limits faster than single chats; pricing unchanged
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Claude Mythos 5.2, Opus 5.5, Sonnet 5.5 available for cyber defense via Bedrock in AWS GovCloud (US)
- Limited to verified U.S. public sector teams via Cyber Verification Program
- First GovCloud offering of Mythos; first region allowing ITAR-subject workloads
- Earlier limited program found at least 129,000 verified vulnerabilities (Apr-Jul 2026)
- Validation is the new bottleneck; plan for more validation and remediation capacity
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Anthropic moved its Messages API from Python to Rust while live
- Claude wrote the first Rust core request path in about a week; verification took longer
- Replayed production traffic through both versions, grouped mismatches by fingerprint, used sandbox, production, and memory loops
- Results: about 70% less CPU per request, about 20% lower median time to first token, no downtime
- Verification, not code writing, is now the main migration constraint; humans reviewed judgment calls
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust
