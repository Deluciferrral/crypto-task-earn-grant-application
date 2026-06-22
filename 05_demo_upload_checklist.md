# Demo and Drive Upload Checklist

## Files to Upload

Upload the complete `grant_application/` folder:

- `README.md`
- `01_prompt_response.md`
- `02_application_answers.md`
- `03_technical_plan.md`
- `04_milestones_budget.md`
- `05_demo_upload_checklist.md`
- `06_submission_form.md`
- `codex-session.jsonl` as a separate upload or grant-form attachment. Do not publish this transcript in a public GitHub repository unless you have reviewed it.

## Suggested Additional Files

Add these from the repository root if the Drive folder should include technical proof:

- `README.md`
- `PROJECT_COMPLETE.md`
- `DEVELOPMENT.md`
- `API_REFERENCE.md`
- `CONTRACTS_DEPLOYMENT.md`
- `packages/contracts/programs/task-escrow/src/lib.rs`
- `packages/contracts/programs/reputation/src/lib.rs`
- `packages/backend/src/services/matchingService.ts`
- `packages/frontend/src/pages/NodeEarnPage.tsx`

## Demo Video Script

Length: 2 to 4 minutes.

1. Open the repository and show the monorepo structure.
2. Show the React app pages:
   - Home.
   - Tasks.
   - Node Earn.
   - Dashboard.
   - God Mode.
3. Show wallet integration in `App.tsx`.
4. Show backend task application and completion routes.
5. Show matching score logic.
6. Show Anchor escrow and reputation programs.
7. Explain the grant upgrade:
   - Agent creates task scopes.
   - Agent matches workers.
   - Worker submits evidence.
   - Verification agent recommends approval.
   - Solana escrow releases payment.
   - Reputation is updated.

## Recommended Drive Structure

```text
Superteam Agentic Engineering Grant - Crypto Task Earn/
  01_prompt_response.md
  02_application_answers.md
  03_technical_plan.md
  04_milestones_budget.md
  05_demo_upload_checklist.md
  06_submission_form.md
  codex-session.jsonl
  repo_evidence/
    README.md
    PROJECT_COMPLETE.md
    DEVELOPMENT.md
    API_REFERENCE.md
    task-escrow-lib.rs
    reputation-lib.rs
    matchingService.ts
    NodeEarnPage.tsx
  demo_video.mp4
```

## Submission Blurb

Use this as the Drive description or application note:

```text
Crypto Task Earn is a Solana-native agentic engineering marketplace. The current repo includes a React frontend, Express backend, Solana wallet authentication, task and matching flows, Anchor escrow and reputation programs, and a Bitcoin node-operator earning surface. The fixed 200 USDG Agentic Engineering Grant will fund the next phase: agent-assisted task planning, explainable matching, evidence verification, devnet escrow settlement, and reputation updates. The attached files include the required prompt response, application answers, technical plan, milestone/budget plan, demo checklist, submission form draft, and Codex session transcript.
```

## Caveats to Be Transparent About

- The current SOL/BTC bridge page is display-only and does not execute swaps.
- The grant demo should use Solana devnet escrow first.
- Agent verification should recommend approval but not automatically release funds without human review in the initial demo.
- Production deployment should not custody private keys or wallet seeds.
