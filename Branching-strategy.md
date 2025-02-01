### `master`
main branch for the project.
Contains 2 workflow files:
1. `pr_master.yml` triggers after PR is created from the current working branch into the `master` branch. Workflow runs all `e2e` tests from the current working branch.
2. `night_run.yml` triggers by scheduled time (Runs at 3:00 AM UTC which is 6:00 AM in Kyiv timezone (UTC+3)). Workflow runs only `smoke` (health) tests from the `master` branch.

### `release`
The main branch is used to release/deploy the project.
Contains 1 workflow file:
1. `e2e.yml` triggers after `deployment_status.state == 'success'`. Workflow runs all `e2e` tests from the `master` branch.