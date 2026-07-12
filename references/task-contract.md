# Task Contract

Copy this template for every delegated Builder or Reviewer task. Keep each field brief, concrete, and testable.

```markdown
# Task Contract: <short task name>

## Objective
<One bounded outcome.>

## Business Context
<Why this outcome matters to the product or user.>

## Current State
<Relevant existing behavior, evidence, and known constraints.>

## Dependencies
<Prerequisite tasks, interfaces, decisions, or “None”.>

## Allowed Files
- <Exact files, directories, or clearly bounded areas>

## Forbidden Areas
- <Files, systems, branches, data, or configurations that must not change>

## Required Interfaces
- <Inputs, outputs, schemas, signatures, events, or compatibility requirements>

## Hard Constraints
- <Project instructions, dependencies, style, performance, or compatibility rules>

## Safety Boundaries
- <External effects, credentials, production, personal data, destructive commands, or network limits>

## Non-goals
- <Tempting adjacent work that is explicitly excluded>

## Acceptance Criteria
- [ ] <Observable product behavior or artifact>
- [ ] <Scope or compatibility requirement>

## Required Tests
- <Exact command or test level and required evidence>

## Expected Deliverables
- <Code, tests, investigation report, diff, or other bounded output>

## Branch/Worktree Information
- Repository: <path>
- Branch: <name or read-only>
- Worktree: <path or shared-read-only>
- Ownership: <files exclusively owned by this task>
- Integration dependency: <task or order>

## Completion Report Format
- Changed:
- Why:
- Files:
- Interfaces Changed:
- Tests Run:
- Test Results:
- Risks:
- Remaining Work:
- Diff/Commit Scope:
```

## Contract rules

- Assign one accountable outcome per contract.
- Resolve shared-file ownership before dispatch.
- Freeze required interfaces before parallel Builders start.
- State `None` instead of omitting an inapplicable section.
- Require evidence paths, commands, or diff references rather than unsupported conclusions.
- Preserve the original authorization; never use delegation to broaden it.
- Issue a separate Reviewer contract with read-only scope unless the user authorized remediation and the main agent explicitly assigns it.

## Reviewer contract additions

Add these fields for independent review:

```markdown
## Artifact Under Review
<Branch, commit, diff, worktree, or file set.>

## Required Gates
<Applicable Scope, Architecture, Safety, Test, Regression, Integration, and Product Acceptance gates.>

## Independence
Do not implement the original task. Do not rely on the Builder report as the sole evidence.

## Verdict Format
- Verdict: PASS | FAIL | REWORK REQUIRED
- Gate Results:
- Evidence:
- Blocking Findings:
- Non-blocking Risks:
- Required Rework:
```
