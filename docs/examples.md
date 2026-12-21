# Daily and Dynamic pipelines

[Overview](../README.md) · [Remediate an existing STO scan](walkthrough.md)

Both pipelines run the Auto-Remediation agent on every run. Replace `<your_org>` and `<your_project>`, keep Harness expressions (anything starting with `<+`) unchanged, and run each pipeline once by hand on a test repository before scheduling it.

## Scan a list of repositories on a schedule

[Daily pipeline](../pipelines/daily.yaml) · `STO_AI_Remediation_Daily` · [Daily 0900 trigger](../triggers/daily-0900.yaml)

Daily runs the [Scan and Remediate](../pipelines/scan-and-remediate.yaml) pipeline once for each repository in a list, as separate child executions, two at a time.

1. Import and test `STO_AI_Remediation` first, following the [Setup walkthrough](../README.md#setup-walkthrough). Daily calls it by identifier.
2. Import Daily and edit the `REPOS` list in the **List Repos** step. Every listed repository must have the selected branch.
3. Run Daily manually. Check each child execution's repository, branch, scan results and pull requests.
4. Import the Daily 0900 trigger. Set the organization and project identifiers and replace `<run_as_user_id>`, or choose **Run pipeline as** in the trigger UI, with a least-privileged identity.
5. Adjust the schedule. The default cron expression `0 9 * * *` runs at 09:00 in the `Europe/London` time zone.
6. Enable the trigger.

To stop future runs, disable the trigger. Executions already started continue until they finish or are cancelled.

Daily needs `PIPE_ENABLE_STRATEGY_FOR_CHAINED_PIPELINES`, `PIPE_POPULATE_STEP_DETAILS_IN_RUNTIME_ID_FOR_STRATEGY_CHILD_NODES` and, for the scheduled trigger, `PIPE_ENFORCE_TRIGGER_EXECUTOR_IDENTITY`. See [Required feature flags and settings](../README.md#required-feature-flags-and-settings).

## Generate the remediation stage at runtime

[Dynamic pipeline](../pipelines/dynamic.yaml) · `STO_AI_Remediation_Dynamic`

Dynamic does the same work as [From Scan](walkthrough.md), but the Resolve stage generates the remediation stage at runtime with the repository, branch, connector and scanner job IDs written in as literal values. A `Dynamic` stage then runs it. This lets each run choose the connector from the scanned repository's provider: the `scm_connector` variable for GitHub, or no connector for Harness Code. Any other provider stops the run with an error.

1. Enable dynamic execution: the `PIPE_DYNAMIC_PIPELINES_EXECUTION` feature flag and the account setting **Allow Dynamic Execution for Pipelines**. See [Dynamic execution pipelines](https://developer.harness.io/harness-platform/use-harness-platform/pipelines/dynamic-execution-pipeline). The pipeline setting is already in the YAML.
2. Replace `<your_github_connector>` and `<your_llm_connector>`.
3. Run with an explicit `scan_execution_id`. Check that the Resolve step prints the expected repository, branch, connector and scanner job IDs, then review the pull requests.

Differences from From Scan:

- The Resolve step prints the generated stage definition to the log. It includes repository and branch names. Remove the print if your logging policy requires it.
- The agent's `max_fix_attempts` is `3` (From Scan uses `5`).
- No trigger is included. To start Dynamic after each scan, copy the On STO Scan Success trigger and change the pipeline identifier.
