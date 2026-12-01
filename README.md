# EasyMeet AI — CI Runner

This public repository contains **CI workflows only** for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI). All GitHub Actions validation for EasyMeet AI is initiated and executed from this repository; do not create a parallel application CI workflow in the private source repository.

## Run validation

1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`. Scope it only to the private `EasyMeet_AI` repository with Contents: Read-only permission.
2. For a manual run, open **Actions → EasyMeet source validation → Run workflow**.
3. Select `phase1`, `phase3` or `both`. The default is `both`.

The workflow checks out the current `phase-1/core-mvp` branch head for Phase 1 and GitHub's synthetic `refs/pull/38/merge` result for consolidated Phase 3 PR #38. This validates the proposed Phase 3 merge against its Phase 1 base. It runs frontend type-check/build, reproducible server dependency installation with `npm ci`, server unit and Firestore emulator tests, server type-check/build and a Docker image build. A one-shot lockfile-generation job is available through the `[generate-server-lock]` push marker.

## Automatic run convention

A push to `main` in this CI repository that changes either this README or `.github/workflows/validate-source.yml` starts both Phase 1 and Phase 3 validations. After making a source-only implementation update in the private repository, the project execution process updates the **CI trigger marker** below in this README. That creates the CI-repository push event, so the latest private Phase 1 branch head and consolidated Phase 3 PR #38 merge ref are revalidated without adding application code to this public repository.

**CI trigger marker:** `2026-12-01 — Full Phase 1 + Phase 3 validation of current PR #38 head after independent IT provider selectors and Google Calendar + Zoom simulations at 1d167f9`

## Security boundaries

- Workflow permissions are read-only.
- The private source token is used only for checkout and is not persisted in the checkout configuration.
- Do not add private application files, provider credentials, Firebase secrets, OAuth secrets or production data to this public repository.
- Deployments, production operations and live provider acceptance remain separate release gates.

A successful CI run validates the exact PR merge ref checked out by that run only. It is not production acceptance or approval to merge/deploy.

## Phase 3 validation checkpoint

The push-triggered `validate-source.yml` workflow validates the latest Phase 1 branch head and the synthetic merge ref for consolidated Phase 3 PR #38. The PR mergeability and final source diff still require review before merging. Phase 3 closeout includes automated provider simulations and API-contract checks; organisation-only provider acceptance remains a separately documented account-access gate.
