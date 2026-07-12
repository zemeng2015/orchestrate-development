# Review Gates

Apply every relevant gate to the actual diff, code, configuration, and test evidence. Record `PASS`, `FAIL`, or `NOT APPLICABLE` with a brief reason.

## 1. Scope Gate

- Confirm every change belongs to an allowed file or explicitly approved integration seam.
- Reject unrelated refactors, opportunistic dependency upgrades, generated noise, or user-change overwrites.
- Compare the delivered diff and commit scope with the Task Contract.

## 2. Architecture Gate

- Confirm required interfaces, layer boundaries, and existing architectural patterns.
- Detect copied logic, scattered conditionals, hidden coupling, cyclic dependencies, or incompatible abstractions.
- Require explicit review of schema, API, event, type, and configuration changes.

## 3. Safety Gate

- Confirm that authorization has not expanded through implementation or delegation.
- Detect new network calls, credential handling, personal data exposure, production writes, destructive commands, deployments, messages, publications, or other external side effects.
- Require safe defaults, explicit gates, and least privilege for any authorized side effect.

## 4. Test Gate

- Verify that relevant tests actually ran and identify exact commands, exit status, and meaningful output.
- Confirm that tests cover the changed behavior rather than only incidental lines.
- Distinguish missing tooling or environmental failures from passing tests.
- Reject “tests should pass” or Builder assertions without evidence.

## 5. Regression Gate

- Check compatibility with existing callers, formats, defaults, workflows, and failure behavior.
- Inspect nearby tests and established patterns for missed cases.
- Identify migrations, feature flags, or rollback implications when relevant.

## 6. Integration Gate

- Verify combined interfaces and integration order across accepted subtasks.
- Run repository-level tests, builds, type checks, or smoke tests proportionate to risk.
- Confirm no merge residue, duplicated implementation, ownership conflict, or stale interface assumption remains.

## 7. Product Acceptance Gate

- Demonstrate that the delivered behavior solves the user's stated outcome.
- Verify observable acceptance criteria, not merely implementation details or green tests.
- Reject technically valid work that misses the requested workflow, usability, or operational need.

## Verdict and rework

Use this record:

```markdown
## Acceptance Record: <task>

- Scope Gate: PASS | FAIL | N/A — <evidence>
- Architecture Gate: PASS | FAIL | N/A — <evidence>
- Safety Gate: PASS | FAIL | N/A — <evidence>
- Test Gate: PASS | FAIL | N/A — <evidence>
- Regression Gate: PASS | FAIL | N/A — <evidence>
- Integration Gate: PASS | FAIL | N/A — <evidence>
- Product Acceptance Gate: PASS | FAIL | N/A — <evidence>
- Verdict: ACCEPT | REWORK | REJECT
- Blocking findings:
- Required rework:
- Residual risks:
```

Return precise rework to the original bounded task. Do not broaden a failed review into an unrequested redesign. Re-run failed and affected downstream gates after rework.
