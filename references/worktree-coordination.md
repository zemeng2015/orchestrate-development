# Worktree Coordination

## Inspect before writing

Run read-only checks before branch or worktree operations:

```text
git status --short --branch
git branch --show-current
git worktree list
git remote -v
```

Identify uncommitted user changes, existing worktrees, repository instructions, ignored artifacts, and the integration base. Preserve all unrelated state.

## Choose workspace isolation

- Use the current workspace for Direct work only when existing changes are understood and compatible.
- Use a short-lived feature branch for bounded non-parallel work when branch creation is authorized by the workflow.
- Use one independent worktree and branch per writing Builder during a Parallel Sprint.
- Use read-only shared access for research or review agents that do not write.
- Fall back to Delegated Sequential when worktrees, branches, capacity, or file ownership cannot be isolated safely.

Do not use `git reset --hard`, overwrite files to discard user edits, reuse an occupied branch, or perform recursive cleanup without verifying exact paths.

## Allocate ownership

Record before dispatch:

| Task | Branch/worktree | Allowed writes | Forbidden/shared files | Dependencies | Integration order |
| --- | --- | --- | --- | --- | --- |
| `<task>` | `<branch>` / `<path>` | `<files>` | `<files>` | `<task or none>` | `<number>` |

Assign one writer for every shared interface or core file. Define the interface sequentially before parallel work, or reserve its implementation for the main integration step.

## Coordinate Builders

- Give each Builder its exact repository path, branch, allowed files, and required base commit.
- Prevent Builders from merging, cherry-picking, rebasing, pushing, or changing another task's worktree unless explicitly authorized.
- Require Builders to report commit scope or diff scope, interface changes, tests, and unresolved dependencies.
- Stop parallel writes if ownership begins to overlap.

## Integrate deliberately

Let the main agent:

1. Inspect each artifact and review verdict.
2. Reject or rework failed artifacts before integration.
3. Integrate prerequisite and interface changes first.
4. Cherry-pick or merge accepted work only when the user-authorized workflow permits it.
5. Resolve conflicts with awareness of both task contracts; never choose a side blindly.
6. Run combined tests after each risky integration boundary and final repository-level verification.
7. Confirm the final diff excludes unrelated user work.

Do not automatically commit, push, open a pull request, deploy, or publish. Require explicit user authorization for each external or durable side effect not already granted.

## Clean up safely

Remove temporary worktrees or branches only after acceptance, integration, and confirmation that no unmerged work or user artifact remains. Verify resolved absolute paths before recursive deletion. Preserve failed-task artifacts when they are needed for diagnosis or rework.
