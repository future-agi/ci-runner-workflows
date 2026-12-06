# ci-runner-workflows

Trusted reusable workflows that run on the organization's self-hosted runner pool.
Changes are meant to land by pull request. `.github/CODEOWNERS` names one owning team,
`@future-agi/ci-workflow-owners`, for every path. A code-owner review becomes required
only when this repository's `main` ruleset requiring it is enabled, and that waits until
the team exists, is visible and has write access to this repository, with at least two
members; per GitHub's documentation (not yet read back here), a team GitHub cannot use
assigns no code owner, so the requirement would not apply. The ruleset's configuration of record is kept with the runner pool's design, not
in this repository.

## backend-shards.yml

`.github/workflows/backend-shards.yml` runs the backend merge-queue test shards of
`future-agi/future-agi`. It is a reusable workflow (`on: workflow_call`) written for one
caller: that repository's `.github/workflows/backend-queue-gce.yml` ("Backend GCE
shards"). The caller must call it at one pinned full commit SHA of this repository's
`main`, never a branch or tag.

- **Job-level guards.** The guards admit only bot-dispatched runs of the caller on dev
  merge-queue branches: the `future-agi/future-agi` repository, a `workflow_dispatch`
  run of the "Backend GCE shards" workflow (`backend-queue-gce.yml`, at a
  `gh-readonly-queue/dev/` ref), on a `gh-readonly-queue/dev/` branch, with
  `github-actions[bot]` as the triggering actor. A run that fails any of these (a
  person's dispatch or re-run, another event, another workflow or a `main` or other
  branch included) skips every job.
- **What the guards do not do.** They identify the caller by name and path, not by
  content: the caller file is read from the merge group's queue branch, and any
  upstream workflow job holding a workflow token with `actions: write` can dispatch a
  run that passes. Only this file is pinned to a commit SHA.
- **Code that runs on the pool.** The `shard` job checks out the merge group's commit
  and runs that commit's own code on the pool VM: its setup scripts, `.ci` helpers,
  test configuration and tests.
- **Fork pull requests.** This file does not check where a merge group's pull requests
  come from. The caller's route job must send to GitHub-hosted runners any merge group
  that contains a pull request whose head repository is not `future-agi/future-agi`,
  and any group whose pull requests it cannot all resolve; see `future-agi/future-agi`
  `.github/scripts/gce_route.py` (being added).
- **Queue entry.** What reaches a dev merge group relies on the review rules of
  `future-agi/future-agi`'s `dev` branch; their current settings are recorded with the
  pool's go/no-go, not here.
- **Runners.** The `validate` job checks the shard plan input against its schema on a
  GitHub-hosted runner, with no token permissions. The `shard` job needs it and asks for
  the labels `self-hosted` and `fagi-gce-c3d-4`. The self-hosted runner group serving
  those labels must admit only this file, at the same pinned SHA (selected workflows),
  and must run ephemeral VMs, one job per VM.
- **Limits.** `contents: read` only; no secrets; checkout does not persist credentials;
  every action is pinned to a full commit SHA; no cache; every job times out within
  60 minutes.

A change here takes effect only once the caller's pin and the runner group's
selected-workflow entry both move to the new commit.
