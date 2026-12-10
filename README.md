# claude-hackathon-agents

Starter agent team for a Claude Code hackathon: Opus plans, Sonnet builds, Opus judges.

## The team (`.claude/agents/`)

| Agent | Model | Job |
| --- | --- | --- |
| `pm` | Opus | Spec, acceptance criteria, non-goals, contracts, rubric, golden cases |
| `engineer` | Sonnet | Builds one milestone against the contracts, then verifies it |
| `ux-designer` | Sonnet | Flows, screens, the demo moment, screenshot -> critique -> fix |
| `reviewer` | Opus | Feedback-only judge: code graders first, rubric scores with evidence, pass^3 |
| `ceo` | Opus | Approves, sends back to a named role, or cuts scope after 3 send-backs |
| `board-cto` / `board-cpo` / `board-cro` | Opus | One-page critiques before the feature freeze |

## The loop

Subagents can't spawn other subagents, so your main Claude Code session runs the loop:

1. `pm` writes PLAN.md, requirements.md, contracts.md, rubric.md and evals/golden.md.
2. `engineer` and `ux-designer` build in parallel, each in its own git worktree.
3. `reviewer` scores the milestone in a fresh context and writes review.md.
4. `ceo` decides per milestone: APPROVE, APPROVE WITH FOLLOW-UPS, SEND BACK -> role, or CUT. Route the work and repeat (max 3 send-backs).
5. Before the freeze: run the three `board-*` agents, then `ceo` decides what to fix and what to cut.

Kick it off with:

> Use the pm agent to write the spec for: <hackathon prompt>. Then run the build -> review -> ceo loop milestone by milestone.

## Shared files

| File | Owner | Others |
| --- | --- | --- |
| `PLAN.md`, `requirements.md`, `contracts.md`, `rubric.md` | pm | read only (ceo may update PLAN.md when it cuts scope) |
| `evals/golden.md` | pm | engineer and reviewer append in their own sections |
| `design.md` | ux-designer | read only |
| `review.md` | shared | append-only, each entry prefixed with `[role]`; never overwrite |
| `decisions.md` | ceo | read only |
| `logs/review-log.md` | reviewer | read only |
| `board/*.md` | board agents | read only |

Any agent that finds a shared file missing creates it if it's allowed to write to it; otherwise it carries on and says so.

## Notes

- Set `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` so any helper agent without a model defaults to Sonnet.
- The reviewer and board agents have Bash only to run tests and the app. Their prompts forbid edits, but Bash can still write files, so check their diffs.
- Subagents can't ask you questions mid-run. When something's missing, they stop and report it.
- Every judge round is logged to `logs/review-log.md`, and every decision to `decisions.md`. Use them in the pitch.

## Tested

One full round (pm -> engineer + ux-designer in parallel -> reviewer -> ceo) on a sample prompt, a command-line bill splitter. The reviewer caught a crash the engineer missed and disproved a stale bug report with evidence. The agent files were then revised to fix the gaps each agent reported in its own instructions.
