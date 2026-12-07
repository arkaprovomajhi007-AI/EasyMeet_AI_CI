# EasyMeet AI — CI Runner

This public repository contains **CI workflows only** for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI). It checks the two consolidated development lines without copying application source or secrets into this repository.

## Run validation

1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`. Scope it only to the private `EasyMeet_AI` repository with Contents: Read-only permission.
2. For a manual run, open **Actions → EasyMeet source validation → Run workflow**.
3. Select `phase3`, `phase4` or `both`. The default is `both`.

The workflow pins the source refs:
- `phase3` → `phase-3/final-consolidated`
- `phase4` → `phase-4/ai-meeting-intelligence`

Each target runs frontend type-check/build, server unit and Firestore Emulator tests, server type-check/build, and a server Docker image build. A one-shot lockfile-generation job remains available through the `[generate-server-lock]` push marker.

## Branch and release boundaries

- **Phase 3** is the release candidate containing the V3 workspace, persistent alert/action dismissal, provider integration code and simulations, and Conversational Intelligence V2. The only provider acceptance checks intentionally deferred are organisation-account validation for Microsoft Teams, Zoom and Webex, pending suitable organisation access.
- **Phase 4** is a separate evidence-linked meeting-intelligence line based on the consolidated Phase 3 branch. It must not be merged into Phase 3 as part of the Phase 3 closeout.
- Organisation-account acceptance, staging/browser acceptance and production deployment remain distinct from automated CI. A green CI run validates only the exact checked-out branch head.

## Automatic run convention

A push to `main` in this CI repository that changes either this README or `.github/workflows/validate-source.yml` starts both consolidated branch validations. After making a source-only implementation update in the private repository, update the **CI trigger marker** below. The push event revalidates the pinned Phase 3 and Phase 4 branches without adding application source or secrets to this public repository.

**CI trigger marker:** `2026-12-07 — Validate Phase 3 source 14dbfdacd0700515102372e8c27d19bf539ee81f, including server-owned Firebase AI Logic inference, pending rejection/correction and explicit-title guards, slot-versioned manual form-to-conversation draft synchronisation, stable client turn UUIDs, SHA-256 request fingerprints and replay of persisted turn responses.`

## Security boundaries

- Workflow permissions are read-only.
- The private source token is used only for checkout and is not persisted in the checkout configuration.
- Do not add private application files, provider credentials, Firebase secrets, OAuth secrets or production data to this public repository.
- Deployments, production operations and live provider acceptance remain separate release gates.
