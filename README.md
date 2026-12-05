# ci-runner-workflows

Trusted reusable workflows that run on the organization's self-hosted runner pool.
Changes land by pull request with code-owner review only.

## backend-shards.yml

`.github/workflows/backend-shards.yml` runs the backend merge-queue test shards of
`future-agi/future-agi`. It is a reusable workflow (`on: workflow_call`) with one
caller: that repository's `.github/workflows/backend-queue-gce.yml` ("Backend GCE
shards"), which calls it at one pinned full commit SHA of this repository's `main`.

- **Job-level guards.** Every job runs only for the `future-agi/future-agi` repository,
  a `workflow_dispatch` run of the "Backend GCE shards" workflow
  (`backend-queue-gce.yml`) on a `gh-readonly-queue/dev/` or `gh-readonly-queue/main/`
  branch, triggered by `github-actions[bot]`. Any other caller, event, branch or actor
  (a person's dispatch or re-run included) skips every job.
- **Runners.** The `validate` job checks the shard plan input against its schema on a
  GitHub-hosted runner, with no token permissions. The `shard` job needs it and runs on
  the dedicated self-hosted runner group (labels `self-hosted`, `fagi-gce-c3d-4`):
  ephemeral spot VMs, one job per VM. That runner group admits only this file, at the
  same pinned SHA (selected workflows).
- **Limits.** `contents: read` only; no secrets; checkout does not persist credentials;
  every action is pinned to a full commit SHA; no cache; every job times out within
  60 minutes.

A change here takes effect only once the caller's pin and the runner group's
selected-workflow entry both move to the new commit.
