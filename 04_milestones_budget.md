# Milestones and Budget

## Grant Objective

Ship an end-to-end agentic engineering marketplace demo on Solana devnet: task planning, matching, evidence submission, verification recommendation, escrow release, and reputation update.

## Timeline

Suggested grant window: 4 weeks.

## Milestone 1: Baseline Hardening and Demo Scope

Duration: Week 1

Deliverables:

- Confirm local build and dev workflow.
- Clean demo seed data for infrastructure tasks.
- Document current feature status.
- Add agentic task lifecycle specification.
- Add acceptance criteria templates for Bitcoin Core node tasks and Solana engineering tasks.

Success criteria:

- Frontend and backend run locally.
- Demo tasks load consistently.
- Scope is clear and non-custodial.

## Milestone 2: Agentic Task Planning and Matching

Duration: Week 2

Deliverables:

- `POST /api/agent/plan-task` endpoint.
- Generated task draft UI.
- Explainable matching factors.
- Updated dashboard/God Mode view showing match reasons.
- Seeded demo profiles for human operator and AI-agent worker.

Success criteria:

- A natural-language objective can become a publishable task draft.
- Candidate matching shows score and explanation.

## Milestone 3: Evidence and Verification Workflow

Duration: Week 3

Deliverables:

- Evidence submission UI.
- Evidence schema per task type.
- Verification recommendation endpoint.
- Reviewer status workflow.
- Audit trail shown in match/task detail view.

Success criteria:

- Worker can submit task evidence.
- Verification agent returns structured recommendation.
- Human reviewer can approve, reject, or request revision.

## Milestone 4: Solana Escrow and Reputation Demo

Duration: Week 4

Deliverables:

- Devnet deployment of escrow and reputation programs.
- Frontend/backend integration for escrow create/release.
- Completion flow that updates reputation.
- Demo video.
- Public deployment and final documentation.

Success criteria:

- Demo shows one complete lifecycle:
  1. Create task.
  2. Fund escrow.
  3. Match worker.
  4. Submit evidence.
  5. Verify/review.
  6. Release escrow.
  7. Record reputation.

## Budget

Grant amount: 200 USDG fixed Agentic Engineering Grant.

Use of funds:

| Category | Allocation | Purpose |
| --- | ---: | --- |
| Engineering | 65% / 130 USDG | Agent endpoints, frontend flows, contract integration, tests |
| Smart contract hardening | 15% / 30 USDG | Anchor tests, devnet deploy, lifecycle validation |
| Infrastructure | 10% / 20 USDG | Hosting, database, RPC/devnet services, monitoring |
| Documentation and demo | 10% / 20 USDG | Grant deliverables, demo video, setup guide, architecture notes |

## Stretch Goals

If time remains:

- Add dispute workflow.
- Add agent worker profile type.
- Add webhook notification for task status.
- Add public read-only task explorer.
- Add mainnet readiness checklist.

## Post-Grant Roadmap

1. Mainnet beta with conservative escrow limits.
2. Verified operator onboarding.
3. Agent SDK for external agents to claim and update tasks.
4. Third-party verifier plugins.
5. Production bridge/payout provider evaluation.
