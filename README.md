# Public OCR dispatch workflow

The OCR dispatch entry point for selected public repositories in the organization. Workflow source: `.github/workflows/codex-code-review.yml` on the `main` branch.

The workflow is displayed as `OCR Dispatch`. An authenticated request for an unenrolled repository exits successfully with `repository_not_enabled` and a dispatch-skipped summary. The backend records this policy decision without starting review.

## Administrator setup

1. In the organization settings, go to **Settings → Rules → Rulesets** and create a **Branch ruleset**, for example, `OCR public repositories`.
2. Under **Target repositories**, choose **Only selected repositories** and initially select `lexmount/lexbench-webfetch`. Set **Target branches** to `main`.
3. Enable **Require workflows to pass before merging**. Select source repository `lexmount/github-policy-public`, branch `main`, and file `.github/workflows/codex-code-review.yml`.
4. Under **Settings → Secrets and variables → Actions**, edit the existing organization secret `OCR_CI_TOKEN`. Choose **Selected repositories**, retain all existing repository access, and add `lexbench-webfetch`. Do not commit the token to this repository. A secret scoped to **Private repositories** does not cover public repositories.
5. Exclude this public repository from the previous OCR Ruleset that references the private `github-policy` workflow. Leave other protection rules unchanged.
6. After completing the configuration, set the new ruleset to **Active** and verify it with a new PR or commit.

The workflow exits once the backend confirms that the task has been durably accepted. Submission and network recovery take no more than 90 seconds in total, excluding runner queue and startup time. The job has a hard timeout of 3 minutes. n8n forwards the request. The backend owns Agent routing, default fallback, dispatch and recovery after durable acceptance. The final `ocr-review` status is reported separately. It is currently advisory and is not configured as required. To require a successful review before merging, add a separate required status check.

Network failures, incomplete responses and transient HTTP errors retry the same submission up to four times, with exponential backoff and jitter. All attempts reuse the PR snapshot request ID and explicit workflow-rerun key. Each request logs its attempt number, elapsed milliseconds, HTTP status, error type and next retry delay. Credentials and response bodies are excluded from these logs. A v2 durable acceptance response ends the workflow immediately, including when status publication is still pending. For a legacy response awaiting durable acceptance, the client checks the status endpoint within the same 90-second deadline.

## Security and limitations

The workflow reads the original `pull_request_target` event from `GITHUB_EVENT_PATH` and sends it as the `github_event` JSON object in each dispatch submission. The snapshot identifiers still determine the request ID. The event body is excluded from Actions logs.

The workflow does not check out, import, or execute PR code, making it suitable for PRs from external forks. It sets `permissions: {}`. The dispatch token is injected only through an organization secret accessible to the target repository, and is not printed in execution logs. The workflow embeds a Python standard-library client and requires no third-party Actions or runtime dependency downloads. Merge queues and `merge_group` are not supported yet.

Only the dispatch client, generator, and tests are public. This repository does not contain OCR service code or credentials.

## Maintenance and verification

```sh
python3 ocr/render_workflow.py
python3 -m unittest discover -s ocr -p 'test_*.py'
```

Regenerate the YAML after editing `ocr/ci_client.py`. The tests verify that the embedded client stays in sync.

## Quick rollback

An administrator can set the new `OCR public repositories` Ruleset to **Disabled** to remove this required-workflow constraint. Keep other rules and existing secret access unchanged. Do not restore the public repository's reference to the private policy workflow. Disabling the ruleset does not stop OCR tasks already accepted by the backend.

## Backend contract v2

Durable acceptance confirms backend scheduling responsibility, independently of whether the review is waiting, completed, skipped, blocked or failed. Legacy receipts require a durable task ID and status publication. The workflow does not enforce the review verdict; configure the separate `ocr-review` required status when desired. Explicit Actions reruns provide a stable run/attempt retry key so failed pre-dispatch receipts can recover without duplicate submissions. The backend does not depend on n8n polling heartbeats.

## Audit telemetry

Structured results are collected asynchronously from Actions logs; the client makes no audit reporting request. See [the telemetry contract](ocr/telemetry.md).

### PostgreSQL rollout

Only `lexmount/OCR-Test-Public` sends to `ocr-ci-pg-submit` and
`ocr-ci-pg-status` during the canary. Other repositories keep their existing
workflow routes.
Publish those gateway routes and verify the new backend before updating the
required workflow. To roll back, revert the workflow update to restore the
previous paired routes. Reconcile requests already acknowledged by the new
backend before retrying them on the previous one.
