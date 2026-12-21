# Harness STO Auto-Remediation Pipelines

Pipeline templates that turn Harness Security Testing Orchestration (STO) findings into reviewed pull requests. A scan identifies static analysis (SAST) and secret findings, the Harness Auto-Remediation agent proposes a fix on a separate branch, and a developer reviews and merges the change through the normal code review process.

## Contents

- [Overview](#overview)
- [Why this approach](#why-this-approach)
- [Supported source code providers](#supported-source-code-providers)
- [When to use which pipeline](#when-to-use-which-pipeline)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Required feature flags and settings](#required-feature-flags-and-settings)
- [Setup walkthrough](#setup-walkthrough)
- [Usage](#usage)
- [Scope and limitations](#scope-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Further reading](#further-reading)

## Overview

Security scanners are good at finding issues but leave the fix to developers, which is where backlogs build up. These templates close that gap inside Harness:

1. **Scan.** STO runs Semgrep (SAST) and Gitleaks (secrets), plus OSV for dependency visibility.
2. **Resolve.** The pipeline identifies the scanner jobs from the scan so each one can be remediated independently.
3. **Remediate.** The Harness-managed `remediationAgent` worker agent reads the findings, prepares a fix on a new branch and opens a draft pull request against the scanned branch.
4. **Review.** A developer reviews the diff, the validation evidence and the original finding, then decides whether to merge.

The pipelines never push to the scanned branch and never merge. The pull request is the control point.

## Why this approach

- **Fixes arrive where developers already work.** Findings become pull requests with a diff and context, rather than tickets that need to be triaged and reproduced.
- **Humans stay in control.** Every change goes through branch protection, required checks and code review. Nothing is merged automatically.
- **One pipeline per job, one change per scanner.** Each scanner job is remediated separately, which keeps pull requests small and easy to review.
- **Scoped access.** Each stage declares the minimum [agent permissions](https://developer.harness.io/harness-platform/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/permissions) it needs. Harness intersects these with the RBAC of the user or service account running the pipeline, so the agent can never exceed that identity's access.
- **Built on product capabilities.** The templates orchestrate the Harness-managed [Auto-Remediation agent](https://developer.harness.io/harness-ai/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/harness-managed-agents#auto-remediation) rather than reimplementing it, so improvements to the agent apply without changes to the templates.
- **Flexible entry points.** Run on demand for one repository, on a schedule across many, or automatically after a scan completes.

## Supported source code providers

| Provider | Status |
| --- | --- |
| Harness Code | Supported. No SCM connector is needed. |
| GitHub | Supported. Requires a GitHub connector with write access (see [Prerequisites](#prerequisites)). |
| Bitbucket (Cloud and Data Center) | **Not currently supported.** |

> [!NOTE]
> **Bitbucket is not currently supported for agent-generated pull requests.** The Harness [Remediation Agent documentation](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent) lists GitHub and Harness Code as the supported SCM providers. STO can still [scan Bitbucket repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories), and developers can raise a pull request for an individual finding from the STO UI using [Fix security issues using Harness AI](https://developer.harness.io/security-testing-orchestration/use-sto/sto-remediate-issues/ai-based-remediations). Check the [STO release notes](https://developer.harness.io/release-notes/security-testing-agent/security-testing-orchestration) for changes to provider support.

## When to use which pipeline

Start from the situation that matches yours. Each row links to the Harness documentation for the capability it relies on.

| Your situation | Use | Why | Harness docs |
| --- | --- | --- | --- |
| Code is in **Harness Code** and you want to scan and fix a repository in one run, on demand or from a CI trigger | **Scan and Remediate** (`scan-and-remediate.yaml`) | Simplest setup. No SCM connector and no STO repository onboarding. Scans and fixes in the same execution. | [Auto-Remediation agent](https://developer.harness.io/harness-ai/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/harness-managed-agents#auto-remediation) |
| Several **Harness Code** repositories should be scanned and fixed on a schedule | **Daily** (`daily.yaml`) with the Daily 0900 trigger | Runs Scan and Remediate for each repository in a list, two at a time, as separate executions. | [Cron triggers](https://developer.harness.io/harness-platform/use-harness-platform/triggers/schedule-pipelines-using-cron-triggers) |
| Repositories (**GitHub** or Harness Code) are already onboarded to STO and scanned there, all through **one** SCM connector | **From Scan** (`from-scan.yaml`), optionally with the On STO Scan Success trigger | Reuses the scans STO already runs. Can start automatically after every scan. | [Remediation Agent](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent), [Onboard Code Repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories) |
| Scanned repositories are reached through **different SCM connectors**, for example several GitHub organizations | **Dynamic** (`dynamic.yaml`) | The Agent step needs its connector as a fixed value, so a normal pipeline is tied to one connector. Dynamic picks the connector for each scanned repository and generates the remediation stage at runtime with a Dynamic stage. | [Dynamic execution pipelines](https://developer.harness.io/harness-platform/use-harness-platform/pipelines/dynamic-execution-pipeline) |
| You want remediation after every scan with **no custom pipeline** | The Remediation Agent's built-in **Run automatically after the scan completes** setting | Configured on the STO **Agents** page. Supports GitHub and Harness Code. | [Run automatically after a scan](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent#run-automatically-after-a-scan) |
| Code is in **Bitbucket** | None of these pipelines. Use STO's **Create pull request** on individual findings. | Agent-generated pull requests do not support Bitbucket yet. STO can still scan Bitbucket repositories, and a developer can raise an AI-generated fix as a pull request from the finding. | [Fix security issues using Harness AI](https://developer.harness.io/security-testing-orchestration/use-sto/sto-remediate-issues/ai-based-remediations) |

## Repository layout

| Path | Identifier | Purpose |
| --- | --- | --- |
| [`pipelines/scan-and-remediate.yaml`](pipelines/scan-and-remediate.yaml) | `STO_AI_Remediation` | Scans one Harness Code repository and remediates its Semgrep and Gitleaks findings. **Recommended starting point.** |
| [`pipelines/daily.yaml`](pipelines/daily.yaml) | `STO_AI_Remediation_Daily` | Runs `STO_AI_Remediation` for a list of Harness Code repositories, two at a time. |
| [`pipelines/from-scan.yaml`](pipelines/from-scan.yaml) | `STO_AI_Remediation_From_Scan` | Remediates the findings of an existing STO repository scan. |
| [`pipelines/dynamic.yaml`](pipelines/dynamic.yaml) | `STO_AI_Remediation_Dynamic` | Same as From Scan, but chooses the SCM connector per repository and generates the remediation stage at runtime. |
| [`triggers/daily-0900.yaml`](triggers/daily-0900.yaml) | `Daily_0900` | Cron trigger for the Daily pipeline. |
| [`triggers/on-sto-scan-success.yaml`](triggers/on-sto-scan-success.yaml) | `On_STO_Scan_Success` | Starts From Scan when an STO repository scan succeeds. |
| [`docs/guide.md`](docs/guide.md) | | Step-by-step guide for the From Scan, Dynamic and Daily pipelines and their triggers. |

All templates use placeholders such as `<your_org>`, `<your_project>`, `<your_repo>`, `<your_github_connector>`, `<your_llm_connector>` and `<run_as_user_id>`. Replace every placeholder before importing, and keep Harness expressions (anything starting with `<+`) unchanged.

`HARNESS_RSPM_SCAN_PLACEHOLDER` is not a placeholder to replace. It is the identifier of the pipeline that Harness creates automatically in each project to run STO repository scans. From Scan, Dynamic and the On STO Scan Success trigger use it to find scan executions, so leave it unchanged.

Every pipeline runs the Auto-Remediation agent on each run. Both triggers ship disabled, so nothing runs automatically until you enable them.

## Prerequisites

- A Harness SaaS account with **Security Testing Orchestration**, **Continuous Integration** and **Harness AI Worker Agents**.
- **Build infrastructure.** The CI stages are defined with Harness Cloud (`runtime: type: Cloud`). To run them on your own delegate-based infrastructure, replace the `platform` and `runtime` blocks in each CI stage with your infrastructure definition, for example a Kubernetes cluster connector.
- **Harness AI enabled:** Account Settings → Default Settings → Harness AI.
- **An LLM connector in the AI category** backed by Anthropic Claude. The Auto-Remediation agent currently requires a Claude backend. See [Anthropic Model Connector](https://developer.harness.io/harness-ai/use-harness-ai/connect-with-ai/anthropic-model-connector).
- **A source code repository:**
  - *Harness Code:* a repository in the same project. No connector required.
  - *GitHub:* a GitHub connector with **API access using a personal access token (or fine-grained token)** that can clone, push branches and open pull requests on the target repository. Connectors that authenticate with a GitHub App do not provide the token the agent needs to push.
- **Branch protection** on the target branch: required reviews, required status checks and no direct pushes.
- **A test repository** with a known Semgrep or Gitleaks finding of Medium severity or higher, for the first run. Use synthetic, non-functional secrets only.
- Optional: a **scan validation pipeline** and **build validation pipeline** in the same project, so the agent can rescan and build each fix before opening the pull request. See [Auto-Remediation inputs](https://developer.harness.io/harness-ai/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/harness-managed-agents#auto-remediation-inputs).

## Required feature flags and settings

Some capabilities used by these templates are behind feature flags. Feature flags are enabled by Harness Support: open a ticket listing the flags you need and the account ID.

### Feature flags

| Feature flag | Needed for | Pipelines | Reference |
| --- | --- | --- | --- |
| `HARNESS_TOKEN_INJECT` | Stage-level `permissions:` blocks and the scoped stage token (`HARNESS_TOKEN`) used by the Resolve step | All | [Agent permissions](https://developer.harness.io/harness-platform/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/permissions) |
| `PIPE_ENFORCE_TRIGGER_EXECUTOR_IDENTITY` | Worker agent runs started by a trigger, executed as the trigger's **Run pipeline as** identity | Daily (scheduled), From Scan (event trigger) | [Agent permissions](https://developer.harness.io/harness-platform/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/permissions) |
| `AST_AI_AGENTS`, `AST_REMEDIATION_AGENT` | STO agents and the Remediation Agent | All | [Remediation Agent](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent) |
| `AST_REPOSITORIES`, `AST_ONBOARDING`, `AST_HARNESS_SCANNER_SETTINGS` | STO repository onboarding and repository scans | From Scan, Dynamic | [Onboard Code Repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories) |
| `PIPE_DYNAMIC_PIPELINES_EXECUTION` | The `Dynamic` stage type | Dynamic | [Dynamic execution pipelines](https://developer.harness.io/harness-platform/use-harness-platform/pipelines/dynamic-execution-pipeline) |
| `SYSTEM_EVENTS_TRIGGERS` | Triggering a pipeline when another pipeline succeeds | From Scan (event trigger) | |
| `PIPE_ENABLE_STRATEGY_FOR_CHAINED_PIPELINES`, `PIPE_POPULATE_STEP_DETAILS_IN_RUNTIME_ID_FOR_STRATEGY_CHILD_NODES` | Looping over a chained pipeline stage | Daily | |

Flags without a public reference are not described in the Harness documentation. Some may already be enabled or generally available in your account; Harness Support can confirm which apply.

### Account settings

| Setting | Location | Needed for |
| --- | --- | --- |
| Harness AI | Account Settings → Default Settings → Harness AI | All |
| Allow Dynamic Execution for Pipelines | Account Settings → Default Settings → Pipeline | Dynamic |
| Allow Dynamic Execution for Pipeline | Pipeline → Advanced Options → Dynamic Execution Settings | Dynamic (already set in the YAML) |

### Check your account

Account settings are visible to account administrators under **Account Settings → Default Settings**. Feature flags have no settings page in the Harness UI, so use the checks below. Harness Support can confirm the full list for your account.

| What to check | How |
| --- | --- |
| Harness AI | **Account Settings → Default Settings → Harness AI** is enabled. |
| Dynamic execution | **Account Settings → Default Settings → Pipeline → Allow Dynamic Execution for Pipelines** is enabled, and **Dynamic** is offered as a stage type when you add a stage (`PIPE_DYNAMIC_PIPELINES_EXECUTION`). |
| STO agents (`AST_AI_AGENTS`, `AST_REMEDIATION_AGENT`) | **Security Testing Orchestration → Agents** is available and lists the Remediation Agent. |
| Repository onboarding (`AST_REPOSITORIES`, `AST_ONBOARDING`) | You can onboard a repository from **Security Testing Orchestration** as described in [Onboard Code Repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories). |
| Stage token (`HARNESS_TOKEN_INJECT`) | Saving a pipeline with a stage `permissions:` block succeeds, and a Run step in that stage sees a non-empty `HARNESS_TOKEN` environment variable. |
| Everything else | Save and run each pipeline once against the test repository. A missing flag shows up as a YAML validation error on save or a failure at pipeline start. |

To see every flag enabled in your account, Harness describes how to export the list from the browser in [Get feature flag list for a specific account](https://developer.harness.io/harness-platform/knowledge-base-and-faqs/articles/get-feature-flag-list-for-a-specific-account).

## Setup walkthrough

This walkthrough uses **Scan and Remediate** (`STO_AI_Remediation`) on a Harness Code repository. It is the simplest path and needs no SCM connector. Steps for the other pipelines follow in [Usage](#usage).

### 1. Prepare the project

1. Choose a Harness project for the rollout. Start with a non-production project and a single test repository.
2. Confirm the [feature flags and settings](#required-feature-flags-and-settings) are enabled, using [Check your account](#check-your-account).
3. Protect the default branch of the test repository: require pull request review and block direct pushes.

### 2. Create the LLM connector

1. Go to **Project Settings → Connectors → New Connector** and choose the Anthropic connector in the AI category.
2. Configure it with an Anthropic API key, an Amazon Bedrock API key or a cloud connector, as described in [Anthropic Model Connector](https://developer.harness.io/harness-ai/use-harness-ai/connect-with-ai/anthropic-model-connector).
3. Record the connector reference, including its scope prefix if it is defined at org or account level (for example `account.anthropic`).

### 3. Import the pipeline

1. Copy [`pipelines/scan-and-remediate.yaml`](pipelines/scan-and-remediate.yaml) and replace the placeholders:

   | Placeholder | Value |
   | --- | --- |
   | `<your_org>`, `<your_project>` | Organization and project identifiers |
   | `<your_repo>` | Harness Code repository name |
   | `<your_llm_connector>` | LLM connector reference from step 2 |

2. In **Pipelines → Create a Pipeline**, open the YAML editor, paste the definition and save.

### 4. Run the pipeline

1. Run the pipeline on the test repository and the branch you want to scan.
2. Confirm the Semgrep, Gitleaks and OSV steps complete. Open the **Vulnerabilities** tab on the execution to see the findings. The scanner steps use `fail_on_severity: none`, so a successful run does not mean there are no findings.
3. The **Remediate** step group then runs once per scanner (Semgrep, then Gitleaks), starting 60 seconds apart. Each agent run prepares a fix and opens a draft pull request.

### 5. Check the agent runs

1. Check the outcome of each run in the execution logs. A run reports `ZERO_IN_SCOPE` and skips remediation when there are no eligible findings or an open remediation pull request already covers them.

### 6. Review the pull request

1. Open the pull request from the **Remediation Agent** panel on the original finding, or from the repository.
2. Confirm it targets the scanned branch from a separate fix branch, and that the scanned branch is unchanged.
3. Review the diff for unrelated edits and behavioural changes.
4. Check the validation evidence. If no scan or build validation pipeline is configured, run your tests and rescan the fix branch before approving.
5. Merge through your normal review process.

> [!IMPORTANT]
> If a finding is a real credential, revoke or rotate it immediately. Removing it from the latest commit does not remove it from repository history.

## Usage

### Pipeline inputs

| Input | Pipelines | Description |
| --- | --- | --- |
| `branch` | Scan and Remediate, Daily | Branch to scan and fix. Defaults to `main`. |
| `scan_execution_id` | From Scan, Dynamic | Execution ID of an STO repository scan. If empty, the latest successful scan in the project is used. Always set it for manual runs. |
| `scm_connector` | From Scan, Dynamic | GitHub connector for repositories that are not in Harness Code. In Dynamic, the default for repositories not listed in the `CONNECTORS` map. |

### Guides

| Pipeline | Guide |
| --- | --- |
| Scan and Remediate | [Setup walkthrough](#setup-walkthrough) |
| From Scan | [Remediate an existing STO scan](docs/guide.md#remediate-an-existing-sto-scan-from-scan) |
| Dynamic | [Remediate scans across several connectors](docs/guide.md#remediate-scans-across-several-connectors-dynamic) |
| Daily | [Scan a list of repositories on a schedule](docs/guide.md#scan-a-list-of-repositories-on-a-schedule-daily) |

See [When to use which pipeline](#when-to-use-which-pipeline) to choose.

### Stop and clean up

1. Disable any triggers.
2. Cancel queued or running executions.
3. Close unneeded pull requests and delete their fix branches.
4. Revoke tokens created for testing.

## Scope and limitations

- **Finding types.** The agent remediates **SAST** and **SECRET** findings at Critical, High and Medium severity. Dependency (SCA) findings from OSV are reported but not remediated.
- **One pull request per scanner job.** A scan can produce several pull requests, or none.
- **Branch, not commit.** The remediation stage clones the branch by name. If the branch moved since the scan, rescan before remediating.
- **No merge step.** The templates never merge. Enforce review and push restrictions in your code host.
- **Validation is optional.** `scan_pipeline` and `build_pipeline` are empty by default. Set them to have the agent validate each fix before the pull request opens.
- **Endpoint.** The Resolve step calls `https://app.harness.io/gateway`. Update it if your account is hosted on a different Harness cluster.
- **Logging.** From Scan prints the trigger payload and the triggering identity for traceability. Remove those lines if your logging policy requires it.
- **Data handling.** Source code and findings are sent to the configured LLM. Confirm this is approved for each repository in scope.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Resolve fails or finds no jobs | `HARNESS_TOKEN_INJECT` is enabled, `scan_execution_id` belongs to a successful STO repository scan, and the API endpoint matches your cluster. |
| Pipeline fails to start with an Agent template expansion error | `scm_connector_ref` is a literal value, and a GitHub connector uses token-based API access rather than a GitHub App. |
| Agent fails with HTTP 403 when pushing | The stage `permissions:` block is present and the executing identity has push access to the repository. |
| `ZERO_IN_SCOPE`, no pull request | Finding type and severity are in scope, and no open remediation pull request already covers the finding. |
| Trigger does not fire | The source pipeline and status in the trigger condition, the trigger's **Events** tab, and `SYSTEM_EVENTS_TRIGGERS`. |
| Agent does not start | The executing identity can use the LLM connector, and Harness AI is enabled. |

## Further reading

- [Harness Managed Worker Agents: Auto-Remediation](https://developer.harness.io/harness-ai/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/harness-managed-agents#auto-remediation)
- [STO Remediation Agent](https://developer.harness.io/security-testing-orchestration/use-sto/agents/remediation-agent)
- [Agent permissions for Harness Worker Agents](https://developer.harness.io/harness-platform/use-harness-ai/core-capabilities/in-your-pipelines/worker-agent/permissions)
- [Onboard Code Repositories](https://developer.harness.io/security-testing-orchestration/new-to-sto/get-started/onboard-code-repositories)
- [Dynamic execution pipelines](https://developer.harness.io/harness-platform/use-harness-platform/pipelines/dynamic-execution-pipeline)
- [Fix security issues using Harness AI](https://developer.harness.io/security-testing-orchestration/use-sto/sto-remediate-issues/ai-based-remediations)
