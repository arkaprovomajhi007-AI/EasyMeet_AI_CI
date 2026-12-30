# EasyMeet AI — CI Runner

This public repository contains **CI workflows only** for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI). It checks the two consolidated development lines without copying application source or secrets into this repository.

## Run validation

1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`. Scope it only to the private `EasyMeet_AI` repository with Contents: Read-only permission.
2. For a manual run, open **Actions → EasyMeet source validation → Run workflow**.
3. Select `phase3`, `phase4`, `phase5`, `phase6` or `both`. The default is `both`. An optional `source_ref` input validates a review branch instead of the pinned consolidated branch.

The workflow pins the source refs:
- `phase3` → `phase-3/final-consolidated`
- `phase4` → `phase-4/ai-meeting-intelligence`
- `phase5` → `phase-5/workflow-automation`
- `phase6` → `phase-6/final-readiness`

Each target runs frontend type-check/build, server unit and Firestore Emulator tests, server type-check/build, and a server Docker image build. A one-shot lockfile-generation job remains available through the `[generate-server-lock]` push marker.

## Branch and release boundaries

- **Phase 3** is the release candidate containing the V3 workspace, persistent alert/action dismissal, provider integration code and simulations, and Conversational Intelligence V2. The only provider acceptance checks intentionally deferred are organisation-account validation for Microsoft Teams, Zoom and Webex, pending suitable organisation access.
- **Phase 4** is a separate evidence-linked meeting-intelligence line based on the consolidated Phase 3 branch. It must not be merged into Phase 3 as part of the Phase 3 closeout.
- **Phase 5** validates provider-native Zoom/Webex meeting and transcript lifecycles, automatic transcript-to-MoM processing, combined organiser-controlled reader grants, and single-active-browser sign-in.
- Organisation-account acceptance, staging/browser acceptance and production deployment remain distinct from automated CI. A green CI run validates only the exact checked-out branch head.

## Automatic run convention

A push to `main` in this CI repository that changes either this README or `.github/workflows/validate-source.yml` starts consolidated branch validation. By default it validates Phase 3 and Phase 4. Include `[phase3-only]`, `[phase4-only]`, `[phase5-only]` or `[phase6-only]` in the commit message to validate only that phase. An optional `[source-ref=branch-name]` marker selects the source branch for the selected phase. After a source-only implementation update in the private repository, update the **CI trigger marker** below. The runner still checks out the private source repository read-only and does not copy application source or secrets into this repository.

**CI trigger marker:** `2026-12-29 — Validate null-preserving Webex insight metadata mapping and staging-wide MoM [phase6-only] [source-ref=phase-6/final-readiness]`.

## Security boundaries

- Workflow permissions are read-only.
- The private source token is used only for checkout and is not persisted in the checkout configuration.
- Do not add private application files, provider credentials, Firebase secrets, OAuth secrets or production data to this public repository.
- Deployments, production operations and live provider acceptance remain separate release gates.

<!-- automated phase6 validation trigger -->

<!-- automated phase6 validation retry 2 -->

<!-- automated phase6 validation retry 3 -->

<!-- automated phase6 validation retry 4 -->

<!-- automated phase6 validation batch 5 -->

<!-- automated phase6 validation batch 5 corrected staging guard -->

<!-- automated phase6 validation batch 6 -->

<!-- automated phase6 validation batch 7 -->

<!-- automated phase6 validation batch 8: transcript lifecycle diagnostic stage regression [phase5-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 9: post-type-fix validation and dependency audit [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 10: lockfile-aligned dependency upgrades and diagnostics [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 11: verify corrected UTF-8 lockfile and runtime dependencies [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 12: fix MoM source-key idempotent replay [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 13: identity-bound mail permission flows and UI [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 14: guarded MoM email worker, grants and consent [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 15: email delivery worker test suite [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 16: Firestore email outbox emulator and index checks [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 17: correct outbox record syntax [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 14: mail outbox, scoped OAuth consent, UI status and worker regressions [phase6-only] [source-ref=phase-6/final-readiness] -->
<!-- phase6-validation-18: revalidate the current Phase 6 branch after aligning email outbox and OAuth regression assertions -->

<!-- automated phase6 validation batch 15: reconcile email suite regressions and validate current delivery path [phase6-only] [source-ref=phase-6/final-readiness] -->
<!-- phase6-validation-20: final email disclaimer and Firestore outbox index regression validation -->

<!-- automated phase6 validation batch 16: preserve Microsoft delegated scopes and finalize email status safeguards [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- automated phase6 validation batch 17: latest exact-head provider-scope and email release readiness regression suite [phase6-only] [source-ref=phase-6/final-readiness] -->
<!-- phase6-validation-21: strict optional-property fixes, grant reset outbox cancellation, and Firestore index validation -->

<!-- automated phase6 validation batch 18: validate current typed mail worker, OAuth upgrade and Firestore reset fixtures [phase6-only] [source-ref=phase-6/final-readiness] -->
<!-- phase6-validation-22: remove duplicate Firestore reset email outbox assertion and validate current branch -->

<!-- automated phase6 validation batch 19: remove duplicate reset outbox assertion and validate latest release head [phase6-only] [source-ref=phase-6/final-readiness] -->
<!-- phase6-validation-23: validate transcript lifecycle import/enqueue counters and MoM generation outcome telemetry -->

<!-- phase6-validation-24: tenant-wide conflict query, collection-group index, different-attendee same-slot and shared-attendee cross-organiser regressions -->

<!-- phase6-validation-25: final tenant conflict query includes drafts for transaction contention; active states plus attendee intersection determine blocking -->

<!-- phase6-validation-26: shared Webex identity, multi-owner webhook fan-out, independent disconnect, draft-inclusive cross-organiser attendee conflicts and privacy-safe UI preflight -->

<!-- phase6-validation-27: re-run after fixing readonly tenant conflict response typing -->

<!-- phase6-validation-28: validate shared Webex owner UID ordering after the exact-head type fix -->

<!-- phase6-validation-29: isolate shared provider OAuth fixtures and re-run exact source validation -->

<!-- phase6-validation-30: revalidate all Phase 6 source after Webex identity helper type fix -->

<!-- phase6-validation-31: validate latest Webex mapping writer type narrowing and all prior fixes -->

<!-- phase6-validation-32: validate completed-meeting event wakeups for both transcript and MoM workers -->

<!-- phase6-validation-33: validate five-minute MoM recovery fix and organiser workflow dispatch stage diagnostics [source-ref=phase-6/fix-mom-one-shot-and-dispatch-index] -->

<!-- phase6-validation-34: validate tenant-scoped follow-up workflow composite index [source-ref=phase-6/fix-followup-workflow-composite-index] -->

<!-- phase6-validation-35: validate API-owned inference mode and expired workflow dispatch index fallback [phase6-only] [source-ref=phase-6/fix-runtime-inference-and-expired-dispatch] -->


<!-- phase6-validation: remove per-meeting free-test MoM allowlist and classify unknown Firestore publish transaction errors [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation: adjust emulator assertion to test speaker metadata normalisation rather than insight category [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation: assert source entry two, which qualifies for extractive insight, then verify null speaker metadata survives publish and read-back [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation: preserve null speaker attribution on insight read-back and validate the complete current source head [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-36: validate selected @mention forwarding, targeted email-status polling, and access panel state retention on the final readiness branch [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-37: rerun exact Phase 6 after moving selected @mention fixture into the future [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-38: validate grouped transcript evidence, live attendance snapshots, Webex host binding, completed-only Intelligence records, and email rejection diagnostics [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-39: validate single-disclosure evidence rendering in the MoM editing workspace [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-40: validate Webex ended-event organisation binding using data.orgId instead of the opaque envelope orgId [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-41: validate per-meeting attendance refresh with explicit retry override, compact Meeting details and Intelligence transcript deletion confirmation [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-42: revalidate explicit attendance refresh and transcript control changes after strict TS assertion fix [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-43: validate idempotent Firebase auth-state handling and persistent browser-session takeover notices [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-44: validate Webex early host-ended completion for prebound and newly bound meeting instances [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-45: validate Webex ended-instance polling fallback, automatic webhook registration and early completion repository handling [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-46: revalidate Webex early-end lifecycle after binding repository method context [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-47: validate available transcript tile navigation from Meetings details into Intelligence selected transcript view [phase6-only] [source-ref=phase-6/final-readiness] -->

<!-- phase6-validation-48: validate transcript navigation and stale availability reset in Meeting details [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-49: validate independent attendance notice consent, consent revocation, Google OAuth scope freshness and Gmail RPC ErrorInfo diagnostics [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-50: persist scope changes returned during OAuth refresh; rerun independent attendance consent and Gmail provider diagnostics [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-51: use the same tenant-scoped active employee snapshot to resolve department/team mentions; tolerate normalised label casing and stale lowercase search fields [phase6-only] [source-ref=phase-6/final-readiness] -->


<!-- phase6-validation-52: browser-session claim recovery and visibility-aware polling remediation [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-53: fix review branch frontend typecheck findings [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-54: quota-aware 503 retry handling and admin audit on-demand [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-55: Firestore read/write request instrumentation [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-56: add worker-level Firestore metrics [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-57: fix Firestore instrumentation test doubles [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-58: measure Firestore transaction.getAll and async failures [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-59: durable transcript lifecycle due-work queue, transactional event wiring, and paged one-time backfill [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-60: transcript metadata/ETag and bounded paged reads; transactional due-work queue fixture isolation [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-61: transcript pagination fixture correction, coalesced email outbox wake-up, and bounded MoM status queries [phase6-only] [source-ref=phase-6/claude-review-remediation] -->


<!-- phase6-validation-62: bounded dismissed-draft compaction; legacy MoM ordering and transcript metadata route test corrections [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-63: validate exact remediation head after transcript cursor and limit parsing fix [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-final: validate source 52e44b2cd888134b4288faf794b52c89c7a4c41b after MoM projection, quota circuit and legacy alert paging changes [phase6-only] [source-ref=phase-6/claude-review-remediation] -->
 
<!-- phase6-validation-final2: validate source 465aff9e24ca95fb368af76fc6bdb016797b31ba after due-time MoM worker and test fixes [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-next: validate source a8822e27936e7649f7aa923491b8ce62d5920a4f after server type-check fixes [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-next: validate source b3b8d6048d20dfea39dd1587d3714c3c8ca64e57 after worker log type correction [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-final-exact: validate source e0f4872baed765482488014448d0733d028c1d2f including lease fairness and shared limiter circuit [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-test-isolation: validate source 1bc369b6b9176592e8ee0cab2ade8a7689f7ec12 after backoff fixture isolation [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-resume: exact-head validation for 1bc369b6b9176592e8ee0cab2ade8a7689f7ec12 [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-exact: retry exact Claude remediation source head 1bc369b6b9176592e8ee0cab2ade8a7689f7ec12 -->

<!-- phase6-validation-64: visibility-gated Intelligence transcript refresh and final worker audit [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-65: attendance retry-backoff write-amplification regression suite [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-65b: attendance API test syntax fix [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-66: chunked transcript storage, scoped meeting reuse, bounded dismissals and meeting poll reduction [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-66b: transcript metadata tenant type fix [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-67: fix emulator findings after chunk storage migration [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-68: final scoped dismissal and membership cooldown fix [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-69: fix dismissal effect membership dependency [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-70: unchanged attendance snapshot write suppression and return-contract fix [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-70: attendance stable-snapshot no-op with unavailable retry preservation [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-71: event-driven email worker and targeted Admin pending-sign-in polling [phase6-only] [source-ref=phase-6/claude-review-remediation] -->

<!-- phase6-validation-72: fix worker runOnce coalescing and Admin JSON test middleware [phase6-only] [source-ref=phase-6/claude-review-remediation] -->
