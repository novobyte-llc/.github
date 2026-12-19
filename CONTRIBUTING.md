# Contributing

## Testing changes

- Add or update focused unit tests for the main behavior you change. Reuse existing coverage where it already checks that behavior.
- For bug fixes, add or update a regression test that fails before the fix and passes after it. Use the smallest test that exercises the failure.
- Run the relevant tests before requesting review. In the PR, list the commands and results, and explain any checks you couldn’t run.

## Pull request descriptions

Every PR, including drafts, documentation changes and PRs created by agents, must explain the problem, what changed, why and how the author verified it. Follow the [PR template](pull_request_template.md) even if your tool starts with a blank description. Link related work and keep the body current as the implementation changes.

Put a visible **Rollout** section in the description. A teammate should be able to release the change using the PR. Cover prerequisites before merge, the deployment sequence after merge, post-deployment actions and verification, and rollback or recovery. Identify the people or roles responsible for manual actions and what automation handles. Include safe commands, configuration key names and expected results. Never include credentials or private customer data.

Keep each step proportional to the change. If a stage needs no action, say why. If a step is unknown, identify who will confirm it and what must wait. Reviewers should request missing instructions before approval.
