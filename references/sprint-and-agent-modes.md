# Sprint and Agent Modes

## Selection decision

Choose the first mode whose conditions fit without inventing work:

| Mode | Select when | Avoid when |
| --- | --- | --- |
| Direct | The change is small, tightly scoped, or single-file; delegation costs more than implementation; or the user requests direct work. | A bounded independent implementation or independent validation would materially help. |
| Delegated Sequential | The task is medium-sized; dependencies are ordered; files overlap; or one Builder followed by an independent Reviewer is safest. | Two or more tasks are genuinely independent and safely isolated. |
| Parallel Sprint | At least two tasks have separate file ownership, defined interfaces, isolated workspaces, independent validation, and meaningful latency benefit. | Tasks share core files, interfaces are unsettled, or isolation/capacity is unavailable. |
| Long-Goal Orchestration | The user explicitly asks to create or continue a long-running development goal. | The task is merely complex, lengthy, or multi-step. |

Re-evaluate the mode when dependencies, ownership, capacity, or authorization changes. Downgrade from parallel to sequential rather than accepting unsafe contention.

## Direct

Use this flow:

1. Orient and confirm the bounded scope.
2. Implement directly in the main agent.
3. Run proportionate tests.
4. Inspect the diff and report acceptance evidence.

Do not spawn a Builder, Reviewer, or long-running goal solely to conform to the Skill.

## Delegated Sequential

Use this flow:

1. Define product outcome, interfaces, and a Builder Task Contract.
2. Dispatch one Builder.
3. Inspect its code, diff, interfaces, and test evidence in the main agent.
4. Dispatch an independent Reviewer with the artifact and acceptance criteria.
5. Send bounded rework to the Builder when needed.
6. Integrate and run final checks in the main agent.

Use separate Builder and Reviewer agents when capacity permits. If capacity does not permit independence, perform the review in the main agent and disclose the reduced independence.

## Parallel Sprint

Require all entry conditions:

- Define at least two independent outcomes.
- Freeze shared interfaces or allocate an earlier sequential interface task.
- Assign mutually exclusive write ownership.
- Provide a dedicated branch/worktree or equivalent isolation for each writing Builder.
- Define local tests and integration tests separately.
- Reserve integration order and conflict resolution for the main agent.

Use this flow:

1. Complete shared architecture and interface decisions sequentially.
2. Create isolated task contracts and workspaces.
3. Dispatch Builders within available capacity.
4. Review each artifact independently.
5. Integrate accepted work in dependency order.
6. Run combined regression and product acceptance.

Never allow parallel Builders to edit the same core file. Convert overlapping tasks to sequential work or assign the shared file to one integration owner.

## Long-Goal Orchestration

Obtain explicit user intent to establish or continue the long-running goal. Then repeat:

`Orient → Plan Sprint → Dispatch → Build → Review → Rework/Integrate → Verify → Update State → Next Sprint/Complete`

Maintain durable state for:

- Objective and completion definition
- Explicit permissions and prohibited effects
- Architecture decisions and interface versions
- Current Sprint, task status, ownership, and dependencies
- Accepted evidence, unresolved risks, and next work

Do not mark the goal complete until the complete objective and final acceptance criteria are satisfied. Treat a finished Sprint as a checkpoint, not implicit goal completion.

## Role assignment

### Main Agent

Own product direction, architecture, planning, task contracts, interface control, file ownership, dispatch, diff inspection, integration, final verification, acceptance, and user reporting.

### Builder

Own bounded research, implementation, local tests, and an evidence-based completion report. Stay within allowed files, forbidden areas, constraints, safety boundaries, and non-goals.

### Reviewer/QA

Remain independent of the original implementation. Inspect the actual artifact and evidence, apply the named gates, and return `PASS`, `FAIL`, or `REWORK REQUIRED` without starting an unrequested refactor.

## Capacity degradation

- Use fewer parallel Builders than the theoretical task count when slots are limited.
- Sequence tasks that cannot receive isolated writable workspaces.
- Let the main agent perform independent review only when a separate Reviewer is unavailable, and report that limitation.
- Continue directly only when doing so remains within user intent and the selected mode's safety properties.
