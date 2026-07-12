---
name: orchestrate-development
description: Coordinate complex software development through scoped subagent delegation, sprint orchestration, manager-builder-reviewer separation, parallel implementation, and main-agent integration and acceptance. Use when the user explicitly requests multi-agent development, subagents, sprint-based delivery, parallel module work, a manager-builder-reviewer workflow, or creation or continuation of a long-running development goal. Do not trigger merely because a routine change is moderately difficult; keep small or tightly coupled work in the smallest suitable mode.
---

# Orchestrate Development

Coordinate development while retaining product intent, architecture, integration order, and final acceptance in the main agent.

## Preserve authority

Classify the request before acting:

- Treat review and explanation as read-only.
- Diagnose without implementing unless the request also authorizes a change.
- Modify only for an explicit build or change request.
- Create or continue a long-running goal only when the user explicitly requests it.
- Never infer permission to commit, push, publish, deploy, send messages, create tasks, alter production, or contact third parties.
- Require every delegated agent to follow the same authorization, project instructions, and safety boundaries.
- Stop and ask for direction when progress requires new authority, external coordination, or a material product decision.

## Orient the work

Before planning or delegation:

1. Read applicable `AGENTS.md` files and repository instructions.
2. Inspect Git status and preserve existing user changes.
3. Identify build, test, lint, and type-check entry points.
4. Read the architecture, public interfaces, relevant code, recent history, and durable project state.
5. Restate the product outcome, constraints, non-goals, and acceptance evidence.
6. Map dependencies, file ownership, shared interfaces, and integration order.

Keep the main agent informed enough to review critical code, diffs, interfaces, tests, safety, and integration. Delegate implementation context, not product accountability.

## Select the smallest execution mode

Read [sprint-and-agent-modes.md](references/sprint-and-agent-modes.md) and choose exactly one initial mode:

- Use **Direct** for small, tightly scoped work whose handoff cost exceeds its implementation cost.
- Use **Delegated Sequential** for dependent or overlapping work that benefits from separate building and review.
- Use **Parallel Sprint** only for at least two independently writable and independently verifiable tasks with stable interfaces.
- Use **Long-Goal Orchestration** only after the user explicitly asks to establish or continue a long-running goal.

Downgrade safely when agent capacity, tooling, or workspace isolation is unavailable. Never manufacture parallelism.

## Retain role boundaries

Assign the main agent to Product Owner, Architect, Integrator, and final Acceptor duties. Require it to:

- Define the Sprint, dependencies, interfaces, ownership, and acceptance criteria.
- Read critical code and every relevant diff.
- Inspect interface changes and test evidence.
- Run or independently verify final integration checks.
- Accept, request rework, or reject each deliverable.
- Implement only small integration seams or blocking fixes; do not casually reclaim an entire delegated task.

Assign each Builder a bounded implementation task. Require it to stay within allowed files and non-goals, add reasonable tests, run local checks, and report evidence without declaring product acceptance.

Assign Reviewer/QA independently from the Builder. Require it to inspect real code, diffs, and test evidence against acceptance criteria without treating the Builder's report as proof or expanding review into an unrelated refactor.

## Contract every delegated task

Create a concrete Task Contract from [task-contract.md](references/task-contract.md) before dispatch. Include dependencies, allowed files, forbidden areas, required interfaces, safety boundaries, acceptance criteria, tests, workspace information, and report format.

Reject vague assignments such as “implement and test the feature.” Split tasks until ownership and evidence are unambiguous.

## Execute and integrate

Follow this loop:

1. Plan the smallest coherent Sprint.
2. Freeze or explicitly version shared interfaces before parallel implementation.
3. Dispatch bounded Task Contracts.
4. Inspect Builder output, actual diffs, and test evidence.
5. Run an independent review using [review-gates.md](references/review-gates.md).
6. Return precise rework to the same bounded task when a gate fails.
7. Integrate in dependency order under the main agent's control.
8. Run final integration and product-acceptance verification.
9. Update durable state with decisions, interface changes, accepted work, risks, and next dependencies.

Do not equate a green local test, a Builder completion claim, or a completed subtask with final acceptance.

## Coordinate Git and worktrees

Read [worktree-coordination.md](references/worktree-coordination.md) before any branch, worktree, commit, merge, or parallel write operation.

Never use `git reset --hard`, overwrite unrelated changes, or allow two Builders to compete for the same core file. Prefer isolated worktrees for parallel writes. Fall back to sequential delegation when ownership or isolation cannot be made safe.

## Control context

Retain durable orchestration state:

- Product goal and explicit authorization
- Current architecture decisions and interfaces
- Current Sprint and dependency graph
- File ownership and integration order
- Acceptance decisions and supporting evidence
- Unresolved risks and next prerequisites

Discard or summarize completed debugging traces, full logs, large generated output, page markup, selector dumps, temporary code, and private chain-of-thought. Prefer project-owned durable sources such as `AGENTS.md`, architecture docs, ADRs, Sprint state, build configuration, test entry points, and Git history.

## Complete honestly

Mark a subtask accepted only after all applicable review gates pass. Mark a Sprint complete only after integration and product acceptance pass. Mark a long-running goal complete only when its full objective is achieved; never complete it merely because one Sprint ended, a budget tightened, work became difficult, or some tests passed.

Report the selected mode, dispatched contracts, accepted and rejected work, validation commands and results, integration state, risks, remaining work, and any user decision still required.
