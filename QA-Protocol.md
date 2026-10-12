# QA Protocol

This page defines the **rules** every defect in this repository follows. Established during Activity 2 of the
Project Management course (CO2) and applied identically to all issues.

## 1. Issue Body Format

Every issue is filed using the body below (template lives at `.github/ISSUE_TEMPLATE/QA_issue_template.md`):

```markdown
## Summary
<one-line description>

## Expected Behavior / Actual Behavior / Steps to Reproduce

## Root Cause Analysis (5-Why)
1..5 Why chain ending in: **ROOT CAUSE:** <statement>

## Labels
severity: high|medium|low · type: bug|enhancement

## Proposed Resolution
branch, approach, verification plan

## Resolution Log
| Date | Commit | Note |
```

## 2. Lifecycle Rules

1. **Log first, fix second.** Every defect begins as a GitHub Issue with reproduction steps *before* any code is written.
2. **One defect → one branch.** Each fix lives on `fix/issue-<N>-<slug>`, merged to `main` with an explicit "closes #N" merge commit.
3. **Commit traces to issue.** Commit messages use the `fixes #N` keyword so the issue and commit cross-reference automatically.
4. **Severity drives priority.** High (safety/function) → Medium (reliability) → Low (efficiency/polish).
5. **No close without evidence.** An issue is only closed when the verification test in `testing/QA_test_log.md` passes.
6. **Regression sweep before declaring production-ready.** All prior fixes re-run after every merge batch.

## 3. Root-Cause Techniques

- **5-Why:** mandatory per issue; the chain must end at a systemic cause (policy/design gap), not a symptom.
- **Fishbone (Ishikawa):** used to group defects across issues into Measurement / Logic / Environment / Process bones — see the consolidated analysis in the Activity report.

## 4. Labels Used

| Label | Meaning |
|---|---|
| `bug` | Functional defect |
| `enhancement` | Improvement / power / efficiency item |
| `high` | Safety or core-function impact |
| `medium` | Reliability impact |
| `low` | Efficiency / polish impact |

## 5. Current Issue Status

See [[Issue-Index]] for the live table of all 5 issues with fix commits and branches.
