## Zero data retention with Enterprise Frontier Safeguards is now in beta
- Enterprise Frontier Safeguards (EFS) detects misuse spread across many requests, not just single ones
- Works with zero data retention (ZDR); customers keep inputs/outputs in their own cloud storage
- Moved from private beta (100+ customers) to public beta
- Available on Claude Platform, Claude Platform on AWS, Amazon Bedrock, Claude on Google Cloud; Microsoft Foundry coming
- Risks surface as Safety Cases (no inputs/outputs) via cloud storage or API; helps regulated enterprises
Category: announcement
Date: 2026-11-23
URL: https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards

## Containing AI agents with honeytokens
- Honeytokens are decoy data (fake credentials) placed where AI agents shouldn't go
- Paired with refusal strings, an agent that reads one is halted, not just flagged
- Open-source Rust implementation released; works with inference hooks for Claude Enterprise
- Replayed Siren sessions: about 93% of sandbox escapes would have been stopped, no false positives in-scope
- Adds a layer on top of sandboxing; limits: agents going straight to a known target can avoid it
Category: feature update
Date: 2026-12-03
URL: https://www.anthropic.com/research/honeytokens

## Understanding the business value of Claude Code
- Summarizes an Anthropic-sponsored IDC Business Value Solution Brief of four U.S. enterprises
- Average 46.7% time saving (about 18.7 hours per developer per 40-hour week)
- IDC estimates about $49.6M per organization per year in developer time value
- Faster feature delivery, more releases, faster legacy onboarding, modernization over 50% faster
- Sponsored study, so validate figures against your own metrics
Category: announcement
Date: 2026-12-03
URL: https://claude.com/resources/articles/understanding-the-business-value-of-claude-code

## New ways to build with Claude on AWS
- Announces two new AWS routes: Managed Agents for Amazon Bedrock and Claude via AWS AI Factories
- Managed Agents (public preview): long-running agents, AWS-hosted, governed with IAM and CloudTrail
- AI Factories: Opus, Sonnet, Haiku run in customer data center, managed by AWS; Fable availability varies by geography
- Enterprise Frontier Safeguards in public beta, but not covering Managed Agents sessions yet
- Helps regulated orgs with data residency/sovereignty needs
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

## Claude Managed Agents for Amazon Bedrock is now available in public preview
- Bedrock customers can build and deploy autonomous agents with Claude, AWS managing infrastructure
- Second AWS route to Managed Agents, alongside Claude Platform on AWS
- Tools run in sandboxes in customer's AWS account; S3 files and AgentCore Gateway access
- Prompts, outputs, memory, session history stay in AWS; IAM, encryption, CloudTrail apply
- No added charge; standard Bedrock rates plus AWS resource costs
Category: feature update
Date: 2026-12-02
URL: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

## Run Claude on premises via AWS AI Factories
- Enterprises run Claude in their own data center on a dedicated deployment AWS builds and operates
- Served through Amazon Bedrock; customer supplies space, power, cooling
- Opus, Sonnet, Haiku included; Fable models vary by geography
- Enterprise Frontier Safeguards in public beta
- Fits regulated industries and data sovereignty; available in approved geographies via account team
Category: announcement
Date: 2026-12-02
URL: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

## Claude projects are now in beta on Team and Enterprise plans
- Each project has one coordinator chat; Claude runs work in parallel threads
- Existing projects become "classic projects"; upgrade optional, by original creator
- Team orgs get it on by default from Dec 9 unless Owner opts out; Enterprise stays off until enabled
- HIPAA-ready and ZDR configurations not eligible
- Coordinates multi-part work (launches, migrations, multi-repo updates) across web, desktop, mobile
Category: feature update
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

## Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud
- Verified U.S. public sector security teams get Mythos 5.2, Opus 5.5, Sonnet 5.5 via Bedrock in AWS GovCloud (US)
- First Mythos availability in GovCloud, including ITAR workloads; limited to Cyber Verification Program members
- Mythos 5.2 finds, reproduces, and fixes more vulnerabilities than earlier models
- Earlier limited program reported at least 129,000 verified vulnerabilities (Apr-Jul 2026)
- Humans must still validate and approve fixes; validation is the new bottleneck
Category: announcement
Date: 2026-11-30
URL: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

## Migrating our Messages API to Rust
- Anthropic migrated the Messages API from Python to Rust
- Used the live Python API as reference: replayed outputs, compared each step, grouped diffs by fingerprint
- Claude agents fixed differences in nested loops with human review
- Results: about 70% less CPU per request, about 20% faster median time to first token, no downtime
- Takeaway: as code gets cheap, verification is the bottleneck; production can act as verifier
Category: announcement
Date: 2026-11-25
URL: https://www.anthropic.com/research/migrating-api-to-rust

## Turn artifacts into Mac and Windows apps
- Artifacts can be installed as desktop apps via "Install as app" (beta)
- Apps get own icon and window, are shareable, and auto-update when artifact is edited
- Three permission levels: browser-equivalent, extra features (notifications, menu bar), full computer access (own/org apps only)
- Claude requests count toward plan usage limits
- Not reviewed by Anthropic; unavailable for HIPAA-ready or hybrid deployments
Category: feature update
Date: 2026-11-24
URL: https://claude.com/resources/articles/install-as-app
