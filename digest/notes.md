## Claude Tag is now generally available in Slack
- Slack integration: tag @Claude in a thread or let it monitor a channel to triage, investigate, and finish work
- GA after June beta; adds personal connectors, group DM support, Slack Connect channel support
- Enterprise gets delegated admin and a Claude Tag API (beta)
- Carvana reported 56% drop in alert volume in one channel
- Team/Enterprise plans, no per-seat Slack charge; usage billed under spend limits; not covered by BAA
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

## Workload Authorization Grant: an open standard for secure agent access
- WAG is an OAuth-based open standard giving AI agents traceable identity and scoped access
- Each agent gets its own short-lived credential, replacing shared API keys/service accounts
- Supported in Claude Tag (public beta) and Claude Managed Agents (private beta)
- Datadog, PostHog, Defakto support it; Okta building; CVS Health using it
- Proposed IETF draft co-authored by Anthropic, Defakto, Okta, OpenAI, Ping Identity
Category: announcement
Date: 2026-12-08
URL: https://claude.com/resources/articles/workload-authorization-grant

## Bringing QuickBooks Financial Platform into Claude
- Intuit QuickBooks plugin and Intuit Accountant Suite plugin (beta, U.S.) for Claude
- Read/write access to general ledger: categorize transactions, reconcile, manage bills, draft invoice reminders
- Claude proposes changes; users approve before saving; changes linked to conversation
- Accountants can manage multiple clients' books under firm standards
- Available in U.S. on all Claude plans
Category: feature update
Date: 2026-12-08
URL: https://claude.com/resources/articles/intuit-quickbooks-in-claude

## How Anthropic's engineers turn ideas into AI agents
- Describes five-phase, 13-step process used by Anthropic forward deployed engineers to take enterprise agents to production
- Phases: use case prioritization, discovery/design, build and evaluate, go-live sign-off, maintenance
- Prototyping is quick; slow parts are system access, SME time, security/compliance review, so start them day one
- Build evals from live production data snapshots; define acceptance criteria before build; run shadow mode
- Shared agent platform and eval suite speed up later agents
Category: announcement
Date: 2026-12-07
URL: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents

## Containing AI agents with honeytokens
- Honeytokens are planted fake secrets that act as refusal strings; reading one aborts the model response
- Open-source Rust implementation released, works with Claude Enterprise inference hooks; tokens customizable and rotatable
- In replayed Siren eval sessions, would have stopped ~93% of sandbox escapes, no false positives in-scope
- Low-cost layer alongside sandboxing; ineffective if agent never probes environment
Category: announcement
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens

## Understanding the business value of Claude Code
- Summarizes Anthropic-sponsored IDC study of four U.S. enterprises using Claude Code
- Average 46.7% time savings (~18.7 hrs per developer per 40-hr week)
- Faster feature delivery, more releases, quicker legacy onboarding, migrations 50%+ faster
- IDC estimates ~$49.6M developer staff-time value per org per year (avg 1,063 developers)
- Sponsored study, so validate against own metrics
Category: announcement
Date: 2026-12-03
URL: https://claude.com/resources/articles/understanding-the-business-value-of-claude-code

## New ways to build with Claude on AWS
- Announced at AWS re:Invent: two new ways to run Claude on AWS
- Claude Managed Agents for Amazon Bedrock in public preview
- Claude via AWS AI Factories brings Opus, Sonnet, Haiku into customer data centers
- Helps orgs with data residency/sovereignty needs use Claude on sensitive workloads
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- APIs for building and running long-running agents, infrastructure operated by AWS
- Prompts, outputs, memory, session history stay within AWS; tools run in sandboxes in customer's AWS account
- Encryption at rest, IAM policies, CloudTrail auditing; S3 files and MCP tools via AgentCore Gateway
- No extra charge beyond standard Bedrock usage and AWS resources
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Claude available in AWS AI Factories: dedicated deployment in customer's data center, built and operated by AWS
- Runs on Amazon Bedrock on premises; inputs and outputs stay in customer environment
- Customer supplies space, power, cooling; Opus, Sonnet, Haiku included (Fable access varies by geography)
- Lets regulated industries and sovereign agencies use Claude without building own AI infrastructure
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- Describe a job in one main chat; coordinator chat breaks it into parallel threads
- Threads inherit project instructions; cloud threads use project memory
- Older projects become "classic projects"; upgrading is optional and archives the original
- Team orgs get it by default Dec 9 unless Owner opts out; Enterprise off until enabled; HIPAA-ready and ZDR setups unsupported
- Consumes plan limits faster than single chats; pricing unchanged
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise
