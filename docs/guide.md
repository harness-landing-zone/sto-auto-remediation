# Pipeline guide

[Overview](../README.md)

This guide covers the two pipelines that build on the main setup in the [README](../README.md#setup-walkthrough):

- [Remediate an existing STO scan (From Scan)](#remediate-an-existing-sto-scan-from-scan)
- [Remediate scans across several connectors (Dynamic)](#remediate-scans-across-several-connectors-dynamic)
- [Scan a list of repositories on a schedule (Daily)](#scan-a-list-of-repositories-on-a-schedule-daily)

Every pipeline runs the Auto-Remediation agent and opens draft pull requests on each run. Both triggers ship disabled. Replace every placeholder, keep Harness expressions (anything starting with `<+`) unchanged, and run each pipeline once by hand on a test repository before enabling its trigger.

Supported repositories are Harness Code and GitHub. Bitbucket is not currently supported. See [Supported source code providers](../README.md#supported-source-code-providers).

## Remediate an existing STO scan (From Scan)

[`pipelines/from-scan.yaml`](../pipelines/from-scan.yaml) · `STO_AI_Remediation_From_Scan` · [On STO Scan Success trigger](../triggers/on-sto-scan-success.yaml)

Use From Scan when repositories are already onboarded to STO and scanned there, all through one SCM connector, and you want to turn the findings of a scan into pull requests. Run it by hand for a chosen scan, or start it automatically after each scan with the On STO Scan Success trigger.

### How it works

1. **Resolve** reads an execution of `HARNESS_RSPM_SCAN_PLACEHOLDER`, the pipeline that Harness creates automatically to run STO repository scans, through the Harness pipeline API. Keep this identifier unchanged. It finds the scanned repository, branch and SCM provider, and collects the job ID of every scanner step.
2. **Remediate** clones the scanned branch and runs the Auto-Remediation agent once per scanner job, two at a time and 60 seconds apart.
3. Each agent run opens a draft pull request against the scanned branch when it finds eligible findings.

| Identifier | Where it is used |
| --- | --- |
| Scan execution ID (`planExecutionId`) | The `scan_execution_id` input of From Scan. The trigger supplies it automatically. |
| Scanner job ID (`JOB_ID`) | Collected by Resolve and passed to each agent run as `scan_id`. |
| From Scan execution ID | Where to find the remediation logs. |

### 1. Before you begin

- Complete the [Prerequisites](../README.md#prerequisites) and enable the [feature flags and settings](../README.md#required-feature-flags-and-settings) for From Scan.
- For GitHub repositories, create a GitHub connector with token-based API access that can clone, push branches and open pull requests. Run **Test Connection** and record its identifier.
- Choose one test repository with a known Semgrep or Gitleaks finding of Medium severity or higher.

### 2. Onboard and scan the repository

1. Follow [Onboard Code Repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories). Select the repository and branch, and choose **Semgrep** and **Gitleaks**.
2. Start a scan. When it succeeds, open the **Vulnerabilities** tab and confirm there is at least one eligible finding.
3. Record the scan's **pipeline execution ID**.

### 3. Import From Scan

1. Copy [`pipelines/from-scan.yaml`](../pipelines/from-scan.yaml) and replace the placeholders:

   | Placeholder | Value |
   | --- | --- |
   | `<your_org>`, `<your_project>` | Organization and project identifiers used by the scan |
   | `<your_github_connector>` | GitHub connector identifier. It appears twice: in the `scm_connector` variable and in the Agent step's `scm_connector_ref`. Keep both the same. For Harness Code repositories, set both to `""`. |
   | `<your_llm_connector>` | LLM connector reference, with its scope prefix if needed |

2. In **Pipelines → Create a Pipeline**, open the YAML editor, paste the definition and save. Confirm the identifier is `STO_AI_Remediation_From_Scan`.
3. Limit who can edit and run the pipeline.

The Agent step's `scm_connector_ref` must be a literal value. Harness expands the Agent step before pipeline expressions are resolved, so an expression in that field causes the pipeline to fail at start.

The Remediate stage declares these permissions: code repository view and push, pipeline view and execute, input set view, connector view and access, AI gateway access, and STO scan and issue view. Harness intersects them with the RBAC of the identity running the pipeline.

### 4. Run From Scan

Run From Scan manually with `scan_execution_id` set to the recorded ID. Always set the ID on manual runs: when it is empty, the pipeline uses the latest successful scan in the project, which may be a different repository.

| Checkpoint | Expected result |
| --- | --- |
| Resolve Scans | Status `Success`, with the repository, branch and connector of your test repository. |
| Scanner jobs | One job ID per scanner step (Semgrep and Gitleaks). |
| Remediate stage | The clone of the scanned branch succeeds. |
| Remediate step group | One agent run per scanner job. |

The pipeline clones the branch by name. If the branch has moved since the scan, rescan it and use the new execution ID.

### 5. Review the results

1. Check each agent run in the execution logs. A run reports `ZERO_IN_SCOPE` when no findings are eligible or an open remediation pull request already covers them.
3. On the original scan, open **Vulnerabilities** and check the **Remediation Agent** panel for pull request links. See [Monitor remediation executions](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent#monitor-remediation-executions).
4. Review each pull request as described in [Review the pull request](../README.md#6-review-the-pull-request).

### 6. Run automatically after each scan

The [On STO Scan Success trigger](../triggers/on-sto-scan-success.yaml) starts From Scan whenever an STO repository scan in the project succeeds, and passes the scan's execution ID. It ships disabled.

1. Set the organization and project identifiers. Replace `<run_as_user_id>`, or choose **Run pipeline as** in the trigger UI, with a least-privileged identity that can run the pipeline and use the connectors.
2. Import the trigger on the From Scan pipeline and enable it.
3. Run one new repository scan. Under **Triggers → Events**, confirm exactly one From Scan execution started with the new scan's execution ID, and repeat the checks in [step 4](#4-run-from-scan).

The trigger matches every successful repository scan in the project. Use it in projects where every onboarded repository should be remediated, and exclude remediation fix branches from scheduled scans to avoid repeated runs.

As an alternative to this trigger, the Remediation Agent can be set to [run automatically after a scan](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent#run-automatically-after-a-scan) from the STO **Agents** page.

### Stop and clean up

1. Disable the trigger.
2. Cancel queued or running executions.
3. Close unneeded pull requests and delete their fix branches.
4. Revoke tokens created for testing.

## Remediate scans across several connectors (Dynamic)

[`pipelines/dynamic.yaml`](../pipelines/dynamic.yaml) · `STO_AI_Remediation_Dynamic`

Use Dynamic instead of From Scan when the repositories scanned in STO are reached through different SCM connectors, for example several GitHub organizations each with its own connector.

From Scan is tied to one connector because the Agent step's `scm_connector_ref` must be a fixed value: Harness expands the Agent step before pipeline expressions are resolved. Dynamic works around this. Its Resolve stage reads the scan, picks the connector for the scanned repository, and writes the whole remediation stage as YAML with that connector as a literal value. A [Dynamic stage](https://developer.harness.io/harness-platform/use-harness-platform/pipelines/dynamic-execution-pipeline) then runs the generated YAML.

1. Enable dynamic execution: the `PIPE_DYNAMIC_PIPELINES_EXECUTION` feature flag and the account setting **Allow Dynamic Execution for Pipelines**. The pipeline-level setting is already in the YAML.
2. Copy [`pipelines/dynamic.yaml`](../pipelines/dynamic.yaml) and replace `<your_org>`, `<your_project>` and `<your_llm_connector>`.
3. In the **Resolve Scans** step, edit the `CONNECTORS` map so each repository name points to its GitHub connector identifier:

   ```python
   CONNECTORS = {
       "payments-api": "github_payments_org",
       "web-frontend": "github_web_org",
   }
   ```

   Repositories not in the map use the `scm_connector` variable (`<your_github_connector>`). Harness Code repositories need no connector.
4. Import the pipeline and run it with an explicit `scan_execution_id`. Check that the Resolve step prints the expected repository, branch, connector and scanner job IDs, then review the pull requests as in [step 5 of From Scan](#5-review-the-results).
5. To start Dynamic after each scan, copy the [On STO Scan Success trigger](../triggers/on-sto-scan-success.yaml) and change `pipelineIdentifier` and the `identifier` in `inputYaml` to `STO_AI_Remediation_Dynamic`.

Notes:

- The Resolve step prints the generated stage definition to the log for traceability. It includes repository and branch names.
- The agent's `max_fix_attempts` is `3` (From Scan uses `5`).
- Any provider other than Harness Code or GitHub stops the run with an error.

## Scan a list of repositories on a schedule (Daily)

[`pipelines/daily.yaml`](../pipelines/daily.yaml) · `STO_AI_Remediation_Daily` · [Daily 0900 trigger](../triggers/daily-0900.yaml)

Daily runs the [Scan and Remediate](../pipelines/scan-and-remediate.yaml) pipeline once for each Harness Code repository in a list, as separate child executions, two at a time.

1. Import and test `STO_AI_Remediation` first, following the [Setup walkthrough](../README.md#setup-walkthrough). Daily calls it by identifier.
2. Import Daily and edit the `REPOS` list in the **List Repos** step. Replace `<repo-1>`, `<repo-2>` and `<repo-3>` and remove unused entries. Every listed repository must have the selected branch.
3. Run Daily manually. Check each child execution's repository, branch, scan results and pull requests.
4. Import the Daily 0900 trigger. Set the organization and project identifiers and replace `<run_as_user_id>`, or choose **Run pipeline as** in the trigger UI, with a least-privileged identity.
5. Adjust the schedule. The default cron expression `0 9 * * *` runs at 09:00 in the `Europe/London` time zone.
6. Enable the trigger.

To stop future runs, disable the trigger. Executions already started continue until they finish or are cancelled.

Daily needs `PIPE_ENABLE_STRATEGY_FOR_CHAINED_PIPELINES`, `PIPE_POPULATE_STEP_DETAILS_IN_RUNTIME_ID_FOR_STRATEGY_CHILD_NODES` and, for the scheduled trigger, `PIPE_ENFORCE_TRIGGER_EXECUTOR_IDENTITY`. See [Required feature flags and settings](../README.md#required-feature-flags-and-settings).
