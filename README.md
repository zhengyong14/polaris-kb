# polaris-kb

The knowledge base for projects driven by the [polaris](https://github.com/zhengyong14/polaris) plugin. Code lives in each project's own repo; this repo holds the records.

## Layout

```
<project>/
  _project/          notes for the whole project (ideas, deployment)
    design/          the project's theme, design rules and shared components
  YYYY-MM-DD-<name>/ one feature, e.g. 2026-11-09-core
    project.yaml     stage machine: events, changes, steps, artifacts
    requirement.md
    plan.md
    reviews/         code and SQL reviews; reviews/sql/ holds check and revert scripts
    testing/         test-cases.md, evidence/, reports/
    web/             the frontend: its own project.yaml, screens.md, mockups/, plan.md, testing/
  TEST-REPORTS.md    every test report, newest first
```

## Naming

A feature folder is the date the feature started plus a name of two to four words. The date never changes. Everywhere else (commit messages, code branches, talking to Claude) use the name without the date, e.g. `core`.

Stages: initiated, requirement, planning, development, testing, closed.

Frontend stages, in `web/project.yaml`: mockup, waiting, refine, development, testing, closed.

## Rules

- Skills append to `project.yaml`; nothing is edited or removed.
- Only the `main` branch. Claude commits and pushes here after each change (the owner's standing go-ahead, for this repo only).
- Commit messages: `kb(<project>/<name>): <what changed>`, e.g. `kb(crothos/core): …`.
