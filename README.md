# EasyMeet AI — CI Runner

This public repository contains **CI workflows only** for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI). All GitHub Actions validation for EasyMeet AI is initiated and executed from this repository; do not create a parallel application CI workflow in the private source repository.

## Run validation

1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`. Scope it only to the private `EasyMeet_AI` repository with Contents: Read-only permission.
2. For a manual run, open **Actions → EasyMeet source validation → Run workflow**.
3. Select `phase1`, `phase3` or `both`. The default is `both`.

The workflow checks out the current `phase-1/core-mvp` branch head for both suites. PR #38 has been merged, so Phase 3 now runs against the integrated Phase 1 branch rather than a closed pull-request merge ref. It runs frontend type-check/build, reproducible server dependency installation with `npm ci`, server unit and Firestore emulator tests, server type-check/build and a Docker image build. A one-shot lockfile-generation job is available through the `[generate-server-lock]` push marker.

## Automatic run convention

A push to `main` in this CI repository that changes either this README or `.github/workflows/validate-source.yml` starts both Phase 1 and Phase 3 validations. After making a source-only implementation update in the private repository, the project execution process updates the **CI trigger marker** below in this README. That creates the CI-repository push event, so the latest private `phase-1/core-mvp` branch is revalidated by both suites without adding application code to this public repository.

**CI trigger marker:** `2026-12-01 — Revalidate CI after staging workflow reuses existing CORS-allowlisted Firebase channel`

## Security boundaries

- Workflow permissions are read-only.
- The private source token is used only for checkout and is not persisted in the checkout configuration.
- Do not add private application files, provider credentials, Firebase secrets, OAuth secrets or production data to this public repository.
- Deployments, production operations and live provider acceptance remain separate release gates.

A successful CI run validates the exact PR merge ref checked out by that run only. It is not production acceptance or approval to merge/deploy.

## Phase 3 validation checkpoint

The push-triggered `validate-source.yml` workflow validates the latest `phase-1/core-mvp` branch head in both Phase 1 and Phase 3 suites. PR #38 is merged; source integration is complete. Phase 3 closeout includes automated provider simulations and API-contract checks; organisation-only provider acceptance remains a separately documented account-access gate.


## Firebase staging preview deployment

The separate workflow `EasyMeet Firebase staging preview deploy` publishes only a seven-day Firebase Hosting preview channel from the merged private source branch `phase-1/core-mvp`. It never deploys to the live Hosting channel and does not modify Firestore rules, indexes, OAuth configuration, or production resources.

Before running it, configure these in this CI repository:

**Repository secret**
- `FIREBASE_SERVICE_ACCOUNT`: JSON key for a dedicated deploy service account on project `easymeetai-80440`. Grant only the roles required for Firebase Hosting preview deployment and preview-domain authorisation (Firebase Hosting Admin and Firebase Authentication Admin; API Keys Viewer if required by the Firebase CLI). Never commit the key.

**Repository variables**
- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID` (must equal `easymeetai-80440`)
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_STORAGE_BUCKET` (optional)

These are Firebase Web App configuration values used by the browser build, not server credentials. The workflow checks that the required entries exist without printing their values. `SOURCE_REPO_READ_TOKEN` must remain configured with read-only access to the private application repository.

The workflow maps the `staging` target to Hosting site `easymeetai-80440-staging` and refreshes the existing `phase3-outlook-test` channel (seven-day expiry). Reusing the existing channel preserves its current preview origin, which is already on the API's exact CORS allowlist. It points the frontend to the existing `easymeet-api-preview.onrender.com` API; update that API service to `phase-1/core-mvp` and confirm its health before running the frontend deployment. The workflow is intentionally separate from source validation. It runs only after an explicit manual dispatch or a maintainer-created `.staging-deploy-trigger` marker commit.
