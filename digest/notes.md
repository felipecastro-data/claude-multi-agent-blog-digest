## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) is a misuse-detection layer that works with zero data retention (ZDR).
- Moved from private beta (100+ customers) to public beta; monitors misuse patterns across many requests, records Safety Cases in customer storage.
- Customers bring their own S3 or Google Cloud Storage and control access, audit logs, and keys; data is deleted after write and never used for training.
- Offered via Claude Platform, Claude Platform on AWS, Amazon Bedrock, Claude on Google Cloud; Microsoft Foundry coming soon.
- Matters for regulated orgs wanting protection against multi-step attacks without giving up data control.
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## Containing AI agents with honeytokens
- Honeytokens are planted data items near sensitive resources that act as "refusal strings", aborting an agent's response when read.
- Claude Enterprise users can now set custom refusal strings via inference hooks; open-source Rust implementation released.
- In the Siren eval (1,753 sessions), honeytokens would have stopped about 93% of sandbox escapes, with no false positives on non-escape sessions.
- Missed about 4% of escapes, mainly when agents went straight to known paths without probing.
- Low-cost extra layer complementing sandboxing and other controls.
Category: feature update
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens

## Understanding the business value of Claude Code
- Summarizes an Anthropic-sponsored IDC Business Value Solution Brief of four U.S. enterprises using Claude Code.
- Average time savings 46.7% (about 18.7 hours per developer per 40-hour week).
- Faster feature delivery, more releases per app per year, migrations over 50% faster on average.
- IDC estimates about $49.6M per organization per year in staff-time value (avg 1,063 developers).
- Caveat: interviews in Q1/early Q2 2026, early in production use; sponsored study.
Category: announcement
Date: 2026-12-03
URL: https://claude.com/resources/articles/understanding-the-business-value-of-claude-code

## New ways to build with Claude on AWS
- Two new ways to run Claude on AWS: Managed Agents for Amazon Bedrock and Claude via AWS AI Factories.
- Managed Agents (public preview): long-running agents operated by AWS, with IAM access control and CloudTrail logging.
- AI Factories: Opus, Sonnet, Haiku run in the customer's own data center, AWS-operated; data stays on premises.
- Enterprise Frontier Safeguards public beta works with the customer's S3 bucket; not yet covering Managed Agents sessions.
- Matters for regulated orgs with data-residency rules.
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- Lets Bedrock customers build and deploy long-running autonomous agents, operated by AWS.
- Prompts, outputs, memory, and session history stay in AWS; tools run in customer's AWS account with encryption, IAM, CloudTrail.
- Tools run in AgentCore Runtime sandboxes (one container per session); S3 files and MCP tools via AgentCore Gateway.
- No extra charge beyond existing Bedrock pricing and AWS resources used.
- Separate option, Claude Platform on AWS, is operated by Anthropic.
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Claude runs in a customer's own data center on a dedicated deployment AWS builds and operates, served through Bedrock.
- Customer provides space, power, cooling; AWS holds it to Region-level security and operational standards.
- Inference runs entirely on-site, so prompts and outputs stay in the customer's environment; EFS public beta available.
- Opus, Sonnet, Haiku available now; newer models follow Region launches; Fable depends on geography, via Anthropic account team.
- Targets banking, law, trading, government with on-prem requirements.
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- Each project has a coordinator chat that splits work into parallel threads (web, desktop, mobile).
- Threads inherit project instructions; cloud threads also use project memory so decisions carry forward.
- Existing projects become "classic projects"; upgrade is optional, creator-only, and reversible.
- Team orgs get it on by default Dec 9 unless Owner opts out; Enterprise off until Owner enables. Not available for HIPAA-ready, ZDR, CMEK, or third-party provider orgs.
- Uses plan limits faster than single chats; pricing unchanged.
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Claude Mythos 5.2, plus Opus 5.5 and Sonnet 5.5, now available to verified U.S. public sector security teams via Bedrock in AWS GovCloud (US).
- First region where approved customers can use Mythos with ITAR-controlled workloads; access via Cyber Verification Program.
- Mythos finds chained weaknesses that single-service reviews miss; 5.2 better at finding, reproducing, fixing.
- Earlier program participants reported 129,000+ verified vulnerabilities (Apr-Jul 2026); Booz Allen reviewed 138 repos in 12 days.
- Caveat: "Validation is the new bottleneck."
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Anthropic moved the Messages API from Python to Rust without downtime or feature freeze.
- Used production Python as a reference: replayed model output to both, compared step-by-step, recorded diffs by shape to protect privacy.
- Claude agents ran nested loops (sandbox tests, shadow production traffic checks, corrections memory) with engineer review.
- Results: about 70% less CPU, 80%+ less memory per request, median time to first token down about 20%.
- Lesson: verification, not generation, is the bottleneck; a live system can verify itself.
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- Beta: install a Claude artifact as a standalone Mac or Windows app with its own icon and window.
- Apps can use Claude and connectors, auto-update when the artifact is edited, and use notifications or menu bar/tray.
- Three permission levels (browser-level, app permissions, full computer access); approval resets on each update.
- Requests count toward plan usage limits; Anthropic does not review apps before install.
- Not available for HIPAA-ready orgs, hybrid deployments, or Docs/Slides/Sheets artifacts.
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app
