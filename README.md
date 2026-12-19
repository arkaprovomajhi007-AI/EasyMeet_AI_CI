# EasyMeet AI — CI Runner

This public repository contains **CI workflows only** for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI). It checks the two consolidated development lines without copying application source or secrets into this repository.

## Run validation

1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`. Scope it only to the private `EasyMeet_AI` repository with Contents: Read-only permission.
2. For a manual run, open **Actions → EasyMeet source validation → Run workflow**.
3. Select `phase3`, `phase4`, `phase5` or `both`. The default is `both`. An optional `source_ref` input validates a review branch instead of the pinned consolidated branch.

The workflow pins the source refs:
- `phase3` → `phase-3/final-consolidated`
- `phase4` → `phase-4/ai-meeting-intelligence`
- `phase5` → `phase-5/workflow-automation`

Each target runs frontend type-check/build, server unit and Firestore Emulator tests, server type-check/build, and a server Docker image build. A one-shot lockfile-generation job remains available through the `[generate-server-lock]` push marker.

## Branch and release boundaries

- **Phase 3** is the release candidate containing the V3 workspace, persistent alert/action dismissal, provider integration code and simulations, and Conversational Intelligence V2. The only provider acceptance checks intentionally deferred are organisation-account validation for Microsoft Teams, Zoom and Webex, pending suitable organisation access.
- **Phase 4** is a separate evidence-linked meeting-intelligence line based on the consolidated Phase 3 branch. It must not be merged into Phase 3 as part of the Phase 3 closeout.
- **Phase 5** validates provider-native Zoom/Webex meeting and transcript lifecycles, automatic transcript-to-MoM processing, combined organiser-controlled reader grants, and single-active-browser sign-in.
- Organisation-account acceptance, staging/browser acceptance and production deployment remain distinct from automated CI. A green CI run validates only the exact checked-out branch head.

## Automatic run convention

A push to `main` in this CI repository that changes either this README or `.github/workflows/validate-source.yml` starts consolidated branch validation. By default it validates Phase 3 and Phase 4. Include `[phase3-only]`, `[phase4-only]` or `[phase5-only]` in the commit message to validate only that phase. An optional `[source-ref=branch-name]` marker selects the source branch for the selected phase. After a source-only implementation update in the private repository, update the **CI trigger marker** below. The runner still checks out the private source repository read-only and does not copy application source or secrets into this repository.

**CI trigger marker:** `2026-12-19 — Phase 5 exact-head validation after removing all directory invitation/acceptance paths and adding live role/permission refresh for signed-in employees. Covers direct verified-email onboarding, immediate role propagation, two-person Administrator approvals, legacy Admin non-escalation, tenant dispatch and MoM paging, bare-@ lookup, provider-health paging, alert pagination and workflow diagnostics (source head c0a8068de55ecd3dfd9198e750f27ceec28fe952) [phase5-only] [source-ref=phase-5/workflow-automation].`

## Security boundaries

- Workflow permissions are read-only.
- The private source token is used only for checkout and is not persisted in the checkout configuration.
- Do not add private application files, provider credentials, Firebase secrets, OAuth secrets or production data to this public repository.
- Deployments, production operations and live provider acceptance remain separate release gates.
