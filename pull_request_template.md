<!-- Write for a teammate who will release this change without the original conversation. Replace all prompts. Keep small changes brief. -->

## Problem and Asana task

[Asana task title](TASK_URL)

<!-- Who is affected, what happens today and what should happen? Link companion PRs and link this PR back from Asana. Keep private details out of public PRs. -->

## What changed and why

- `File or component` — explain the change, the reason for it and the observable result.

<!-- Cover relevant changes to user workflows, APIs, data or schema, startup, workers, dependencies and cost. -->

## Rollout

<!-- Complete every stage. Write “None” and a short reason when no action is needed. Separate planned work from completed work. Give the owner, environment, exact commands or UI steps and expected result for each manual action. Use configuration key names only. -->

1. **Before merge** — prerequisites, approvals, companion PR order and anything that must be ready before merging triggers a release.
2. **After merge and during deployment** — what runs automatically, what someone must run, and in what order. Include migrations, configuration, service or worker restarts and feature flags where relevant.
3. **After deployment** — follow-up work, a smoke check with the expected result, and what to monitor. Specify any backfill, cleanup or later activation.
4. **Rollback or recovery** — when to stop, how to restore service and how to verify recovery. Flag irreversible data changes and give a safe recovery plan.

## Verification

- Relevant test commands or manual scenarios and their results
- Remaining gaps, risks or decisions, who owns them and which step must wait

## Before merge — reviewer checklist

- [ ] The change meets the linked task’s acceptance criteria. The description explains what changed and why.
- [ ] The approach is as simple as the task allows. Focused unit and regression coverage and test results are clear.
- [ ] I can follow the rollout in order, distinguish automatic and manual actions, verify success and recover safely.
- [ ] All blocking review comments and pre-merge prerequisites are resolved.
