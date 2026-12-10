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
4. `ceo` decides: APPROVE, SEND BACK -> role, or CUT. Route the work and repeat (max 3 rounds).
5. Before the freeze: run the three `board-*` agents, then `ceo` decides what to fix and what to cut.

Kick it off with:

> Use the pm agent to write the spec for: <hackathon prompt>. Then run the build -> review -> ceo loop milestone by milestone.

## Notes

- Set `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` so any helper agent without a model defaults to Sonnet.
- The reviewer and board agents have Bash only to run tests and the app. Their prompts forbid edits, but Bash can still write files, so check their diffs.
- Every judge round is logged to `logs/review-log.md`, and every decision to `decisions.md`. Use them in the pitch.
