# polaris-kb

The knowledge base for projects driven by the [polaris](https://github.com/zhengyong14/polaris) plugin. Code lives in each project's own repo; this repo holds the records.

## Layout

```
<project>/
  _project/          notes for the whole project (ideas, deployment)
  <feature>/
    project.yaml     stage machine: events, changes, steps, artifacts
    requirement.md
    plan.md
    reviews/         code and SQL reviews; reviews/sql/ holds check and revert scripts
    testing/         test-cases.md, evidence/, reports/
  TEST-REPORTS.md    every test report, newest first
```

Stages: initiated, requirement, planning, development, testing, closed.

## Rules

- Skills append to `project.yaml`; nothing is edited or removed.
- Only the `main` branch. Claude commits and pushes here after each change (the owner's standing go-ahead, for this repo only).
- Commit messages: `kb(<project>/<feature>): <what changed>`.
