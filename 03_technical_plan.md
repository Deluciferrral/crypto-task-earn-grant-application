# Technical Plan

## Current Architecture

Crypto Task Earn is organized as a monorepo:

```text
packages/frontend   React + TypeScript + Vite + Tailwind
packages/backend    Express + TypeScript API
packages/contracts  Anchor/Rust Solana programs
```

## Existing Frontend Surface

The frontend currently includes:

- Home page.
- Task marketplace.
- Node earning page.
- Operator terms page.
- Swap page with bridge execution intentionally disabled.
- Profile page.
- Dashboard page.
- God Mode page.
- Modal system for task details, task creation, wallet selection, settings, profile editing, and match details.

Wallet integration is already set up with:

- Phantom.
- Solflare.
- Trust Wallet.
- Solana devnet endpoint configuration.

## Existing Backend Surface

The backend currently includes route modules for:

- `/api/auth`
- `/api/tasks`
- `/api/users`
- `/api/matching`
- `/api/admin`

The backend supports:

- JWT-based authenticated routes.
- Wallet-oriented user flows.
- Task creation, listing, application, completion.
- Matching service.
- JSON store fallback and PostgreSQL initialization path.

## Existing Contract Surface

Current Anchor programs:

1. `task-escrow`
   - Create escrow.
   - Release funds.
   - Close escrow.
   - Emit escrow lifecycle events.

2. `reputation`
   - Record task completion.
   - Track completed tasks.
   - Track total earned.
   - Track rating sum.
   - Emit completion event.

## Agentic Engineering Upgrade

### 1. Agent Task Planner

Input:

- Natural-language objective.
- Budget.
- Deadline.
- Required chain/network.
- Evidence expectations.

Output:

- Task title.
- Task description.
- Required skills.
- Acceptance criteria.
- Evidence schema.
- Suggested reward.
- Risk flags.

Implementation:

- Backend endpoint: `POST /api/agent/plan-task`
- Stored generated draft.
- Human approval before publishing.

### 2. Agent Matcher

Input:

- Published task.
- User/agent profiles.
- Skill tags.
- Historical completions.
- Reputation.

Output:

- Ranked candidates.
- Matching explanation.
- Suggested reviewer path.

Implementation:

- Extend existing `matchingService.calculateScore`.
- Add explainable match factors.
- Store score evidence alongside match record.

### 3. Evidence Workflow

Evidence types:

- Signed message.
- Endpoint URL.
- Block height.
- Transaction signature.
- Log excerpt.
- Delivery notes.
- Screenshot or artifact link.

Implementation:

- Add evidence schema per task category.
- Extend match evidence fields.
- Add frontend submission form.
- Add reviewer status states: pending, accepted, rejected, needs_revision.

### 4. Verification Agent

The verification agent should not blindly approve payments. It should:

- Check whether required fields are present.
- Validate formats where possible.
- Detect missing or contradictory evidence.
- Generate a reviewer summary.
- Recommend approve/reject/manual review.

Initial checks:

- Endpoint reachability.
- Block height format and freshness.
- Solana transaction signature format.
- Required signed message present.
- Delivery notes meet minimum specificity.

### 5. Solana Escrow Integration

Flow:

1. Task creator funds escrow on devnet.
2. Worker accepts matched task.
3. Worker submits evidence.
4. Reviewer/verification agent recommends approval.
5. Creator releases escrow.
6. Reputation program records completion.

Deliverables:

- Devnet deployment instructions.
- Contract IDs documented.
- Frontend transaction hooks wired for create/release/record completion.
- Backend route emits consistent task lifecycle state.

## Security and Safety Constraints

- No custody of private keys.
- No browser storage of wallet seeds.
- Bridge execution remains disabled until a real audited provider is configured.
- Agent recommendations require human approval for payment release in the grant demo.
- Evidence verification should be conservative and explain uncertainty.

## Main Technical Risks

1. Escrow program hardening.
   - Mitigation: add tests for status transitions, unauthorized release, duplicate release, close behavior.

2. Evidence verification false positives.
   - Mitigation: verification agent recommends; human approves.

3. Bridge/payment scope creep.
   - Mitigation: grant demo focuses on Solana devnet escrow; BTC rewards remain marketplace denomination until bridge provider is configured.

4. Data persistence mismatch between JSON and PostgreSQL.
   - Mitigation: define canonical persistence model and migration tests.
